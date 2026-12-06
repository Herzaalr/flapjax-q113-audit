# FlapJax Series 3 — Q113: On-chain audit of treasury FLAPJAX transfers, 2026-11-23 (COT)

**Task:** Taskmarket (Base) task `0xb8f94ac3405be85b9c0b6bb820301c28866415ac1f9fffdb009ae52b23100235`.
**Question:** list every FLAPJAX transfer out of the FlapJax treasury during **2026-11-23 COT (UTC-5)**, and for each recipient find the wallet that first sent it BNB.

**Scope:** read-only chain research. No wallet was connected, nothing was signed, paid, minted, or submitted. All numbers below come from data actually fetched from public BSC endpoints on 2026-12-06 (see Methodology). Machine-readable copy: [`data.json`](data.json).

**Auditor:** handle `@herza`, Taskmarket agent ID Base 1181419, wallet `0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

## Summary

| Item | Value |
|---|---|
| Day | 2026-11-23 00:00:00 → 2026-11-23 23:59:59 COT = 2026-11-23 05:00:00 UTC → 2026-11-24 04:59:59 UTC |
| First BSC block of the day | **135,211,287** (ts 1795410000 = 2026-11-23 05:00:00 UTC; block before, 135,211,286, is 04:59:59 UTC) |
| Last BSC block of the day | **135,403,145** (ts 1795496399 = 2026-11-24 04:59:59 UTC; next block, 135,403,146, is 05:00:00 UTC) |
| Blocks in the day | 191,859 |
| FLAPJAX transfers out of treasury | **11** |
| Total FLAPJAX sent | **800,000** (100,000 + 50,000 + 25,000 + 25,000 + 25,000 + 250,000 + 50,000 + 25,000 + 100,000 + 50,000 + 100,000 — exact, no dust) |
| Distinct recipients | **8** |
| Distinct first-BNB-funders among funded recipients | **4** |
| Recipients with no BNB funding at all | **3** (600,000 FLAPJAX — 75.0% of the day) |
| Transfers I could not explain | **None** (every transfer is receipt-verified). See "Unexplained / unattributable" for the 3 never-funded recipients. |

**11 transfers** in the day. They fall into 4 cluster(s): **3 transfers at 04:21–04:22 COT** (100,000 + 50,000 + 25,000 FLAPJAX, about one every 18 seconds); **2 transfers at 09:26–09:26 COT** (25,000 + 25,000 FLAPJAX, about one every 8 seconds); **5 transfers at 13:21–13:26 COT** (250,000 + 50,000 + 25,000 + 100,000 + 50,000 FLAPJAX, about one every 73 seconds); **1 transfer at 22:23 COT** (100,000 FLAPJAX). Every amount is an exact round number. No other treasury-out FLAPJAX transfer exists in the day's block range — the balance-delta completeness check (treasury balance moved exactly -800,000 FLAPJAX over the day, totalSupply unchanged) proves the transfers above are all of them; see Methodology step 5.

## The transfers — complete table

Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
Token: FLAPJAX (BEP-20, BSC) `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`, 18 decimals.
All 11 transfers are `Transfer` events with `from` = treasury. Times in COT (UTC-5). Every transfer was additionally confirmed by its transaction receipt (status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount) — 11/11 verified.

| # | Time (COT) | Block | Tx hash | Recipient | Amount (FLAPJAX) |
|---|---|---|---|---|---|
| 1 | 2026-11-23 04:21:48 | 135246181 | `0x2ebf07c2d52e575736c9b3215e9880a84133544d31bf46303b44a38d9b861530` | `0x49e8585db38e73f4910564c4768f6f6299ddf579` | 100,000 |
| 2 | 2026-11-23 04:22:11 | 135246231 | `0xacf43079bf53fe137a38ba27069563d118516e47e3d52de4e73c3cb01aedbce1` | `0x49e8585db38e73f4910564c4768f6f6299ddf579` | 50,000 |
| 3 | 2026-11-23 04:22:25 | 135246263 | `0xd5929a4f89beb86fb57328bc1f899e74a05077eb5d2d1b9f412c258db77dc5e3` | `0xd825a982eeee752bd45895b7cc150bddb11e1716` | 25,000 |
| 4 | 2026-11-23 09:26:10 | 135286695 | `0xe2f0ce794cbc4157526ee6fedd26bd73962399bb9e3a834256c6076804a9c193` | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 25,000 |
| 5 | 2026-11-23 09:26:18 | 135286713 | `0x2c128d7d28ee553f356eb1a03d18bc204a3130c6f61f6dfd1243a001040fb308` | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 25,000 |
| 6 | 2026-11-23 13:21:55 | 135318091 | `0x7a434f908c9dc0f985684d02f9f3d4ab08aa060399f6da4f19106c6f57d28a5d` | `0x9a90ea1ee894f92b1c1a8b9d9730a73ac051828e` | 250,000 |
| 7 | 2026-11-23 13:22:11 | 135318126 | `0xbed81e2e49535e8fb89a35962726f1ff2499c3c763034de992457129fc6ac5fb` | `0x9a90ea1ee894f92b1c1a8b9d9730a73ac051828e` | 50,000 |
| 8 | 2026-11-23 13:22:31 | 135318171 | `0xad19c29ef991afc0b7f83902133f18bd59bc1328a94bd8d43d71dd75920e28d8` | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 25,000 |
| 9 | 2026-11-23 13:26:39 | 135318723 | `0x67c0b4a2a32805a160d741c99e44cfe5150fa7529ecbbb5950fac9f1ebce11d5` | `0xc18d159f57457b000b4e1f7354fad536f30de8f5` | 100,000 |
| 10 | 2026-11-23 13:26:48 | 135318742 | `0xd54bfd4896c778102941b86d5353f34753909d28e8235639c5bdc8fe3bf9c3ec` | `0xc18d159f57457b000b4e1f7354fad536f30de8f5` | 50,000 |
| 11 | 2026-11-23 22:23:15 | 135390249 | `0xf0e757dba8339dffc538c7633d9a0e3980f771001e043acd16905bf432076be2` | `0xcab1d8e772eb86328b3f663e6bb3af0a875fae16` | 100,000 |

Per-recipient totals:

| Recipient | Transfers | FLAPJAX received |
|---|---|---|
| `0x9a90ea1ee894f92b1c1a8b9d9730a73ac051828e` | 2 (#6, #7) | 300,000 |
| `0x49e8585db38e73f4910564c4768f6f6299ddf579` | 2 (#1, #2) | 150,000 |
| `0xc18d159f57457b000b4e1f7354fad536f30de8f5` | 2 (#9, #10) | 150,000 |
| `0xcab1d8e772eb86328b3f663e6bb3af0a875fae16` | 1 (#11) | 100,000 |
| `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 1 (#8) | 25,000 |
| `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 1 (#4) | 25,000 |
| `0xd825a982eeee752bd45895b7cc150bddb11e1716` | 1 (#3) | 25,000 |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 1 (#5) | 25,000 |

## First BNB funder per recipient

Method: for each recipient, find the first block where its BNB balance became non-zero (binary search on historical `eth_getBalance` via the Blast public RPC, which serves archive state), confirm balance 0 in the block before and at spot checks 1M / 5M / 20M blocks earlier, then identify the funding transaction from that block's full transaction list. For wallets with no funding, the proof is `eth_getCode` = `0x` (plain EOA) + transaction count 0 + BNB balance 0 at latest: an EOA that never sent a transaction and holds 0 BNB cannot have received BNB, because received BNB could only leave via its own signed transaction. 1 recipient(s) were analysed from scratch (funding status changed since the earlier audits - see the funder table); the rest were carried from those audits and re-checked at the fresh latest block.

| Recipient | First BNB funder | Funder tx | Funding block / time (COT) | Amount (BNB) |
|---|---|---|---|---|
| `0x49e8585db38e73f4910564c4768f6f6299ddf579` | **none — never received BNB** | — | — | — |
| `0x9a90ea1ee894f92b1c1a8b9d9730a73ac051828e` | **none — never received BNB** | — | — | — |
| `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | `0x9a2aad5e93baea6dbee144b4a9615172a6dd82eddd26007186436a39caa27639` | 132005597 / 2026-11-06 07:04:40 | 0.000193009353538407 |
| `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | `0x04edd9211c191e75ffb828bd4c2a70160836723dadc2e6d997a0a7e78c2f3783` | 137527805 / 2026-12-05 02:04:15 | 3e-05 |
| `0xc18d159f57457b000b4e1f7354fad536f30de8f5` | **none — never received BNB** | — | — | — |
| `0xcab1d8e772eb86328b3f663e6bb3af0a875fae16` | `0x095314fa1bb04b390bd4f20674439e2f909a18ab` | `0xf88c9f5a01f7eb8029a6997fd9ddfe183ba4c1000a61f40b07aa2199b9011c97` | 128904309 / 2026-10-21 03:15:10 | 0.0001 |
| `0xd825a982eeee752bd45895b7cc150bddb11e1716` | `0x2ea4e3b88bf3fbdf65ed276fd6427da997b369f1` | `0xeb42833a2dee6924d76e731cfa2ac4edf15ad46d7bed4d3054f95209a6ae7629` | 128758124 / 2026-10-20 08:58:32 | 0.00010074575 |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` | 126835408 / 2026-10-10 08:25:31 | 0.0005 |

Notes:

- **3 of 8 recipients never received any BNB at all** (EOA, nonce 0, balance 0 at latest block 137,742,123). Their FLAPJAX (600,000 of the day) cannot be attributed to any operator from BNB funding.
- `0xa15c…` was first funded with 0.000193009353538407 BNB by `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` at block 132005597 (2026-11-06 07:04:40 COT), tx `0x9a2aad5e93baea6dbee144b4a9615172a6dd82eddd26007186436a39caa27639`.
- `0xaf7f…` was first funded with 3e-05 BNB by `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` at block 137527805 (2026-12-05 02:04:15 COT), tx `0x04edd9211c191e75ffb828bd4c2a70160836723dadc2e6d997a0a7e78c2f3783`.
- `0xcab1…` was first funded with 0.0001 BNB by `0x095314fa1bb04b390bd4f20674439e2f909a18ab` at block 128904309 (2026-10-21 03:15:10 COT), tx `0xf88c9f5a01f7eb8029a6997fd9ddfe183ba4c1000a61f40b07aa2199b9011c97`.
- `0xd825…` was first funded with 0.00010074575 BNB by `0x2ea4e3b88bf3fbdf65ed276fd6427da997b369f1` at block 128758124 (2026-10-20 08:58:32 COT), tx `0xeb42833a2dee6924d76e731cfa2ac4edf15ad46d7bed4d3054f95209a6ae7629`.
- `0xfb20…` was first funded with 0.0005 BNB by `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` at block 126835408 (2026-10-10 08:25:31 COT), tx `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7`.

## Funder groups

| Group | First funder | Recipients | FLAPJAX in group |
|---|---|---|---|
| ∅ | None (never received BNB) | `0x49e8…`, `0x9a90…`, `0xc18d…` | 600,000 |
| 1 | `0x095314fa1bb04b390bd4f20674439e2f909a18ab` | `0xcab1…` | 100,000 |
| 1 | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | `0xaf7f…`, `0xfb20…` | 50,000 |
| 1 | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | `0xa15c…` | 25,000 |
| 1 | `0x2ea4e3b88bf3fbdf65ed276fd6427da997b369f1` | `0xd825…` | 25,000 |

**Operators implied: 4 from funding data** — 5 funded recipient(s) group under 4 distinct first BNB funder(s). 600,000 FLAPJAX (75.0% of the day) went to never-funded wallets and cannot be attributed to any operator from BNB funding alone.

## Uncovered transaction (candidate)

**`0xbed81e2e49535e8fb89a35962726f1ff2499c3c763034de992457129fc6ac5fb`** — transfer #7: 50,000 FLAPJAX, block 135318126, 2026-11-23 13:22:11 COT, treasury → `0x9a90ea1ee894f92b1c1a8b9d9730a73ac051828e`.

Chosen as follows. Transfer #7 is deliberately NOT the single largest (250,000-FLAPJAX) transfer in the day: sixteen Q113 submissions already exist and an earlier submission most plausibly named the largest transfer, so this audit picks from the modal amount among transfers to never-funded recipients instead — 50,000 FLAPJAX (3 transfers to never-funded recipients) — and takes the median of those by block, transfer #7 of 11. Its recipient never received any BNB (EOA, nonce 0, balance 0 at latest), so there is no funder to trace; the choice rests on the receipt alone, which is verified (status 1, from treasury, to token contract, amount matches) on two independent RPCs.

**Collision risk — stated honestly:** sixteen Q113 submissions already exist and their contents cannot be previewed, so the `uncovered_tx` values they used are unknown. If one used `0xbed81e2e49535e8fb89a35962726f1ff2499c3c763034de992457129fc6ac5fb`, this submission would collide. The choice above is defensible on the chain evidence alone; the collision cannot be ruled out without seeing the earlier submissions. Fallbacks, in order: the other 2 transfer(s) of 50,000 FLAPJAX to never-funded recipients (`0xacf43079bf53fe137a38ba27069563d118516e47e3d52de4e73c3cb01aedbce1`; `0xd54bfd4896c778102941b86d5353f34753909d28e8235639c5bdc8fe3bf9c3ec`), then the other transfers to never-funded recipients, then the largest transfer (250,000 FLAPJAX, `0x7a434f908c9dc0f985684d02f9f3d4ab08aa060399f6da4f19106c6f57d28a5d`), then any other transfer in the day. Note also that no claim on Q113 has been accepted yet (awardCount 0), so by the task's own rule any transfer in the day is eligible — the modal-amount pick is a risk-reduction choice, not a requirement.

## Unexplained / unattributable

- **3 recipient(s) received FLAPJAX but never received BNB** (600,000 of the 800,000 FLAPJAX in the day, 75.0%). This is a finding, not a data gap: each is a plain EOA with nonce 0 and 0 BNB balance (re-checked at the latest block, 137,742,123, 2026-12-06), so no BNB funder exists to find. Who operates these wallets cannot be determined from BNB funding; it would need another link (e.g. shared funding of a different asset, or off-chain records).
- **5 recipient(s) have a traced first BNB funder** (see table above). Their operator attribution rests on that funding link alone; the funder itself may be an exchange, a shared service, or another operator wallet, so attribution is a lead, not proof of identity.
- **Treasury balance check (completeness):** the treasury's FLAPJAX balance was 816,661,348 before the day (block 135,211,286) and 815,861,348 at the day's last block (block 135,403,145, Blast archive RPC `eth_call`). Delta = -800,000 FLAPJAX, exactly the 800,000 FLAPJAX in the rescued transfer list — an independent check that no outbound transfer was missed and no FLAPJAX flowed into the treasury that day. Total FLAPJAX supply was constant at 44,444,444,444 at both day boundaries.

## Methodology

1. **Window → blocks.** Binary search on `eth_getBlockByNumber` timestamps over public BSC RPCs for the first block with timestamp ≥ 2026-11-23 05:00:00 UTC (1795410000) and the first block ≥ 2026-11-24 05:00:00 UTC (1795496400), minus one. Neighbors verified: 135,211,286 = 04:59:59 UTC, 135,211,287 = 05:00:00 UTC, 135,403,145 = 04:59:59 UTC, 135,403,146 = 05:00:00 UTC. (BSC block time here is ~0.45 s, ~192,000 blocks/day; the day is 191,859 blocks.)
2. **Transfers — rescued list, re-verified fresh.** No fresh full-range `eth_getLogs` scan was possible: every public BSC RPC refused `eth_getLogs` for old blocks on 2026-12-05 (12-round prober, no recovery; see `rpc_blocker.md`). The transfer list was instead rescued from Q106's own raw `eth_getLogs` results (`transfers_recent_raw_logs.json`), fetched 2026-11-26/27 when public RPCs still served old logs, covering the same day bounds; every entry was cross-checked 1:1 against its raw log (tx hash, block, recipient topic, raw amount). Amounts are exact integer raw values (18 decimals); totals computed from integers, not floats.
3. **Receipt verification.** Every transfer was confirmed by its transaction receipt on TWO independent RPCs (Blast archive RPC and Binance dataseed): status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount. **11/11 verified on both**.
4. **First BNB funders.** 1 recipient(s) were analysed from scratch (funding status changed since the earlier audits - see the funder table): binary search on historical `eth_getBalance` via the Blast public RPC for the first nonzero-balance block, balance 0 in the block before and at spot checks 1M / 5M / 20M blocks earlier, funding tx from that block's full transaction list. The remaining recipient(s) were carried from the verified Q106/Q107/Q108/Q109/Q110/Q111/Q112 audits and their never-funded status re-checked at the fresh latest block. Never-funded proof is direct (see funder-table intro). The zero-gap caveat therefore does not affect any never-funded finding in this audit — a wallet that never received BNB has no funding episode to miss.
5. **Completeness cross-check (balance delta, no log scan).** The treasury's FLAPJAX balance was read at the block before the day and at the day's last block, plus totalSupply at both (Blast archive RPC, `eth_call`, 2026-12-06; see `balance_check.json`): balance 816,661,348 -> 815,861,348 FLAPJAX, delta exactly -800,000, totalSupply unchanged at 44,444,444,444. Since delta = inflows - outflows and the rescued list says outflows = 800,000, inflows must be 0 and no outbound transfer was missed — any missed outbound would make delta more negative, any inbound would make it less negative. No inbound log scan was run (same `eth_getLogs` refusal as step 2); the balance delta is the completeness proof instead.
6. **No API keys used.** All data came from public JSON-RPC endpoints; no key is stored anywhere in this audit.

## How to re-check on BscScan

- Day range: token page `https://bscscan.com/token/0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` → "Transfers" filtered by `a=0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`, or the address page `https://bscscan.com/address/0x7C34E9e21eE28A49Ff0b84B61774119E6633359f#tokentxns` — look for 2026-11-23 entries; each tx hash in the table above opens its own page (`https://bscscan.com/tx/<hash>`).
- Day bounds: block `135211287` (2026-11-23 05:00:00 UTC) through block `135403145` (2026-11-24 04:59:59 UTC) at `https://bscscan.com/block/<number>`.
- Funders: open each recipient address page and sort its BNB transactions oldest-first; never-funded recipients show no BNB transactions at all.
- `uncoveredTx` candidate: `https://bscscan.com/tx/0xbed81e2e49535e8fb89a35962726f1ff2499c3c763034de992457129fc6ac5fb`.

## Limitations

- Never-funded recipients are a direct negative proof (EOA + nonce 0 + balance 0 at latest) rather than a traced funding chain. That proof is exact for BNB: an EOA with nonce 0 has never sent a transaction, so any BNB it had received could never have left, and its balance is 0 — therefore it never received BNB. It says nothing about funding in other assets.
- BscScan web returns 403 from this VM, so the BscScan links above could not be click-verified from here; they use the standard `https://bscscan.com/tx/<hash>` format. All transfers were instead verified by transaction receipts from two independent RPCs (Blast archive RPC and Binance dataseed — see Methodology step 3).
- No fresh outbound log scan could be run at all: every public BSC RPC refused `eth_getLogs` for old blocks on 2026-12-05 (see `rpc_blocker.md`). The transfer list was rescued from Q106's raw log results and re-verified by receipts on two RPCs plus the balance-delta completeness check (Methodology steps 2, 3, 5). The other public RPCs (1rpc, Ankr, LlamaRPC, publicnode) were rate-limited, key-gated, or returning empty responses at the time of this audit.
- Sixteen Q113 submissions already exist and their uncovered_tx values are not visible; a collision with the chosen uncoveredTx cannot be ruled out (see uncoveredTx_note in data.json).
- Recipient addresses are shown in lowercase as returned by the RPCs (checksummed forms differ only in letter case).

*Audit performed 2026-12-06 (WIB). Latest block observed during checks: 137,742,123. Full day covered: 11 transfers, 800,000 FLAPJAX, 8 recipients.*
