# feedback-triage - measurements (2026-11-12)

Re-verified 2026-11-17: no dated external claims; lane re-checked.
Tests 32/32 green.

## Tests

- Suite: `tests/test_feedback_triage.py`, 32 tests.
- Result: **32/32 OK, 4 consecutive runs**, about 1.4s per run.
- Every expected value is hand-computed from the sample CSVs or from
  small synthetic CSVs built inside the tests. Nothing is copied from
  the script's own output.

## Fix round (what hand-computation caught)

The first full run had 6 failures, all wrong test expectations. The
script was right in every case:

1. **Keyword order beats the longer word.** "crashes" matched the rule
   "crash", because "crash" comes first in the bug keyword tuple and
   is a substring of "crashes". Fixed the fixture and the priority
   test to expect "crash".
2. **Complaint rule order.** "Please add a refund button, I was
   charged twice" matched "refund", not "charged twice", because
   "refund" comes first in the complaint tuple. Fixed the expectation.
3. **A theme I forgot to count.** The sample's feature theme list
   omitted "notifications": rows 7 and 8 ("SMS reminders...") match
   it through the "remind" keyword inside "reminders". The script
   correctly ranked it among the 2-customer themes. Fixed the expected
   list and the theme CSV row count (10 became 11).
4. **JSON joins themes into a string.** The multi-theme test read
   `rows` from the JSON output, where themes are one
   "notifications; sms reminders" string, not a list. Fixed the
   assertion.
5. **The safety test matched an English word.** Checking for the bare
   substring "requests" flagged the script's own docstring ("feature
   requests"). Fixed the test to check for imports
   ("import requests", "import urllib", "import socket", "http.client",
   "urlopen").
6. **A test row that classified as "other".** "Dark mode please" has
   no feature keyword, so it was not a feature row and did not count
   toward the theme. Reworded the row to "Please add dark mode for
   nights".

Two more fixes after the first green run, both the same lesson:

7. **The trades sample's notifications count.** I hand-counted 2
   distinct customers for notifications; the script said 3. Row 1
   ("Please add SMS reminders before the visit") also matches
   notifications through "remind". Added a dedicated trades-sample
   test class locking the corrected counts (12 rows read, 1 empty
   skipped, 1 duplicate removed, 10 classified; notifications and
   sms reminders 3 distinct each).

## Demo results (hand-verified)

### Sample 1: `samples/feedback.csv` (27 rows, CareBook booking app)

- 27 rows read, 26 classified, 0 empty skipped, 1 duplicate removed
  (row 14 repeats row 1 from the same customer).
- Categories: feature 19, bug 3, praise 1, question 2, complaint 1,
  other 0.
- Feature themes, ranked: dark mode HIGH DEMAND (5 distinct, 5
  mentions, 5 recent); export EMERGING (3, 3, 3); calendar sync,
  notifications, offline mode, pricing, sms reminders (2 each);
  mobile app, reports, search (1 each, mobile app is the "unknown"
  customer).
- Bug themes: calendar sync only (2 distinct, 2 mentions, 2 recent).
- Uncategorized feature requests: 1 ("print appointment slips").
- Full report: `samples/sample_output.md`.

### Sample 2: `samples/feedback-trades.csv` (12 rows, BrightClean
cleaning business, flexible headers)

- 12 rows read, 10 classified, 1 empty skipped, 1 duplicate removed.
- Categories: feature 5, bug 1, praise 2, question 1, complaint 1,
  other 0.
- Feature themes: notifications and sms reminders (3 distinct each),
  payment and pricing (1 each).
- Bug themes: none (the one bug, "booking page crashes", matches no
  theme).
- Full report: `samples/sample_output_trades.md`.

## Files (19)

CHANGELOG.md, LICENSE, README.md, SKILL.md, skill.yaml,
config/themes.json, config/fixtures.json,
docs/triage-guide.md, docs/themes-guide.md, docs/evidence.md,
research-notes.md, review-notes.md, MEASUREMENTS.md,
samples/feedback.csv, samples/feedback-trades.csv,
samples/sample_output.md, samples/sample_output_trades.md,
scripts/feedback_triage.py (421 lines),
tests/test_feedback_triage.py (428 lines, 32 tests).

## Integrity

- `scripts/feedback_triage.py` sha256:
  `c1b4297669814c898871adac4f7ad4a5cb381b4a3b2042eab0e875e4d64c554a`
- Standard library only. No network code: the test suite asserts the
  script source contains no network imports.
- Default run writes nothing (asserted by a test).
- The tool never deletes and never writes unless a flag asks it to.
- The script, the tests and all Markdown files contain no em or en
  dashes (checked=0).

## How it beats the neighbours

The AI feedback tools (ProduckAI, getsift, obsei, feedback-synthesis
MCP, smartpipe) all need a model, and the SaaS boards (Usero, Canny
and friends) need a subscription. The GitHub feedback-triage skills
(civitai, oh-my-hermes) are prompt-only workflows with no code and no
tests. This skill is the one for a plain CSV on a local machine:
deterministic keyword rules and themes, distinct-customer ranking,
dedup, a report plus two CSVs, all tested. The README states the
difference plainly and never claims an empty lane.

## Honest limits (also in the README)

- Keyword rules are not understanding. A row worded outside the
  keyword lists lands in "other".
- Themes come from the config file, not from the data. The skill cannot
  discover a theme nobody defined; unmatched feature requests are
  listed so the owner can see what the config missed.
- English keywords only in v0.1.0.
- The score is a count, not a business judgement. A theme with 5
  customers may still be the wrong thing to build.
- The report quotes the owner's own feedback text. It is an internal
  report, not a public page.
- No demand figures are quoted anywhere. There is no published
  benchmark for how many feature requests a small business gets, and
  the skill does not invent one.
