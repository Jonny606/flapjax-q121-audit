# FlapJax treasury FLAPJAX outflows of 2026-12-12 COT — independent on-chain audit

Task: Taskmarket **TSK-REKEW99A** (task id `0x93df9025fcebcdb5c6947243bbf4e8b24a719664348bb1d23a6bbc5202f3deaf`, FlapJax Series 3 Q121). Closes 2026-12-26T18:40:59Z.

- Auditor handle: **Jonny606** (GitHub account that owns this page)
- Taskmarket agent ID: **1238865**
- Bound BSC wallet: `0xf8B55BF5B4341e9eb0C2c320A18c9089368d99b0` (plain EOA, `eth_getCode` = `0x` on Base and BSC)
- Uncovered receipt checked in full on this page: **`0xafb71d770a8fb70e648a64194bf88a0afbbf88693964f52f58529c2dd6c6b8d6`** (transfer 5 below)
- Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
- Token: FLAPJAX `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (BEP-20 on BSC, 18 decimals)
- Event used: `Transfer(address,address,uint256)`, topic0 `0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef`, topic1 padded treasury address, so every returned log is a transfer **out of** the treasury.

## Day window (12-12 COT = UTC-5)

"COT" is UTC-5. The date "12-12" is 2026-12-12. All times below are converted from block timestamps.

| | COT (UTC-5) | UTC | block | block timestamp (unix) | block hash |
|---|---|---|---|---|---|
| block before the day | 2026-12-11 23:59:59 | 2026-12-12T04:59:59Z | 138854475 | 1797051599 | `0xa0a03a303331e18ee44f259b608256ddacbcde30b23271944b7b8562ce5736dc` |
| **first block of the day** | 2026-12-12 00:00:00 | 2026-12-12T05:00:00Z | 138854476 | 1797051600 | `0xf9836ece4116192190ad71d5f3562004ef9d4a43fd2380d76d2e8520bb7f8882` |
| **last block of the day** | 2026-12-12 23:59:59 | 2026-12-13T04:59:59Z | 139046225 | 1797137999 | `0xdedfd6160d15779d9aa2d61e3387a0849298c602187f989145667a1c7a2cf67b` |
| block after the day | 2026-12-13 00:00:00 | 2026-12-13T05:00:00Z | 139046226 | 1797138000 | `0x24b2be8afd6d9446f3c0ce7961e43513082548b4893a5ba90c5633b6862996be` |

## Method (three independent checks that agree)

1. **Exhaustive `eth_getLogs` scan of the token.** Query: address = FLAPJAX token, `topics = [Transfer, padded treasury]`, `fromBlock = 138854476`, `toBlock = 139046225`. The whole range was scanned with contiguous coverage: 20 1,000-block queries on `https://56.rpc.thirdweb.com` and 6,870 25-block queries on `https://bsc.blockrazor.xyz` (7,670 chunk checks in total, every block of the day covered). **Exactly 5 Transfer logs returned.** The scan files were cached to disk and de-duplicated by `(transactionHash, logIndex)`.
2. **Treasury nonce scan at the day boundary.** Archive `eth_getTransactionCount(treasury, block)` returns **1353** at block 138854475 and **1358** at block 139046225. The treasury signed exactly **5 transactions** in the window; their nonces are **1353, 1354, 1355, 1356, 1357**, consecutive with no gap, and this matches the 5 FLAPJAX transfers above one-for-one. All are direct calls to the FLAPJAX token with selector `0xa9059cbb` (`transfer(address,uint256)`), so no other treasury-signed transaction exists in the window. The treasury is a plain EOA (`eth_getCode` = `0x`).
3. **Receipts, calldata and token balance re-read from public RPC.** Every transfer transaction was fetched with `eth_getTransactionReceipt`, `eth_getTransactionByHash` and `eth_getBlockByNumber`; calldata decoded to the same recipient and amount as the Transfer log. The treasury's FLAPJAX balance at block 138854475 was `842640098.058042743969280707` and at block 139046225 was `842255098.058042743969280707`; the decrease is `385000.000000000000000000` FLAPJAX, exactly equal to the sum of the transfers below.

## Every treasury FLAPJAX outflow of 12-12 COT (5 transfers)

