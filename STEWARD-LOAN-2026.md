# SUGR Steward Treasury Loan — 2026

**Status:** Completed / Executed  
**Agreement Date:** 2026-09-17  
**Execution Date:** 2026-09-18  
**Network:** Cardano Mainnet

## Purpose

Nicholas and IQ provided interest-free ADA loans to support the SUGR Community Treasury during the 2026 Community Revival.

The funding supports:

- first-year essential project operating costs;
- Community Treasury ADA reserves; and
- acquisition of SUGR as a Community Treasury asset.

These are loans to the project. They are not donations, compensation arrangements, or personal SUGR purchases.

## Loan Terms

| Lender | Principal | Interest | Repayment Date |
|---|---:|---:|---|
| Nicholas | 2,000 ADA | 0% | 2027-08-23 |
| IQ | 1,000 ADA | 0% | 2027-08-23 |
| **Total** | **3,000 ADA** | **0%** | |

The loans are denominated entirely in **ADA**. The repayment obligations remain **2,000 ADA to Nicholas** and **1,000 ADA to IQ** regardless of subsequent ADA or SUGR market prices.

The loans provide no additional SUGR allocation, compensation, voting rights, ownership rights, or other project privileges to either lender.

## Operating Costs

Nicholas paid the project's first-year essential operating costs directly using a personal payment method on behalf of SUGR.

| Expense | Public Accounting Reference |
|---|---:|
| `sugarcardano.io` — 1-year renewal | $76 |
| X Premium — annual web plan | $84 |
| **Total** | **$160** |

The domain reference uses the displayed Namecheap 1-year renewal price of **$75.98**, rounded to **$76** for public accounting. The X Premium allocation uses X's published **$84 annual web price in USD**.

Supporting pricing evidence:

- [`2026-09-17-domain-renewal-price.png`](./evidence/2026-09-17-domain-renewal-price.png)
- [`2026-09-17-x-premium-price-reference.png`](./evidence/2026-09-17-x-premium-price-reference.png)

### Operating-Cost ADA Conversion

**Reference Date:** 2026-09-18  
**Reference Time:** 06:10 UTC  
**Reference Source:** DexHunter  
**Approved Operating Costs:** $160 USD  
**Fixed ADA Accounting Equivalent:** **799 ADA**  
**Displayed ADA Value:** approximately **$160.20**

For this agreement, **799 ADA** is the fixed accounting equivalent of the $160 operating-cost allocation. It will not be retrospectively changed because of subsequent ADA price movements.

Supporting evidence:

- [`2026-09-18-operating-cost-ada-conversion.png`](./evidence/2026-09-18-operating-cost-ada-conversion.png)

## Why Steward Execution Wallets Were Used

The Community Treasury is secured by a 2-of-3 Cardano native-script multisignature arrangement. The normal DexHunter browser-wallet workflow is not being assumed to support direct trading from this native-script multisig.

To avoid weakening treasury custody or rushing an untested multisig DEX workflow, the disclosed SUGR acquisitions were executed from steward wallets. All SUGR acquired under the authorized loan allocations was then transferred to the Community Treasury.

The execution wallets were temporary transaction paths only. They did not change ownership of the acquired assets.

## Completed Principal Allocation

| Allocation | Nicholas | IQ | Total |
|---|---:|---:|---:|
| SUGR Treasury acquisition principal | 1,000 ADA | 1,000 ADA | 2,000 ADA |
| Operating-cost allocation | 799 ADA | — | 799 ADA |
| ADA reserve transferred to treasury | 201 ADA | — | 201 ADA |
| **Loan principal** | **2,000 ADA** | **1,000 ADA** | **3,000 ADA** |

The full principal therefore reconciles as:

`2,000 ADA SUGR acquisition + 799 ADA operating costs + 201 ADA treasury reserve = 3,000 ADA`

DEX, platform, order/deposit and Cardano network execution costs required to perform the acquisitions were borne separately by the executing stewards. They do **not** increase the 3,000 ADA loan principal or repayment obligation.

## SUGR Acquisition Execution

### Nicholas — Executed

**Loan Principal:** 2,000 ADA  
**ADA Used for SUGR Acquisition:** **1,000 ADA**  
**SUGR Acquired:** **7,335,817 SUGR**  
**Operating-Cost ADA Equivalent:** **799 ADA**  
**ADA Reserve Sent to Treasury:** **201 ADA**

**Minswap:** **122 ADA → 906,320 SUGR**  
**Splash:** **878 ADA → 6,429,497 SUGR**

**DexHunter Order TXID:**  
`5e36c36609cfd3e2715165c2b9c46a71607a936d34c5506516e1856cf6b20195`

**Minswap Execution TXID:**  
`35a48a85a81c87da97b504e364c19432561679b8d99a97e9a1eec1642397194c`

**Splash Execution TXID:**  
`c78c80d4af627eb3313e791864bdf9b6fdc38a04893b7bc60b2e71cd80da6fb3`

**Treasury Deposit:** **7,335,817 SUGR + 201 ADA**  
**Treasury Deposit TXID:**  
`2adea2d5a08fd3c4954fe025827f19330d8897076ba4809fae0173267d393de8`

