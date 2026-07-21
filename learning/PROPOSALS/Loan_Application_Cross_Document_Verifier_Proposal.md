# Project Proposal

---

## 1. Title

**Loan Application Cross-Document Verifier: A Multi-Modal AI System for Detecting Inconsistencies Across Pay Stubs, Tax Returns, Bank Statements, and Identity Documents in U.S. Home Loan Applications**

**Industry / Domain:** Finance / FinTech — Mortgage Underwriting & Fraud Detection

**Topic Area:** Document Correlation, Document Intelligence, Applied Machine Learning

---

## 2. Introduction

The U.S. residential mortgage industry originated approximately **6.5 million loans worth $2.3 trillion in 2025** [1], making it one of the largest and most documentation-intensive consumer-credit processes in the world. Each application file is a heterogeneous package of evidence: borrowers submit pay stubs, employer-issued IRS Form W-2s, signed tax returns (Form 1040), three to twelve months of bank statements, government-issued photo ID, and a Uniform Residential Loan Application (Form 1003). Federal regulation requires lenders to verify, not merely receive, these documents. Under the Dodd-Frank Ability-to-Repay rule (12 CFR §1026.43), creditors must make a *"reasonable, good faith determination"* of a borrower's repayment ability using *"IRS Form W-2, tax returns, payroll receipts, financial institution records, or other third-party documents"* [2]. Fannie Mae's Selling Guide chapter B3-3 codifies this further into hundreds of pages of income-assessment rules covering tax returns, transcripts, employment, and verbal verification [3].

In practice, verification is still largely manual. Underwriters and processors visually compare numbers across pages, re-key figures into spreadsheets, and rely on their own pattern recognition to spot inconsistencies — a process that is slow, error-prone, and increasingly under siege from a new generation of generative-AI document-fraud tools. Inscribe's *2026 State of Document Fraud Report* found that **AI-generated document fraud rose nearly 500% between April and December 2025**, and approximately **1 in 16 documents** processed across its lending platform was flagged as fraudulent [4]. Sumsub reported a **300% increase in synthetic identity document fraud in the U.S.** and a **1,100% surge in deepfake-based fraud** in 2024 [5][6]. Pay-stub generators marketed online sell fraud-ready templates for as little as **$10**, requiring no technical skill from the user [7].

Existing automated tools — Fannie Mae Day 1 Certainty, Freddie Mac AIM, Equifax The Work Number, Truework, Plaid Income, FormFree AccountChek — solve a different problem. They each verify one component (income, employment, or assets) against a *single trusted third-party data source* (a payroll feed, a bank API, an employer database) [8][9][10]. They do not, and were not designed to, perform **cross-document semantic reconciliation** — checking that the employer name on the pay stub matches the W-2, that year-to-date earnings on a March pay stub are arithmetically consistent with the prior-year W-2, that net direct-deposit amounts on bank statements match net pay on stubs, and that all of these line up with the figure typed into the Form 1003. This is the gap the proposed project addresses.

The U.S. case, while the most data-rich context for this study, is representative rather than unique. Sri Lanka illustrates the same structural gap at a different scale: the Central Bank of Sri Lanka (CBSL) regulates 24 licensed commercial banks under the Banking (Amendment) Act No. 24 of 2024 [52] and mandates that lenders obtain a Credit Information Bureau (CRIB) report — the South Asian region's first statutory credit bureau, established in 1990 — for every credit application [53]. Yet CRIB reports surface only repayment history, not document-level consistency across submitted income evidence; the reconciliation of pay slips, employer letters, EPF/ETF contribution statements, and salary-credit entries in bank statements remains a manual task performed by credit officers across every licensed bank. CBSL regulates maximum interest rates on mortgage-backed housing loans [59] but has no published equivalent to the Fannie Mae Selling Guide's explicit income-verification arithmetic rules, leaving consistency checks entirely to human discretion. As the analysis below shows, this is the gap where fraud — and costly underwriting errors — concentrate regardless of jurisdiction.

This proposal describes the design and prototype of a **Loan Application Cross-Document Verifier**: a multi-modal AI pipeline that ingests a complete loan application document package, extracts structured financial entities from each document, builds a unified evidence graph linking those entities across documents, applies symbolic and learned consistency rules to flag inconsistencies, and produces a ranked, human-readable report for an underwriter. The system combines recent advances in document understanding (LayoutLMv3 [11], Donut [12], Qwen2-VL [13]), cross-document claim verification (FEVER [14], FinDVer [15]), and document forgery detection (ICDAR 2023 Tampered-Text benchmark [16]) into an end-to-end fraud-screening tool aligned with the regulatory requirements of 12 CFR §1026.43, the FTC Safeguards Rule (16 CFR Part 314) [17], and Fannie Mae Selling Guide §B3-3 [3].

---

## 3. Current Situation Leading to Problem Identification

### 3.1 The scale of mortgage application fraud

Mortgage application fraud is rising in the United States, not falling. The Cotality (formerly CoreLogic) National Mortgage Application Fraud Risk Index increased **8.3% year-over-year in Q2 2024**, with an estimated **1 in 123 mortgage applications** showing fraud indicators (1 in 111 for purchase loans) [18]. By Q4 2025 the index reached 133 — approximately **1 in 118 applications flagged** [19]. Fannie Mae's own enforcement activity reflects the trend: the GSE opened **193 multifamily fraud investigations in 2024**, up from 14 in 2022, confirmed fraud in **87 cases**, and set aside **$752 million in credit-loss provisions** that year citing mortgage fraud [20]. FinCEN received approximately **4.7 million Suspicious Activity Reports in FY 2024**, and law-enforcement investigations of financial crime drew on those filings in 16% to 40% of cases [21].

### 3.2 Income misrepresentation is the single largest fraud category

Among the fraud-type segments tracked by CoreLogic — income, employment, identity, occupancy, property, and transaction — **income misrepresentation has historically been the most common fraud finding** in Fannie Mae's investigative findings, accounting for roughly **46% of confirmed cases** in the publicly released 2005–2021 dataset [22]. Although the *index* for income fraud declined slightly in Q2 2024 [18], that decline reflects a tactical shift toward identity- and transaction-based attacks, not a structural reduction in income-document fraud. Industry field data is more sobering: lender-reported statistics indicate that **approximately 1 in 5 pay stubs** received during mortgage origination are forged or generated using online pay-stub generators with falsified figures [7]. Point Predictive's 2026 lending-fraud report — covering an adjacent vertical with similar income-verification mechanics — finds that **income and employment misrepresentation accounted for 45% of total fraud exposure** and grew **21% year-over-year**, with total exposure reaching **$10.4 billion** [23].

### 3.3 Generative AI is collapsing the cost of high-quality forgery

Inscribe's 2026 report documents a near-500% increase in AI-generated fraudulent documents from April to December 2025. **Fake bank statements** account for **59% of all fraudulent documents detected**, with pay stubs second [4]. One in five flagged documents in 2025 showed signs of template-based manipulation, up from 1 in 14 the prior year [24]. National Mortgage News reported in late 2024 that bank chief innovation officers describe the situation as *"an arms race"* — applicants can now produce realistic fake W-2s, bank statements, and employment letters in minutes, and underwriters relying on visual inspection are no longer keeping pace [25]. Point Predictive observed a **644% increase in Telegram conversations** about AI-assisted fraud between 2023 and 2024 and now identifies on average **100 new fake employer entities per week** [23].

