# Clearing: MiFIR vs EMIR

Status: First-pass source-checked research note, not a final legal conclusion.
Research question: What are the differences between MiFIR and EMIR regarding clearing?
Terminology note: This note treats "minor" as a likely typo for MiFIR.
Access date for online sources: 2026-05-28.

## Mobile Summary

EMIR is the EU rulebook that creates the main OTC derivatives clearing obligation: it decides which OTC derivative classes must be cleared, which counterparties are in scope, which thresholds matter, and which CCP framework applies. MiFIR does not recreate that general OTC clearing regime. Instead, MiFIR uses EMIR clearing status as an input for the derivatives trading obligation, requires derivatives concluded on regulated markets to be cleared by a CCP, imposes automated clearing-submission and acceptance workflow duties, and governs access between trading venues and CCPs.

The practical difference is that EMIR answers "must this OTC derivative be cleared, by whom, and through what CCP setup?" MiFIR answers "if the derivative is clearing-linked and sufficiently liquid, must it be traded on an eligible venue, and how must venue/CCP clearing workflows operate?"

## Source Keys

- EMIR-LEG: Regulation (EU) No 648/2012, 2012-07-04, consolidated EUR-Lex text checked at 2025-01-17, Articles 1, 2, 4, 4a, 4b, 5, 6, 7a, 10.
- EMIR3: Regulation (EU) 2024/2987, 2024-11-27, Official Journal 2024-12-04, applies from 2024-12-24 except specified provisions.
- EMIR-ESMA: ESMA Interactive Single Rulebook, EMIR Articles 4, 4a, 4b, 5, 6, 7a, 10; no standalone article-page publication date shown; accessed 2026-05-28.
- EMIR-REGISTER: ESMA Public Register for the Clearing Obligation under EMIR, ESMA70-151-2218, last update 2024-06-04.
- MIFIR-LEG: Regulation (EU) No 600/2014, 2014-05-15, consolidated EUR-Lex text checked at 2025-01-17, Title V and Title VI.
- MIFIR-REVIEW: Regulation (EU) 2024/791, 2024-02-28, Official Journal 2024-03-08, entered into force 2024-03-28.
- MIFIR-ESMA: ESMA Interactive Single Rulebook, MiFIR Articles 28, 29, 30, 31, 32, 34, 35, 36; no standalone article-page publication date shown; accessed 2026-05-28.
- MIFIR-REGISTER: ESMA Public Register for the Trading Obligation for derivatives under MiFIR, ESMA70-156-3921, 2023-09-04.

Full URLs and status notes are recorded in `docs/SOURCES.md`.

## Executive Distinction

Direct source claim: EMIR lays down clearing and bilateral risk-management requirements for OTC derivative contracts, reporting requirements for derivative contracts, and uniform requirements for CCPs and trade repositories. Source: EMIR-LEG, Article 1.

Direct source claim: MiFIR covers, among other things, derivatives trading on organised venues, clearing/timing requirements for derivatives traded on regulated markets, indirect clearing arrangements for exchange-traded derivatives, and non-discriminatory clearing access provisions. Source: MIFIR-LEG and MIFIR-ESMA, Title V and Title VI.

Inference: EMIR is the primary EU rulebook for deciding when an OTC derivative must be centrally cleared and through which CCP framework. MiFIR is not a second general OTC clearing mandate. MiFIR instead uses EMIR clearing status as a gate for the derivatives trading obligation, imposes clearing and clearing-acceptance workflow rules for regulated-market derivatives, and regulates access between trading venues and CCPs.

## EMIR: Direct Source Claims

### Clearing Obligation

Direct source claim: EMIR Article 4 requires counterparties to clear all OTC derivative contracts belonging to a class declared subject to the clearing obligation under Article 5(2), where the contract is between qualifying financial counterparties, non-financial counterparties, or relevant third-country entities, and the contract is entered into or novated on or after the applicable clearing start date. Source: EMIR-ESMA, Article 4(1).

Direct source claim: OTC derivative contracts that are intragroup transactions under EMIR Article 3 are not subject to the clearing obligation, subject to Article 4 conditions and notifications/authorisations. Source: EMIR-ESMA, Article 4(2).

Direct source claim: OTC derivative contracts subject to the EMIR Article 4 clearing obligation must be cleared in a CCP authorised under EMIR Article 14 or recognised under EMIR Article 25 to clear that class, and listed in the Article 6 register. A counterparty must become a clearing member, client, or establish qualifying indirect clearing arrangements. Source: EMIR-ESMA, Article 4(3).