**Treasury Deposit Timestamp:** **2026-09-18 07:16:57 UTC**  
**Treasury Deposit Block:** **13955855**

Nicholas's principal reconciliation:

`1,000 ADA acquisition + 799 ADA operating costs + 201 ADA treasury reserve = 2,000 ADA`

### IQ — Executed

**Loan Principal:** 1,000 ADA  
**ADA Used for SUGR Acquisition:** **1,000 ADA**  
**SUGR Acquired:** **7,319,842 SUGR**

**Minswap:** **181 ADA → 1,349,215 SUGR**  
**Splash:** **819 ADA → 5,970,627 SUGR**

The initial DEX order funded **185 ADA** to the Minswap order contract and **824 ADA** to the Splash order contract. Those contract-funding amounts include execution/deposit mechanics and should not be read as the acquisition principal. The final settlement records show that the acquisition principal itself was exactly **181 + 819 = 1,000 ADA**.

IQ's initial order transaction had a wallet outflow of **1,016.719137 ADA**. The approximately **16.719137 ADA** above the 1,000 ADA acquisition principal reflects the gross additional ADA required by the initial transaction for DEX/platform/order execution mechanics and the Cardano network fee. This figure should not be interpreted as a single net fee amount. These execution requirements were borne separately by IQ and are not part of the 1,000 ADA loan principal.

**DexHunter Order TXID:**  
`24dfd046a173e7383831e65ac372edbfbb231bdaa8062bccc70065fb0cf8ca10`

**Minswap Execution TXID:**  
`e5c4af503983b7a82555ab5d09ed0e58f260ca613aeda2f6282fd769d1b7f68d`

**Splash Execution TXID:**  
`bdc382830fd5b078a7a056bc59eb7ce4c6c3d1571ad96d91fded82064c244442`

**Treasury Deposit:** **7,319,842 SUGR**  
**Minimum ADA accompanying SUGR output:** **1.06026 ADA**  
**Treasury Deposit TXID:**  
`224ccf337e347637693dc624113a6d5d13ccdbbc4c744030867c9dd9112717b1`

**Treasury Deposit Timestamp:** **2026-09-18 09:40:54 UTC**  
**Treasury Deposit Block:** **13956288**

The **1.06026 ADA** accompanying IQ's SUGR deposit is the ADA carried with the Cardano token output and is not an additional part of IQ's 1,000 ADA loan principal.

## Combined Acquisition Result

| Steward | ADA Acquisition Principal | SUGR Acquired |
|---|---:|---:|
| Nicholas | 1,000 ADA | 7,335,817 SUGR |
| IQ | 1,000 ADA | 7,319,842 SUGR |
| **Total** | **2,000 ADA** | **14,655,659 SUGR** |

All **14,655,659 SUGR** acquired under this agreement was transferred to the Community Treasury.

## Community Treasury

**Control:** 2-of-3 Cardano native-script multisig  
**Authorized Signers:** Nicholas, IQ, Akinga

**Treasury Address**

`addr1wx8m0ykl983j099ulp93z6q2tm5v4uwu63h209vfujjr4mc4cu408`

Two signatures are required to move treasury funds. No single signer controls the Community Treasury.

### Post-Execution SUGR Classification

| Classification | SUGR |
|---|---:|
| Pre-existing Community Treasury balance | 12,100,000 |
| 2026-09-18 treasury acquisition | 14,655,659 |
| **Discretionary Community Treasury** | **26,755,659** |
| Legacy Factory recovery reserve | 46,643,937 |
| **Total SUGR held at treasury address** | **73,399,596** |

The **46,643,937 SUGR** Factory recovery reserve remains separately designated for legacy-holder recovery and is not ordinary discretionary Community Treasury funding.

At the final post-execution verification point, Cardanoscan showed **209.473883 ADA** at the treasury address. Current balances should always be verified directly on-chain because future treasury activity can change them.

## Repayment

**Repayment Date:** 2027-08-23  
**Interest:** 0%

Principal due:

- Nicholas — **2,000 ADA**
- IQ — **1,000 ADA**

The amount of SUGR acquired and subsequent changes in ADA or SUGR market value do not change these repayment obligations.

Repayment transactions will be publicly documented when completed. Any material modification to these terms must be agreed by the relevant parties and publicly documented.

## Transparency

This record distinguishes between:

1. steward loan liabilities;
2. project operating costs;
3. steward-executed acquisition activity performed for the Community Treasury;
4. unrestricted Community Treasury assets; and
5. the restricted legacy Factory recovery reserve.

The Cardano blockchain provides the authoritative record of asset movements. This agreement provides the public context and terms behind those movements.

Detailed execution record:

- [`transactions/2026-09-18-steward-loan-execution.md`](./transactions/2026-09-18-steward-loan-execution.md)

## Status

**COMPLETED / EXECUTED ON CARDANO MAINNET**

Both steward allocations were completed on 2026-09-18. The full **3,000 ADA** loan principal has been accounted for and the SUGR acquired under the agreement has been transferred to the 2-of-3 Community Treasury.