### 3.4 Existing automated verification tools do not address cross-document consistency

The mortgage industry has invested heavily in single-source automation. Fannie Mae's Day 1 Certainty / DU Validation Service grants enforcement relief on representations and warranties when third-party vendor data (payroll, bank, asset) aligns with the loan file [8]. Freddie Mac's Loan Product Advisor AIM provides automated assessment of direct-deposit income through providers such as FormFree AccountChek [9]. Equifax The Work Number holds **823 million employment records** from 5 million employers and processed **149 million verifications** in 2024 [10]. Blend's Autopilot agent reviews loan files in roughly 15 seconds [26], and Truework reports a 75% instant-completion rate [27].

Each of these systems verifies a single fact against a single trusted source. **None resolves the mutual consistency of the documents the borrower has actually submitted.** The Day 1 Certainty FAQ explicitly notes that the lender remains responsible for resolving any *"conflicting or contradictory information"* identified [8]. Coverage gaps compound the issue: The Work Number has limited reach for self-employed, gig-economy, and cash-income borrowers; payroll-feed integrations require the employer to participate; and many small employers, sole proprietorships, and 1099 workers fall through the cracks. For these borrowers — a growing share of the workforce — the only available evidence remains the documents themselves, and those documents are exactly what the underwriter must reconcile.

### 3.5 Manual reconciliation is expensive and slow

The Mortgage Bankers Association reported that **U.S. independent mortgage banks spent a series-high $11,258 to originate each loan in 2023**, with **personnel costs accounting for 67%** of total production cost [28]. Freddie Mac's *2024 Cost to Originate Study* found average origination cost of approximately **$11,600 per loan** and showed that lenders making heavy use of digital capabilities saved **~$2,300 per loan** [29]. Top-quartile lenders averaged $6,900 per loan; bottom-quartile lenders $16,500. The cross-document comparison work that a human underwriter does is precisely the kind of repetitive, pattern-matching task whose automation drives that gap.

### 3.6 The privacy and regulatory pressure cooker

The cost of *not* catching fraud is also rising. The FTC's updated GLBA Safeguards Rule (effective June 2023) explicitly covers non-bank mortgage lenders, mandates MFA for all information-system access, and requires breach notification within 30 days for events affecting 500+ consumers [17]. New York's amended 23 NYCRR Part 500 imposes a 72-hour breach notification window and Class A audit obligations on covered mortgage lenders [30]. LexisNexis Risk Solutions' *True Cost of Fraud* study quantifies the multiplier: every $1 of fraud loss costs U.S. financial institutions **$4.41 in total response burden** (investigation, recovery, legal fees, labor) — a 9% year-over-year increase [31]. The FTC reported total consumer fraud losses of **$12.5 billion in 2024**, up 25% over 2023 [32].

### 3.7 The problem is global: evidence from Sri Lanka

Although this proposal's regulatory analysis is U.S.-centric, the underlying problem — unsupported cross-document consistency checking in document-heavy loan applications — is a universal feature of any retail lending system that relies on submitted financial documents. Sri Lanka provides an instructive parallel. The Financial Intelligence Unit of Sri Lanka's National Risk Assessment 2024/25, conducted in collaboration with 86 governmental and private-sector institutions, rated the country's overall money-laundering risk at **"medium"** and identified financial fraud and tax offences as growing predicate threats within the formal banking sector [54]. High-profile cases illustrate the operational reality: in 2025, allegations of irregularities exceeding **Rs. 13.2 billion (~USD 45 million)** at the National Development Bank PLC prompted CBSL intervention, with analysts questioning how such large-scale transaction anomalies could pass undetected by existing review processes [55]. At the retail level, Sri Lanka's Criminal Investigation Department recorded **457 complaints of online financial fraud in 2023**, and cybersecurity analysts recorded **9,218 financial-phishing incidents** targeting Sri Lankan institutions in 2024 — a pattern consistent with the global pivot toward AI-assisted document and identity fraud [56].

On the regulatory side, Sri Lanka has moved quickly to modernise its data-protection and identity-verification frameworks. The **Personal Data Protection Act No. 9 of 2022** made Sri Lanka the first South Asian nation to enact comprehensive privacy legislation, supplemented in the financial sector by the **Financial Consumer Protection Regulations No. 1 of 2023 (FCPR)** — already fully operational — which imposes data-minimisation, purpose-limitation, and breach-notification obligations on all CBSL-licensed institutions [57]. CBSL has also completed a proof-of-concept blockchain-based shared KYC platform tested across ten commercial banks, demonstrating institutional readiness for digital document-verification infrastructure [58]. The proposed system's privacy-by-design architecture — on-prem PII tokenisation, no data shared with third-party APIs, and a federated-learning pathway — is directly compatible with both the PDPA and the FCPR, making Sri Lanka a tractable near-term deployment jurisdiction pending rule-library localisation (see §11.5).

### 3.8 Problem statement

Lenders, underwriters, and quality-control teams need a tool that:

1. Reads a complete heterogeneous mortgage document package (PDF scans, photos, digital documents) without bespoke per-form parsing;
2. Extracts structured financial entities (employer, employee, dates, amounts, account numbers, identifiers) along with the visual evidence of where each entity appears;
3. Resolves entity references across documents (the same employer, the same person, the same time period);
4. Verifies that numerical, temporal, and identity claims are mutually consistent across all submitted documents;
5. Detects image-level forgery and synthetic-document signatures (font inconsistencies, splicing, AI generation artefacts);
6. Produces a ranked, evidence-cited report an underwriter can act on without revisiting every page;
7. Operates within GLBA and state-level data-protection requirements without exporting PII to third-party APIs.

No commercial product, regulatory tool, or open-source system currently delivers all seven capabilities in an integrated pipeline. This project proposes to design, prototype, and evaluate one.

---

## 4. Proposed Technique to Solve the Current Problem

The proposed system is a **seven-stage pipeline** combining state-of-the-art document understanding, knowledge-graph-based entity resolution, hybrid symbolic-plus-learned consistency reasoning, image-forensic forgery detection, and a human-in-the-loop review interface. The pipeline is illustrated below.

```
[Borrower Document Package]
           |
           v
(1) Ingestion & Page Classification     <-- LayoutLMv3 / RVL-CDIP
           |
           v
(2) Multi-Modal Extraction              <-- Qwen2-VL + Donut + LayoutLMv3
   {employer, employee, dates,
    amounts, identifiers, line items}
           |
           v
(3) Entity Normalization                <-- rule-based + embeddings
   {canonical employer, period, $value}
           |
           v
(4) Cross-Document Evidence Graph       <-- Neo4j / NetworkX
   nodes: Person, Employer, Period,
          Amount, Account, Document
   edges: APPEARS_IN, MATCHES, CONFLICTS
           |
           v
(5) Consistency Reasoning Layer
    (a) Symbolic arithmetic rules
    (b) LLM-based soft reasoning
    (c) FEVER-style claim verification
           |
           v
(6) Forgery & Synthetic-Doc Detection   <-- ELA + edge-attention CNN +
                                            VLM artefact classifier
           |
           v
(7) Risk Scoring & Underwriter Report
    {score, flagged claims, evidence
     bounding boxes, suggested action}
```

### 4.1 Stage 1 — Ingestion and page classification

