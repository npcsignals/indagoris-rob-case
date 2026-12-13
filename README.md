# Robinhood Chain fund trace

**Indagoris Intelligence · ROB-FINAL · Review copy · NO-GO**

## Executive summary

Five valid type 2 signatures recovered to A. In 102 seconds, A approved spending of USDG and INDEX, sold both through OKX, and sent **2.391722718212849593 ETH** to C. C used **2.391 ETH** in a Bitget Wallet order linked to a confirmed Tron payout of **12,793.286759 TRX** to D. On Base, A separately sent **77.444265 USDC** to E. Both traced amounts remained attributable to their recipient balances at the final checkpoints.

## Reported incident and key findings

The account owner reported losing nearly USD 4,000 and said the transactions were not knowingly authorized. The ETH transfer represents about **USD 3,502.25** at the historic 11:31 UTC ETH/USD minute close. The USDC payment on Base is a separate case flow. The account owner’s claim does not establish who produced the signatures.

- Both OKX swaps succeeded. Combined ETH proceeds net of router commissions were **2.317414401147629009 ETH**.
- The Robinhood swap for the bridge order produced **3,488.336919 USDG**. The Bitget cross-chain linkage is **SUPPORTED**. The Tron payout amount is **CONFIRMED** by the destination receipt.
- Historical bridge reuse is documented, while a further instance of the full sequence remains unverified.

## Transaction timeline

12 December 2026, UTC. The first approval and swap share a timestamp and are ordered by transaction index.

