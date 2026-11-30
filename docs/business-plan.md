# SolvIQ: Business plan

**Traceable first-pass credit screening from public filings.**

EDHEC Business School · Programming and AI for Corporate Finance (FIN_8546) · Final project, December 2026

Team: Oshank (foundation and documentation), Asgeir (SEC data), Chiara (PDF and manual input), Krishay (analysis engine), Samy (dashboard, commentary and report)

**Audience:** a sponsoring executive at a commercial lender, or an early-stage investor.

**Decision requested:** sponsor a controlled pilot of SolvIQ with one corporate credit team.

> SolvIQ provides an illustrative financial risk screening score, not an agency credit rating, a validated default probability, or a substitute for professional credit judgment.

**Conventions used in this plan.** Every external figure states its source, currency and unit. Figures marked **estimate** or **illustrative** are our own assumptions, and we show how we got them. Company results come from the working MVP run on SEC EDGAR data on 28–29 November 2026. Results for the demonstration company come from data we created ourselves and are labelled **SYNTHETIC**.

---

## 1. Executive summary

Corporate credit analysts start every new borrower with the same first-pass screen: find the right company, collect three years of statements, compute a standard set of ratios, look for red flags and write a short note on whether the case deserves deeper work. Most of that work is manual. Figures are copied from filings into spreadsheets, units and fiscal years are reconciled by hand, and a reviewer often has to redo the extraction to trust a number.

**SolvIQ** is a working web application that does this first pass in one traceable flow. The analyst types a company name. SolvIQ finds the company in the SEC's free EDGAR database and asks the analyst to confirm it. It then pulls up to three annual periods, computes 15 standard credit ratios, an illustrative 0–100 screening score and rule-based risk alerts, and presents a dashboard, a stress scenario and a downloadable report. Every number keeps its source: the filing, the accession number and filing date, and whether it was reported, derived or typed by the analyst. Where public data is not available, the analyst can upload PDF statements or type the figures in. In every case the analyst confirms the inputs before any analysis runs.

**What already works (evidence, not promises):**