Incoming application packages arrive as multi-page PDFs, scanned images, photos taken on a borrower's phone, or digitally generated PDFs. Pages are split, deskewed, OCR'd with a layout-preserving engine, and classified into document types (pay stub, W-2, 1040, bank statement, ID, 1003, other) using a fine-tuned **LayoutLMv3** classifier [11]. RVL-CDIP [33] provides a standard document-class benchmark, and the FUNSD dataset [34] provides form-understanding training signal. Pages of the same physical document are grouped using header/footer fingerprints and account-number stitching.

### 4.2 Stage 2 — Multi-modal extraction

Each classified document is routed to a type-specific extractor. The proposed extractor architecture uses two complementary backbones:

- **LayoutLMv3** [11] for documents with stable layouts (W-2, 1040, pay stubs from major payroll providers — ADP, Paychex, Gusto). LayoutLMv3 jointly models text, position, and image patches and is the current state-of-the-art on FUNSD, CORD, and DocVQA.
- **Donut** (OCR-free) [12] and **Qwen2-VL** [13] for documents with unstable or unseen layouts (small-business pay stubs, smaller-bank statements, foreign IDs). Donut maps document images directly to JSON without OCR, which avoids OCR error propagation; Qwen2-VL uses Naive Dynamic Resolution and is state-of-the-art on DocVQA, InfoVQA, TextVQA, and OCRBench.

Both backbones produce structured JSON keyed against a unified ontology of mortgage document fields (e.g., `payStub.employerName`, `payStub.payPeriodStart`, `payStub.grossYTD`, `w2.box1Wages`, `bankStatement.endingBalance`, `id.dateOfBirth`). Each extracted field carries a bounding box and a confidence score so downstream stages can show the underwriter exactly where evidence was found.

For longer-document retrieval (twelve months of bank statements span hundreds of pages), the system uses **ColPali** [35] — a vision-language retrieval model that embeds page images directly with PaliGemma and supports late-interaction matching, outperforming OCR-based retrieval baselines on the ViDoRe benchmark.

### 4.3 Stage 3 — Entity normalization

Raw extracted strings are normalized into canonical forms:

- Employer names → matched to a canonical employer registry using fuzzy matching and embedding similarity (`"Acme Corp."`, `"ACME CORPORATION"`, `"Acme Co"` → one entity).
- Dates → ISO 8601, with pay-period inference where only "Period 03" is given.
- Amounts → cents-precision integers with currency.
- Identifiers (SSN, EIN, account number) → masked but retained as canonical hashes for matching.

This stage borrows ideas from cross-document entity resolution literature [36] and from financial-document PII detection work [37], using a hybrid rule-based + ML approach.

### 4.4 Stage 4 — Cross-document evidence graph

Normalized entities are written to a property graph (proposed implementation: Neo4j for the artefact, NetworkX for fast prototyping). Node types include `Person`, `Employer`, `Period`, `Amount`, `Account`, `Document`. Edge types include `APPEARS_IN(document, page, bbox)`, `EARNS(person, employer, amount, period)`, `DEPOSITED_INTO(amount, account, date)`, and `CONFLICTS_WITH(claim_a, claim_b, rule_id)`. The graph becomes the canonical evidence substrate for downstream reasoning. Graph-based representations have been shown to improve fact-verification accuracy in recent claim-verification work [38].

### 4.5 Stage 5 — Consistency reasoning layer

The consistency layer is **deliberately hybrid** — symbolic rules are interpretable, auditable, and aligned with regulatory guidance; learned reasoning catches the long tail.

**(a) Symbolic arithmetic and temporal rules.** Hand-coded checks encode the mechanical relationships that mortgage underwriters already apply, drawn directly from Fannie Mae Selling Guide B3-3.1-02 [3] and CFPB ATR commentary [2]. Examples:

- *YTD ↔ W-2 reconciliation:* `payStub.grossYTD ≈ (months_elapsed/12) × w2.box1Wages × employer_match_factor` within tolerance.
- *Net pay ↔ deposit reconciliation:* sum of payroll deposits in `bankStatement` for period P should match `payStub.netPay × pay_periods_in_P` within tolerance.
- *Tax-return ↔ W-2 reconciliation:* `1040.line1a` should equal sum of `w2.box1Wages` across all W-2s.
- *Identity reconciliation:* employee name on pay stub, W-2, 1040, bank statement, and ID must canonicalize to a single `Person` entity.
- *Temporal coverage:* application date, pay-stub date, bank-statement closing date, and ID issuance date must all be within Selling-Guide-permitted windows.

**(b) LLM-based soft reasoning.** A constrained LLM (e.g., Llama 3, deployed on-prem to satisfy GLBA) is given the structured graph plus the original document snippets and asked to produce a free-form list of *"assertions about the borrower that are true if every document is genuine, and any pair of documents that mutually contradict."* This catches semantic anomalies the symbolic layer cannot — for example, a borrower listing themselves as *"self-employed"* on the 1003 while submitting W-2s with no Schedule C, or a pay-stub format that does not match the employer's known template style. Recent benchmarks (FinDVer [15]) confirm that even top frontier models lag human experts on financial claim verification, so the LLM output is treated as candidate evidence, not a final verdict.

**(c) FEVER-style claim verification.** Each numerical or factual claim in the application form (Form 1003) is treated as a hypothesis and verified against the document graph using a **Supported / Refuted / NotEnoughInfo** classifier inspired by FEVER [14]. This produces a uniform, citable verdict for every claim with a pointer to the exact bounding box of supporting or contradicting evidence.

### 4.6 Stage 6 — Forgery and synthetic-document detection

In parallel with reasoning, every page is run through a forgery-detection ensemble:

- **Error Level Analysis (ELA)** identifies regions of inconsistent JPEG re-compression that betray copy-paste edits [39].
- **Edge-attention CNNs** (MDPI Symmetry, 2025) [40] focus on character outlines where font substitution or splicing creates micro-discontinuities.
- **ICDAR 2023 Tampered-Text** [16] and **Receipt Forgery** [41] datasets provide pretraining and benchmarking.
- A **VLM-based artefact classifier** is fine-tuned on Inscribe-style AI-generated samples to detect modern synthetic documents — irregular character spacing, watermark inconsistencies, and the statistical fingerprints of generative pipelines.

This stage outputs a per-page forgery probability and a per-region heatmap.

### 4.7 Stage 7 — Risk scoring and underwriter report

The final stage fuses (1) consistency-layer verdicts, (2) forgery probabilities, (3) confidence scores from extraction, and (4) external risk signals (e.g., known fake-employer registry matches [23]) into a single application-level risk score and a structured report containing:

- A traffic-light summary (Pass / Review / Decline-Recommended).
- Each *flagged claim* with: the claim, the conflicting evidence, all bounding boxes, the rule or model that fired, and a plain-English explanation.
- A *what would resolve this?* section suggesting follow-up (e.g., "request 4506-T tax transcript from IRS to confirm 1040 line 1a").

This output is consumed via a web UI by an underwriter, whose accept/override/escalate decision is logged for active learning.

### 4.8 Privacy-by-design

PII (SSN, account numbers, DOB) is detected and tokenized using a hybrid rule-based + NLP approach [37] before any data leaves the on-prem extraction container. All LLM calls in the prototype use a locally hosted open-weights model. The architecture is designed to satisfy 16 CFR Part 314 [17] and NY DFS 23 NYCRR Part 500 [30], with the option to deploy under a privacy-preserving federated-learning scheme [42][43] for cross-lender model improvement without raw-data sharing.