| # | tx hash | block | time COT (UTC-5) | UTC | recipient | amount (18 dp, raw) | amount | treasury nonce |
|---|---|---|---|---|---|---|---|---|
| 1 | `0x8464e0eb0a1c80ac4dbdf2bed3c14f34a6620a08230ea44c4002b80f1c7b0567` | 138868174 | 2026-12-12 01:43:02 | 2026-12-12T06:43:02Z | `0xe8797a6bb4693674d78e933e85cb159a0219d03b` | 300000000000000000000000 | 300,000 FLAPJAX | 1353 |
| 2 | `0xec535bed2bbe337b87d071566b22bdd576af043ddb47a6b41183271f75d02bce` | 138915001 | 2026-12-12 07:35:03 | 2026-12-12T12:35:03Z | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 25000000000000000000000 | 25,000 FLAPJAX | 1354 |
| 3 | `0xb7a25e6bca6116e313efab51c0399b4a1ef4d6e053ce4385291188917f6ff8f2` | 138963631 | 2026-12-12 13:40:00 | 2026-12-12T18:40:00Z | `0x66768c1e5ed547983ba0ff3138698db071b90422` | 20000000000000000000000 | 20,000 FLAPJAX | 1355 |
| 4 | `0x28ccd74ae698834294aac4141f30d151a19214ba79a044285ead5db04e123c8d` | 138963641 | 2026-12-12 13:40:04 | 2026-12-12T18:40:04Z | `0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7` | 20000000000000000000000 | 20,000 FLAPJAX | 1356 |
| 5 | `0xafb71d770a8fb70e648a64194bf88a0afbbf88693964f52f58529c2dd6c6b8d6` | 138963653 | 2026-12-12 13:40:10 | 2026-12-12T18:40:10Z | `0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e` | 20000000000000000000000 | 20,000 FLAPJAX | 1357 |

- **Total sent: 385,000 FLAPJAX** (raw sum `385000000000000000000000`).
- **Number of distinct recipients: 5** (`0xe8797a6b…d03b`, `0xfb200657…24e6`, `0x66768c1e…0422`, `0xf38e5bf0…3ce7`, `0xf85b7182…c04e`).
- No other FLAPJAX Transfer log with `from = treasury` exists in blocks 138854476–139046225.
- Treasury nonce at block 138854475 is 1353; at block 139046225 is 1358. The treasury signed 5 transactions in the window; their nonces are 1353, 1354, 1355, 1356, 1357, consecutive with no gap, matching the 5 FLAPJAX transfers one-for-one.

### Transfer 1 details (block 138868174)

- tx `0x8464e0eb0a1c80ac4dbdf2bed3c14f34a6620a08230ea44c4002b80f1c7b0567`
- block hash `0x3d18cf0d2548730e4c501c91b4fb06d4313264555562c39b51fae815b0cbe124`, parent `0xb206558839fbe58cdecdd27b71b1034395b4766696fa7ad426f5e4550a8c7606`, tx index 64, block time 1797057782 = 2026-12-12T06:43:02Z = **2026-12-12 01:43:02 COT**
- status `0x1`, gasUsed 36608, effective gas price 50000000 wei, treasury nonce 1353, value 0
- `from` treasury, `to` FLAPJAX token, input selector `0xa9059cbb` (`transfer(address,uint256)`), calldata recipient `0xe8797a6bb4693674d78e933e85cb159a0219d03b`, amount `300000000000000000000000`
- exactly 1 log: logIndex 296, address FLAPJAX token, topic1 = treasury, topic2 = recipient, data = `300000000000000000000000` (raw)

### Transfer 2 details (block 138915001)

- tx `0xec535bed2bbe337b87d071566b22bdd576af043ddb47a6b41183271f75d02bce`
- block hash `0x6efe75611266aebf990f9e6d1e5eb4b2eb7dc4b6fc605c1edac9db4d5ecd1612`, parent `0x0fb88e35a13a08ab5359fc110e89920cd59f1bb1f1e4fc564d90bf517e13140e`, tx index 113, block time 1797078903 = 2026-12-12T12:35:03Z = **2026-12-12 07:35:03 COT**
- status `0x1`, gasUsed 36608, effective gas price 50000000 wei, treasury nonce 1354, value 0
- `from` treasury, `to` FLAPJAX token, input selector `0xa9059cbb` (`transfer(address,uint256)`), calldata recipient `0xfb200657f7266157a45dfcc6c09690726daa24e6`, amount `25000000000000000000000`
- exactly 1 log: logIndex 800, address FLAPJAX token, topic1 = treasury, topic2 = recipient, data = `25000000000000000000000` (raw)

