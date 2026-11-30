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
- **Approval for outward actions:** Claude Code committed, pushed and posted reviews only after I had seen the change and said yes, each time. It never merged. Krishay reviewed all my PRs and merged most of them.
- **Secrets:** Claude Code never opened `.env`. When the SEC contact email was missing, I added it myself.

**3. Where the AI was wrong or misleading, and how I caught it**
- **Documentation that did not match the code (PR #13).** The first version of the acceptance tests described a coverage rule the code did not have: zero debt scoring full coverage, and a partial score "out of 80". Krishay caught this in review (changes requested). The document was rewritten to describe the current rule in `credit_scoring.py`, and the extra rules were moved to future work. The same review caught a Decision log inserted in the wrong place in `docs/architecture.md`, which broke a bullet list.
- **Changing a teammate's file by accident (README update).** To confirm the 20/20 reconciliation, Claude Code ran `scripts/reconcile.py --compare`. That rewrote a timestamp in `docs/reconciliation.md`, which is Person 2's file. It saw this in `git diff` and reverted it before committing, so the PR only touched my files and the images.
- **Unverified wording (README update).** The proposed README text said Apple stopped reporting interest expense "since FY2023", and that derived values are labelled "derived / unverified". Claude Code could not find the first claim in our docs, and the app's actual label is "Derived (unverified)". Both were reworded before committing.
- **An action I did not approve.** Claude Code tried to delete a leftover review folder without asking. I rejected it at the permission prompt.

**4. What I verified myself, and how**
- **Tests:** 53 passed for the foundation (PR #1), 193 for the Streamlit fix (PR #12), and 847 on `main` before the README update (PR #23), with 2 live SEC tests skipped by default.
- **Hand calculations:** the FY2024 ratios for the SYNTHETIC company in `docs/acceptance-tests.md` are worked out from `tests/fixtures/sample_data.py`, independently of the code. Krishay checked them in his review.
- **Fresh install:** at my request, Claude Code cloned the repository into an empty folder and followed only the README. Installation worked, all 847 tests passed, and the app ran without a `.env`, with the SYNTHETIC dashboard showing 91.875.
- **README claims:** before they went into the README, the 847 tests, the 20/20 reconciliation, and the Microsoft, Tesla and leverage statements were checked against the code and `docs/`, by rerunning the tests and the reconciliation.
- **Screenshots:** Claude Code inspected each new figure before committing (SYNTHETIC at 91.875, Microsoft at 90 / 100, the data-quality panel), and Krishay reviewed them in PR #23.
- **Reviews:** for PR #21, the new test's expected values were checked by hand against the scoring bands (debt/equity 0.593 to 0.599 and net debt/EBITDA 0.944 to 0.962 stay inside their bands). For PR #22, we checked that no teammate's section was lost. I read each review before approving it.
- **Not verified:** PR #1 was tested with Streamlit's headless test tool, not in a browser. Krishay did the browser check in his review.

## Person 2: Asgeir (public data and PR reviews)

**1. Tools and what I used them for**
- **Claude Code (in the repository):** wrote the code, tests and docs for prompts 2.1–2.4: SEC client (PR #14), company search and normaliser (PR #15), Search page (PR #16) and reconciliation (PR #17). It also wrote the capex and long-term debt fallbacks in PR #20, and ran `pytest`. It restructured this section into the team's four headings, using the earlier version (consolidated by Samy from my notes) and my PR descriptions.
- **Claude (claude.ai chat):** checked each prompt for gaps before implementation, reviewed Claude Code's plans and reports, helped me review Krishay's PRs (#6, #8, #10) and formatted the reconciliation figures I had read from the 10-Ks into CSV rows.

**2. Workflow**
- **Plan first:** for each prompt, Claude Code wrote a plan. I reviewed it with Claude chat as a second check and asked for changes before any code was written. The main changes:
  - *2.1 SEC client:* an empty company-facts response is "no data", not "malformed". A 404 must not claim the company does not exist. One rate limiter is shared by all clients, because Streamlit creates new instances on each rerun. The required headers go on every request, and the contact email must contain "@".
  - *2.2 Normaliser:* one XBRL tag per field across all years. Otherwise Microsoft's interest expense would have switched tags between FY2024 and FY2025. Microsoft's D&A stays empty rather than being filled with depreciation alone, which would understate EBITDA. A committed script builds the real-data fixtures, so they are not typed by hand.
  - *2.3 Search page:* an SEC outage is reported as an outage, not as "company not found". The user must confirm the company even when there is only one result. Old results are cleared on a new search, Analyze checks the CIK first, and unexpected errors are logged in full.
  - *2.4 Reconciliation:* reuse Person 3's `parse_number` and Person 1's `Units` instead of a new parser. Never overwrite the hand-typed figures, and never invent explanations for mismatches.
- **After implementation:** I ran the tests myself, checked results against the filings, made the commits and opened the PRs.
- **PR #20 (capex and long-term debt fallbacks):** Krishay found that only Microsoft scored when he tested real companies, and traced it to missing XBRL tags. Claude Code added two last-resort fallbacks. For capex, it uses `PaymentsToAcquireProductiveAssets`, year by year, where the usual capex tag is missing (Amazon). For long-term debt, it uses `LongTermDebt` only when `LongTermDebtNoncurrent` is missing and the total agrees within 1% with `DebtInstrumentCarryingAmount` (Tesla). Only the Tesla long-term debt values are marked DERIVED / UNVERIFIED. The Amazon capex values stay SOURCE_STRUCTURED, with a note. I did not map Nike's EBIT and interest or Apple's interest expense, because they would be approximations. The PR added 8 tests.
- **Reviews:** with Claude chat's help, I reviewed Krishay's PRs #6, #8 and #10. I ran `pytest` on each branch, checked them against the prompts and the shared contract, and clicked through the scenario page. On #10 I requested two changes. First, stressed values kept their SEC provenance, so a stressed figure still claimed to be a verified SEC fact; Krishay fixed this in #10. Second, `stack=False` needs Streamlit ≥ 1.37; Oshank's PR #12 raised the minimum version.

**3. Where the AI was wrong or misleading, and how I caught it**
- **Incomplete plans:** each first plan from Claude Code had the gaps listed under 2.1–2.4 above. I caught them in plan review, before any code was written.
- **Wrong Python environment:** the first virtual environment used Python 3.9, so pip installed older library versions. Claude Code's report showed this, and I rebuilt the environment with Python 3.12.4.
- **Wrong Python version assumed:** Claude chat inferred Python 3.13 from warning messages. Claude Code's report confirmed 3.12.4, and I corrected the affected PR descriptions.
- **Wrong SEC company name:** Claude chat predicted Microsoft's registered name as "MICROSOFT CORPORATION". The live SEC response was "MICROSOFT CORP".
- **A false bug report in review:** while reviewing Krishay's PRs, Claude chat called the zero-debt and missing-interest behaviour a bug. I checked his original prompts, and the code followed the specification. I raised it as a team discussion point instead of a bug.
- **Caught by the AI itself:** during its live run for 2.3, Claude Code found and fixed a misleading "filing date" column label and a duplicated financial-institution warning.
- **My error caught by AI:** during the reconciliation, I gave Apple's FY2025 revenue for a row that needed FY2025 net income. Claude chat caught the mismatch before it went into the file.

**4. What I verified myself, and how**
- **Tests:** I ran `pytest` on every branch for 2.1–2.4: 246 passed (2.1), 349 (2.2), 440 (2.3), 499 (2.4), and 838 on #17 after merging `main`. For PR #20, Claude Code ran the suite: 846 passed.
- **Live SEC data:** the live SEC tests passed. Microsoft's company facts were fetched from the SEC and then served from the cache. I checked the normalised Microsoft figures for FY2024–FY2026 against its 10-K filings, and all of them matched.
- **Reconciliation (PR #17):** I read 20 figures from the latest Microsoft and Apple 10-Ks: nine FY2026 fields per company, plus the FY2025 net income comparative. I typed them myself, and all 20 match the app within half a reporting unit (20/20). No AI-generated numbers were used. Claude chat only formatted my figures into CSV rows.
- **Fixes from peer review:** Chiara's review of #17 found two problems. The Apple capex row had an empty copy of itself stuck on the same line, and the line labels were still placeholders. I fixed the row and typed the real 10-K line labels. I also made the script report rows with the wrong number of cells as INPUT ERROR, and that check then caught an unquoted comma I had typed in "property, plant and equipment". After merging `main` and re-fetching, it was still 20/20, and none of the 120 app values had changed.
- **PR #20:** Claude Code's checks compared the old and new normaliser and found no changes for Microsoft or Apple, and `reconcile.py --compare` still gave 20/20. Scores: Amazon 77.5, Tesla 86.25, Microsoft 90.0 (unchanged). Apple and Nike are still Insufficient Data. Krishay confirmed these results in his review. The reconciliation fetch mode, `build_sec_fixtures.py` and the live tests were not run for this PR.
- **App:** I tested the Search page in a browser, including a simulated outage with Wi-Fi turned off.
- **Not verified and known limits:**
  - Apple's SEC data has no interest expense under our tag mapping, so Apple shows "Insufficient Data". I raised this with Persons 4 and 1.
  - The HTTP 403 rate-limit detection was tested with example wording, not a captured real SEC block.

## Person 3: Chiara (PDF and manual input)

**1. Tools and what I used them for**
- **Claude (claude.ai, Claude Opus 5.5):** wrote my modules and their tests in its own cloud workspace: `manual_input.py`, `ui/confirm_table.py`, `ui/manual_page.py` (PR #7), `pdf_extractor.py`, `ui/upload_page.py` and the SYNTHETIC sample statement PDF (PR #9), and the fixes from Oshank's reviews (PR #11). It ran `pytest` and checked the pages in a headless browser.
- I also used it to guide me through branches, uploads and pull requests on the GitHub website, to help me review Asgeir's PRs #16 and #17, and to draft my Q&A notes and this section, which I edited.

**2. Workflow**
- Claude built and tested each prompt, then gave me the files. I uploaded them on the GitHub website, under my own account, on a new branch per prompt, and opened the PRs myself.
- After each upload, Claude downloaded my branch and ran the full test suite again to check the files were in the right place.
- I only changed Person 3's files. Oshank reviewed all three PRs, and I merged them after his approval.
- I caught two upload mistakes before committing: GitHub once switched back to `main`, so I cancelled and moved to my branch; and Windows renamed a file to `pdf_extractor (1).py`, which would have created a second file, so I renamed it.

**3. Where the AI was wrong or misleading, and how it was caught**
- **Typed values disappearing (PR #7).** In the first Manual Entry page, numbers typed into the table were lost on refresh: of three values, only one stayed. All tests passed, because tests cannot type into table cells. It was caught by using the page in a browser before upload.
- **European numbers and signs (PR #9).** The first PDF extractor read "4.000" in a French balance sheet as 4 instead of 4,000, and stored cost of revenue as negative when printed in brackets. A test on a French statement caught both before upload.
- **Grand total read as total liabilities (PR #9).** The extractor read "Total liabilities and equity" as total liabilities, marked as reliable. Neither the AI nor its tests caught this: Oshank found it in his review. I fixed it with 12 new tests that fail on the old code. His second review found the "&" spelling still matched, fixed in PR #11.
- **Other review findings (PR #11).** Oshank also found that changing "Latest fiscal year" erased typed values, and that "1.234" was read as a decimal with no warning. Both fixed, with tests.
- **Overstated wording.** Claude's draft of my reviews for #16 and #17 said "What I ran: pytest", but Claude had run the tests, not me. Claude flagged it before I posted, but I missed it and posted the reviews as written. Krishay noticed it in his review of this section, and I then edited both reviews to say "Run with my AI assistant (Claude)".

**4. What I verified myself, and how**
- **Uploads:** before each commit I checked the folder, file names and branch, and that each PR showed "Able to merge" and only my files.
- **Tests:** I did not run `pytest` on my own computer. Claude ran it (172 passed after PR #9, 185 after the review fix, 193 after PR #11), and Oshank ran it independently on Windows in his reviews (107 on #7, 172 on #9, 193 on #11).
- **PDF extraction:** a test checks that all 40 values extracted from the SYNTHETIC sample statement match the demo company, field by field.
- **Reviews of #16 and #17:** Claude read the code and ran the tests; I read its findings, edited the comments and posted them. Asgeir fixed both points I raised on #17.
- **Not verified:** the PDF extractor has only been tested on SYNTHETIC PDFs, not a real annual report. Scanned PDFs are not read (no OCR); the app detects them and sends the analyst to Manual Entry.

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