---

## 5. Feasibility

The project is rated **Medium feasibility**, **High academic novelty**, and **Medium risk**. Each rating is justified below.

### 5.1 Technical feasibility — Medium

Every component of the pipeline has demonstrated state-of-the-art results in published benchmarks within the past three years:

- **Document extraction:** LayoutLMv3 [11], Donut [12], and Qwen2-VL [13] are open or freely accessible and have published results on FUNSD, CORD, DocVQA, and OCRBench. Hugging Face hosts pretrained checkpoints.
- **Cross-document reasoning:** FEVER [14] has been studied for seven years; the FinDVer benchmark [15] provides a financial-domain test set. Knowledge-graph augmented verification [38] is mature.
- **Forgery detection:** The ICDAR 2023 Tampered-Text competition [16] and receipt-forgery dataset [41] provide labelled training data.
- **Privacy:** Open-source PII detectors and on-prem LLM serving (Ollama, vLLM, llama.cpp) make GLBA-compatible deployment achievable on a single workstation.

The risk lies in *integration*. No prior published system fuses these stages end-to-end on a real mortgage document package, and engineering effort, not algorithmic invention, dominates the schedule.

### 5.2 Data feasibility — Medium

A core challenge is obtaining realistic mortgage document corpora. Three complementary strategies make this tractable:

1. **Public open datasets:** FUNSD [34], CORD, RVL-CDIP [33], DocVQA, Kleister-NDA, ICDAR-2023 Tampered-Text [16], and synthetic 1099/W-2 generators in the IRS-format-validation literature.
2. **Synthetic-document generation:** A controllable pay-stub / W-2 / bank-statement generator (similar to Inscribe's reported template-fraud market [24]) is built as part of the deliverables, allowing **paired genuine/forged ground truth** at scale. This is a methodological contribution in itself.
3. **Public regulatory data:** FinCEN's mortgage-fraud SAR datasets [44] provide aggregate statistics for evaluation framing.

No real borrower PII is required to demonstrate the system; evaluation uses synthetic populations whose ground truth is fully known.

### 5.3 Regulatory feasibility — High

The system is *aligned* with — not in conflict with — every U.S. mortgage-regulatory regime examined: 12 CFR §1026.43 [2], Fannie Mae Selling Guide B3-3 [3], TRID [45], the GLBA Safeguards Rule [17], and 23 NYCRR Part 500 [30]. The privacy-by-design architecture removes the single largest barrier to adoption.

### 5.4 Resource feasibility — Medium

A capable single GPU workstation (RTX 4090 / 5090-class, 24–32 GB VRAM) is sufficient to run inference for LayoutLMv3 and 7-billion-parameter VLMs locally. Training is performed on the same hardware with parameter-efficient fine-tuning (LoRA / QLoRA). No paid API is required for the core demonstration. Free Neo4j Community Edition handles the graph layer.

### 5.5 Academic novelty — High

The novelty rests on three contributions that the literature review confirms are unfilled gaps:

1. **End-to-end cross-document financial verification** as a unified problem formulation, with an evaluation protocol grounded in actual mortgage Selling-Guide rules — extending FEVER-style claim verification [14] from open-domain Wikipedia to closed-domain regulated finance.
2. **A controllable paired genuine/forged mortgage-document corpus** with ground-truth inconsistency labels, addressing the FinDVer authors' note that even GPT-4o lags human experts on financial verification [15].
3. **A hybrid symbolic-plus-learned reasoning stack** that produces auditable, regulation-traceable verdicts — directly relevant to the *"reasonable, good faith"* standard of 12 CFR §1026.43 [2], where a black-box ML decision would be legally fragile.

### 5.6 Risk profile — Medium

Principal risks: (i) extraction error compounding through downstream stages; (ii) synthetic-data distributional mismatch with real fraud; (iii) computational cost of running both Donut/Qwen2-VL and LayoutLMv3 over long bank statements. Mitigations are baked into the time plan (§10).

---

## 6. Project Description

The project will deliver a working **Loan Application Cross-Document Verifier** prototype with three interacting layers and a demonstration UI.

### 6.1 Layer A — Document Intelligence Service

A FastAPI microservice exposing endpoints:

- `POST /ingest` — accepts a multi-document PDF/zip, returns a job ID.
- `GET /jobs/{id}` — returns extraction status, classified pages, and structured entities.
- `GET /jobs/{id}/graph` — returns the cross-document evidence graph as JSON.

Internally, the service runs the LayoutLMv3 + Donut + Qwen2-VL extraction stack on a containerized GPU worker, with results persisted to PostgreSQL and the property graph persisted to Neo4j.

### 6.2 Layer B — Reasoning & Verification Service

A second service that:

- Loads the per-application graph;
- Executes the symbolic rule library against the graph;
- Calls a locally hosted LLM (Llama 3 / Mistral) with structured graph context for soft reasoning;
- Performs FEVER-style classification of each Form 1003 claim;
- Runs the forgery-detection ensemble over each page image;
- Emits a structured `VerificationReport` JSON.

### 6.3 Layer C — Underwriter Review UI

A Next.js / React web interface where an underwriter:

- Uploads a document package;
- Sees the traffic-light verdict and ranked list of flagged claims;
- Clicks any flag to see the original page with bounding boxes highlighting the conflicting evidence;
- Accepts, overrides, or escalates the flag;
- Decisions are logged to a feedback store used for active learning.

### 6.4 Synthetic Document Corpus Generator

A standalone component (`mortgage-doc-synth`) that programmatically generates statistically plausible pay stubs, W-2s, 1040s, bank statements, and IDs, with the option to inject specific *inconsistency types* (income mismatch, employer mismatch, date mismatch, identity mismatch) and *forgery types* (font substitution, copy-paste, AI generation). This generator is itself a research contribution and is released as the project's evaluation artefact.

### 6.5 Demonstration scenario

A scripted end-to-end demonstration on a synthetic borrower with:

- A pay stub showing $7,500 gross monthly income;
- A W-2 showing $72,000 box-1 wages (inconsistent with $7,500/mo × 12);
- Bank statements whose direct deposits sum to a third figure;
- A 1003 claiming yet another stated income.

The system flags the income inconsistency, identifies the supporting bounding boxes, runs forgery detection on each page, and produces an auditor-ready report — all in under five minutes of compute time on a single GPU.

### 6.6 Out of scope

The project does **not** attempt: (i) full end-to-end loan origination workflow, (ii) real-time secondary-market integration with Fannie Mae's DU API, (iii) production-grade SOC 2 certification, (iv) credit-decision automation. These are commercial-product concerns beyond the scope of an academic prototype.

---

## 7. Deliverables

The project will produce the following tangible outputs, each independently assessable:

| # | Deliverable | Form | Assessment evidence |
|---|---|---|---|
| D1 | **Literature review report** (~25 pp.) covering document AI, cross-document verification, financial-fraud ML, and regulatory framing | PDF | Bibliography and critical analysis |
| D2 | **System architecture document** | PDF + diagrams | Reviewable design artefact |
| D3 | **Synthetic mortgage-document corpus generator** with paired genuine/forged outputs | Open-source Python package + CLI | Reproducible dataset, code on GitHub |
| D4 | **Document Intelligence Service** (extraction + graph) | Containerised microservice | Deployable Docker image, API tests |
| D5 | **Reasoning & Verification Service** (symbolic + LLM + FEVER + forgery) | Containerised microservice | Unit + integration test suites |
| D6 | **Underwriter Review UI** | Next.js application | Live demonstration |
| D7 | **Evaluation report** quantifying precision/recall on the synthetic test set across each inconsistency category, plus ablation studies | PDF | Tables, plots, statistical analysis |
| D8 | **Final dissertation / project report** | PDF | The principal academic deliverable |
| D9 | **Conference-style short paper** drafted for ICDAR / ACL Findings / FinNLP submission | PDF | Optional but planned |
| D10 | **Reproducibility package**: code, model weights, synthetic dataset, evaluation scripts | GitHub repository, MIT license | Public repo |

A live end-to-end demonstration on a previously unseen synthetic application, plus a video walkthrough, will be presented at the project viva.

---

## 8. Resources Required

### 8.1 Hardware

- **Development workstation:** Modern CPU (≥16 cores), ≥64 GB RAM, **single GPU with ≥24 GB VRAM** (RTX 4090, RTX 5090, or A6000). Sufficient for fine-tuning LayoutLMv3 with LoRA and serving 7B-parameter VLMs locally. **Either University-provided lab access or self-funded.**
- **Storage:** 2 TB NVMe SSD for synthetic corpora and model checkpoints.

### 8.2 Software & open-source frameworks

| Component | Tool / library | Licence |
|---|---|---|
| OS | Ubuntu 22.04 LTS / Windows 11 + WSL2 | Free |
| Containers | Docker, Docker Compose | Apache 2.0 |
| Document AI | Hugging Face Transformers (LayoutLMv3, Donut), Qwen2-VL via vLLM | Apache 2.0 / Tongyi Qianwen |
| OCR | Tesseract 5, PaddleOCR | Apache 2.0 |
| LLM serving | Ollama / vLLM / llama.cpp | MIT / Apache 2.0 |
| Graph DB | Neo4j Community Edition | GPL v3 |
| Data store | PostgreSQL 16 | PostgreSQL Licence |
| Backend | FastAPI, Pydantic | MIT |
| Frontend | Next.js, React, Tailwind, shadcn/ui | MIT |
| Forensics | scikit-image, OpenCV, PIL ELA scripts | BSD / MIT |
| Experimentation | Weights & Biases (free academic) or MLflow | MIT |
| Synthetic data | ReportLab, fpdf2, custom generators | LGPL / MIT |

### 8.3 Datasets

- FUNSD [34], CORD, RVL-CDIP [33], DocVQA, Kleister.
- ICDAR 2023 Tampered-Text Competition dataset [16].
- ICDAR 2023 Receipt Forgery dataset [41].
- Self-generated **synthetic mortgage-document corpus** (deliverable D3).
- FinCEN public mortgage-fraud SAR datasets [44] for aggregate evaluation framing.

### 8.4 No third-party paid APIs are required for the core demonstration. Optional comparison runs against frontier APIs (GPT-4o, Claude, Gemini) may be performed within a small fixed budget for benchmarking only.

### 8.5 Ethics & data protection

All evaluation uses synthetic data; no real borrower PII is processed. The project complies with the host institution's ethics framework. Should a future extension involve real document samples, an Institutional Review Board / Ethics Committee submission would precede any data collection, and the GLBA-aligned on-prem architecture is the substrate.

---

## 9. Expected Output and Outcome

### 9.1 Output (the things produced)

1. A working prototype of the seven-stage pipeline, deployable as a Docker Compose stack on a single workstation.
2. A reproducible synthetic mortgage-document corpus (≥10,000 borrower applications, ≥80,000 documents, with ground-truth genuine/forged labels and inconsistency annotations).
3. Quantitative evaluation results, including:
   - Document-classification accuracy on RVL-CDIP-style splits.
   - Field-extraction F1 on FUNSD/CORD-style splits and on the synthetic mortgage corpus.
   - Cross-document inconsistency detection precision/recall on the synthetic test set, by inconsistency type.
   - Forgery-detection AUROC on ICDAR-2023 Tampered-Text and on the synthetic corpus.
   - End-to-end latency and resource footprint on the target single-GPU workstation.
4. A dissertation, a short conference-style paper draft, and a public code repository.

### 9.2 Outcome (the difference made)

For the mortgage-underwriting industry, the system articulates and partially answers a research question with direct economic significance: *can a single AI pipeline eliminate the manual-reconciliation labour identified in the Freddie Mac Cost-to-Originate Study* [29] *while raising fraud-detection sensitivity to the level required by* 12 CFR §1026.43? An order-of-magnitude business case follows: at $11,600 per loan and 6.5 million originations annually [1][29], even a 5% reduction in manual-verification time across the industry would represent multi-billion-dollar savings; at the LexisNexis $4.41 fraud-multiplier [31], even a modest improvement in fraud detection compounds further.

For academia, the project contributes a paired genuine/forged financial-document corpus and a new closed-domain claim-verification benchmark — directly responsive to the unsolved problem flagged by FinDVer [15] — plus an empirical evaluation of how hybrid symbolic-plus-learned reasoning compares to pure-LLM and pure-symbolic baselines in a regulated-finance setting.

For the student, the project demonstrates: (i) practical and analytical mastery across the full stack of an AI-engineering programme; (ii) creative synthesis of document AI, knowledge graphs, claim-verification NLP, image forensics, and privacy-preserving deployment; (iii) a quality solution evaluated against a realistic baseline, with self-aware critique of its limits; (iv) clear alignment to a real-world industry need; (v) self-management of a substantial multi-month project; and (vi) a critical post-mortem of what worked, what did not, and what production-readiness would require.

---

## 10. Time Plan for Implementation

The project is scoped to fit a single-academic-year undergraduate dissertation (≈9 months from kick-off to viva) or a two-semester taught-Masters dissertation (≈6 months full-time). The plan below is given for a **9-month timeline** in two-week sprints; a 6-month timeline compresses sprints S5–S8 by parallelizing forgery detection and the UI.

| Phase | Sprint | Weeks | Goal | Key output |
|---|---|---|---|---|
| **Phase 1 — Foundations** | S1 | 1–2 | Literature review, ethics approval, environment setup | D1 outline, dev workstation operational |
| | S2 | 3–4 | Synthetic-corpus generator v1 (pay stub + W-2) | D3 alpha |
| | S3 | 5–6 | Document classifier + extraction baseline (LayoutLMv3) on FUNSD | First end-to-end extraction demo |
| **Phase 2 — Extraction** | S4 | 7–8 | Donut + Qwen2-VL for unstable-layout documents; ColPali for long bank statements | D4 alpha |
| | S5 | 9–10 | Entity normalization + evidence-graph schema (Neo4j) | D4 beta |
| **Phase 3 — Reasoning** | S6 | 11–12 | Symbolic rule library (Selling-Guide-derived) | D5 alpha |
| | S7 | 13–14 | LLM soft reasoning + FEVER-style claim verification | D5 beta |
| **Phase 4 — Forensics** | S8 | 15–16 | Forgery-detection ensemble (ELA + edge-attention CNN + VLM artefact) | D5 v1 |
| **Phase 5 — Integration** | S9 | 17–18 | Underwriter Review UI; end-to-end pipeline integration | D6 alpha |
| | S10 | 19–20 | Demonstration scenario; synthetic-corpus expansion to ≥10k applications | D3 final |
| **Phase 6 — Evaluation** | S11 | 21–22 | Full evaluation; ablation studies; baseline comparisons (LLM-only, symbolic-only) | D7 |
| | S12 | 23–24 | Bug fixes, performance optimization, UI polish | D6 final |
| **Phase 7 — Writing** | S13 | 25–26 | Dissertation draft | D8 draft |
| | S14 | 27–28 | Short paper draft; reproducibility package; revisions | D9, D10 |
| **Phase 8 — Submission** | S15 | 29–30 | Final dissertation, viva preparation, demonstration video | D8 final, viva |

**Critical path:** S2 → S3 → S6 → S9 → S11. A two-week buffer is built into S12 to absorb slippage. A go/no-go review at the end of S5 (extraction working end-to-end) and S8 (forgery detection working) gates progress into the integration phase. Weekly supervisor check-ins are assumed throughout, with monthly written status notes and a mid-project formal progress review at the end of S6.

---

## 11. Limitations

The student is expected to be candid about what this project will *not* accomplish, both for academic honesty and to scope downstream work realistically.

**11.1 Synthetic-data ceiling.** Real fraud is adversarial and creative. A synthetic corpus, however carefully designed, embeds the imagination of its author. Real-world deployment would require a held-out evaluation against confidential lender data — beyond the scope of an academic project — and the FinDVer team's finding that even GPT-4o lags human experts [15] suggests that benchmark-good ≠ production-ready.

**11.2 Coverage of document types.** The prototype targets the most common U.S. mortgage documents (W-2, 1040, pay stub, bank statement, ID, 1003). It will not, in initial scope, support: 1099-MISC, K-1 partnership returns, Schedule C profit-and-loss for self-employed borrowers, VA / FHA-specific certifications, divorce decrees with alimony, or non-U.S. documents. Each of these is a meaningful extension.

**11.3 OCR ceiling on poor-quality scans.** Phone-camera photographs at oblique angles, severely creased originals, and low-DPI fax-quality scans degrade extraction even for state-of-the-art models. Real-world ingestion would benefit from upstream document-quality scoring and re-capture flows, which the prototype ackowledges but does not implement.

**11.4 Adversarial robustness.** AI-generated documents will continue to evolve. The forgery-detection ensemble is benchmarked on 2023–2025-era synthetic samples; an adversary specifically targeting this system could likely degrade detection accuracy. A production deployment would require continuous adversarial retraining — out of scope here but flagged.

**11.5 Single-jurisdiction focus.** The regulatory framing is U.S.-centric (12 CFR §1026.43 [2], Fannie Mae Selling Guide [3], GLBA [17]). UK / EU / Canadian mortgage regulation differs materially; the system architecture is portable but the rule library is not. Sri Lanka is a concrete illustrative case: the CBSL's credit-risk and mortgage-lending framework — enforced through Banking Act Directions and CRIB mandates [52][53] — does not have a published equivalent of the Fannie Mae Selling Guide's income-arithmetic rules, so the symbolic rule library (Stage 5a) would need to be reconstructed against CBSL lending directions and the Employees' Provident Fund (EPF) and Employees' Trust Fund (ETF) contribution schedules that Sri Lankan lenders use as salary-claim corroboration. The FIU's Customer Due Diligence Rules and the Suspicious Transaction Reporting framework [54] would govern what the system is obliged to report. However, the privacy architecture is directly applicable: the Personal Data Protection Act No. 9 of 2022 and the Financial Consumer Protection Regulations No. 1 of 2023 [57] impose data-minimisation and breach-notification obligations that the on-prem, tokenised-PII design already satisfies, and the CBSL's own blockchain KYC proof-of-concept [58] demonstrates that the institutional environment is receptive to automated document-intelligence infrastructure. A Sri Lanka adaptation is therefore an engineering localisation task — rewriting the rule library and adapting the document ontology to local document types — rather than an architectural rethink, and it represents an explicitly identified future-work direction.

**11.6 Cost of LLM reasoning.** The locally hosted LLM stage is the slowest pipeline component. At single-GPU scale the prototype targets minutes-per-application; production lenders processing thousands of applications per day would require horizontal scaling, batched inference, or smaller distilled task-specific models.

**11.7 Liability and certification.** A real production system would carry explicit liability under the *"reasonable, good faith"* standard of 12 CFR §1026.43 [2] and would require auditor sign-off, model-risk-management documentation (SR 11-7-style), SOC 2 Type II, and likely independent algorithmic-audit evidence. The prototype is a research artefact and is not certified for production lending decisions.

**11.8 Evaluation versus human underwriters.** The most rigorous evaluation would be a head-to-head against human underwriters on the same cases. Scheduling, cost, and ethics make this challenging within an academic project; a small-N (n≈5 underwriters, n≈50 applications) study is offered as a stretch goal but not promised.

The student will revisit each of these limitations in the dissertation's *Critical Self-Evaluation* chapter, with concrete recommendations for follow-on work.

---

## 12. References

[1] Mortgage Bankers Association, *MBA Forecast: Total Single-Family Mortgage Originations to Increase 8% to $2.2 Trillion in 2026*, October 2025. https://www.mba.org/news-and-research/newsroom/news/2025/10/19/mba-forecast--total-single-family-mortgage-originations-to-increase-8-percent-to--2.2-trillion-in-2026

[2] Consumer Financial Protection Bureau, *§ 1026.43 — Minimum standards for transactions secured by a dwelling*, eCFR. https://www.consumerfinance.gov/rules-policy/regulations/1026/43/ ; *Federal Register: Ability-to-Repay and Qualified Mortgage Standards Under TILA (Regulation Z)*, 2013. https://www.federalregister.gov/documents/2013/06/12/2013-13173/ability-to-repay-and-qualified-mortgage-standards-under-the-truth-in-lending-act-regulation-z

[3] Fannie Mae, *Selling Guide — Chapter B3-3 Income Assessment* (last updated March 2026), and *B3-3.1-02 Tax Return and Transcript Documentation Requirements*. https://selling-guide.fanniemae.com/sel/b3-3/income-assessment ; https://selling-guide.fanniemae.com/sel/b3-3.1-02/tax-return-and-transcript-documentation-requirements

[4] Inscribe AI, *2026 State of Document Fraud Report*, 2026. https://www.inscribe.ai/reports/2026-document-fraud-report

[5] Sumsub, *Identity Fraud Report 2024–2025*, 2024. https://sumsub.com/blog/guides-reports/identity-fraud-report-2024-2025/

[6] Sumsub Newsroom, *Synthetic Identity Document Fraud Surges 300% in the U.S.*, 2024. https://sumsub.com/newsroom/synthetic-identity-document-fraud-surges-300-in-the-u-s-sumsub-warns-e-commerce-healthtech-and-fintech-at-risk/

[7] BackOfficePro, *Mortgage Fraud Risk Spikes: 2025 Statistics Revealed*, 2025. https://www.backofficepro.com/blog/mortgage-fraud-statistics-2025/

[8] Fannie Mae, *Day 1 Certainty* and *DU Validation Service FAQ*, 2024. https://singlefamily.fanniemae.com/applications-technology/day-1-certainty ; https://selling-guide.fanniemae.com/sel/b3-2-02/du-validation-service

[9] FormFree / PR Newswire, *FormFree's AccountChek joins forces with Freddie Mac for industry's first automated assessment of direct deposit income*, 2022. https://www.prnewswire.com/news-releases/formfrees-accountchek-joins-forces-with-freddie-mac-for-industrys-first-automated-assessment-of-direct-deposit-income-301485437.html

[10] Equifax, *The Work Number*, and Equifax Newsroom, *Equifax Helps Expand Financial Access for Consumers with The Work Number*, 2024. https://theworknumber.com/ ; https://www.equifax.com/newsroom/all-news/-/story/equifax-helps-expand-financial-access-for-consumers-with-the-work-number-/

[11] Y. Huang, T. Lv, L. Cui, Y. Lu, F. Wei, *LayoutLMv3: Pre-training for Document AI with Unified Text and Image Masking*, ACM Multimedia 2022. arXiv:2204.08387. https://arxiv.org/abs/2204.08387

[12] G. Kim et al., *OCR-free Document Understanding Transformer (Donut)*, ECCV 2022. arXiv:2111.15664. https://arxiv.org/abs/2111.15664

[13] P. Wang, S. Bai et al. (Alibaba Qwen Team), *Qwen2-VL: Enhancing Vision-Language Model's Perception of the World at Any Resolution*, arXiv 2024. arXiv:2409.12191. https://arxiv.org/abs/2409.12191

[14] J. Thorne, A. Vlachos, C. Christodoulopoulos, A. Mittal, *FEVER: A Large-scale Dataset for Fact Extraction and VERification*, NAACL-HLT 2018. arXiv:1803.05355. https://arxiv.org/abs/1803.05355

[15] Y. Zhao et al., *FinDVer: Explainable Claim Verification over Long and Hybrid-Content Financial Documents*, EMNLP 2024. arXiv:2411.05764. https://arxiv.org/abs/2411.05764

[16] *ICDAR 2023 Competition on Detecting Tampered Text in Images*, Springer LNCS, 2023. https://link.springer.com/chapter/10.1007/978-3-031-41679-8_36

[17] U.S. Federal Trade Commission, *FTC Safeguards Rule: What Your Business Needs to Know*, 2023; *Standards for Safeguarding Customer Information*, 16 CFR Part 314. https://www.ftc.gov/business-guidance/resources/ftc-safeguards-rule-what-your-business-needs-know ; https://www.federalregister.gov/documents/2023/11/13/2023-24412/standards-for-safeguarding-customer-information

[18] CoreLogic / MBA NewsLink, *CoreLogic 2024 Mortgage Fraud Report — Highlights*, 2024. https://content.corelogic.com/mortgage-report/2024/ ; https://newslink.mba.org/servicing-newslink/2024/october/mba-servicing-newslink-tuesday-oct-15-2024/corelogic-mortgage-application-fraud-risk-index-up-8-3-in-q2/

[19] Cotality, *Mortgage Fraud Risk Continues Its Upward Trend to End 2025*, 2025. https://www.cotality.com/press-releases/mortgage-fraud-risk-continues-its-upward-trend-to-end-2025

[20] CRE Daily and Multi-Housing News, *Fannie Mae Earmarks $752M to Fight Multifamily Fraud* / *Fannie Finds Fraud in Multifamily Lending*, 2024. https://www.credaily.com/briefs/fannie-mae-earmarks-752m-to-fight-multifamily-fraud/ ; https://www.multihousingnews.com/fannie-finds-fraud-in-multifamily-lending/

[21] FinCEN, *Year in Review FY 2024*, 2025. https://www.fincen.gov/system/files/2025-08/FinCEN-Infographic-Public-2025-508.pdf ; NICE Actimize, *Unpacking FinCEN's SAR Stats for 2024*, 2025. https://www.niceactimize.com/blog/fraud-prevention-insights-from-unpacking-the-2024-fincen-sar-stats

[22] Fannie Mae Single Family, *Mortgage Fraud Investigative Findings 2005–2021*, 2022. https://singlefamily.fanniemae.com/media/8461/display

[23] Point Predictive, *2026 Auto Lending Fraud Trends Report — Fraud Exposure Reaches Record $10.4 Billion*, 2026; *Quantifying the Problem of Income Misrepresentation in Lending*. https://pointpredictive.com/press-releases/point-predictive-releases-2026-auto-lending-fraud-trends-report-fraud-exposure-reaches-record-10-4-billion/ ; https://pointpredictive.com/quantifying-the-problem-of-income-misrepresentation-in-lending/

[24] Inscribe AI, *Top 5 types of document fraud in 2025*, 2025. https://www.inscribe.ai/blog/top-5-types-of-document-fraud-in-2025

[25] National Mortgage News, *"This is an arms race": Banks cope with AI-faked documents*, 2024. https://www.nationalmortgagenews.com/news/this-is-an-arms-race-banks-cope-with-ai-faked-documents

[26] Blend Newsroom, *Blend Launches Autopilot — Completing Loan Origination Reviews in Seconds*, 2024. https://blend.com/company/newsroom/blend-launches-autopilot-completing-loan-origination-reviews-in-seconds/

[27] Truework, *Automated Income & Employment Verification*; TransUnion Newsroom, *TransUnion and Truework Align to Provide Mortgage Lenders Expanded Access to VOI/E*, 2024. https://www.truework.com/ ; https://newsroom.transunion.com/transunion-and-truework-align-to-provide-mortgage-lenders-expanded-access-to-verification-of-income-and-employment/

[28] Mortgage Bankers Association, *IMB Production Losses Reach Series High in 2023*, April 2024; *Independent Mortgage Bankers Post Net Production Profits in 2024*, April 2025. https://www.mba.org/news-and-research/newsroom/news/2024/04/25/imb-production-losses-reach-series-high-in-2023 ; https://www.mba.org/news-and-research/newsroom/news/2025/04/17/independent-mortgage-bankers-post-net-production-profits-in-2024

[29] Freddie Mac Single-Family, *2024 Cost to Originate Study*, 2024. https://sf.freddiemac.com/articles/insights/2024-cost-to-originate-study ; https://sf.freddiemac.com/docs/pdf/cost-to-originate-full-study-2024.pdf

[30] New York Department of Financial Services, *23 NYCRR Part 500 — November 2023 Amendment*, 2023; Hogan Lovells, *NYDFS Final Set of Cybersecurity Requirements Take Effect November 1, 2025*. https://www.dfs.ny.gov/system/files/documents/2023/12/rf23_nycrr_part_500_amend02_20231101.pdf ; https://www.hoganlovells.com/en/publications/nydfs-final-set-of-cybersecurity-requirements-under-amended-part-500-take-effect-november-1-2025

[31] LexisNexis Risk Solutions, *Annual True Cost of Fraud Study*, 2022 / 2023. https://risk.lexisnexis.com/about-us/press-room/press-release/20221116-study-finds-fraud-costs ; https://nationalmortgageprofessional.com/news/every-dollar-fraudster-makes-financial-firm-loses-441

[32] Federal Trade Commission, *New FTC Data Show a Big Jump in Reported Losses to Fraud to $12.5 Billion in 2024*, March 2025. https://www.ftc.gov/news-events/news/press-releases/2025/03/new-ftc-data-show-big-jump-reported-losses-fraud-125-billion-2024

[33] A. W. Harley, A. Ufkes, K. G. Derpanis, *RVL-CDIP*, Hugging Face dataset. https://huggingface.co/datasets/aharley/rvl_cdip

[34] G. Jaume, H. K. Ekenel, J.-P. Thiran, *FUNSD: A Dataset for Form Understanding in Noisy Scanned Documents*, ICDAR 2019 Workshop. arXiv:1905.13538. https://guillaumejaume.github.io/FUNSD/ ; https://arxiv.org/abs/1905.13538

[35] M. Faysse et al., *ColPali: Efficient Document Retrieval with Vision Language Models*, arXiv 2024. arXiv:2407.01449. https://arxiv.org/abs/2407.01449

[36] S. Barhom et al., *Revisiting Joint Modeling of Cross-document Entity and Event Coreference Resolution*, ACL 2019. arXiv:1906.01753. https://arxiv.org/abs/1906.01753

[37] Anonymous (open-access), *A hybrid rule-based NLP and machine learning approach for PII detection and anonymization in financial documents*, Scientific Reports / Nature, 2025. https://www.nature.com/articles/s41598-025-04971-9

[38] *Fact or Fiction? Improving Fact Verification with Knowledge Graphs through Simplified Subgraph Retrievals*, arXiv 2024. arXiv:2408.07453. https://arxiv.org/html/2408.07453v1

[39] Survey on Detection of Fraudulent Documents, TechRxiv preprint, 2024. https://www.techrxiv.org/users/908787/articles/1282650/master/file/data/Fraud_Detection_Survey_TechRxiv/Fraud_Detection_Survey_TechRxiv.pdf

[40] *Enhancing Document Forgery Detection with Edge-Focused Deep Learning*, MDPI Symmetry, 2025. https://www.mdpi.com/2073-8994/17/8/1208

[41] *Receipt Dataset for Document Forgery Detection*, ICDAR 2023, ACM/Springer. https://dl.acm.org/doi/10.1007/978-3-031-41682-8_28

[42] *Privacy-preserving federated credit risk models: evaluating differential privacy and homomorphic encryption techniques*, Scientific Reports / Nature, 2025. https://www.nature.com/articles/s41598-025-34536-9

[43] *PrivChain-AI: leveraging blockchain and federated learning for private financial reporting*, Scientific Reports / Nature, 2025. https://www.nature.com/articles/s41598-025-32606-6

[44] FinCEN, *Mortgage Fraud SAR Datasets*. https://www.fincen.gov/fincen-mortgage-fraud-sar-datasets

[45] CFPB, *TILA-RESPA Integrated Disclosures (TRID) compliance resources*. https://www.consumerfinance.gov/compliance/compliance-resources/mortgage-resources/tila-respa-integrated-disclosures/

**Foundational document AI references (cited in Section 4 architecture):**

[46] Y. Xu et al., *LayoutLM: Pre-training of Text and Layout for Document Image Understanding*, ACM KDD 2020. arXiv:1912.13318. https://arxiv.org/abs/1912.13318

[47] Y. Xu et al., *LayoutLMv2: Multi-modal Pre-training for Visually-Rich Document Understanding*, NAACL 2021. arXiv:2012.14740. https://arxiv.org/abs/2012.14740

[48] S. Appalaraju et al., *DocFormer: End-to-End Transformer for Document Understanding*, ICCV 2021. arXiv:2106.11539. https://arxiv.org/abs/2106.11539

[49] J. Wang, L. Jin, K. Ding, *LiLT: A Simple yet Effective Language-Independent Layout Transformer*, ACL 2022. arXiv:2202.13669. https://arxiv.org/abs/2202.13669

[50] Z. Tang et al., *Unifying Vision, Text, and Layout for Universal Document Processing (UDOP)*, CVPR 2023. arXiv:2212.02623. https://arxiv.org/abs/2212.02623

[51] Z. Chen et al. (OpenGVLab), *Expanding Performance Boundaries of Open-Source Multimodal Models with Model, Data, and Test-Time Scaling (InternVL2.5)*, arXiv 2024. arXiv:2412.05271. https://arxiv.org/abs/2412.05271

**Sri Lankan regulatory and fraud-landscape references (cited in §2, §3.7, §11.5):**

[52] Central Bank of Sri Lanka, *Implementation of the Banking (Amendment) Act, No. 24 of 2024*, June 2024. https://www.cbsl.gov.lk/en/news/implementation-of-banking-amendment-act-no-24-of-2024

[53] Credit Information Bureau of Sri Lanka, *Bureau Profile — First Credit Information Bureau in the South Asian Region*, established under CRIB Act No. 18 of 1990; Central Bank of Sri Lanka, *Credit Information*, 2024. https://www.crib.lk/en/about-us/bureau-profile ; https://www.cbsl.gov.lk/en/financial-system/financial-infrastructure/credit-information

[54] Financial Intelligence Unit of Sri Lanka, *Executive Summary: National Risk Assessment on Money Laundering, Terrorist Financing and Proliferation Financing 2024/25*, Securities and Exchange Commission of Sri Lanka / CBSL, March 2026. https://www.sec.gov.lk/wp-content/uploads/2026/02/Sri-Lanka-National-Risk-Assessment-on-Money-Laundering-2024-25-Executive-Summary.pdf ; https://www.cbsl.gov.lk/en/news/fiu-of-srilanka-releases-the-executive-summary-of-the-national-risk-assessment-on-money-laundering-terrorist-financing-and-proliferation-financing-2024-25

[55] SL Guardian, *Rs. 13.2 Billion Bank Fraud Allegations Shake Sri Lanka's Financial Oversight System*, 2025; Central Bank of Sri Lanka Newsroom, *National Development Bank PLC — Internal Fraud*, 2025. https://slguardian.org/rs-13-2-billion-bank-fraud-allegations-shake-sri-lankas-financial-oversight-system/ ; https://www.cbsl.gov.lk/en/node/20190

[56] Newswire.lk, *Sri Lanka faced rising threats of financial phishing attacks in 2024* (citing Kaspersky Security Bulletin data: 9,218 financial-phishing incidents), April 2025; Sri Lanka Police CID, *Online Financial Fraud Complaints 2023 — 457 cases*, cited in Sunday Times / Newswire.lk, 2024. https://www.newswire.lk/2025/04/25/sri-lanka-faced-rising-threats-of-financial-phishing-attacks-in-2024/ ; https://www.newswire.lk/2026/01/12/9-common-online-scams-listed-by-sri-lanka-police/

[57] Parliament of Sri Lanka, *Personal Data Protection Act No. 9 of 2022*, March 2022; Central Bank of Sri Lanka, *Financial Consumer Protection Regulations No. 1 of 2023*, August 2023 (fully operational). https://www.parliament.lk/uploads/acts/gbills/english/6242.pdf ; https://www.dpa.gov.lk/

[58] Central Bank of Sri Lanka, *CBSL Successfully Completes the Process of Developing and Testing a Blockchain Technology Based Shared Know-Your-Customer (KYC) Proof-of-Concept (POC)* — tested with 10 licensed commercial banks, 2024. https://www.cbsl.gov.lk/en/news/cbsl-successfully-completes-the-process-of-developing-and-testing-a-blockchain-technology-based-shared-kyc-poc

[59] Central Bank of Sri Lanka, *Maximum Interest Rates on Mortgage-backed Housing Loans (Monetary Law Act Order No. 3 of 2020)*, updated 2024. https://www.cbsl.gov.lk/en/node/9337

---

*Word count target: ~7,500 words / 15 pages at standard report formatting (Calibri 11pt, 1.15 line spacing, 2.5 cm margins). Adjust formatting at submission to your institution's required style sheet.*