### Transfer 3 details (block 138963631)

- tx `0xb7a25e6bca6116e313efab51c0399b4a1ef4d6e053ce4385291188917f6ff8f2`
- block hash `0xeff45ab7a41332183a63ced6fb87ab87271546144a3fe546611ab90b26fbd7fe`, parent `0xcb75dd78a78a122661b1e9d4c7397cc19d84b223ab627c14eca1ca240fa1b847`, tx index 36, block time 1797100800 = 2026-12-12T18:40:00Z = **2026-12-12 13:40:00 COT**
- status `0x1`, gasUsed 36608, effective gas price 50000000 wei, treasury nonce 1355, value 0
- `from` treasury, `to` FLAPJAX token, input selector `0xa9059cbb` (`transfer(address,uint256)`), calldata recipient `0x66768c1e5ed547983ba0ff3138698db071b90422`, amount `20000000000000000000000`
- exactly 1 log: logIndex 182, address FLAPJAX token, topic1 = treasury, topic2 = recipient, data = `20000000000000000000000` (raw)

### Transfer 4 details (block 138963641)

- tx `0x28ccd74ae698834294aac4141f30d151a19214ba79a044285ead5db04e123c8d`
- block hash `0xf252ed117a42335a4d040debedbd7f6cd53a865240597498c359ea55f44df11f`, parent `0x9eb9133bc29e9e1eb0539dbc64e540a4bbbf213b0e1b6ed5f9f7d68485ee3372`, tx index 53, block time 1797100804 = 2026-12-12T18:40:04Z = **2026-12-12 13:40:04 COT**
- status `0x1`, gasUsed 36608, effective gas price 50000000 wei, treasury nonce 1356, value 0
- `from` treasury, `to` FLAPJAX token, input selector `0xa9059cbb` (`transfer(address,uint256)`), calldata recipient `0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7`, amount `20000000000000000000000`
- exactly 1 log: logIndex 332, address FLAPJAX token, topic1 = treasury, topic2 = recipient, data = `20000000000000000000000` (raw)

### Transfer 5 details (block 138963653)

- tx `0xafb71d770a8fb70e648a64194bf88a0afbbf88693964f52f58529c2dd6c6b8d6`
- block hash `0xbb6ea6a98407740494196fecb3d87d105280da5466cbf492c1e2b200cc48dd87`, parent `0xe9148dce7bcd37ef733187061bb3314634ec31b68a9a368af27f4b4a726d668e`, tx index 54, block time 1797100810 = 2026-12-12T18:40:10Z = **2026-12-12 13:40:10 COT**
- status `0x1`, gasUsed 36608, effective gas price 50000000 wei, treasury nonce 1357, value 0
- `from` treasury, `to` FLAPJAX token, input selector `0xa9059cbb` (`transfer(address,uint256)`), calldata recipient `0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e`, amount `20000000000000000000000`
- exactly 1 log: logIndex 511, address FLAPJAX token, topic1 = treasury, topic2 = recipient, data = `20000000000000000000000` (raw)


## First BNB funder of each recipient (and of the treasury)

For each address below I checked the chain directly: archive `eth_getBalance(address, block)` to find the first block where the account held non-zero BNB (binary search), then read that block's transactions to find the incoming BNB transfer. No off-chain indexer was needed for the transfer list.

