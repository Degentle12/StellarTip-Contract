# Course Registry Contract

A Soroban smart contract for managing courses on the Orivex platform. This contract handles course lifecycle, learner enrollment, module-completion tracking, soulbound badge minting, and reward-payout triggering.

## Overview

The Course Registry contract provides functionality to:
- Create and manage courses with per-course instructor ownership
- Enroll learners and track per-module progress
- Verify module completion (admin-only verification)
- Mint soulbound badges and trigger USDC rewards on course completion
- Transfer course ownership between instructors
- Upgrade the contract WASM with storage-schema migration

## Architecture

```
                               ┌──────────────┐
                               │  CourseReg.  │
                               └──┬───┬───┬───┘
                                  │   │   │
                    ┌─────────────┘   │   └─────────────┐
                    ▼                 ▼                 ▼
            ┌───────────┐    ┌───────────┐     ┌───────────┐
            │  BadgeNFT  │    │ BadgeNFT  │     │   BadgeNFT │
            │  (mint)    │    │  (revoke) │     │  (verify)  │
            └───────────┘    └───────────┘     └───────────┘
```

The contract is wired via `set_reward_pool_address` and `set_badge_nft_address` to the RewardPool and BadgeNFT contracts respectively. These must be configured before course completions trigger payouts or badge mints.

## Core Functions

### Initialization & Configuration

#### `initialize(env: Env, admin: Address)`

Sets the Protocol Admin in instance storage. Must be called once upon deployment.

**Parameters:**
- `env`: The Soroban environment
- `admin`: The protocol admin address (must be authenticated via `require_auth()`)

**Panics:** If `DataKey::Admin` is already present (re-initialization guard).

**Auth model:** `admin.require_auth()` — the caller's signature must match the supplied address, preventing front-runner attacks.

---

#### `set_reward_pool_address(env: Env, admin: Address, reward_pool_address: Address)`

Registers the RewardPool contract address so the registry can trigger payouts on course completion.

**Panics:**
- `"Contract not initialized"` if `initialize()` was never called
- `"Unauthorized: Caller is not the protocol admin"` if `admin` doesn't match the stored admin

**Note:** The RewardPool must additionally whitelist the CourseRegistry via `add_approved_spender` before payouts will execute.

---

#### `set_badge_nft_address(env: Env, admin: Address, badge_nft_address: Address)`

Registers the BadgeNFT contract address so the registry can mint soulbound badges on course completion.

**Panics:** Same auth checks as `set_reward_pool_address`.

---

### Course Lifecycle

#### `create_course(env: Env, admin: Address, instructor: Address, total_modules: u32, metadata_hash: BytesN<32>) -> u32`

Registers a new course on-chain. Allocates a monotonically-increasing course ID starting at 1.

**Parameters:**
- `env`: The Soroban environment
- `admin`: Protocol admin address (must be authenticated)
- `instructor`: The course instructor's address
- `total_modules`: Number of modules in the course (must be > 0 and ≤ `DEFAULT_TOTAL_MODULES_BOUND` = 1000)
- `metadata_hash`: 32-byte IPFS CID hash pointing to course metadata

**Returns:** The newly assigned course ID (u32).

**Events:** Emits `CourseCreated { id, instructor, total_modules }`

**Panics:**
- `"Contract not initialized"` if `initialize()` was never called
- `"Unauthorized: Caller is not the protocol admin"`
- `"total_modules must be greater than 0"`
- `"total_modules exceeds bound"` if > 1000
- `"Course ID limit reached"` if `u32::MAX` courses exist

---

#### `get_course(env: Env, id: u32) -> Course`

Returns the full `Course` struct for the given course ID.

**Returns:** `Course { instructor: Address, total_modules: u32, metadata_hash: BytesN<32>, active: bool }`

**Panics:** `"Course not found"` if the course ID has no record.

---

#### `set_course_status(env: Env, admin: Address, id: u32, active: bool)`

Toggles a course's active flag. Deactivated courses remain in storage (preserving learner progress), but block new enrollments.

**Events:** Emits `CourseStatusChanged { id, active }`

**Panics:**
- `"Contract not initialized"`
- `"Unauthorized: Caller is not the protocol admin"`
- `"Course not found"`

---

#### `update_metadata(env: Env, id: u32, new_hash: BytesN<32>)`

Replaces a course's IPFS metadata hash. Only callable by the current course instructor (`course.instructor.require_auth()`).

**Events:** Emits `MetadataUpdated { id, instructor, new_hash }`

**Panics:** `"Course not found"`

---