Direct source claim: EMIR Article 5 sets the procedure for determining the classes of OTC derivatives subject to clearing. ESMA develops RTS after CCP authorisation/recognition or on its own initiative, and the criteria include standardisation, volume and liquidity, and availability of fair, reliable, generally accepted pricing information. Source: EMIR-ESMA, Article 5(2)-(5).

Direct source claim: EMIR Article 6 requires ESMA to maintain a public register identifying classes of OTC derivatives subject to clearing, CCPs authorised or recognised for those classes, dates of application including phase-ins, classes identified by ESMA under Article 5(3), notified CCPs, and proportions cleared in EU vs recognised third-country CCPs. Source: EMIR-ESMA, Article 6.

### Counterparties and Thresholds

Direct source claim: Financial counterparties may calculate every 12 months both uncleared positions and aggregate cleared/uncleared OTC derivative positions. If a financial counterparty does not calculate or exceeds the relevant clearing thresholds, it must notify ESMA and its competent authority, establish clearing arrangements within four months, and become subject to clearing for all OTC derivative contracts in any class subject to the clearing obligation entered into or novated more than four months after notification. Source: EMIR-ESMA, Article 4a(1).

Direct source claim: Non-financial counterparties may calculate every 12 months their uncleared positions. If a non-financial counterparty does not calculate, or exceeds clearing thresholds in one or more OTC derivative classes, it must notify ESMA and its competent authority, establish clearing arrangements within four months, and become subject to the clearing obligation for the exceeded asset classes, or any class subject to clearing where it did not calculate. Source: EMIR-ESMA, Article 10(1).

Direct source claim: For non-financial counterparties, the Article 10 calculation excludes OTC derivative contracts that are objectively measurable as reducing risks directly related to commercial activity or treasury financing activity of the counterparty or group. Source: EMIR-ESMA, Article 10(3).

Direct source claim: EMIR can also reach third-country entities where they would be subject to the clearing obligation if established in the Union and, for two third-country entities, where the contract has a direct, substantial and foreseeable effect within the Union or where the obligation is needed to prevent evasion. Source: EMIR-ESMA, Article 4(1)(a)(iv)-(v).

### Products

Direct source claim: ESMA's clearing register states that several classes of interest-rate OTC derivatives denominated in EUR, GBP, JPY, NOK, PLN, SEK, and USD, and several classes of credit OTC derivatives denominated in EUR, are required to be centrally cleared with authorised or recognised CCPs. Source: EMIR-REGISTER, Section 1, last update 2024-06-04.

Direct source claim: The EMIR clearing register identifies mandatory OTC interest-rate classes including basis swaps, fixed-to-float interest-rate swaps, forward rate agreements, and overnight index swaps, and mandatory credit classes including European untranched index CDS referencing iTraxx Europe Main and iTraxx Europe Crossover. Source: EMIR-REGISTER, Tables 1-5, last update 2024-06-04.

### Exemptions and Operational Consequences

Direct source claim: EMIR Article 4b provides that the Article 4(1) clearing obligation does not apply to an OTC derivative contract initiated and concluded as the result of an eligible post-trade risk reduction exercise, subject to conditions for the PTRR service provider and participants. Source: EMIR-ESMA, Article 4b.

Direct source claim: EMIR Article 7a requires financial and non-financial counterparties that are subject to the clearing obligation and exceed specified thresholds in listed derivative categories to hold at least one active account at an EU-authorised CCP, where that CCP provides the relevant clearing services, and to clear at least a representative number of trades in that active account. Source: EMIR-ESMA, Article 7a(1).

Inference: EMIR's operational burden is counterparty and clearing-infrastructure heavy: threshold calculation, ESMA/NCA notifications, clearing-member/client/indirect-clearing arrangements, CCP eligibility checks, Article 6 register checks, possible active-account implementation, and risk mitigation for non-cleared OTC derivatives.

## MiFIR: Direct Source Claims

### Trading Obligation Link to EMIR Clearing

Direct source claim: MiFIR Article 28 requires financial counterparties and non-financial counterparties that are subject to the EMIR Title II clearing obligation to conclude transactions with other such counterparties in derivatives belonging to a class declared subject to the MiFIR trading obligation only on regulated markets, MTFs, OTFs, or qualifying equivalent third-country trading venues. Source: MIFIR-ESMA, Article 28(1).