| UTC | Action | Amount | Explorer |
|---|---|---:|---|
| 11:29:53 | Approve USDG | 650,046,540.758867 USDG limit | [TX-001](https://robin.etherscan.io/tx/0xf97a9463f9f8671429d084946d1d50b0e315069822150746089e8f1535f048e0) |
| 11:29:53 | Swap USDG to ETH | 2,766.109162 USDG sold | [TX-003](https://robin.etherscan.io/tx/0x42f23007c2b3b8e876cbfa535c08baa8ced1c4769be4dee64e8c4b0e1ad49d7f) |
| 11:30:04 | Approve INDEX | 1,000,000,000 INDEX limit | [TX-002](https://robin.etherscan.io/tx/0x676924e34f61f9d387640b15f7b64d14810315ccd4168fd2d01ae8e5e54ee223) |
| 11:30:05 | Swap INDEX to ETH | 143,666.789851763585062305 INDEX sold | [TX-004](https://robin.etherscan.io/tx/0xb6c6264cc572b572c592cfaefb0de0e6ab187aeb954ca72c128406029039a8ec) |
| 11:31:35 | Send ETH to C | 2.391722718212849593 ETH sent | [TX-005](https://robin.etherscan.io/tx/0xfec7bea487e17518384ebd705ad858211e43a08b171dac7a2a9eee1f380733a9) |

[Timeline diagram](assets/transaction-timeline.svg) · [Authorization diagram](assets/authorization-analysis.svg)

## Fund flow

![Incident fund flow showing the OKX swaps, Robinhood transfer, supported Bitget link, Tron payout, and separate Base payment](assets/fund-flow.svg)

[Robinhood source swap](https://robin.etherscan.io/tx/0x37b86db9c995410c53ca57ad50a4c601d04440e081e1764df8307adfdfcfda3b) · [Bitget order](https://web3.bitget.com/explorer/cf1c8db06f864717a2c4db3af1e149b8) · [Tron payout](https://tronscan.org/#/transaction/8c2bc72beb60600e1898e3a75c991f4612385aa8eb675f2e09f21b1523701caa) · [Base payment](https://basescan.org/tx/0x346360bf530ee5203d057e608c353ee708e0dafa2c3a28202a9afa49cd0d880b)

## Latest verified locations

13 December 2026, UTC.

| Chain | Traced amount | Account balance | Block and UTC |
|---|---:|---:|---|
| Tron · D | 12,793.286759 TRX | 21,888.104959 TRX | 88,834,411 · 16:05:48 |
| Base · E | 77.444265 USDC | 1,052.4228 USDC | 69,938,266 · 16:07:08 |
| Robinhood · C | 0.000705254352849593 ETH | 0.000705254352849593 ETH | 137,186,098 · 16:07:23 |

| Alias | Address |
|---|---|
| A | `0xac9c2099a6a3b223b32a9392af6fa7c60d130c9e` |
| C | [`0xfa2fb9d84ce446e90c000138383604d4e174178a`](https://robin.etherscan.io/address/0xfa2fb9d84ce446e90c000138383604d4e174178a) |
| D | [`TYn575FuPi5CTEqz9DtsnvXKgoTNdgf8GY`](https://tronscan.org/#/address/TYn575FuPi5CTEqz9DtsnvXKgoTNdgf8GY) |
| E | [`0x5690c7a00ce97081e5652b5b4785f957694172fd`](https://basescan.org/address/0x5690c7a00ce97081e5652b5b4785f957694172fd) |

## Historical recipient activity

F, `0xb86c5dca3c0196b6fb416a10ffe8b1e0adde66ad`, funded the six earlier orders on Ethereum or BNB Chain. Four TRX pairings match both the order ID and exact payout. Two USDT pairings remain supported by amount, time and the documented bridge payer. The historical orders document bridge use. The records do not establish unauthorized activity.

| Order | Date | Source chain | Tron payout | Order linkage | Explorer |
|---|---|---|---:|---|---|
| HIST-001 | 2026-10-04 | BNB Chain | 9,997.202412 TRX | CONFIRMED | [Receipt](https://tronscan.org/#/transaction/5d49769cd5e0f76edc707c12f31c6e37dc87443130c452e0035a77c292973e36) |
| HIST-002 | 2026-11-05 | BNB Chain | 9,352.88602 TRX | CONFIRMED | [Receipt](https://tronscan.org/#/transaction/efb59acb7cbdfbe1caf611616c978ef236e1ff0652b981fea8c83ec5a8676d52) |
| HIST-003 | 2026-11-06 | Ethereum | 2,221.499786 TRX | CONFIRMED | [Receipt](https://tronscan.org/#/transaction/ac72abc3c38b2a8bbd1c2776a241e6295ffc68cbf329174ae8f3a2571017e498) |
| HIST-004 | 2026-11-18 | BNB Chain | 21,782.187856 TRX | CONFIRMED | [Receipt](https://tronscan.org/#/transaction/d4da42efc7c9fc9f84aaf630d3e6a6ffbe75c752eaefb0de712fb5f0f75bab96) |
| HIST-005 | 2026-11-26 | BNB Chain | 1,721.350705 USDT | SUPPORTED | [Receipt](https://tronscan.org/#/transaction/d0ade02c53ab892e2df61e94e783b2814356411bc5141229d0206136c34c281a) |
| HIST-006 | 2026-11-26 | Ethereum | 12,649.866257 USDT | SUPPORTED | [Receipt](https://tronscan.org/#/transaction/39d5e12c879342b3cf975545b106de5359492fbb992fb61b4f656121f1ea346b) |

[Historical bridge diagram](assets/historical-bridge-flow.svg) · [Order register](data/bridge-orders.csv)

## Evidence classifications and unresolved questions

- **CONFIRMED** — directly verified through relevant primary records. The two ERC-20 approvals authorized token spending within set limits. The direct ETH transfer used its own valid signature with empty calldata.
- **SUPPORTED** — corroborated, with a decisive element missing. This includes the incident’s Bitget cross-chain linkage and the two historical USDT pairings.
- **UNRESOLVED** — available evidence cannot settle the question. This includes who produced the signatures, whether they were knowingly authorized, the allocation of all provider fees, the claimed total loss and any repeated full incident sequence.

## Downloads and methodology

- [One-page incident summary](reports/incident-summary.pdf)
- [Investigation report · external review copy](reports/investigation-report.pdf)
- [External evidence archive](evidence/evidence.zip) and [SHA-256 checksums](evidence/checksums.sha256)
- [Transactions](data/transactions.csv) · [Addresses](data/addresses.csv) · [Claims](data/claims.csv) · [Sources](data/sources.csv) · [Checkpoints](data/balance-checkpoints.csv)
- [Limitations and disclosures](disclosures.md)

ROB-FINAL reconciles transaction envelopes, standard receipts, supported service order records and block-pinned balances. The source and settlement legs represent the same flow. Counts and amounts at different stages cannot be added as losses. For some earlier state and traces, public archive access was insufficient. See the report for the valuation method, evidence classes and bounds.
