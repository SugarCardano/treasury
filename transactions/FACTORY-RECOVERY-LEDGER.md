# Factory Recovery Ledger

**As of:** 2026-11-26 (UTC)  
**Network:** Cardano Mainnet

This single ledger records completed legacy-holder distributions. The recovery rate is 1 DN = 1.10 SUGR, rounded up per position. Claimant identifiers and wallet mappings are not published here.

## Completed settlement batches

| Cycle | Block date (UTC) | Positions | SUGR distributed | Transaction |
|---|---|---:|---:|---|
| 2026-11 | 2026-11-26 | 2 | 384,567 | [Cardanoscan](https://cardanoscan.io/transaction/9290039776462bd09bb84e1099c853e9514d0296a0f9b1fd814b9653e4f83009) |
| **Cumulative** | | **2** | **384,567** | |

## November 2026

- TXID: `9290039776462bd09bb84e1099c853e9514d0296a0f9b1fd814b9653e4f83009`
- Block: 14250988; absolute slot: 204132091; timestamp: 2026-11-26 13:06:22 UTC.
- Treasury authorization: 2-of-3 native-script multisig; two signers reported by Cardanoscan.
- Output 0: 329,567 tokens and 1.5 ADA; output 1: 55,000 tokens and 1.5 ADA.
- Output 2: treasury change of 6,951,250 tokens and 197.814567 ADA.
- Fee: 0.185433 ADA. Total ADA paid to recipients: 3 ADA.
- Production recovery records reconciled; November queue: zero.

The exact asset observed in the settlement outputs has policy `766fce8055f39d40fcfc19721677b3deb2e7846950ae08dce757f1e7` and asset name hex `53554741522042555348` (SUGAR BUSH). See the [asset identity note](../VERIFICATION.md#november-2026-asset-identity-note) for the corrected canonical identifier and September migration evidence. The amounts above use the recovery portal's SUGR denomination.

## DN return reconciliation

Based on confirmed production DN-return audit records as of 26 November 2026. November returns were verified before the cut-off; the later return belongs to December.

| Cycle | DN returned | Positions | SUGR distributed | Outstanding SUGR entitlement |
|---|---:|---:|---:|---:|
| November 2026 | 349,606 | 2 | 384,567 | 0 |
| December 2026 (pending) | 1,001,229 | 1 | 0 | 1,101,352 |
| **Total** | **1,350,835** | **3** | **384,567** | **1,101,352** |

November DN returns: [299,606 DN](https://cardanoscan.io/transaction/266596ee726c39e60311901af298405f6930cf2f927f3214898a6a0571a3b68c) and [50,000 DN](https://cardanoscan.io/transaction/c72b4125c8b2cecf831db15313b414b9f76daac6681cdbad11949c00622039d2). December pending return: [1,001,229 DN](https://cardanoscan.io/transaction/e2fb5ecdfc53c7bbdc7619a6bdf59c3cdd5839d642460b7be5eb0673b76154f2). These links identify public blockchain transactions, not claimant identities; on-chain activity can be correlated by observers. No internal recovery IDs or explicit wallet mappings are published.

## Recovery reserve accounting

| Item | SUGR |
|---|---:|
| Original designated reserve | 46,643,937 |
| Recorded distributions | 384,567 |
| Calculated remaining designated reserve | 46,259,370 |
| Original maximum reconciled entitlement | 42,986,672 |
| Remaining maximum entitlement | 42,602,105 |

The calculated reserve assumes no other reserve movements or adjustments; it is not a live wallet balance. Treasury change from one transaction is not the entire reserve. The reserve remains separately accounted for from ordinary treasury assets. The original reserve amount is taken from the historical handover record; its exact asset identifier has not yet been independently rechecked for this update. The calculated reserve is provisional pending that check and reconciliation of other reserve movements.

## Public recovery snapshot

At the post-recording website check: 92 legacy positions, 7 registered, 3 verified DN returns, 2 recovered, 1 awaiting settlement, 1,350,835 DN returned, and zero November pending distribution. One position is carried forward to December (1,101,352 SUGR entitlement); it is not a completed payout.

## References

- [Original reserve handover](2026-09-11-factory-reserve-handover.md)
- [Factory Recovery portal](https://sugarcardano.io/factory/)
- [November transaction](https://cardanoscan.io/transaction/9290039776462bd09bb84e1099c853e9514d0296a0f9b1fd814b9653e4f83009)
