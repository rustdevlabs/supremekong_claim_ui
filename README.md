# Supreme Kong Claim – Admin Guide

This guide explains **everything an admin can do in the claim UI** and how it connects to the on‑chain Solana program and EVM contracts.

It is written for operators / team members, not end users.

---

## 1. Prerequisites

- You have:
  - The **Solana authority wallet** that owns the claim program (`ClaimState.authority`).
  - The **EVM admin wallet(s)** as needed to manage the underlying NFT contracts (not strictly required for the claim admin panel, but needed when regenerating snapshots).
- Environment for the UI:
  - `claim-ui/.env` or `.env.local` is configured with:
    - `NEXT_PUBLIC_SOLANA_RPC` – the Solana RPC endpoint for the *cluster you care about* (e.g. mainnet, devnet).
    - `NEXT_PUBLIC_PROGRAM_ID` – the deployed `supremekong` program ID.
    - `NEXT_PUBLIC_CLAIM_MINT` – the SPL token mint used for claims.
    - `NEXT_PUBLIC_CLAIM_AUTHORITY` – (optional) the authority public key, used only for labelling.
- The **admin** always loads the UI for the same cluster that the program and snapshots target.

> If you see “Transaction confirmed” but cannot find the tx in a block explorer, you are probably mixing clusters (e.g. UI on devnet, explorer on mainnet).

---

## 2. Accessing the admin panel

1. Start the UI:

```bash
cd claim-ui
npm install   # first time only
npm run dev
```

2. Open `http://localhost:3000/admin`.
3. Connect your **Solana wallet** that holds the **authority** key.
   - The header will show `Authority` if you’re connected with the correct wallet.
4. If the program has been initialized, you’ll see the **Claim state** card and all admin sections.

If the program is **not yet initialized**, you will see the **Initialize** section instead (see below).

---

## 3. Initialize (first‑time setup)

Only do this **once per deployment**.

### 3.1 Preconditions

- You know the final:
  - Merkle roots for contracts 1, 2, 3.
  - Total staked amounts:
    - Contract 1: total “amount” in the snapshot.
    - Contract 2: total weight (sum of `weightForLevel(level)` across all NFTs).
  - Initial claim pools you want to seed for each contract (in token units, respecting `TOKEN_DECIMALS`).
- Your authority wallet **already holds enough SPL tokens** of the chosen mint.

### 3.2 Steps (in `/admin` → “Initialize” card)

1. **Select mint**:
   - In **“Authority token balances”**, pick the SPL mint that will be used for claims.
   - This mint is stored in the `ClaimState` account and used for all three contracts.
2. **Load roots & totals from snapshots (optional but recommended)**:
   - Click **“Load from snapshots”**.
   - This pulls Merkle roots via `/api/merkle-root` and computes:
     - Contract 1 total amount from `snapshot.json`.
     - Contract 2 total weight from `snapshot-contract2.json`.
3. **Review / edit**:
   - `Merkle root 1 / 2 / 3` – 64 hex chars each (32 bytes).
   - `Amount` (contract 1 total_staked_amount, f64).
   - `Amount2` (contract 2 total weight, u64).
   - Initial claim amounts per contract (how many tokens to deposit into the vault initially).
4. **Click “Initialize”**:
   - Your Solana authority wallet:
     - Creates the `ClaimState` and `token_vault` PDAs.
     - Transfers the initial claim amounts from your authority token account into the vault.
     - Stores the merkle roots and total staked amounts.

After this, the **Claim state** info card appears and other admin controls become active.

---

## 4. Deposits (add more tokens to a contract pool)

Once initialized, you can add more tokens to any contract’s claim pool.

In `/admin` → **“Deposit (add supply)”**:

1. Select **Contract** – 1, 2, or 3.
2. Enter **Amount** – in human units (e.g. `100.5`, respecting the token decimals configured).
3. Click **Deposit**.

Under the hood:

- The admin instruction `deposit(index)` is called.
- Tokens are transferred from the authority’s token account into the vault.
- The chosen contract’s `claim_amount` (or `claim_amount2`/`claim_amount3`) increases accordingly.

Effect on users:

- Their **entitlement is recomputed using pool = claim_amount + amount_claimed**, so future claims scale with the pool size.

---

## 5. Toggling claim enabled (pause / resume per contract)

In `/admin` → **“Set claim enabled”**:

For each contract (1/2/3) you have a button:

- “Enable” – sets `claim_enabled_X = true`.
- “Disable” – sets `claim_enabled_X = false`.

When disabled:

- The on‑chain `claim`, `claim2`, or `claim3` instruction will reject with `ClaimDisabled`.
- The UI shows a red notice and the **Claim** button is disabled for that contract.

Use this to **pause claiming** during maintenance or if there’s a concern with snapshots.

---

## 6. Ban / unban a binding (per contract + EVM address + index)

Bindings are per (contract, EVM address, leaf index):

- For Contract 1: user’s share in the ERC‑20 snapshot.
- For Contract 2: a given EVM address and NFT leaf index.
- For Contract 3: a given EVM address and Gen2 NFT leaf index.

### 6.1 When to use ban

- When an allocation should be disabled (e.g. suspected exploit, blacklist).
- Banned bindings:
  - Cannot claim for that contract.
  - Will cause the **client UI** to show:  
    “This eligibility has been restricted. You are not allowed to claim.”

### 6.2 Steps to ban or unban

In `/admin` → **“Ban / unban binding”**:

1. **Contract** – choose `1`, `2`, or `3`.
2. **ETH address** – paste the EVM address (0x…).
3. **Look up leaf index**:
   - Either rely on auto‑lookup (pasting a valid address triggers a background lookup)  
   - Or click **“Look up index”**.
   - This queries `/api/eligibility/admin-lookup` across:
     - Contract 1 snapshot (`snapshot.json`).
     - Contract 2 snapshot (`snapshot-contract2.json`).
     - Contract 3 snapshot (`snapshot-contract3.json`).
   - It fills **Leaf index** for the selected contract.
4. **Action**:
   - `Ban (disable claims)` – sets `binding.banned = true`.
   - `Unban (re-enable claims)` – sets `binding.banned = false`.
5. Click **“Ban binding”** or **“Unban binding”**.

Notes:

- The binding PDA is derived from:  
  `BINDING_SEED`, `mint`, `contract_index (1/2/3)`, `eth_address (20 bytes)`, `index (u64 LE)`.
- `SetBindingBan` will **create the binding account if needed** (for admin‑pre‑bans).

---

## 7. Update binding (change the bound Solana wallet)

Each binding (contract + EVM address + leaf index) is associated with a **single Solana wallet**:

- First successful claim sets `bound_solana`.
- Future claims for that binding **must** use the same Solana wallet.

If a user loses access to their Solana wallet, you can **recover** their allocation by pointing the binding to a new wallet.

In `/admin` → **“Update binding”**:

1. **Contract** – 1/2/3.
2. **ETH address** – the EVM address from the snapshot.
3. Click **“Lookup index”** (optional but recommended):
   - Fills **Leaf index** for the selected contract using `/api/eligibility/admin-lookup`.
4. **Leaf index** – can be adjusted manually if needed (must match the snapshot index).
5. **New Solana wallet** – paste the new wallet address (base58).
6. Click **“Update binding”**.

On-chain:

- Calls `update_binding` admin instruction.
- If the binding account does **not** exist, it is created (with default values) and then `bound_solana` is set to the new wallet.
- If it exists, its `bound_solana` is simply updated.

Effect on users:

- Subsequent claims for that binding must be made with the **new Solana wallet**.

---

## 8. Update Merkle roots (after NFT transfers / snapshot changes)

Use this whenever:

- You regenerate **any** snapshot JSON:
  - Contract 1: `snapshot.json`.
  - Contract 2: `snapshot-contract2.json`.
  - Contract 3: `snapshot-contract3.json`.
- Or run one of the admin scripts that update snapshots.

### 8.1 Via admin UI

In `/admin` → **“Update merkle roots”**:

1. Click **“Load from snapshots”**:
   - Calls `/api/merkle-root?contract=1`, `2`, `3`.
   - Fills the three hex roots.
2. Review / copy roots as needed.
3. Click **“Update merkle roots”**:
   - Calls on‑chain `update_merkle_roots(merkle_root1, merkle_root2, merkle_root3)`.

All three roots are updated in a **single transaction**, using the values shown.

### 8.2 Via scripts (recommended for contracts 2 & 3)

In `claim-ui/scripts`:

- Contract 2 (Supreme Kong 1999 NFT):  
  `scripts/contract2/update-snapshot-and-merkle-root2.ts`
  - Rebuilds `snapshot-contract2.json` from current `ownerOf()` on EVM.
  - Computes `merkle_root2`.
  - Sends `update_merkle_roots` with:
    - `merkle_root` & `merkle_root3` unchanged,
    - `merkle_root2` updated.

