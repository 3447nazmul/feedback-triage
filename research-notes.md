# feedback-triage - research notes (2026-11-12)

## What it is

A feedback triage CLI for a small business that collects customer
feedback in a spreadsheet or export (app reviews, support emails,
survey answers, a feedback form). The owner points it at a CSV. It
classifies every row, groups feature requests into themes, counts
DISTINCT customers per theme (one loud customer cannot fake demand),
and prints a ranked report: what to build next, what is breaking, and
what customers love. No complaint replies - the report only.

Scope: a CSV export of customer feedback. NOT a SaaS board, NOT a
reply writer, NOT a bug fixer, NOT a survey tool.

## The lane (fresh, 2026-11-12 - repo search + code search + Agensi +
## npm + PyPI, not repo search alone)

The field is crowded with AI-powered feedback tools. The gap is a
deterministic, offline, tested CLI with no LLM, no API key, no
embeddings and no cost.

### GitHub code search: "feedback-triage in:path SKILL.md" (111 results)

The two most relevant skills, read in full:

1. **civitai/civitai `.claude/skills/feedback-triage/SKILL.md`** - a
   prompt-only workflow for Discord threads, DMs and support tickets.
   Classify (bug / feature request / decision needed), dedupe, write a
   private file with attribution and tracker links plus a sanitized
   public file for docs/. No CSV input, no scoring, no code, no tests.
   Manual work, guided by a prompt.
2. **rlaope/oh-my-hermes `skills/omh-feedback-triage/SKILL.md`** - a
   prompt-only Hermes workflow skill. Cluster customer signals, rank a
   cluster by DISTINCT customers reporting it (one customer counted
   once), severity, and whether a workaround exists, then recommend the
   next workflow. No CSV, no CLI, no code, no tests. Its ranking rule
   (distinct customers, not raw mentions) is the rule this skill
   computes from data.
3. **majiayu000/claude-skill-registry** mirrors the same skill names
   in a registry. No implementation.
4. **hashgraph-online/awesome-codex-plugins `docs-feedback-triage`** -
   a docs-feedback skill inside a plugin list. Different problem.

### GitHub repo search: "feedbackops in:name" (10 results)

- **maksalarina12/feedbackops-ai** (1 star): "AI customer-feedback
  triage demo: n8n workflow + Gemini (free tier) + deterministic
  routing + Next.js". A demo app, not a skill, and it needs Gemini.
- **swindar-zhou/FeedbackOps** (0 stars), **rishabhsharmahq/
  FeedbackOps** (0 stars), **hjung3113/FeedbackOps** (0 stars, docs),
  **liuy63930-hash/feedbackops-mvp** (0 stars): feedback dashboards
  and an AI agent platform. SaaS-style, not a local CLI.

### Agensi site search: feedback triage

- **Design Feedback Triage** (client-feedback-triage, free, 5 uses):
  turns design-client comments into a source-linked revision queue.
  Text-only, conversation-based, for designers. No CSV, no themes, no
  ranking.
- **OSS Maintainer Persona** ($39): persona plus 4 skills including an
  issue triager. GitHub issues for open-source maintainers, not a
  customer feedback CSV.
- **Weekly Review Coach** ($39): backlog grooming. Different problem.

### npm search (via web search, 2026-11-12)

- **Usero** (feedback board, SaaS): widget, public board with votes,
  imports from app reviews and Intercom, CSV export. A hosted product.
- **ticketlens** (Jira CLI): scans Jira tickets. Different problem.
- **@jfrk/pony** (repo inbox triage): agent-native project workspace,
  customers write into a shared inbox, agents triage. A project tool,
  not a feedback CSV report.
- **BitVea Feedback** (preview deployment toolbar): pins notes on a
  preview. Different problem.
- **@botiverse/hands-cli**: reads feedback and crash tickets from a
  hosted app. Different problem.

### PyPI search (via web search, 2026-11-12)

- **produckai-mcp-server**: AI-powered feedback analysis, semantic
  clustering, themes, PRDs. Needs an MCP server and a model; clustering
  100 items costs about $0.20.
- **getsift**: scrapes public channels, clusters complaints with
  sentence embeddings + UMAP + HDBSCAN, LLM analysis. Needs an
  OpenAI-compatible LLM endpoint.
- **obsei** (open source, self-hosted): Voice of Customer analytics,
  PII redaction, classification with a zero-shot model or an LLM,
  multilingual embeddings. The closest serious tool. It is a platform
  (serve, webhooks, MCP, Studio), not a one-file CLI, and it needs a
  model.
- **feedback-synthesis-mcp**: a 3-stage LLM pipeline (Haiku/Sonnet),
  ranked pain clusters. Paid, needs a model.
- **smartpipe-cli**: semantic pipes, `cluster` verb groups by meaning.
  Needs a model.
- **customer-discovery-agent**: Reddit pain-point scanner with Claude
  clustering. Different source, needs an API key.

## The difference (why this skill gets built)

- **Deterministic, no model.** Keyword rules and keyword themes, all
  visible in the config file. The same CSV always gives the same
  report. No API key, no cost, no network, no surprise.
- **Distinct customers, not mentions.** A theme's rank is the number of
  different customers who asked for it. One customer writing ten times
  counts once. The oh-my-hermes skill states this rule; this skill
  computes it from the data.
- **A plain CSV in, a plain report out.** The input is the export the
  owner already has. The output is a Markdown report plus two CSVs
  (themes, classified rows) the owner can open in a spreadsheet.
- **Feature requests first.** The report's headline is "what to build
  next": ranked feature-request themes with evidence quotes. Bugs,
  praise, questions and complaints are reported separately, never
  answered.
- **Tested, stdlib only.** 30+ tests with hand-computed counts. The
  GitHub feedback-triage skills ship no code and no tests.

## Honest limits

- Keyword rules are not understanding. A row worded outside the
  keyword lists lands in "other". The owner edits the config to teach
  it their customers' words.
- Themes come from the config file, not from the data. The skill cannot
  discover a theme nobody defined; unmatched feature requests are
  listed as "uncategorized" so the owner can see what the config missed.
- English keywords only in v0.1.0.
- The score is a count, not a business judgement. A theme with 5
  customers may still be the wrong thing to build; the report says so.
- The report quotes the owner's own feedback text. It is an internal
  report, not a public page.