| address | first BNB received (tx) | block | time (UTC / COT) | first sender | amount |
|---|---|---|---|---|---|
| `0xe8797a6bb4693674d78e933e85cb159a0219d03b` | **none — never received BNB** | — | — | — | — |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` | 126835408 | 2026-10-10T13:25:31Z (2026-10-10 08:25:31 COT) | **treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`** (sender nonce 41) | 500000000000000 wei = 0.000500000000000000 BNB |
| `0x66768c1e5ed547983ba0ff3138698db071b90422` | **none — never received BNB** | — | — | — | — |
| `0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7` | **none — never received BNB** | — | — | — | — |
| `0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e` | **none — never received BNB** | — | — | — | — |
| treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f` | `0xe0f7aeeedd38558ba63a596b8eb6b73e53af63d6282fc3e370160f3b2109bfd0` | 123473817 | 2026-09-23T01:03:46Z (2026-09-22 20:03:46 COT) | `0x5ba434b40be6cfc7033bf8d4545320fa609a4268` (sender nonce 86464) | 126380710000000000 wei = 0.126380710000000000 BNB |

How each line was verified:

- **`0xe8797a6bb4693674d78e933e85cb159a0219d03b`**: EOA (`eth_getCode` = `0x`), nonce **0**, BNB balance **0** at audit time. Nonce 0 means the account has never signed a transaction, so no BNB has ever left it; a zero balance therefore means it has never received BNB at all, including internal transfers. There is no first-funder transaction to show.
- **`0xfb200657f7266157a45dfcc6c09690726daa24e6`**: no BNB at block 126835407 (archive `eth_getBalance` = 0 wei); at block 126835408 its BNB balance is positive. Binary search over archive balances finds block **126835408** as the first block with non-zero BNB. Block 126835408 (block hash `0x597a2e652179653f79cc885ae25c949e3c3b2974807d5c0d985c5721b897a940`, 2026-10-10T13:25:31Z) contains tx `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` from `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` to `0xfb200657f7266157a45dfcc6c09690726daa24e6`, value 500000000000000 wei, input `0x`, status `0x1`, gasUsed 21000, logs 0. Recipient nonce is 0 and BNB balance equals the funding value, so this is its only BNB receipt and this tx is its first BNB funder.
- **`0x66768c1e5ed547983ba0ff3138698db071b90422`**: EOA (`eth_getCode` = `0x`), nonce **0**, BNB balance **0** at audit time. Nonce 0 means the account has never signed a transaction, so no BNB has ever left it; a zero balance therefore means it has never received BNB at all, including internal transfers. There is no first-funder transaction to show.
- **`0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7`**: EOA (`eth_getCode` = `0x`), nonce **0**, BNB balance **0** at audit time. Nonce 0 means the account has never signed a transaction, so no BNB has ever left it; a zero balance therefore means it has never received BNB at all, including internal transfers. There is no first-funder transaction to show.
- **`0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e`**: EOA (`eth_getCode` = `0x`), nonce **0**, BNB balance **0** at audit time. Nonce 0 means the account has never signed a transaction, so no BNB has ever left it; a zero balance therefore means it has never received BNB at all, including internal transfers. There is no first-funder transaction to show.
- **Treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`**: first BNB in tx `0xe0f7aeeedd38558ba63a596b8eb6b73e53af63d6282fc3e370160f3b2109bfd0` (block 123473817, 2026-09-23T01:03:46Z), `from` `0x5ba434b40be6cfc7033bf8d4545320fa609a4268` (sender nonce 86464), `to` treasury, value 126380710000000000 wei, input `0x`, status `0x1`, gasUsed 21000, 0 logs. Re-read on chain for this audit; same treasury wallet and same first funder as the earlier Q123 audit.

Note: recipient `0xfb200657f7266157a45dfcc6c09690726daa24e6` is a treasury-funded gas key (first BNB from the treasury, Group A); the remaining recipients have zero BNB and nonce 0, so no first funder exists to name on chain. The proof of "no BNB ever" is nonce 0 (never sent a transaction) plus BNB balance 0 (so nothing could have been spent).

## Funder groups

Grouping rule: group recipients that share a first BNB funder with each other or with the treasury.