- Contract 3 (Gen2 NFT):  
  `scripts/contract3/update-snapshot-and-merkle-root3.ts`
  - Rebuilds `snapshot-contract3.json` from:
    - Direct holders via `ownerOf()`.
    - Self‑staked tokens via `stakedNfts()`.
  - Computes `merkle_root3`.
  - Sends `update_merkle_roots` with only root3 changed.

See `scripts/README.md` for exact env variables and commands.

---

## 9. Withdraw from recipient (pull unclaimed allocation)

This is a **per‑user, per‑contract** operation:

- Used when:
  - A user is **forfeited** (e.g. missed the forfeit window).
  - You want to reclaim their unclaimed tokens to the authority.

In `/admin` → **“Withdraw from recipient”**:

1. **Contract** – choose:
   - `1 — amount-based`
   - `2 — weight-based`
   - `3 — nft_count-based`
2. **Recipient (ETH address)**:
   - Paste the EVM address.
   - Click **“Look up”**:
     - Calls `/api/eligibility/admin-lookup`.
     - Shows indices and allocation details for contracts 1/2/3.
3. **Leaf index** – auto‑filled for selected contract (you can adjust if needed).
4. For Contract 1:
   - **Amount** – the original “amount” (f64) from the snapshot.
5. For Contract 2:
   - **Weight** – use the `weight` from lookup (derived from `level`).
6. For Contract 3:
   - **NFT count** – use the `nftCount` from lookup.
7. Click **“Withdraw from recipient”**.

On-chain behavior:

- Computes the user’s **entitled amount** based on pool size and total staked.
- Computes **unclaimed = entitled − amount_claimed** from the binding.
- Transfers `unclaimed` tokens from the vault to the **authority’s token account**.
- Marks the binding as fully claimed so the user cannot claim later.

---

## 10. Withdraw from vault (contract pool or all tokens)

In `/admin` → **“Withdraw from vault”**:

There are two modes controlled by **Purpose**.

### 10.1 Purpose = “One contract (after vesting)”

1. Select **Contract** (1/2/3).
2. Click **Withdraw**.

On-chain:

- Checks that vesting for that contract has ended (`VestingPeriodNotEnded` otherwise).
- Transfers the **remaining claim pool for that contract** from the vault to the authority.
- Sets that contract’s `claim_amountX = 0`.

Use this *after* a vesting schedule has completed and you want to reclaim unclaimed tokens.

### 10.2 Purpose = “Withdraw all”

1. Enter **Destination wallet (base58)** – can be your treasury wallet.
2. Click **Withdraw all**.

On-chain:

- Transfers the **entire vault balance** to the destination wallet, regardless of vesting.

This is a powerful, destructive operation; the UI warns accordingly.

---

## 11. Common errors and troubleshooting

- **“Binding not found / AccountNotInitialized / could not find account”**:
  - The binding for that (contract, address, index) does not exist yet.
  - For ban/update/withdraw operations, use the **lookup buttons** so you’re using the correct index.
  - For some admin instructions (ban, update, withdraw_from_recipient), the program will **init_if_needed**, so this error should largely be handled now.

- **“This eligibility has been banned by the authority.”**:
  - The binding is marked `banned = true`.
  - In the admin panel, use **Ban / unban binding** with the correct contract + address + index, choose **Unban**, and submit.

- **“Invalid proof” on claim after updating snapshots**:
  - Usually means **on‑chain Merkle root ≠ root from new snapshot**.
  - Use `/admin` → **Update merkle roots** or the scripts to push the new root.

- **Explorer shows “Error: custom program error 3012 / account not initialized” for `update_binding`**:
  - Older versions of the program required the binding account to exist.
  - With the current code, `UpdateBinding` now uses `init_if_needed`; make sure the **latest program is deployed** and the UI is using the updated IDL.

- **You see a tx confirmed in the UI but not in explorer**:
  - Check that the **cluster** in explorer matches `NEXT_PUBLIC_SOLANA_RPC`.
  - Devnet vs mainnet mismatch is the usual cause.

---

If you need a one‑page “runbook” for non‑technical ops (e.g. step‑by‑step procedures for airdrop rounds), we can derive that from this admin guide and strip it down to only the buttons and sequences they need to press. 