#### `transfer_ownership(env: Env, current_instructor: Address, new_instructor: Address, course_id: u32)`

Transfers course ownership to a new instructor. Only callable by the current instructor.

**Events:** Emits `OwnershipTransferred { course_id, previous_instructor, new_instructor }`

**Panics:**
- `"Course not found"`
- `"Unauthorized: Caller is not the course instructor"`

---

#### `course_count(env: Env) -> u32`

Returns the total number of courses currently registered on-chain. Returns 0 if no courses have been created.

---

### Enrollment & Progress

#### `enroll(env: Env, learner: Address, id: u32)`

Enrolls a learner in an active course, initializing their progress to 0. The learner must authenticate via `require_auth()`.

**Panics:**
- `"Course not found"` if the course doesn't exist
- `"Course is not active"` if the course is deactivated
- `"Learner already enrolled"` if a progress record already exists

---

#### `get_progress(env: Env, learner: Address, id: u32) -> u32`

Returns a learner's current module-completion count for a course. Returns 0 if the learner has not enrolled (no `DataKey::Progress` slot).

---

#### `is_course_finished(env: Env, learner: Address, id: u32) -> bool`

Returns `true` when the learner's stored progress is ≥ `course.total_modules`. Progress values exceeding total_modules also count as finished (defensive check).

**Panics:** `"Course not found"`

---

### Module Completion & Rewards

#### `complete_module(env: Env, verifier: Address, learner: Address, id: u32)`

Records a verifier-confirmed module completion. Only callable by the Protocol Admin. Follows the checks-effects-interactions pattern.

On the **final module** (when progress reaches `total_modules`):
1. Mints a soulbound badge via the configured BadgeNFT contract
2. Attempts to distribute a reward via RewardPool; if it fails, a pending reward record is stored for later retry

**Events:** Emits `ModuleCompleted { learner, course_id, new_progress }` — and `CourseCompleted { learner, course_id, reward_amount }` on the final module if reward distribution succeeds.

**Panics:**
- `"Contract not initialized"`
- `"Unauthorized: Caller is not the protocol admin"`
- `"Course not found"`
- `"Course already completed"` if progress already reached total_modules

---

#### `claim_completion_reward(env: Env, learner: Address, course_id: u32)`

Allows a learner to retry claiming a pending course completion reward that wasn't distributed during `complete_module` (e.g. due to a transient RewardPool failure). The learner must authenticate.

**Panics:** `"No pending reward for this learner and course"` if no pending reward record exists.

---

### Upgrade & Migration

#### `upgrade_contract(env: Env, admin: Address, new_wasm_hash: BytesN<32>)`

Replaces the contract WASM with the supplied hash. Admin-only.

**Events:** Emits `ContractUpgraded { admin, new_wasm_hash }`

**Panics:**
- `"Not initialized"`
- `"Unauthorized"`

---

#### `migrate(env: Env, admin: Address)`

Applies pending storage-schema migrations. Must be called by the admin in the first transaction after `upgrade_contract`.

**Version transition table:**

| from | to | changes |
|------|----|---------|
| 0    | 1  | Writes initial `Version = 1` marker; no struct changes |

**Panics:**
- `"Not initialized"`
- `"Unauthorized"`
- `"Already at current version"` if called when already at latest version

---

#### `contract_version(env: Env) -> u32`

Returns the schema version stored in instance storage. Returns 0 for pre-versioning contracts.

---

## Storage Layout

The contract uses Soroban's persistent and instance storage with the following keys:

| DataKey Variant | Storage | Type | Description |
|-----------------|---------|------|-------------|
| `Admin` | Instance | `Address` | Protocol admin address |
| `CourseCount` | Instance | `u32` | Monotonically-increasing course counter |
| `BadgeNftAddress` | Instance | `Address` | BadgeNFT contract address |
| `RewardPoolAddress` | Instance | `Address` | RewardPool contract address |
| `Version` | Instance | `u32` | Schema version (0 = pre-versioning) |
| `Course(u32)` | Persistent | `Course` | Course struct keyed by ID |
| `Progress(Address, u32)` | Persistent | `u32` | Learner progress for (learner, course) |
| `PendingReward(Address, u32)` | Persistent | `bool` | Pending reward flag for (learner, course) |

### Course Struct

```rust
pub struct Course {
    pub instructor: Address,
    pub total_modules: u32,
    pub metadata_hash: BytesN<32>,
    pub active: bool,
}
```

## Events

All events use typed Soroban `#[contractevent]` structs.

