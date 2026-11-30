# SolvIQ | Nine-minute presentation

Slides: docs/slides.pdf. Editable source: docs/slides.pptx.

## Run of show

| # | Slide | Speaker | Time | Key points |
|---|---|---|---|---|
| 1 | Title and team | Asgeir | 0:15 | SolvIQ = traceable first-pass credit screen; 5 roles; "illustrative screening score, not a credit rating" |
| 2 | Problem | Asgeir | 0:45 | 6 manual steps; time, silent errors, review effort; USD 38.18/h median wage (BLS 13-2041, May 2023); hours per screen not yet measured, the pilot measures it |
| 3 | Solution | Samy | 0:30 | Search → confirm → collect → analyse → stress → report; PDF/manual fallback; every number keeps its source; MSFT FY2026 90.0 |
| 4 | Live demo | Krishay | 3:00 | MSFT search and confirm → 90.0 → score breakdown → ratio formula and source → stress EBIT −20% stays 90.0 (bands, big buffers) → AT&T 62.5 → 59.375, Moderate → Elevated (leverage factor moves) → report |
| 5 | Evidence | Oshank | 0:40 | 847 tests pass offline (2 live SEC tests skipped by default); 20/20 reconciliation vs MSFT and AAPL 10-Ks (Asgeir's work); data-quality panel; missing is never zero |
| 6 | Honest limits | Chiara | 0:35 | Apple and Nike Insufficient Data and why; weights never redistributed; 5 of 12 fully scored (6 Insufficient Data, 1 not found); PDF/manual route; thresholds illustrative, not back-tested |
| 7 | AI: where yes, where no | Samy | 0:35 | AI built and checked the product (Claude Code, Claude, ChatGPT, Codex), reviewed by people, errors in AI-USAGE.md; numbers deterministic, commentary rule-based; LLM designed with consent flag, not enabled |
| 8 | Organisation and SDG 9 | Oshank | 1:45 | Analyst / reviewer / credit policy roles change; rule-based escalation, the screen never decides; SDG 9.3 contribution indirect; small firms rely on PDF route; no lending outcome measured |
| 9 | Business model and ask | Krishay | 0:50 | USD 99/seat/month (USD 1,188/yr), Team USD 495/month, illustrative; ≈31 h/yr pays for a seat; 4,205 FDIC institutions, 43,330 analysts; no customers claimed; ask = 6–8 week pilot with one desk; roadmap |

Total about 9:00, then 4 min Q&A.

**If we run over 8 minutes:** cut slide 8 to 1:15 and the demo to 2:45.

## Live demonstration checklist

1. Open a prepared application tab. Confirm the SEC path and filings can be reached. Run MSFT and AT&T once before the presentation so SEC responses are cached.
2. Demo order (slide 4): MSFT search and confirm → 90.0 → score breakdown → ratio formula and source → stress EBIT −20% stays 90.0 → AT&T 62.5 → 59.375, Moderate → Elevated → report.
3. Rehearse a no-coverage case and an unavailable-service case separately. Confirm manual or PDF fallback and a corrected value.
4. Open an available ratio, an unavailable ratio if present, score factors and source details. Open commentary and download HTML. Check the exported value matches the screen.
5. Where a step remains unavailable on presentation day, state the limitation and show the closest verified alternative. Distinguish public and synthetic evidence on screen.
6. Rehearse at about nine minutes with all five speakers and reserve four minutes for questions.

## Demo fallback

1. Live demo.
2. If live fails: recorded video (silent, narrated live by Krishay).
3. If the video fails: SYNTHETIC demo company (91.875 → 78.75 under EBIT −20%), labelled as synthetic on screen.

Before the presentation, run MSFT and AT&T once so SEC responses are cached. Keep a local copy of the video and of the HTML report, and test playback on a second machine. If live SEC access fails, say so explicitly before switching to the fallback.

## Q&A answers (agreed)

| Owner | Question | Answer |
| --- | --- | --- |
| Samy | "Powered by AI" but LLM off? | AI built and checked the product; numbers are deterministic by design; commentary is rule-based; LLM path designed with a consent flag, not enabled. |
| Chiara | Insufficient Data? | The app never guesses; if any of the five factors is missing there is no total and weights are never redistributed; a partial score is on the roadmap. |
| Krishay | MSFT not moving under stress? | The score uses bands and Microsoft has large buffers; AT&T shows the movement. |
| Krishay | Is it a credit rating? | No: an illustrative screening score, not a rating, PD or lending decision, and not back-tested. |

## Other likely questions

| Owner | Likely question | Suggested answer |
| --- | --- | --- |
| Oshank | How do pages share data and handle a company change? | “The confirmed statements are stored through shared state helpers. Changing the confirmed company invalidates the stored analysis so the dashboard can request fresh results.” |
| Oshank | What did you test independently? | “I would show the actual acceptance record and distinguish local tests from live data checks. I would report any test that could not be run.” |
| Asgeir | How do you validate a real filing number? | “Match the issuer, report date, filing reference, XBRL tag and currency units. Compare the extracted amount to the source before validating any derived metric.” |
| Asgeir | What happens when EDGAR fails? | “An outage indicates a retrieval problem. The UI distinguishes it from lack of supported statements and offers fallback routes.” |
| Chiara | How do you deal with conflicting PDF values? | “Ambiguous values require analyst confirmation. Scanned or unusable statements can be routed to manual entry.” |
| Chiara | Does a blank cell become a zero? | “It stays missing. A typed zero has a different financial meaning and is preserved.” |
| Krishay | What if current liabilities are zero? | “A zero denominator makes the current ratio undefined, so the engine supplies that status and reason. A missing input produces an unavailable result.” |
| Samy | Where does a value on the chart come from? | “The dashboard reads confirmed values and engine outputs. It rescales currency into millions and decimal margins into percentages for display.” |
| Samy | How do you control unsupported AI claims? | “This release generates commentary locally using fixed rules and actual validated results. An unavailable ratio produces a reason and is carried into the missing-information list.” |
| Samy | How do you prevent injection in the report? | “All dynamic text is HTML-escaped. The report uses inline CSS and needs no external assets. Tests cover hostile company names and source labels.” |
| Samy | What impact on SDG 9 can you defend? | “A smaller team can evaluate a traceable workflow using free public data where available. The contribution is indirect. We would measure traceability and review effort in a pilot. No lending outcome has been measured.” |
