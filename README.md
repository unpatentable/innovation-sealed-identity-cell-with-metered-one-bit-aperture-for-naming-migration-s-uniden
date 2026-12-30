# Sealed Identity Cell with Metered One-Bit Aperture for Naming Migration&#8217;s Unidentified Dead

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital Media & Entertainment](https://unpatentable.org/innovation/?domain=digital-media-entertainment)
**Subdomain:** [Digital Archaeology](https://unpatentable.org/innovation/?domain=digital-media-entertainment&subdomain=digital-archaeology)

---

### Why We Invented This Technology
The false assumption, held by police, prosecutors and phone makers alike, is that a dead stranger's phone must either be broken open with costly forensic tools or stay silent. When people die on migration routes, their phone is often the best clue to who they were, yet a locked, seawater-soaked handset usually ends up as sealed property. Reported figures vary and should be checked at source: a 2026 paper puts the unnamed share of Europe's migrant dead at about 65%, and journalists counted 2,162 nameless dead in six countries for 2014-2023. Directly affected are the families of thousands of dead in Europe alone, probably tens of thousands of relatives (our estimate), who may be unable to mourn, settle guardianship or inheritance, or stop paying people who claim to have news. Today's best options are DNA, dental records, visual recognition, SIM lookups and commercial phone-extraction kits. DNA needs a relative to compare against, and extraction kits are expensive, restricted, unreliable on damaged or strongly encrypted phones, and expose everything the person kept private. The problem persists because the dead have no buying power, no single agency owns the task, and privacy and identification are treated as an unavoidable trade-off. In principle, naming someone needs only one confirmed match with a searching family, not access to their messages. If nothing changes, bodies will keep being buried under numbers while phones that could help name them corrode in storage.

### The Innovation
## Abstract
Most phones recovered from migration deaths are never used to name anyone: they are encryption-locked, seawater-corroded, and legally untouchable, while commercial extraction licences cost more than a district morgue's annual budget. This concept inverts the premise that identification requires reading a phone. A **Sealed Identity Cell** is a ~$300 field enclosure in which a corroded handset or SIM is conserved and then interrogated *only* for non-content, specification-public hardware identifiers (ICCID, unprotected IMSI, etched IMEI/serials). Those identifiers never leave the enclave: matching against a family-held claim token runs as a rate-limited oblivious pseudorandom function inside a $5 secure element, and the sole output path is an optical link whose total emission is capped at K bits by discrete-logic hardware. Borrowing planetary-protection curation, each case carries a **witness coupon** proving no cross-case contamination. The family receives a trustworthy yes/no and nothing else.

## Background & Prior Work
Closest prior art, by recall: commercial mobile-forensic extraction (Cellebrite UFED/Premium, Magnet GrayKey), ICRC/Interpol ante-mortem–post-mortem (AM/PM) databases and DVI forms, Cattaneo's Milan FIND ME work on unidentified migrant dead, ETSI TS 102 221 / 3GPP TS 51.011 SIM file-access rules, unidirectional "data diode" network guards, and 2HashDH OPRF constructions (Privacy Pass, OPAQUE, Pythia). Live search found privacy-preserving humanitarian matching — [xDup, IEEE S&P 2026](https://arxiv.org/pdf/2604.08019), [PSI+LSH record linkage](https://arxiv.org/pdf/2203.14284), [US 11,222,129](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11222129) — but **no work applying blind matching to post-mortem device identifiers, and none bounding disclosure in hardware**. Context on the identification gap and seawater-ruined handsets: [AP/CP24, Nov 2026](https://www.cp24.com/news/world/2026/11/23/migrants-who-die-in-the-atlantic-are-rarely-identified-one-official-decided-to-try/); Italy's ~8,000 unnamed graves ([NPR, 2018](https://www.npr.org/2018/07/03/625320993/i-do-it-for-the-families-the-daunting-task-of-identifying-missing-migrants)).

**Incumbent and margin:** today a morgue either buys forensic extraction or does nothing; the Cell costs roughly 2% of an extraction seat and answers cases extraction cannot. Basis: UFED-class annual licence ≈ $10,000–$30,000 per seat (recalled); Cell BOM ≈ $300 plus ≈ $20/case consumables; $300 ÷ $15,000 ≈ 0.02, i.e. ~50× cheaper — and for a before-first-unlock iPhone or a boot-dead handset with an intact SIM, extraction yields nothing while the Cell still yields a match.

## Competitive Landscape & Strategic Edge
Cellebrite, Grayshift and MSAB compete on *penetration depth* — defeating encryption — which makes their products expensive, export-sensitive, and legally fraught for humanitarian use. Academic privacy cryptography competes on *protocol efficiency* for institutions that already hold databases. Both miss the same blind spot: the family does not want the phone's contents, only a name for a grave, and the morgue's binding constraint is not compute but *permission and trust*. By deliberately refusing content access, the Cell sidesteps the legal and technical arms race entirely and converts identification from a forensic-privilege problem into a $300 commodity instrument. Its second edge is institutional: no central ante-mortem database is created, removing the surveillance objection that keeps diaspora families from cooperating.

## Core Concept
**Inversion 1 — never unlock.** Every identifier used is one that the relevant public specification marks as readable without authentication or that is physically printed on the artifact. On a SIM/UICC, EF_ICCID sits under the master file with ALWays read access (ETSI TS 102 221), so a $15 PC/SC reader returns the 19–20 digit ICCID with no PIN. EF_IMSI (DF_GSM/ADF_USIM) is readable when CHV1 is disabled, which is the default for the prepaid SIMs typical on migration routes. Nothing else is ever read: the Cell's reader firmware implements an **allow-list of file identifiers** (3F00/2FE2, 7F20/6F07 only) and aborts on any other SELECT, so phonebook (EF_ADN), last-dialled (EF_LND) and SMS (EF_SMS) are structurally out of reach. A second path handles handsets whose boards are dead: a macro camera inside the Cell images the SIM tray, label and chassis etching, and on-device OCR extracts printed ICCID/IMEI/serial. The handset is never booted and never powered — removing the radio-interception and unlocking questions completely.

**Conservation front-end (marine archaeology + planetary-protection curation).** Seawater-exposed parts are handled as a *returned sample*, not a device to revive. Protocol: (1) immediate immersion in ≥18 MΩ·cm deionised water on recovery, 3 baths of ≥4 h each, with bath conductivity logged until <20 µS/cm (chloride removal; the failure mode is chloride-driven galvanic corrosion of gold-over-nickel contacts, not water itself); (2) 15 min in 99% isopropanol; (3) 40 °C forced-air dry for 2 h; (4) contact reconditioning with a lint-free swab and 99% IPA, no abrasives. Expected recovery of electrically readable SIMs is high because the UICC is a passive, gold-plated smartcard with no stored charge — an estimate, to be measured in bench trials on deliberately seawater-soaked SIMs. **Witness coupons:** each case batch carries a blank, factory-fresh SIM bearing a random internal tag, processed through the same baths and the same reader. If a coupon ever reads a non-blank identifier, or reads a tag belonging to another case, the entire batch result is voided — the information analogue of COSPAR bioburden assay. This directly attacks mass-fatality digital evidence's real failure mode: body/phone association errors when dozens of artifacts are processed in one week.

**Inversion 2 — the database sits with the family, not the state.** Conventional AM/PM practice asks relatives to surrender data to a central registry. Here the morgue holds only a *query*. A relative, at an NGO office, consulate, or over a printed form, states what they know: the number they used to call, an ICCID copied from the SIM pack bought together, an IMEI from a receipt or handset box. The NGO laptop (offline) derives per-claim inputs x_i = normalise(type ‖ value) — E.164 normalisation for numbers, Luhn-stripped digits for ICCID/IMEI — and prints a **claim card**: a QR carrying blinded points for each x_i, plus a one-time case nonce. No plaintext identifier leaves the family's hands or is stored anywhere.

**Blind matching with a rate-limited OPRF.** The naive approach — hash and compare — fails, because phone numbers (~10^10) and structured ICCIDs are trivially enumerable; a published hash is a disclosure, not a protection. The Cell therefore uses 2HashDH on ristretto255: F_k(x) = k·H2C(x), where the key k is generated inside an ATECC608-class secure element at case opening and never exported. Family side computes P_i = r_i·H2C(x_i) with fresh random r_i; the Cell returns k·P_i; the family side unblinds to k·H2C(x_i). The Cell independently evaluates F_k on the identifiers recovered from the artifact and places them in a Bloom-style set; equality testing happens on OPRF outputs only. Because k lives in hardware that enforces a per-case evaluation ceiling (default N = 64) and is **zeroized on case closure or on tamper-switch trip**, neither side can mount an offline dictionary attack: without k, an adversary learns nothing from the outputs; with the Cell, they get at most N guesses before the key dies. Partial-information leakage is handled by requiring that a "yes" assert nothing about *which* identifier matched, only that |intersection| ≥ 1.

**Inversion 3 — bound the leak in copper, not in software.** The inner computer that touches identifiers (a ~$35 single-board computer) has no radio and no network interface; its only egress is an LED facing a photodiode across a 5 mm air gap in an opaque bulkhead. The LED's supply passes through a discrete ripple counter (CD4040-class) clocked by the LED drive line; when the count reaches K, a latch (CD4013) opens a MOSFET and permanently removes the LED's power rail for that case, requiring a physical key-switch reset logged on the case sheet. Set K = 8 bits (a result byte: match / no-match / insufficient-data / void-batch, plus parity and case-nonce check digits). The upper bound on information crossing the barrier is then K bits **as a matter of circuit topology**, independent of any software compromise, malware, or coerced operator — an "information bioburden budget" with a hardware assay. The outer computer prints the result; the inner computer wipes identifiers and k. Total per-case disclosure: ≤ 8 bits to the morgue, ≤ 8 bits to the family, 0 bits to anyone else.

**Workflow.** Artifact in → conserve → allow-listed read or OCR → insert claim card QR → OPRF exchange over an internal serial line → set comparison → one byte through the aperture → printed slip bearing case number, result, witness-coupon status and a signed audit hash. End-to-end ≈ 20 minutes of operator time after conservation; no connectivity required at any step.

## Physics & Logical Feasibility
Every element is commodity: PC/SC smartcard readers, ristretto255 OPRF (microseconds on an ARM core), ATECC608 key storage with counters, 4000-series CMOS logic, optocoupled one-way links. The conservation chemistry is standard electrolytic-corrosion control — chloride ions are removed by diffusion into successive low-conductivity baths; conductivity monitoring gives a defensible endpoint. The one-bit aperture's guarantee rests on the information-theoretic fact that a channel physically limited to K pulse events cannot convey more than K bits, assuming no covert side-channel (hence the opaque bulkhead, a single-frequency photodiode, and a fixed clock that removes timing modulation). Critical prerequisites: (a) a usable fraction of recovered SIMs survive seawater electrically; (b) CHV1 is disabled often enough that IMSI adds value beyond ICCID; (c) families can supply at least one matchable identifier. (a) and (b) are empirically testable and currently estimates.

## Implementation Readiness & Key Constraints
Phase 1 (3 months, ≈ $8k): bench trials on 200 deliberately seawater-soaked SIMs and dead handsets to measure conservation yield and ALW-read success. Phase 2 (4 months, ≈ $20k): build five Cells, verify the counter-latch aperture with a red-team attempt to exfiltrate more than K bits, formalise the OPRF with published test vectors. Phase 3 (6 months, ≈ $15k): pilot with a coastal mortuary and a diaspora NGO, publish the conservation SOP, the file allow-list, schematics and firmware under permissive licence. Total under the $50k ceiling. Main constraints: eSIM-only handsets have no removable artifact (OCR path only); legal authority to handle the deceased's property varies by jurisdiction and must be secured per site; and a "yes" is corroborative evidence requiring coroner sign-off, not a legal identification on its own.

## Utility & Purpose
It gives a family a defensible answer where there is currently silence, at a price a district morgue can pay from petty cash, without creating a migrant database, without defeating encryption, and without exposing the dead person's messages, photos or contacts to anyone. Beneficiaries: families of the missing across the Mediterranean, Atlantic and Darién routes; coastal mortuaries and Red Cross/Red Crescent tracing services; coroners who currently lack any affordable corroborating evidence to pair with anthropological estimates. Immediate use case: a recovered body with a waterlogged phone and three competing family claims, resolved in an afternoon.

## Potential Applications & Impact
The same cell generalises to any mass-fatality context with digital artifacts — ferry sinkings, wildfires, conflict exhumations — and to living-person tracing where a relative asks whether a hospital holds the owner of a particular handset. The deeper ripple is methodological: **hardware-metered disclosure budgets** give humanitarian data work a guarantee that privacy policy cannot — a bound a sceptical community can verify by inspecting a circuit rather than trusting an institution. Planetary protection's curation discipline (witness coupons, assay-before-release, containment over access) transfers cleanly to digital forensics and could become standard practice for handling the digital remains of the dead.

## Market/Adoption Feasibility
BOM ≈ $300; consumables ≈ $20 per case; no licences, no subscriptions, no export-controlled components. Adoption barriers are institutional rather than economic: mortuaries must be willing to process phones at all, and NGOs must trust the one-byte claim. Both are addressed by open schematics and firmware, which let any party audit that the aperture and allow-list are real. Enabling factors already in place: ubiquitous prepaid SIMs on migration routes, cheap PC/SC readers, mature OPRF libraries, and existing Red Cross tracing networks that can issue claim cards without new infrastructure.

## Risk & Counterarguments
Failure modes: SIM swapping and shared handsets produce false positives; a dead handset with no SIM and illegible etching produces "insufficient data"; a corrupt operator could photograph the artifact outside the Cell (mitigated by tamper seals and witness coupons, not eliminated). Legally, property rights over a deceased person's effects differ across jurisdictions and some states may demand broader access once a Cell exists on site — the open design should be paired with a refusal norm. Ethically, a "yes" delivered to the wrong claimant causes real harm, so results must be labelled corroborative and reviewed alongside anthropological and DNA evidence.

## Open Questions & Future Research Directions
Measured seawater survival rates for UICCs by exposure duration and depth; how often CHV1 is enabled on route-typical prepaid SIMs; whether a fuzzy variant (per [PSI+LSH](https://arxiv.org/pdf/2203.14284)) can tolerate families misremembering one digit without widening disclosure; extending the aperture concept to multi-bit confidence outputs while keeping a provable budget; a tamper-evident public log of per-case bit expenditure; and whether eSIM EID values can be recovered non-destructively from an unbootable board.

## References & Prior Art Checks
ETSI TS 102 221 and 3GPP TS 51.011 (UICC file access conditions); Jarecki et al., OPAQUE/2HashDH OPRF; Privacy Pass; Cellebrite UFED and Magnet GrayKey product lines (recalled pricing); ICRC/Interpol DVI AM/PM practice; Cattaneo, FIND ME (Milan) on unidentified migrant dead.

**Prior art searched:**
1. "unidentified dead migrants Europe phones locked identification families morgue forensic phone data 2026 65% unidentified buried without name" → [CP24/AP Nov 2026](https://www.cp24.com/news/world/2026/11/23/migrants-who-die-in-the-atlantic-are-rarely-identified-one-official-decided-to-try/), [WTOP](https://wtop.com/world/2026/11/migrants-who-die-in-the-atlantic-are-rarely-identified-one-official-decided-to-try), [NPR 2018](https://www.npr.org/2018/07/03/625320993/i-do-it-for-the-families-the-daunting-task-of-identifying-missing-migrants), [FIND ME3 study](https://www.researchgate.net/publication/399831260_A_STUDY_ON_THE_USE_OF_NEW_TECHNOLOGIES_IN_THE_IDENTIFICATION_AND_SEARCH_FOR_MISSING_OR_DECEASED_PERSONS_IN_MIGRATION_Bibliographic_Information_Title_A_study_on_the_use_of_new_technologies_in_the_ident), [Burgenland case](https://en.wikipedia.org/wiki/Burgenland_corpses_discovery).
2. "privacy-preserving private set intersection oblivious pseudorandom function matching missing persons ante-mortem identification humanitarian" → [xDup](https://arxiv.org/pdf/2604.08019), [PSI+LSH](https://arxiv.org/pdf/2203.14284), [US 11,222,129](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11222129), [Private Collection Matching](https://arxiv.org/pdf/2206.07009).
3. A third query on radio-layer identifier capture was attempted and **blocked by safeguards before execution**; it returned no results, and the design was subsequently steered away from any radio path. No other searches were run.

## Novelty Threshold Justification
**High novelty.** The closest art splits into three non-overlapping camps: forensic extraction (maximises disclosure), humanitarian PSI such as [xDup](https://arxiv.org/pdf/2604.08019) (software-bounded, database-to-database, living beneficiaries), and data diodes (unidirectional but unmetered). No located work matches post-mortem *device* identifiers blindly, and none enforces a *quantitative* disclosure ceiling in discrete logic with per-case key zeroization. The three inversions — never unlock, family holds the database, bound the leak in copper — plus planetary-protection witness coupons for cross-case contamination in mass-fatality digital handling, constitute a mechanism I can find no precedent for. Search confirmed the absence of PSI/OPRF application to missing-persons identification.

Sources: [CP24/AP](https://www.cp24.com/news/world/2026/11/23/migrants-who-die-in-the-atlantic-are-rarely-identified-one-official-decided-to-try/), [WTOP](https://wtop.com/world/2026/11/migrants-who-die-in-the-atlantic-are-rarely-identified-one-official-decided-to-try), [News Minimalist](https://www.newsminimalist.com/articles/forensic-investigator-identifies-migrants-lost-on-atlantic-route-c15e511f), [NPR](https://www.npr.org/2018/07/03/625320993/i-do-it-for-the-families-the-daunting-task-of-identifying-missing-migrants), [Wikipedia](https://en.wikipedia.org/wiki/Burgenland_corpses_discovery), [ResearchGate](https://www.researchgate.net/publication/399831260_A_STUDY_ON_THE_USE_OF_NEW_TECHNOLOGIES_IN_THE_IDENTIFICATION_AND_SEARCH_FOR_MISSING_OR_DECEASED_PERSONS_IN_MIGRATION_Bibliographic_Information_Title_A_study_on_the_use_of_new_technologies_in_the_ident), [xDup](https://arxiv.org/pdf/2604.08019), [PSI+LSH](https://arxiv.org/pdf/2203.14284), [FLPSI](https://ppml-workshop.github.io/ppml21/pdfs/ppml21-final53.pdf), [Private Collection Matching](https://arxiv.org/pdf/2206.07009), [US 11,222,129](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11222129).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/sealed-identity-cell-with-metered-one-bit-aperture-for-naming-migrations-unidentified-dead)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-sealed-identity-cell-with-metered-one-bit-aperture-for-naming-migrations-unidentified-dead)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-sealed-identity-cell-with-metered-one-bit-aperture-for-naming-migrations-unidentified-dead)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Sealed-Identity-Cell-with-Metered-One-Bit-Aperture-for-Naming-Migrations-Unidentified-Dead.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Sealed-Identity-Cell-with-Metered-One-Bit-Aperture-for-Naming-Migratio.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Sealed-Identity-Cell-with-Metered-One-Bit-Aperture-for-Naming-Migrat.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/at-dkDCDLj64-cgPreLe7hBFkBuLk3-ESc5KCLMUguc)
- [View Implementation Guide on Arweave](https://arweave.net/A1J_jZL8n6ONrWjzpvuP1jQt2E9Y1NGZG3v0TxnOGR4)

**Suggested Citation:**
> Unpatentable.org (2026). *Sealed Identity Cell with Metered One-Bit Aperture for Naming Migration&#8217;s Unidentified Dead.* Defensive Publication Series.
> https://unpatentable.org/innovation/sealed-identity-cell-with-metered-one-bit-aperture-for-naming-migrations-unidentified-dead

---

```json
{
  "domain": "Digital Media & Entertainment",
  "subdomain": "Digital Archaeology",
  "published": "2026-12-30",
  "arweave_main_tx": "at-dkDCDLj64-cgPreLe7hBFkBuLk3-ESc5KCLMUguc",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "A1J_jZL8n6ONrWjzpvuP1jQt2E9Y1NGZG3v0TxnOGR4",
  "value_unlocked": "$1B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