Direct source claim: MiFIR Article 28(2a), as reflected after the MiFIR Review, states that transactions in derivatives that are exempt from or not subject to the clearing obligation under EMIR Title II shall not be subject to the MiFIR trading obligation. Source: MIFIR-ESMA, Article 28(2a); MIFIR-REVIEW.

Direct source claim: MiFIR Article 32 requires ESMA to specify which classes of derivatives declared subject to the EMIR clearing obligation, or relevant subsets, must be traded on Article 28 venues. For the trading obligation to take effect, the class or subset must be traded on at least one Article 28 venue and have sufficient third-party buying and selling interest so that it is sufficiently liquid for venue trading. Source: MIFIR-ESMA, Article 32(1)-(3).

Direct source claim: MiFIR Article 32 allows ESMA to request suspension of the MiFIR trading obligation where the EMIR Article 6a suspension of clearing is a material change in the trading-obligation criteria, and also allows standalone trading-obligation suspension for liquidity or financial-stability reasons. Source: MIFIR-ESMA, Article 32(4a)-(4d).

Direct source claim: MiFIR Article 34 requires ESMA to publish and maintain a register specifying the derivatives subject to the Article 28 trading obligation, the venues where they are admitted to trading or traded, and the dates from which the obligation takes effect. Source: MIFIR-ESMA, Article 34.

### Clearing of Regulated-Market Derivatives and Clearing Workflow

Direct source claim: MiFIR Article 29 requires the operator of a regulated market to ensure that all transactions in derivatives concluded on that regulated market are cleared by a CCP. Source: MIFIR-ESMA, Article 29(1).

Direct source claim: MiFIR Article 29 requires CCPs, trading venues, and investment firms acting as clearing members to have effective systems, procedures, and arrangements so that transactions in cleared derivatives are submitted and accepted for clearing as quickly as technologically practicable using automated systems. Source: MIFIR-ESMA, Article 29(2).

Direct source claim: For MiFIR Article 29(2), "cleared derivatives" include derivatives cleared under MiFIR Article 29(1), derivatives cleared under EMIR Article 4, and derivatives that the relevant parties otherwise agree to clear. Source: MIFIR-ESMA, Article 29(2)(a)-(b).

Direct source claim: MiFIR Article 30 permits indirect clearing arrangements for exchange-traded derivatives if those arrangements do not increase counterparty risk and provide assets/positions protection with equivalent effect to EMIR Articles 39 and 48. Source: MIFIR-ESMA, Article 30.

### Clearing Access

Direct source claim: MiFIR Article 35 requires a CCP, without prejudice to EMIR Article 7, to accept clearing of financial instruments on a non-discriminatory and transparent basis, including collateral requirements and access fees, regardless of the trading venue where a transaction is executed. The first-subparagraph requirement does not apply to exchange-traded derivatives. Source: MIFIR-ESMA, Article 35(1).

Direct source claim: MiFIR Article 36 requires a trading venue, without prejudice to EMIR Article 8, to provide trade feeds on a non-discriminatory and transparent basis to authorised or recognised CCPs that wish to clear transactions in financial instruments concluded on that venue, with carve-outs for derivative contracts already subject to EMIR Article 8 access obligations and exchange-traded derivatives. Source: MIFIR-ESMA, Article 36(1).

### Products

Direct source claim: ESMA's MiFIR trading-obligation register states that several classes of EUR interest-rate derivatives and EUR credit derivatives are required to be traded on RMs, MTFs, OTFs, or equivalent third-country venues; GBP and USD interest-rate classes previously included in the trading obligation are no longer in scope after Commission Delegated Regulation (EU) 2022/749 entered into force on 2022-05-18. Source: MIFIR-REGISTER, 2023-09-04.

Direct source claim: The MiFIR trading-obligation register lists EUR fixed-to-float interest-rate swaps referencing EURIBOR 6M and EURIBOR 3M, and European untranched iTraxx Europe Main and iTraxx Europe Crossover index CDS as subject to the trading obligation. Source: MIFIR-REGISTER, Tables 1-2, 2023-09-04.

### Exemptions and Operational Consequences

Direct source claim: MiFIR Article 31 provides that MiFIR transparency requirements in Articles 8a, 10, and 21, the Article 28 trading obligation, and MiFID II best-execution obligation under Article 27 do not apply to OTC derivative transactions formed and established as a result of post-trade risk reduction services. Source: MIFIR-ESMA, Article 31.

Inference: MiFIR's clearing-related operational burden is venue and execution workflow heavy: determining whether the derivative is in the Article 34 trading-obligation register, routing subject derivatives to eligible venues, ensuring regulated-market derivatives are cleared by a CCP, and maintaining automated clearing submission/acceptance processes.

