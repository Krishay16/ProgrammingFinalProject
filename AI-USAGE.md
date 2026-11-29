# AI usage and verification

## Team-level summary

- **Tools:** Claude Code (in VS Code) for writing code, tests and docs; Claude (claude.ai) for planning, PR reviews and drafting documents. ChatGPT and Codex (Samy; see his section).
- **Shared rules for AI output (from our team contract):**
  - AI never invents financial data, test results or citations.
  - A missing value is `None`, never 0.
  - AI may only edit files owned by the member using it.
  - AI does not commit or push: each member reviews the diff, runs `pytest`, then commits and pushes from their own machine.
  - Every pull request is reviewed by another member, who pulls the branch, runs the tests and tries the page.
- **What AI does in the product:** nothing in the numbers. Ratios, score, alerts and stress scenario are deterministic code. The commentary is a rule-based template. An optional LLM path is designed but not enabled, and would require explicit user consent.

## Team workflow

The team uses a shared data contract, one branch and pull request per prompt, fixture-based tests and review by teammates. Record the exact tool, material prompts, corrections, tests, reconciliations and manual checks actually performed. Reviewed test output and filing reconciliation should be attributed to the person who performed the work.

## Person 1: Oshank (foundation and documentation)

**1. Tools and what I used them for**
- **Claude Code in VS Code** (Claude Sonnet 5.5 for the foundation on 24 November, Claude Opus 5.5 from 27 November, as shown in the commit trailers). It wrote the foundation in PR #1: folder layout, the shared data model (`src/models.py`), config, session state, data validation, the app shell and theme, the SYNTHETIC fixtures, the README and `docs/architecture.md`. It also wrote `docs/acceptance-tests.md` (PR #13), the Streamlit version fix (PR #12) and the README update with new screenshots (PR #23).
- **Reviews:** I used Claude Code to review teammates' pull requests (#21, #22). It read the diff, ran `pytest` on the branch and checked claims against the code.
- **Screenshots:** for the business-plan figures, Claude Code drove a headless browser (Playwright, installed in a temporary environment, not in the project) to capture the dashboard at a fixed width.

**2. Workflow**
- **Plan first:** Claude Code proposed a plan for each prompt and only wrote code after I approved it.
- **My files only:** it was told to edit only Person 1's files. When it found a problem in a teammate's file, it wrote a message for me to send instead of fixing it.
- **Approval for outward actions:** Claude Code committed, pushed and posted reviews only after I had seen the change and said yes, each time. It never merged. Every one of my PRs was reviewed and merged by Krishay.
- **Secrets:** Claude Code never opened `.env`. When the SEC contact email was missing, I added it myself.