- **Real data, end to end.** On live SEC data the MVP fully scores Microsoft (90.0/100), Tesla (86.25) and Amazon (77.5), and the stress scenario moves the scores of leveraged companies such as AT&T and Carnival.
- **Checked numbers.** 20 out of 20 figures extracted by the app for Microsoft and Apple match values typed by hand from their official 10-K filings, within half a reporting unit.
- **Tested calculations.** 847 automated tests pass offline, including every ratio, the score, the alerts and the stress scenario.
- **Honest gaps.** When a company does not report a required input (for example, Apple's recent SEC filings have no separate interest-expense value; the last one in its structured data is for FY2023), SolvIQ says "Insufficient Data" instead of guessing.

**What we ask for:** a six-to-eight-week pilot with one credit desk, using public cases first. We would measure time to a reviewable first-pass screen, the share of figures a reviewer can trace without help, and the correction rate. We make no claim of customers, revenue or measured time savings today.

---

## 2. Problem

### 2.1 Who has the problem

Corporate credit analysts and their reviewers at commercial banks, specialist lenders and credit funds. The first-pass screen decides whether a borrower moves on to full underwriting, so it is repeated for every new name and every annual refresh.

### 2.2 How it is solved today

A typical first-pass screen involves six manual steps:

1. Find the right legal entity: similar names, parent versus subsidiary, changes of ticker.
2. Download the 10-K or the company's PDF statements.
3. Copy 15–20 line items for each of three years into a spreadsheet template.
4. Normalise units ("in millions"), signs (capex shown in brackets) and fiscal year-ends (Microsoft's year ends in June, Apple's in late September).
5. Compute the ratios and compare them with internal thresholds.
6. Write a short memo. A reviewer then re-checks a sample of figures against the source.

### 2.3 What it costs

| Cost | Where it comes from | Example failure |
|---|---|---|
| **Time** | Steps 2–4 are repeated for every borrower and every refresh. | An analyst spends the time on transcription rather than judgment. |
| **Errors** | Mixed fiscal years, wrong units, a blank copied as zero, an amended filing ignored. | Leverage or growth looks better or worse than it is. |
| **Review effort** | No source reference next to the number. | The reviewer repeats the extraction to trust one figure. |
| **Risk** | Unsupported conclusions travel into the credit file. | A weak borrower passes the first screen. |

**What analyst time is worth.** The U.S. Bureau of Labor Statistics reports a median wage of **USD 38.18 per hour** (USD 79,420 per year) for credit analysts (occupation 13-2041, national estimates, May 2023). This is the wage only and excludes overhead. We do **not** yet know how many hours a first-pass screen takes or how much SolvIQ would save. That is the first thing the pilot measures (Section 2.4). As an **illustrative** link between the two, every hour saved on a screen is worth about USD 38 of median wage cost.

### 2.4 Evidence we have and evidence to collect

The problem statement is a product hypothesis. It is grounded in the steps above, in our own experience building the reconciliation, and in the course brief's examples. It has not yet been validated with practitioners. The pilot will collect:

- **Paired work samples.** The same public case is prepared with the analyst's current process and with SolvIQ.
- **Metrics:** time to a first reviewable screen; fields corrected by the analyst; figures the reviewer could trace without asking; unresolved exceptions.
- **Reporting:** sample size, median and spread, and the reasons for any exclusions. Time savings will be reported as pilot observations, never extrapolated to the market.

---

## 3. Solution

### 3.1 What the MVP does

| Step | What the analyst sees | Why it is better than a spreadsheet |
|---|---|---|
| **1. Search** | Type a name or ticker; SolvIQ lists matching SEC registrants with their CIK (company identifier). | The wrong company is never analysed silently: the analyst must confirm the match. |
| **2. Collect** | Up to 3 annual 10-K periods from SEC EDGAR (free, official API). If public data is not available, the app says so and offers PDF upload or manual entry. | Annual 10-K / 10-K/A only, fiscal year = year the period ends, newest first, amounts in full units, capex and interest stored as positive amounts. |
| **3. Confirm** | Values from PDFs or manual input are shown in an editable table, with the page and printed text each PDF value came from. Uncertain values are flagged; the analyst corrects them and ticks a review box. | Nothing unconfirmed enters the analysis. A blank stays missing and is never read as zero. |
| **4. Analyse** | 15 ratios, an illustrative 0–100 score across 5 factors, and alerts with severity. | Every ratio shows its formula, its inputs and why it is unavailable or undefined. A missing value is never treated as zero. |
| **5. Stress** | Sliders and presets (e.g. EBIT −20%) recompute the ratios and the score on a labelled copy of the latest year. | The analyst sees how much buffer the borrower has before a scoring band changes. |
| **6. Report** | Dashboard with charts, rule-based commentary, data-quality panel and a downloadable HTML report. | Sources, limitations and the disclaimer travel with the result. |

![Figure 1: Credit health overview](images/dashboard.png)

*Figure 1. Dashboard overview for the SYNTHETIC demonstration company (screening score 91.875/100).*

![Figure 2: Data quality and sources](images/data-quality.png)

*Figure 2. Data-quality panel: statement completeness, source document access and freshness warnings (SYNTHETIC data).*

![Figure 3: Microsoft dashboard](images/dashboard-msft.png)

*Figure 3. Dashboard for Microsoft (MSFT), FY2026, from SEC EDGAR data: screening score 90.0/100, Lower Indicative Financial Risk. The second card shows EBIT rather than EBITDA, because Microsoft reports depreciation but no combined D&A figure, and SolvIQ does not use depreciation alone, which would understate EBITDA (see Section 3.3).*

### 3.2 How the score works

The score is deliberately simple and fully inspectable. The full method is in `docs/methodology.md` and summarised in Appendix A.

| Factor | Weight | Ratio(s) used | Full points at |
|---|---|---|---|
| Liquidity | 20 | Current ratio | ≥ 2.0x |
| Leverage | 25 | Debt / equity and net debt / EBITDA (averaged) | ≤ 0.5x and ≤ 1.0x |
| Profitability | 20 | Operating margin | ≥ 15% |
| Coverage | 20 | Interest coverage (EBIT / interest) | ≥ 8x |
| Cash flow | 15 | Free-cash-flow margin | ≥ 10% |

Each factor earns a share of its weight according to bands (100%, 75%, 50%, 25% or 0%; cash flow has no 25% band, and leverage averages its two ratios, e.g. 87.5%; see `docs/methodology.md`). The total maps to four risk bands, from "Lower" (≥ 80) to "High" (< 40) Indicative Financial Risk. **The weights and bands are illustrative design choices by the team. They are not validated banking standards and have not been calibrated against default data.**

Two design rules matter for trust:

- **No guessing.** If any factor cannot be scored, the total is shown as "Insufficient Data — Full Credit Score Unavailable". Weights are never redistributed, and missing data never counts as good.
- **Bands, not decimals.** A borrower with a large buffer stays in the same band under moderate stress. The page says so explicitly, so the analyst does not mistake stability for a broken tool.

### 3.3 Evidence that it works

**(a) Results on real companies** (SEC EDGAR data, run 28–29 November 2026, latest fiscal year):

| Company | Latest fiscal year (end) | Score | Band | Notes |
|---|---|---|---|---|
| Microsoft (MSFT) | FY2026 (30 Jun 2026) | 90.0 | Lower | No EBITDA or combined D&A figure reported (depreciation alone is not used, as it would understate EBITDA): leverage is scored on debt/equity only and EBITDA is flagged as a missing input |
| Tesla (TSLA) | FY2025 (31 Dec 2025) | 86.25 | Lower | Long-term debt derived from a broader tag after a 1% cross-check against total debt; shown as "Derived (unverified)" with a note. No D&A figure, so leverage is scored on debt/equity only |
| Amazon (AMZN) | FY2025 (31 Dec 2025) | 77.5 | Moderate | Capex read from the tag Amazon uses after FY2016 |
| Apple (AAPL) | FY2026 (26 Sep 2026) | Insufficient Data | — | No separate interest-expense value in recent filings (the last one in SEC structured data is for FY2023) |
| Nike (NKE) | FY2026 (31 May 2026) | Insufficient Data | — | No operating-income line and no interest-expense tag |

**Stress test on real data.** Under "EBIT −20%", Microsoft's operating margin falls from 46.8% to 37.4% and interest coverage from 50.9x to 40.7x, but both stay in the top band, so the score stays at 90.0. Only an extreme case (EBIT −80%, debt +100%, interest +100%) moves it, to 80.0. For more leveraged companies the factor scores move under ordinary shocks: AT&T falls from 62.5 to 59.375 under each standard preset, moving from Moderate to Elevated Indicative Financial Risk, and Carnival's factor scores also move. That is the intended behaviour: the scenario shows how much buffer a borrower has.

**Coverage of public data.** In an informal test of 12 well-known non-financial companies, 5 were fully scored (Microsoft, Tesla, Amazon, AT&T, Carnival). Six returned "Insufficient Data" because one or more required inputs were not reported under a mapped tag (Apple, Nike, Kraft Heinz, Charter, Wolverine World Wide, JetBlue). One was not found as a current SEC filer under its ticker (Hanesbrands). This is a convenience sample, not a statistic about SEC coverage. It shows that **coverage, not calculation, is the main limit of the public-data route.** Manual entry and PDF upload are the fallback, and wider tag coverage is on the roadmap (Section 8.4).

**(b) Number checks.** For Microsoft and Apple, a team member typed 20 values by hand from the official 10-K filings (10 per company): revenue, operating income, net income, total assets, current assets, current liabilities, total equity, operating cash flow and capex for the latest year, plus net income for the prior year. Each row records the statement line label, the document URL and the accession number. The reconciliation script compares them with what the app extracted: **20 of 20 match within half a reporting unit** (±USD 0.5 million for figures reported in millions). Values the app leaves empty (EBITDA, Microsoft's D&A, Apple's interest expense) are not reconciled.

**(c) Tests.** **847 automated tests** pass, with the 2 live-network tests skipped by default. They cover every ratio's formula and edge cases (negative equity, zero interest, net cash), the score bands and boundary values, the alerts, the stress presets (SYNTHETIC: 91.875 → 78.75 / 78.75 / 88.75), the SEC normaliser (units, signs, fiscal years, amended filings), the PDF and manual inputs, and the report. All tests run offline on fixtures and mocked HTTP.

### 3.4 Where AI is used, and where it is not

- **In the product.** All numbers come from deterministic code: fetch, clean, compute, compare. The credit commentary is generated by a rule-based template from the computed ratios and alerts. An optional large-language-model (LLM) path for richer commentary has been **designed but is not enabled**. It would only run with explicit user consent, because uploaded statements may be confidential. We chose this deliberately: a credit screen must be reproducible, and an LLM should explain numbers, never produce them.
- **In building the product.** The team used AI tools (Claude Code, Claude, ChatGPT and Codex) to plan, write, test and review the code, and to draft documents. Each member reviewed and tested the AI's output; examples where the AI was wrong and how we caught them are disclosed in `AI-USAGE.md`.

### 3.5 Scope and limits of the MVP

- Annual statements of **non-financial** companies only. Banks and insurers are detected and not scored.
- PDF extraction has been tested on SYNTHETIC statements only (English and French). Real annual reports vary widely in layout, and scanned PDFs are not read (no OCR), so PDF values must always be checked by the analyst.
- No currency conversion. The reporting currency is kept.
- Public data: U.S. SEC registrants filing XBRL financial statements. Coverage varies by company (Section 3.3).
- The score is a screening aid. It is **not** a credit rating, a probability of default or a lending decision, and has not been back-tested.
- The stress scenario is a mechanical sensitivity on the latest year, not a forecast. For example, a revenue cut on its own raises margins because EBIT is shocked separately, and the page explains this.

---

## 4. Users and market

### 4.1 Users, buyers and reviewers

| Role | What they need from SolvIQ |
|---|---|
| **Primary user:** corporate credit analyst | A fast, traceable first pass and a clear list of what is missing. |
| **Workflow owner:** head of underwriting or credit operations | A consistent first-pass memo across analysts. |
| **Buyer:** chief risk officer or head of credit, with a tooling budget | Evidence of time saved and of control, at a price below one analyst's time. |
| **Reviewers before purchase:** credit policy, information security, data governance | Explainable method, no confidential data sent to third parties, versioned methodology. |

### 4.2 Target segments

| Segment | Use case | Main buying constraint |
|---|---|---|
| **Small and mid-sized U.S. commercial lenders** *(initial target)* | Standardise first-pass screens without an expensive data platform. | Implementation effort; data privacy. |
| Specialist corporate lenders and private-credit funds | Screen many incoming deals quickly. | PDF variety; sector-specific thresholds. |
| Larger banks and advisory teams | Training, internal benchmarking or a pilot. | Procurement, security review, model governance. |

### 4.3 Market size (sourced figures and illustrative estimates)

| Figure | Value | Source / method |
|---|---|---|
| FDIC-insured U.S. banking institutions | **4,205** institutions (Q3 2026) | FDIC Quarterly Banking Profile, Q3 2026 press release (24 Nov 2026) |
| Credit analysts employed in U.S. credit intermediation (NAICS 522) | **43,330** people (May 2023) | BLS Occupational Employment and Wage Statistics |
| Illustrative seat ceiling | **≈ USD 51.5 million per year** | **Estimate:** 43,330 analysts × USD 1,188 per seat per year (Section 8.1). Assumes every analyst in NAICS 522 buys a seat, so it is an upper bound, not a forecast. |
| Illustrative initial target | **≈ USD 1.19 million per year** | **Estimate:** 200 institutions (≈ 4.8% of 4,205) × 5 seats × USD 99 × 12 months = USD 1,188,000. |
| Illustrative first milestone | **USD 118,800 annual recurring revenue** | **Estimate:** 20 institutions × 5 seats × USD 99 × 12. |

Eligibility, adoption and willingness to pay are unvalidated assumptions. We have no customers or commercial traction.

### 4.4 Alternatives and competitors

| Alternative | Strength | Weakness for a first-pass screen | SolvIQ's position |
|---|---|---|---|
| **Excel templates and manual memos** (status quo) | Flexible, familiar, no purchase needed | Manual transcription; numbers lose their source; errors are silent | Same output, but traceable and checked |
| **Market-data terminals** (e.g. Bloomberg, S&P Capital IQ) | Broad coverage, standardised data | Licence cost; the analyst still builds the screen; the method is not the lender's own | Free public data; transparent, inspectable method |
| **Credit-risk platforms** from rating and analytics firms (e.g. Moody's Analytics) | Full credit workflows, calibrated models | Heavy implementation; aimed at large institutions | Lightweight first pass, deployable by a small desk |
| **General-purpose AI chatbots** | Fast summaries | Can invent numbers; no audit trail | Deterministic numbers with provenance; commentary is rule-based, and an optional LLM to explain results is designed but not enabled |

Our proposed position, **a traceable, bounded first-pass screen built on free public data and analyst-confirmed inputs**, is a hypothesis to test in user interviews.

---

## 5. Organisational transformation (LO5)

SolvIQ is not only a faster spreadsheet. It changes **who does what** in the first-pass screen, and moves effort from transcription to judgment and control.

### 5.1 How roles change

| Role | Today | With SolvIQ |
|---|---|---|
| **Analyst** | Finds filings, copies figures, fixes units and fiscal years, builds ratios, drafts the memo. | Confirms the entity and the inputs, investigates exceptions and "Insufficient Data" gaps, and writes the judgment part of the note. |
| **Reviewer** | Re-extracts a sample of figures from the filing to trust the ratios. | Follows each number's provenance (filing, accession number, filing date) and samples a few against the source, starting with values shown as "Derived (unverified)". |
| **Credit policy owner** | Reconciles inconsistent interpretations across analysts. | Owns the thresholds and weights as a versioned methodology; decides approved uses, escalation rules and overrides. |
| **Operations / data owner** | Maintains spreadsheet templates. | Tracks data coverage (tags, sources), runs the reconciliation before each release and manages versioned releases. |

### 5.2 How decisions change

- **From "the spreadsheet says" to "the evidence shows".** Every ratio in the credit file links to its inputs and their source. A missing input is carried into the file as a named gap, not hidden as a zero.
- **Escalation becomes rule-based.** High-severity alerts (e.g. negative equity, coverage below 1x), "Insufficient Data" or a value the analyst cannot match to the filing send the case to full manual review. The screen never approves or rejects a borrower.
- **Stress becomes routine.** The question "how much can EBIT fall before this borrower changes band?" is answered in seconds for every case, not only for large deals.

### 5.3 The desirable future state

A credit desk where analysts spend their time on judgment rather than transcription; where any reviewer, auditor or committee member can trace a number back to the filing in a few clicks; where the screening method is written down, versioned and owned by credit policy rather than by whoever last edited the template; and where AI explains numbers without being trusted to produce them.

### 5.4 Change management for the pilot

1. **Onboarding case:** one public company worked through together, including an "Insufficient Data" example.
2. **Parallel run:** analysts screen the same cases with their current process and with SolvIQ for the first weeks.
3. **Correction workflow:** analysts record every corrected value. Systematic corrections go back to the data owner as tag fixes.
4. **Exit criteria:** a value the analyst cannot match to the filing, or an unsupported company type always hands the case back to the existing process.

**Success metrics:** time to a reviewable screen; share of material figures traceable without escalation; correction rate; share of cases where the analyst records a meaningful open question.

---

## 6. Systems view and risks (LO6)

### 6.1 Stakeholders and data flow

| Step | Who or what | Passes on to |
|---|---|---|
| 1 | **Company (filer)** publishes its 10-K; **borrowers** supply PDF statements | SEC EDGAR (XBRL facts, free API) or the analyst |
| 2 | **SolvIQ** confirms the company, normalises and validates the data, then computes ratios, score and alerts | The analyst |
| 3 | **Analyst** reviews the dashboard, stress scenario and HTML report | Reviewer |
| 4 | **Reviewer** samples figures against the source | Credit committee |
| 5 | **Credit committee** takes the lending decision (SolvIQ never does) | Borrower |
| Oversight | **Credit policy** owns the methodology; **regulators and auditors** may inspect the credit file | — |

**Data dependencies:** SEC EDGAR availability and its fair-access rules (identified User-Agent, rate limit); companies' choice of XBRL tags; the quality of PDFs supplied by borrowers.

### 6.2 Failure modes and controls

| What can go wrong | Control in the MVP | Owner |
|---|---|---|
| **Wrong company** | Search shows CIK and name; the analyst must confirm. | Analyst |
| **Wrong number** (units, sign, fiscal year) | Normaliser rules for full units, positive capex and interest, and fiscal year = year of period end; 20/20 reconciliation against 10-Ks; 847 tests. | Data owner, engine owner |
| **Missing number treated as zero** | A missing input is stored as `None`, never 0. The only values filled in are documented derivations (e.g. EBITDA = EBIT + D&A, total debt = short-term + long-term debt when both are known), and they are labelled as derived. Ratios show "unavailable"; score shows "Insufficient Data"; data-quality alert lists the missing inputs. | Engine owner |
| **Approximated number trusted as reported** | Provenance on every value: reported / derived / manual, and verified / unverified. Tesla's derived debt passes a 1% cross-check first and is shown as "Derived (unverified)". | Data owner, reviewer |
| **Bad data feed** (SEC outage, rate limiting) | Outage is reported as "API unavailable", never as "no data"; responses cached; requests spaced at least 0.15 s apart. | Data owner |
| **Ambiguous PDF extraction** | Extracted values are candidates only. The analyst reviews them in an editable table showing the file, page and text each value came from. Conflicting values are left blank, other uncertain values are flagged and need a second confirmation, units must be chosen if not detected, and scanned PDFs are sent to manual entry. PDFs are processed in memory, not stored and not sent to any AI service. | Analyst, PDF owner |
| **Over-reliance on the score** | Disclaimer on every page and in the report; factor breakdown and gaps shown next to the total; thresholds labelled illustrative; banks and insurers not scored. | Credit policy |
| **Over-reliance on AI** | Numbers are deterministic; commentary is rule-based; LLM path disabled and consent-gated; confidential PDFs never sent to an external AI without explicit consent. | Product and security owners |
| **Methodology drift** | Thresholds in one configuration; methodology documented and tested; changes go through reviewed pull requests. | Credit policy, engine owner |
| **Secrets leakage** | API keys only in a local `.env` file excluded from Git; `.env.example` lists names only. | All |

### 6.3 Responsible use of AI

AI is used where it adds value and where errors can be caught: writing and testing code, and potentially explaining results. It is not used where errors would be silent: producing financial figures or credit decisions. The planned LLM commentary would receive only the computed ratios and alerts, would be labelled as AI-generated, and would require the user's consent each session.

---

## 7. SDG 9 contribution

UN Sustainable Development Goal 9 calls for resilient infrastructure, inclusive industrialisation and innovation. Target 9.3 is about increasing access to financial services, including affordable credit, for small-scale enterprises. Financial software is part of that infrastructure: credit screens are what lenders run on.

**SolvIQ's contribution is modest and indirect, and we state it as such:**

- **Accessible analysis.** A small lender without a data-terminal licence can produce a structured, traceable first-pass screen from free public data or from confirmed borrower statements.
- **More reliable reporting.** Provenance, explicit missing values and reconciliation against filings make errors visible instead of silent.
- **Transparency built on public data.** The method, thresholds and code are open to inspection; the report carries sources and limits with it.
- **Resilience.** The core runs without any paid or third-party AI service, and the SEC client separates outages from missing data.

**Limits:** the MVP screens SEC registrants, mostly large companies, while the small-firm borrowers that Target 9.3 is about usually have no public filings. For them, SolvIQ depends on the PDF and manual routes. We have not measured any change in lending access or outcomes, and claim no environmental benefit. Potential pilot indicators are analyst onboarding time, the share of cases with traceable core figures, and the share of unavailable ratios correctly disclosed.

---

## 8. Business model and next steps

### 8.1 Revenue model (illustrative)

B2B software subscription. **All prices are illustrative hypotheses to be tested in buyer interviews and the pilot:**

| Plan | Price | Annual |
|---|---|---|
| Professional | USD 99 per analyst per month | USD 1,188 per seat |
| Team (5 seats) | USD 495 per month | USD 5,940 |
| Enterprise | Negotiated (deployment, security, support) | — |

**Value check (estimate):** at the BLS median wage of USD 38.18 per hour (Section 2.3), one seat at USD 1,188 per year pays for itself if it saves about **31 hours of analyst time per year** (1,188 ÷ 38.18 ≈ 31), or about 2.6 hours per month. The pilot measures whether that happens.

### 8.2 Rough costs

| Cost driver | Assessment |
|---|---|
| **Data** | SEC EDGAR APIs are free; no paid data is required for the public route. |
| **Infrastructure** | A small web application; cost scales with concurrent users, hosting and monitoring. To be estimated in the pilot. |
| **Data maintenance** | Companies change XBRL tags (Amazon's capex, Tesla's debt). Tag coverage and the reconciliation need regular upkeep, which is the main recurring engineering cost. |
| **Support and onboarding** | Per desk: an onboarding case, documentation, incident handling. |
| **Governance** | Security review, permissions, audit logging and acceptance testing, required before private data is used. |

We have not priced these yet. A cost estimate per desk is a pilot deliverable.

### 8.3 Go-to-market

1. **Sponsor-led pilot** on reproducible public cases with one desk (6–8 weeks).
2. **Private inputs** only once the sponsor's data handling, access and retention rules are in place.
3. **Pilot close-out:** measured time, traceability and correction results, and a go / no-go on a paid Team plan.

### 8.4 Roadmap: what we would build after the MVP

| Phase | Build | Evidence behind it |
|---|---|---|
| **1. Hardening** (pilot) | Wider XBRL tag coverage with a cross-check for each new fallback; refresh the reconciliation each release; audit trail for analyst corrections. | 6 of 12 test companies returned "Insufficient Data" because of unmapped or unreported inputs. |
| **2. Partial score** | A clearly labelled "Partial score: X of Y" when one factor cannot be scored, plus an explicit rule for companies with zero debt and no interest expense. Designed and documented, not yet built. | Apple and Nike are blocked by one or two inputs. |
| **3. Analyst depth** | Industry-specific thresholds; peer benchmarking; multi-year stress; LLM commentary behind a consent flag. | Thresholds are illustrative and the same for all sectors today. |
| **4. Scale** | OCR for scanned PDFs, other public data sources (non-U.S. filers), integration with lenders' credit systems. | The MVP covers SEC filers only. |

---

## Appendix A: Methodology summary

Full detail: `docs/methodology.md`.

- **15 ratios:** current ratio, cash ratio, working capital, total debt, debt/equity, debt/assets, net debt, net debt/EBITDA, operating margin, net profit margin, return on assets, interest coverage, free cash flow, FCF margin, revenue growth. Each returns *valid*, *unavailable* (missing input) or *undefined* (not meaningful, e.g. negative equity), with an explanation.
- **Score:** latest fiscal year only; 5 factors; bands at 100 / 75 / 50 / 25 / 0% (cash flow has no 25% band; leverage averages its two ratios); a value on a boundary scores the better band; any unscored factor gives "Insufficient Data".
- **Alerts:** liquidity, leverage, negative equity, coverage, profitability, cash flow, two-year revenue decline, and data quality (12 key inputs), each with low, medium or high severity.
- **Stress scenario:** percentage shocks to revenue, EBIT, debt and interest expense on a copy of the latest year; stressed values marked *derived*; the page is labelled "Illustrative Stress Scenario — Not Reported Financials".

**Worked example (SYNTHETIC demonstration company, FY2024, USD millions):**

| Factor | Calculation | Points |
|---|---|---|
| Liquidity | 4,800 / 2,600 = 1.85x | 15 / 20 |
| Leverage | D/E 0.59x (75%) and ND/EBITDA 0.94x (100%), average 87.5% | 21.875 / 25 |
| Profitability | 1,350 / 9,000 = 15.0% | 20 / 20 |
| Coverage | 1,350 / 150 = 9.0x | 20 / 20 |
| Cash flow | (1,500 − 600) / 9,000 = 10.0% | 15 / 15 |
| **Total** | | **91.875: Lower Indicative Financial Risk** |

Stress presets on the same company: EBIT −20% → 78.75; Revenue −10% and EBIT −25% → 78.75; Debt +30% → 88.75.

## Appendix B: Evidence log

| Check | Result | Where |
|---|---|---|
| Automated tests | 847 passed, 0 failed (2 live tests skipped by default) | `tests/` |
| Reconciliation to 10-K filings | 20 / 20 MATCH (Microsoft and Apple) | `docs/reconciliation.md`, `scripts/reconcile.py` |
| Acceptance tests | Documented manual and numeric checks | `docs/acceptance-tests.md` |
| Real-company runs | Section 3.3 | Live app, 28–29 Nov 2026 |
| AI use | Tools, workflow, AI errors caught, verification | `AI-USAGE.md` |

## Appendix C: Assumptions

- Fiscal year = the calendar year in which the fiscal period ends.
- Amounts stored in full currency units; the reporting currency is never converted.
- Capex and interest expense stored as positive amounts; losses negative.
- Total debt = short-term + long-term debt, only when both are known; leases are not counted twice.
- Illustrative prices, market shares and seat counts in Sections 4 and 8 are team estimates, not market data.

## References

- Federal Deposit Insurance Corporation. *FDIC-Insured Institutions Reported Return on Assets of 1.28 Percent and Net Income of $84.8 Billion in Third Quarter 2026* (Quarterly Banking Profile, Q3 2026), 24 November 2026. https://www.fdic.gov/news/press-releases/2026/fdic-insured-institutions-reported-return-assets-128-percent-and-net
- U.S. Bureau of Labor Statistics. *Occupational Employment and Wages, May 2023: 13-2041 Credit Analysts.* https://www.bls.gov/oes/2023/may/oes132041.htm
- U.S. Bureau of Labor Statistics. *May 2023 National Industry-Specific Occupational Employment and Wage Estimates, NAICS 522000 – Credit Intermediation and Related Activities.* https://www.bls.gov/oes/2023/may/naics3_522000.htm
- U.S. Securities and Exchange Commission. *EDGAR Application Programming Interfaces.* https://www.sec.gov/search-filings/edgar-application-programming-interfaces
- Microsoft Corporation. *Form 10-K for the fiscal year ended 30 June 2026* (accession 0001193125-26-323660), via SEC EDGAR.
- Apple Inc. *Form 10-K for fiscal year 2026* (accession 0000320193-26-000026), via SEC EDGAR.
- United Nations Department of Economic and Social Affairs. *Goal 9.* https://sdgs.un.org/goals/goal9
- EDHEC Business School. *Programming and AI for Corporate Finance: Final project brief*, 2026–2027.