| Event | Topics | Data Fields |
|-------|--------|-------------|
| `CourseCreated` | `id: u32`, `instructor: Address` | `total_modules: u32` |
| `CourseStatusChanged` | `id: u32` | `active: bool` |
| `MetadataUpdated` | `id: u32`, `instructor: Address` | `new_hash: BytesN<32>` |
| `OwnershipTransferred` | `course_id: u32`, `previous_instructor: Address` | `new_instructor: Address` |
| `ModuleCompleted` | `learner: Address`, `course_id: u32` | `new_progress: u32` |
| `CourseCompleted` | `learner: Address`, `course_id: u32` | `reward_amount: i128` |
| `ContractUpgraded` | `admin: Address` | `new_wasm_hash: BytesN<32>` |

## Authentication Model

| Function | Who Can Call | Auth Mechanism |
|----------|-------------|----------------|
| `initialize` | Any (once) | `admin.require_auth()` — front-runner protection |
| `create_course` | Protocol Admin | `admin.require_auth()` + stored admin check |
| `set_course_status` | Protocol Admin | `admin.require_auth()` + stored admin check |
| `set_reward_pool_address` | Protocol Admin | `admin.require_auth()` + stored admin check |
| `set_badge_nft_address` | Protocol Admin | `admin.require_auth()` + stored admin check |
| `complete_module` | Protocol Admin (verifier) | `verifier.require_auth()` + stored admin check |
| `upgrade_contract` | Protocol Admin | `admin.require_auth()` + stored admin check |
| `migrate` | Protocol Admin | `admin.require_auth()` + stored admin check |
| `update_metadata` | Course Instructor | `course.instructor.require_auth()` |
| `transfer_ownership` | Current Instructor | `current_instructor.require_auth()` + instructor equality |
| `enroll` | Learner | `learner.require_auth()` |
| `claim_completion_reward` | Learner | `learner.require_auth()` |
| `get_course` | Anyone | None (read-only) |
| `get_progress` | Anyone | None (read-only) |
| `is_course_finished` | Anyone | None (read-only) |
| `course_count` | Anyone | None (read-only) |
| `contract_version` | Anyone | None (read-only) |

## Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `VERSION` | `1` | Current schema version |
| `INITIAL_COURSE_ID` | `1` | First course ID |
| `MAX_COURSE_ID` | `u32::MAX` | Maximum course ID |
| `DEFAULT_TOTAL_MODULES_BOUND` | `1000` | Max modules per course |
| `BASE_REWARD_AMOUNT` | `10_0000000` | 10 USDC (7 decimal places) |

## Cross-Contract Wiring

For end-to-end operation, the contract requires:

1. **BadgeNFT** — Set via `set_badge_nft_address`. Called during `complete_module` (final module) via `mint_badge(registry, learner, course_id)`.
2. **RewardPool** — Set via `set_reward_pool_address`. Must also call `RewardPool.add_approved_spender(admin, course_registry_address)` to whitelist the CourseRegistry as a spender. Called during `complete_module` (final module) via `try_distribute_reward(spender, learner, amount)`.

## Building

```bash
cargo build -p course-registry --release --target wasm32-unknown-unknown
```

## Testing

The contract includes comprehensive tests covering:
- Initialization (auth, double-init protection)
- Course creation (ID increment, bounds, events, unauthorized)
- Metadata updates (instructor-only, events, multiple updates)
- Enrollment (success, multi-learner, already-enrolled, inactive course)
- Progress tracking (zero-init, sequential completion)
- Course completion checks (partial, exact, excess, non-existent)
- Course status toggles (activate/deactivate, unauthorized, non-existent)
- Module completion (incremental, multi-learner, unauthorized, already-completed)
- Badge minting (final module only, multi-learner, multi-course)
- Reward distribution (happy path, no whitelist, no RewardPool configured, pending claim, double-claim prevention)
- Ownership transfers (success, unauthorized, events, metadata update by new owner)
- Storage versioning & migration (v0→v1, idempotency, data preservation, unauthorized)

To run tests:
```bash
cargo test -p course-registry --lib
```

## Implementation Notes

- Course IDs start at 1 and increment monotonically from a `CourseCount` counter in instance storage.
- The `VERSION` constant (currently 1) enables future storage-schema migrations.
- Module completion verification is admin-only because the protocol requires off-chain quiz validation before recording progress on-chain.
- Reward distribution follows checks-effects-interactions: all state is written before cross-contract calls.
- If `complete_module`'s reward payout fails, the learner can retry via `claim_completion_reward`.
- Metadata hashes are validated externally (IPFS CID must be correctly formatted on the client side).
