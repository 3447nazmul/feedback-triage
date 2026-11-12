# feedback-triage - review notes (2026-11-12)

Design decisions locked before the build. The reviewer checks each one
against the script after the build.

## Input

A CSV file. Columns, by header name (case-insensitive, flexible):

- `text` (required; also accepts `message` or `feedback`)
- `customer_id` (optional; also accepts `customer` or `email`)
- `date` (optional; also accepts `created_at`; format YYYY-MM-DD)
- `source` (optional; also accepts `channel`)
- `product` (optional)

Rows with empty text are skipped and counted. Unknown extra columns are
ignored. A missing `text` column is an error, not a guess.

## Classification (ordered rules, first match wins, rule recorded)

Priority order: bug, complaint, feature, praise, question, other.

- **bug**: contains a bug keyword (crash, crashes, crashed, error,
  fails, failed, broken, glitch, freeze, frozen, not loading, won't
  open, won't load, bug, stops working).
- **complaint**: contains a complaint keyword (refund, charged twice,
  double charged, cancel, cancelled, terrible, worst, horrible, scam,
  angry, furious, disgusted, never again, waste of money, rip off,
  unacceptable).
- **feature**: contains a feature keyword (add, please add, would like,
  feature, wish, missing, need, needs, should have, support for, allow
  me to, let me, would be great if, can you add).
- **praise**: contains a praise keyword (love, loves, loved, great,
  excellent, amazing, awesome, fantastic, thank, thanks, perfect,
  brilliant, best, really helpful, lifesaver).
- **question**: text ends with "?" or starts with how/what/when/why/
  can/could/does/do/is/are/will/would + "?".
- **other**: everything else.

The category and the matched keyword are stored on the row. "Would be
great if" is a feature phrase, not praise: feature is checked before
praise.

## Themes

Themes come from `config/themes.json`: a list of {name, keywords}.
A row matches a theme when any keyword appears as a case-insensitive
substring of the text. A row can match several themes. Only feature
rows are themed for the headline ranking; bug rows are grouped by
their own bug theme (same config, same matching) under a separate
section. Unmatched feature rows are listed under "uncategorized" with
their text, so the owner can see what the config missed.

## Scoring and ranking

Per theme:

- **distinct customers**: number of unique non-empty customer_ids.
  Rows with no customer_id count as a single customer called
  "unknown" for that theme.
- **mentions**: total rows in the theme.
- **recent**: distinct customers whose row date is within the last 30
  days of the newest date in the file.
- **top category**: the most common category in the theme (feature
  themes are all feature, so this applies to bug themes).

Ranking: distinct customers desc, mentions desc, name asc.

Demand bands (feature themes only):

- HIGH DEMAND: distinct customers >= 5
- EMERGING: 2-4
- SINGLE VOICE: 1

## Dedup

Rows with the same customer_id AND the same normalized text (lowercase,
punctuation stripped, whitespace collapsed) are counted once. The
skipped duplicates are counted and reported. Rows with no customer_id
are never deduped against each other.

## Report

- Counts: rows read, rows skipped (empty text), duplicates removed,
  rows classified, per-category counts.
- "What to build next": ranked feature themes with band, distinct
  customers, mentions, recent distinct, and up to 2 example quotes
  (verbatim, truncated to 120 chars).
- "What is breaking": ranked bug themes with the same counts.
- "What customers love": praise count and up to 3 quotes.
- "Questions to answer": question count and up to 3 quotes.
- "Complaints": complaint count and up to 3 quotes.
- "Uncategorized feature requests": the unmatched feature rows, up to
  10, with their text.
- The report states the newest date in the file, so "recent" is defined.

## Outputs

- Default: print the Markdown report to stdout. Nothing is written.
- `--out report.md`: save the report.
- `--themes themes.csv`: theme table (theme, band, distinct customers,
  mentions, recent, top category).
- `--rows rows.csv`: one row per classified input row (customer_id,
  date, source, product, category, rule, themes, text).
- `--json`: machine-readable output.

## CLI

`feedback_triage.py <feedback.csv> [--themes-file config/themes.json]
[--out report.md] [--themes themes.csv] [--rows rows.csv] [--json]
[--version]`

Default themes file: the config bundled with the skill.

## Tests (hand-computed expectations, verified before the first run)

- Classification units: every category, the priority order (a row with
  both a bug word and a feature word is bug; a "would be great if"
  row is feature, not praise; a question mark alone makes a question).
- Theme matching: substring, case-insensitive, multi-theme rows, no
  false match on a partial word boundary? (substring is the rule, so a
  keyword inside a longer word DOES match; the test asserts that).
- Ranking: distinct customers primary, mentions tiebreak, name
  tiebreak.
- Dedup: same customer + same text counted once; same text from two
  customers counted twice; no-customer rows never deduped.
- Recent window: 30 days from the newest date in the file; rows without
  a date do not count as recent; a row exactly 30 days old counts.
- Unknown customer: rows with no customer_id count as one "unknown"
  customer per theme.
- Flexible headers: message/feedback, customer/email, created_at,
  channel all accepted; missing text column errors.
- Empty text rows skipped and counted.
- Bands: 5 distinct = HIGH DEMAND, 2 = EMERGING, 1 = SINGLE VOICE.
- CSV outputs: header names and row counts.
- The bundled sample: every theme count hand-computed from the sample
  rows (see the sample table in the test file).
- No network code in the script; no em or en dashes in script or tests.