## Difference Matrix

| Topic | EMIR | MiFIR |
| --- | --- | --- |
| Core legal function | Creates the central clearing obligation for specified OTC derivative classes and regulates CCP/TR infrastructure. | Links EMIR clearing status to on-venue trading, requires CCP clearing for regulated-market derivatives, and regulates venue/CCP access and clearing workflow. |
| Trigger | A contract belongs to an OTC derivative class declared subject to clearing and is between counterparties within Article 4. | Article 28 applies only to derivatives declared subject to the MiFIR trading obligation and to counterparties subject to EMIR clearing; Article 29 separately applies to derivatives concluded on regulated markets. |
| Counterparty focus | FCs, NFCs, and relevant third-country entities, with threshold calculations and notifications under Articles 4a and 10. | Article 28 targets FCs/NFCs subject to EMIR clearing when trading with such counterparties; Article 29 targets regulated market operators, CCPs, trading venues, and clearing-member investment firms. |
| Product focus | OTC derivative classes selected through EMIR Article 5 RTS and listed in the Article 6 register. Current register includes multiple IRS currencies and EUR index CDS. | DTO product set is narrower: derivatives must be EMIR-clearing-obligated or a subset, sufficiently liquid, and listed in the Article 34 register. Article 29 also covers regulated-market derivatives. |
| Exemptions | Includes intragroup, PTRR, and other Article 4/4b-specific exemptions or exclusions, plus threshold outcomes for counterparties. | Article 28 excludes derivatives exempt from or not subject to EMIR clearing; Article 31 excludes qualifying PTRR transactions from the trading obligation and specified transparency/best-execution rules. |
| Infrastructure consequence | Counterparty must clear through an Article 14 authorised or Article 25 recognised CCP and establish member/client/indirect clearing arrangements. | Regulated-market derivatives must be cleared by a CCP; cleared derivatives must be submitted/accepted as quickly as technologically practicable using automated systems. |
| Register to check | ESMA EMIR Article 6 clearing register. | ESMA MiFIR Article 34 trading-obligation register, plus Article 28 venue eligibility. |
| Suspension link | EMIR Article 6a can suspend clearing for classes or counterparties. | MiFIR Article 32 can suspend the trading obligation when EMIR clearing suspension is material, or independently for liquidity/financial-stability reasons. |

## Key Inferences for Implementation

1. A derivative can be EMIR-clearing-obligated without being MiFIR-trading-obligated. The ESMA EMIR clearing register is broader than the MiFIR trading-obligation register; for example, the clearing register includes several interest-rate derivative currencies beyond the current MiFIR trading register's EUR IRS set.

2. A MiFIR Article 28 trading-obligated derivative is downstream of EMIR clearing status, but the relationship is not one-to-one. EMIR clearing is necessary for the MiFIR DTO gate, but MiFIR also requires venue availability and sufficient liquidity under Article 32.

3. MiFIR Article 29 is a separate clearing-related obligation from EMIR Article 4. EMIR Article 4 addresses clearing of OTC derivatives by qualifying counterparties; MiFIR Article 29 requires regulated-market operators to ensure derivatives concluded on that regulated market are cleared by a CCP and sets timing/automation duties around clearing acceptance.

4. Threshold logic is materially different. EMIR requires FC/NFC position calculations and threshold outcomes to determine clearing status. MiFIR Article 28 inherits that EMIR status rather than creating a separate threshold test.

5. Product and workflow controls should not use a single "clearing required" flag. At minimum, a compliance or operations workflow needs separate fields for EMIR clearing obligation, EMIR counterparty clearing status, MiFIR trading obligation, eligible venue, regulated-market clearing under MiFIR Article 29, and PTRR/intragroup/other exemption status.

## Open Questions

- Confirm whether any post-2025-01-17 EUR-Lex consolidation of MiFIR changes Article 28, 29, 31, 32, 34, 35, or 36. ESMA's current Interactive Single Rulebook was used for the article text in this first pass.
- Check whether any ESMA Q&A or Commission interpretative material changes practical treatment of package transactions, venue equivalence, or PTRR under the current MiFIR Review transitional regime.
- Verify current active-account RTS status and any 2025/2026 ESMA Q&A relevant to Article 7a before converting this note into a client-facing memo.
- Map the exact RTS source instruments for each mandatory clearing and trading product class, not only the ESMA registers, if the next output needs formal instrument-level citations.