**3. Where the AI was wrong or misleading, and how I caught it**
- **Documentation that did not match the code (PR #13).** The first version of the acceptance tests described a coverage rule the code did not have: zero debt scoring full coverage, and a partial score "out of 80". Krishay caught this in review (changes requested). The document was rewritten to describe the current rule in `credit_scoring.py`, and the extra rules were moved to future work. The same review caught a Decision log inserted in the wrong place in `docs/architecture.md`, which broke a bullet list.
- **Changing a teammate's file by accident (README update).** To confirm the 20/20 reconciliation, Claude Code ran `scripts/reconcile.py --compare`. That rewrote a timestamp in `docs/reconciliation.md`, which is Person 2's file. It saw this in `git diff` and reverted it before committing, so the PR only touched my files and the images.
- **Unverified wording (README update).** The proposed README text said Apple stopped reporting interest expense "since FY2023", and that derived values are labelled "derived / unverified". Claude Code could not find the first claim in our docs, and the app's actual label is "Derived (unverified)". Both were reworded before committing.
- **An action I did not approve.** Claude Code tried to delete a leftover review folder without asking. I rejected it at the permission prompt.

**4. What I verified myself, and how**
- **Tests:** 53 passed for the foundation (PR #1), 193 for the Streamlit fix (PR #12), and 847 on `main` before the README update (PR #23), with 2 live SEC tests skipped by default.
- **Hand calculations:** the FY2024 ratios for the SYNTHETIC company in `docs/acceptance-tests.md` are worked out from `tests/fixtures/sample_data.py`, independently of the code. Krishay checked all eight in his review.
- **Fresh install:** at my request, Claude Code cloned the repository into an empty folder and followed only the README. Installation worked, all 847 tests passed, and the app ran without a `.env`, with the SYNTHETIC dashboard showing 91.875.
- **README claims:** before they went into the README, the 847 tests, the 20/20 reconciliation, and the Microsoft, Tesla and leverage statements were checked against the code and `docs/`, by rerunning the tests and the reconciliation.
- **Screenshots:** Claude Code inspected each new figure before committing (SYNTHETIC at 91.875, Microsoft at 90 / 100, the data-quality panel), and Krishay reviewed them in PR #23.
- **Reviews:** for PR #21, the new test's expected values were checked by hand against the scoring bands (debt/equity 0.593 to 0.599 and net debt/EBITDA 0.944 to 0.962 stay inside their bands). For PR #22, we checked that no teammate's section was lost. I read each review before approving it.
- **Not verified:** PR #1 was tested with Streamlit's headless test tool, not in a browser. Krishay did the browser check in his review.

## Person 2: Asgeir (Public Data and PR Reviews)

### Tools used

- **Claude Code:** Used within the repository to write code, tests and documentation for prompts 2.1–2.4, and to execute automated tests.
- **Claude (chat):** Used separately to:
  - Review each prompt and identify gaps before implementation.
  - Review Claude Code's plans and development reports.
  - Assist with reviewing Person 4's pull requests (#6, #8 and #10).
  - Format manually collected reconciliation figures into CSV rows.

### How the AI was used

For each prompt, Claude Code first produced an implementation plan. Asgeir reviewed the plan with assistance from Claude chat and requested changes before any code was written.

After implementation, Asgeir independently ran the tests, checked results against real financial sources, created commits and opened pull requests himself.

### Corrections required before implementation

#### 2.1 SEC Client

- An empty company facts response must be classified as "no data" rather than "malformed".
- HTTP 404 error messages must not incorrectly claim that the company does not exist.
- Rate limiting must be shared across all clients because Streamlit creates new instances on each rerun.
- Required HTTP headers must be included in every request.
- The contact email must be validated for the presence of an "@" character.

#### 2.2 Financial Data Normalizer

- A consistent XBRL tag must be used for each financial field across reporting years. Otherwise, Microsoft's interest expense would have switched tags between FY2024 and FY2025.
- Microsoft's depreciation and amortisation (D&A) must remain empty rather than being populated using depreciation alone, which would underestimate EBITDA.
- A committed script must generate the real financial fixtures to demonstrate that the figures were not manually fabricated.

#### 2.3 Company Search Page

- SEC service outages must be explicitly reported as outages rather than incorrectly displaying "company not found".
- Company confirmation is required even when only one search result is returned.
- Previous results must be cleared when a new search is initiated.
- The Analyze action must validate the CIK first.
- Unexpected errors must be logged in full.

#### 2.4 Financial Reconciliation

- Reuse Person 3's parse_number function and Person 1's Units model rather than introducing a separate parser.
- Never overwrite manually entered financial figures.
- Never invent explanations for discrepancies between financial sources.

### Personal verification by Asgeir

#### Automated testing

Asgeir independently ran pytest on every development branch.

| Development stage | Tests passed |
|---|---:|
| 2.1 SEC Client | 246 |
| 2.2 Financial Data Normalizer | 349 |
| 2.3 Company Search Page | 440 |
| 2.4 Financial Reconciliation | 499 |

#### Live SEC verification

- Live SEC tests passed.
- Microsoft's company facts were successfully retrieved from the SEC and subsequently served from the cache.
- Normalized Microsoft financial figures for FY2024–FY2026 were checked against Microsoft's official 10-K filings. All checked figures matched.

#### Application verification

Asgeir manually tested the Search page in a web browser, including a simulated connectivity outage by disabling Wi-Fi.

#### Financial reconciliation

Asgeir independently read 20 financial figures from the official Microsoft and Apple 10-K filings, covering FY2026 and one FY2025 comparative figure for each company.

- Figures checked: 20.
- Matching figures: 20.
- Reconciliation success rate: 100% (20/20).
- No AI-generated financial numbers were used.

Claude chat was used only to format the manually collected figures into CSV rows.

### AI mistakes and how they were caught

1. **Incomplete implementation plans:** Claude Code's initial plans contained the gaps described in tasks 2.1–2.4. These were identified and corrected during human plan review before implementation.

2. **Incorrect Python environment:** The initial virtual environment used Python 3.9, resulting in pip installing older library versions. Claude Code's development report revealed the issue. Asgeir rebuilt the virtual environment using Python 3.12.4.

3. **Incorrect Python version assumption:** Claude chat incorrectly inferred that Python 3.13 was being used based on warning messages. Claude Code's report confirmed Python 3.12.4, and Asgeir corrected the affected pull request descriptions.

4. **Incorrect SEC company name prediction:** Claude chat predicted Microsoft's registered SEC name as "MICROSOFT CORPORATION". The live SEC request returned "MICROSOFT CORP".

5. **Incorrect identification of a financial engine bug:** During the review of Person 4's pull requests, Claude chat initially classified the zero-debt and missing-interest behaviour as a bug. After checking Person 4's original prompts, Asgeir established that the implementation followed the specification. The issue was therefore raised as a team discussion point rather than reported as a confirmed bug.

6. **Misleading interface labels and duplicated warnings:** During its live run for task 2.3, Claude Code identified and corrected a misleading "filing date" column label and a duplicated financial-institution warning.

### Human error caught by AI

During manual financial reconciliation, Asgeir accidentally supplied Apple's FY2025 revenue for a row requiring FY2025 net income.

Claude chat detected the mismatch before the figure was entered into the reconciliation file.

This demonstrates the use of AI as an additional verification mechanism, rather than as a source of financial figures.

### Limitations and unresolved issues

- **Apple interest expense:** Apple's SEC data does not contain interest expense under the current data extraction approach. Consequently, Apple's credit score is classified as "Insufficient Data" under the current scoring rules. This issue was raised with Persons 4 and 1.
- **SEC rate-limit detection:** HTTP 403 rate-limit detection was tested using example response wording rather than a captured real SEC blocking response.

These limitations were explicitly reported rather than hidden or resolved using invented financial data.

### Human oversight and responsibility

Asgeir reviewed AI-generated plans before implementation, independently executed tests, checked financial figures against official SEC filings, reviewed teammates' pull requests, and personally created commits and opened pull requests.

The information in this section was supplied by Asgeir and consolidated into AI-USAGE.md by Samy.

## Person 3: Chiara (PDF and manual input)

**1. Tools and what I used them for**

**2. Workflow**

**3. Where the AI was wrong or misleading, and how I caught it** (at least one)

**4. What I verified myself, and how**

## Person 4: Krishay Agarwal (analysis engine)

**1. Tools and what I used them for**
- **Claude Code in VS Code:** wrote my modules and their tests: `financial_calculations.py` (15 ratios), `credit_scoring.py`, `risk_alerts.py`, `engine.py`, `scenario.py`, `ui/scenario_page.py`, `docs/methodology.md`. I also used it to review teammates' pull requests (#13–#20) and to diagnose problems on real SEC data.
- **Claude (claude.ai):** planned the work, checked Claude Code's plans and reports, drafted review comments and merge descriptions, and drafted the business plan with me.

**2. Workflow**
- For every task, Claude Code first wrote a plan, and I only said "go" after reading it. It was only allowed to run `pytest`, and never to commit or push.
- For reviews, I gave Claude Code a review-only prompt with a checklist (contract, file ownership, tests, numbers). It ran pytest on the branch merged with `main` and reported PASS/CONCERN with quoted lines. I read the report and wrote or edited the review comment myself.
- I used Claude chat as a second check on Claude Code's output, and on my own decisions (e.g. cutting the coverage-rule feature to save time before the deadline).

**3. Where the AI was wrong or misleading, and how it was caught**
- **Stressed values labelled as reported data (PR #10).** The first version of the stress scenario kept the original SEC provenance on stressed values, so a stressed figure could look like a reported one. Asgeir caught this in his review. I fixed it: stressed values are now marked DERIVED and UNVERIFIED with no original text, and a new test checks this.
- **Inaccurate merge description (PR #10).** Claude chat drafted a merge description that left out the interest-expense shock and said the scenario "reruns the engine". In fact it recomputes ratios and the score directly, with no validation or alerts. I asked Claude Code to check every claim against the diff, and it found both errors. I used the corrected text.
- **Review against the wrong branch (PR #13).** A teammate's AI checked a documentation change against an old, already-merged branch of my code. Running the check again against `main` found that the PR still contained the old text. The fixes had not been pushed yet.

**4. What I verified myself, and how**
- **Tests:** full suite passes on `main` (847 passed, 0 failed; 2 live tests skipped by default).
- **Hand checks:** I worked out the SYNTHETIC score by hand (91.875 = 15 + 21.875 + 20 + 20 + 15) and the three stress presets (78.75 / 78.75 / 88.75). They match the tests and `docs/methodology.md`.
- **Real data end to end:** I searched Microsoft, Tesla, Amazon, Apple, Nike and others in the app. When only Microsoft scored, I had Claude Code diagnose why. The cause was missing XBRL tags, not my scoring. That led to Asgeir's tag fixes in PR #20 (Amazon 77.5, Tesla 86.25, Microsoft unchanged at 90.0).
- **Stress scenario on real data:** when the bars did not move for Microsoft, I had the scenario tested on 16 cases. It was working as designed: strong companies stay inside a scoring band. I confirmed the bars move for AT&T and Carnival, and added a caption explaining this (PR reviewed by Oshank).
- **Reconciliation:** I spot-checked one value myself: Microsoft's FY2026 capex in the 10-K ("Additions to property and equipment", USD 115,948 million) matches the reconciliation file and the app.

## Person 5: Samy Hatmi

* **Tool and purpose.** ChatGPT and Codex were used to interpret the assignment, implement the financial dashboard, develop deterministic credit commentary, generate the HTML report, write automated tests and prepare the business plan and supporting documentation.

* **Prompting approach.** I provided the assignment requirements and team prompts, restricted the scope to Person 5 responsibilities, and instructed the AI to preserve shared interfaces, use official test fixtures, protect private financial data and disclose unsuccessful checks.

* **Human verification.** I configured the local Git and Python environment, reviewed file changes, managed branches, created commits and submitted pull requests. I also launched the Streamlit application and manually inspected the synthetic company dashboard, credit screening score and data quality section.

* **AI-generated errors and corrections.** The assistant initially interpreted a message as confirmation of a successful Git push, although authentication was still pending. This was corrected after checking the terminal output. Several indentation errors introduced during AI-assisted code modifications were also identified through testing and corrected.

* **Financial reasoning correction.** An AI-assisted review identified that negative net debt/EBITDA does not necessarily indicate a net cash position when EBITDA is negative. The commentary was corrected to rely on an explicitly negative net debt value instead.

* **Peer review and improvements.** Following Krishay's review comments, I updated score formatting, financial input presentation, alert formatting, EBITDA calculation, deterministic commentary and report generation. These corrections were submitted through PR #18.

* **Testing and validation.** The Person 5 review-fixes branch achieved 19 passing targeted tests and 518 passing tests across the full test suite, with zero failures. The synthetic dashboard displayed a screening score of 91.9/100. Screenshots of the dashboard and data quality section were captured and incorporated into the business plan. Not all manual visual checks were completed.

* **Business plan and numerical verification.** AI assisted in developing an illustrative bottom-up market sizing model, subscription pricing assumptions and a commercial roadmap. The revenue calculations were checked, and hypothetical pricing and adoption assumptions were explicitly distinguished from observed commercial results.

* **Responsible AI use and limitations.** AI-generated code and financial interpretations were subject to review and testing. The application uses deterministic, rule-based financial commentary rather than an active external LLM. No independent real-company financial reconciliation was performed by Person 5, and no predictive accuracy or commercial performance is claimed.

* **Personal accountability.** I remain responsible for the submitted Person 5 deliverables, the accuracy of documented claims and the transparent disclosure of AI assistance and its limitations.