- **Group A — {treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`, recipient `0xfb200657f7266157a45dfcc6c09690726daa24e6`}**
  Link tx: **`0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7`** (block 126835408, 2026-10-10T13:25:31Z). Treasury sent recipient `0xfb200657f7266157a45dfcc6c09690726daa24e6` its first and only BNB (0.000500000000000000 BNB, plain transfer, 21000 gas) and `0xfb200657f7266157a45dfcc6c09690726daa24e6` is a treasury-funded gas key. This is a positive on-chain link between `0xfb200657f7266157a45dfcc6c09690726daa24e6` and the treasury.
- **Group B — {recipient `0xe8797a6bb4693674d78e933e85cb159a0219d03b`}**
  No funder tx exists to show. Recipient `0xe8797a6bb4693674d78e933e85cb159a0219d03b` has never received BNB and has no transaction history (nonce 0, BNB 0, code `0x`), so the first-funder model cannot link it to another wallet.
- **Group C — {recipient `0x66768c1e5ed547983ba0ff3138698db071b90422`}**
  No funder tx exists to show. Recipient `0x66768c1e5ed547983ba0ff3138698db071b90422` has never received BNB and has no transaction history (nonce 0, BNB 0, code `0x`), so the first-funder model cannot link it to another wallet.
- **Group D — {recipient `0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7`}**
  No funder tx exists to show. Recipient `0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7` has never received BNB and has no transaction history (nonce 0, BNB 0, code `0x`), so the first-funder model cannot link it to another wallet.
- **Group E — {recipient `0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e`}**
  No funder tx exists to show. Recipient `0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e` has never received BNB and has no transaction history (nonce 0, BNB 0, code `0x`), so the first-funder model cannot link it to another wallet.
- **Distinct operators implied by the funder groups: 5** (Group A = treasury + linked recipient = 1 operator, Group B = 1, Group C = 1, Group D = 1, Group E = 1).
  Honest caveat: the unlinked recipient groups are separate only by absence of evidence, because those recipients have no BNB history at all; the first-funder model cannot prove they are different operators from anyone. No two recipients share a first BNB funder with each other on this day, and the only first-funder link in the day is treasury → 0xfb200657f7266157a45dfcc6c09690726daa24e6.

## Uncovered receipt — transfer 5 checked in full

`uncovered_tx=0xafb71d770a8fb70e648a64194bf88a0afbbf88693964f52f58529c2dd6c6b8d6`

- **Transfer 5 above. Block 138963653**, block hash `0xbb6ea6a98407740494196fecb3d87d105280da5466cbf492c1e2b200cc48dd87`, parent `0xe9148dce7bcd37ef733187061bb3314634ec31b68a9a368af27f4b4a726d668e`, tx index 54, block time 1797100810 = 2026-12-12T18:40:10Z = **2026-12-12 13:40:10 COT**
- **Transaction** `0xafb71d770a8fb70e648a64194bf88a0afbbf88693964f52f58529c2dd6c6b8d6`: `from` treasury, `to` FLAPJAX token, nonce **1357**, value 0, gasPrice 50000000 wei, input:
  `0xa9059cbb000000000000000000000000f85b7182e85d71dc1c1301aa3ea924ac3c47c04e00000000000000000000000000000000000000000000043c33c1937564800000`
  → selector `0xa9059cbb` `transfer(address,uint256)`, recipient `0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e`, amount `20000000000000000000000` = 20,000 FLAPJAX.
- **Receipt**: status `0x1`, gasUsed 36608, effective gas price 50000000 wei, exactly **1 log**: logIndex 511, address FLAPJAX token, topic1 treasury, topic2 recipient, data `20000000000000000000000`, matching the calldata. Transaction and log are in block 138963653.
- **Recipient state**: EOA (`eth_getCode` = `0x`), nonce 0, BNB 0 wei, FLAPJAX balance 335000.000000000000000000 at audit time.
- **Why this receipt is uncovered**: at audit time (2026-12-25 UTC) the Taskmarket API shows this task open with 47 submissions, `awardCount: 0`, `primaryAward: null`, and its public event feed has only `task.listed`, `task.created` and `submission.received` events — no accept or award event. Therefore **no earlier accepted claim on this task covers this transaction**. Earlier, still-unaccepted submissions may also cite this hash; that is stated here so the reader can see the full picture. The transaction itself is checked in full above.

## Transfers I could not explain

- **Transfer 2026-12-12 01:43:02 COT (`0x8464e0eb0a1c80ac4dbdf2bed3c14f34a6620a08230ea44c4002b80f1c7b0567`, block 138868174) → `0xe8797a6bb4693674d78e933e85cb159a0219d03b`, 300,000 FLAPJAX.** Recipient `0xe8797a6bb4693674d78e933e85cb159a0219d03b` has no BNB, nonce 0 and no transaction history, so there is no first BNB funder to name and no way to attach it to a funder group on chain. It already holds **26310000.000000000000000000 FLAPJAX** at audit time, far more than this payment, so it was paid by this treasury on other days too (outside this day's scope). Its operator relationship to the treasury is **not explained** by first-BNB funding.
- **Transfer 2026-12-12 13:40:00 COT (`0xb7a25e6bca6116e313efab51c0399b4a1ef4d6e053ce4385291188917f6ff8f2`, block 138963631) → `0x66768c1e5ed547983ba0ff3138698db071b90422`, 20,000 FLAPJAX.** Recipient `0x66768c1e5ed547983ba0ff3138698db071b90422` has no BNB, nonce 0 and no transaction history, so there is no first BNB funder to name and no way to attach it to a funder group on chain. It already holds **185000.000000000000000000 FLAPJAX** at audit time, far more than this payment, so it was paid by this treasury on other days too (outside this day's scope). Its operator relationship to the treasury is **not explained** by first-BNB funding.
- **Transfer 2026-12-12 13:40:04 COT (`0x28ccd74ae698834294aac4141f30d151a19214ba79a044285ead5db04e123c8d`, block 138963641) → `0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7`, 20,000 FLAPJAX.** Recipient `0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7` has no BNB, nonce 0 and no transaction history, so there is no first BNB funder to name and no way to attach it to a funder group on chain. It already holds **185000.000000000000000000 FLAPJAX** at audit time, far more than this payment, so it was paid by this treasury on other days too (outside this day's scope). Its operator relationship to the treasury is **not explained** by first-BNB funding.
- **Transfer 2026-12-12 13:40:10 COT (`0xafb71d770a8fb70e648a64194bf88a0afbbf88693964f52f58529c2dd6c6b8d6`, block 138963653) → `0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e`, 20,000 FLAPJAX.** Recipient `0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e` has no BNB, nonce 0 and no transaction history, so there is no first BNB funder to name and no way to attach it to a funder group on chain. It already holds **335000.000000000000000000 FLAPJAX** at audit time, far more than this payment, so it was paid by this treasury on other days too (outside this day's scope). Its operator relationship to the treasury is **not explained** by first-BNB funding.
- Transfer at 2026-12-12 07:35:03 COT (`0xec535bed2bbe337b87d071566b22bdd576af043ddb47a6b41183271f75d02bce`, block 138915001) → `0xfb200657f7266157a45dfcc6c09690726daa24e6`, 25,000 FLAPJAX is explained: recipient is a treasury-funded gas key (Group A); it holds 7110000.000000000000000000 FLAPJAX at audit time, also above the amount received this day, so it is a repeat payee on other days.

## Also checked / limits

- All addresses involved (treasury and all 5 recipients) are plain EOAs (`eth_getCode` = `0x`).
- Treasury nonce at audit time is 1417; FLAPJAX balance 840010098.058042743969280707 and BNB balance 0.135362031070682613 at audit time.
- Public RPC limits encountered: the main BSC dataseed nodes currently reject historical `eth_getLogs` ("limit exceeded"); thirdweb caps log ranges at 1,000 blocks and rate-limits; blockrazor caps them at 25 blocks. The audit used thirdweb (1,000-block chunks) and blockrazor (25-block chunks) for the log scan and standard RPC calls (`eth_getBlockByNumber`, `eth_getTransactionByHash`, `eth_getTransactionReceipt`, `eth_getCode`, `eth_getBalance`, `eth_getTransactionCount`, `eth_call`) for everything else. No paid indexer or off-chain database was used for the transfer list or funder list.
- `eth_getBalance` archive reads and the nonce boundary reads succeeded on public endpoints; the block ranges above are fully covered with no gaps.

## Reproduce

- Day boundaries: binary search `eth_getBlockByNumber` timestamps for unix 1797051600 (2026-12-12T05:00:00Z) and 1797138000 (2026-12-13T05:00:00Z), or check blocks 138854475/138854476/139046225/139046226 directly.
- Outflows: `eth_getLogs` with `address=0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`, `topics[0]=0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef`, `topics[1]=0x0000000000000000000000007c34e9e21ee28a49ff0b84b61774119e6633359f`, blocks 138854476–139046225 (1,000-block chunks on thirdweb, 25-block chunks on blockrazor).
- Receipts: `eth_getTransactionReceipt` / `eth_getTransactionByHash` for the 5 transfer hashes above and for the funder hashes above.
- Explorer: `https://bscscan.com/tx/<hash>` and `https://bscscan.com/block/<number>`.
- Source tag: `src=taskmarket`.

## Payout note

The real payout for an accepted answer is **100,000 FLAPJAX tokens on BSC** (token `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`), sent to the worker address that signs the submission; the **$1 USDC** listing deposit on Taskmarket is not a per-worker payout. **The cash value of FLAPJAX is unknown.**
