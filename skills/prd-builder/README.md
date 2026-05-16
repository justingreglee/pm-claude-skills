# prd-builder

A Claude skill that turns raw PM input — an idea, customer interview notes, support tickets, a market hunch — into a structured PRD draft. It runs a market scan and competitor analysis, then drafts a Product Requirements Document scaffolded on the product discovery template maintained in [pm-templates](https://github.com/justingreglee/pm-templates).

The point isn't to replace the PM's thinking. It's to skip the blank page and produce an artifact the team can react to.

## What the skill does

- Accepts a product concept (1–3 sentences) and a target-customer description as the minimum input.
- Optionally ingests raw artifacts the PM already has: interview notes, support tickets, transcripts, NPS verbatims, analytics snippets, named competitors.
- Runs a market scan with `WebSearch` for market-size signals, growth trends, regulatory shifts, and adjacent products.
- Builds a competitor matrix with `WebSearch` and `WebFetch`: positioning, pricing (where visible), strengths, gaps — every claim cited.
- Names the wedge: the riskiest assumption framed as a falsifiable hypothesis.
- Emits a single markdown PRD matching the section structure of [`product-discovery-template.md`](https://github.com/justingreglee/pm-templates/blob/main/product-discovery-template.md). Every non-trivial claim carries a provenance tag — `[PM]` (from the PM's input), `[CITED]` (inline source link), `[INFERRED]` (synthesis the skill produced — the highest hallucination-risk class), or `[TBD]` (gap, with a recommended validation method).
- Runs a self-review pass before emitting and appends a `Self-Review Findings` section that surfaces weak `[INFERRED]` chains, internal contradictions, and load-bearing `[PM]` assumptions whose failure would invalidate downstream sections.

## How to invoke it in Claude Code

Skills are discovered by Claude based on the `description` in their frontmatter. To make this one available, clone the repo and drop the `prd-builder/` directory into your Claude Code skills path:

```bash
git clone https://github.com/justingreglee/pm-claude-skills.git
mkdir -p ~/.claude/skills
cp -r pm-claude-skills/skills/prd-builder ~/.claude/skills/prd-builder
```

**The skill must live in its own subdirectory** — Claude Code only discovers a `SKILL.md` that sits one level down, in `~/.claude/skills/prd-builder/SKILL.md`. A `SKILL.md` copied directly into `~/.claude/skills/` is silently ignored. The final layout should be:

```
~/.claude/skills/
  prd-builder/
    SKILL.md
    README.md
    examples/
```

To confirm it's installed, start a new Claude Code session (or reload the VSCode window so the skills directory is rescanned), then type `/` in the input box — `prd-builder` should appear in the slash-command autocomplete. `/help` also lists discovered skills.

Then start Claude Code in any working directory and prompt with something like:

> "I have a product concept and a stack of interview notes. Draft a PRD using the prd-builder skill."

Claude loads the skill when the request matches its description, asks one clarifying question if the concept or target customer is ambiguous, then runs the market scan, competitor analysis, and PRD draft.

`WebSearch` and `WebFetch` must be available in your Claude Code environment — no other tools or credentials are required.

## Sample input

A realistic minimum input from a PM:

> **Product concept:** A mobile app that scans receipts during a business trip and auto-categorizes them into an expense report by the time the traveler lands home.
>
> **Target customer:** Frequent business travelers at mid-market companies (50–500 employees) who file 2+ expense reports per month and currently use a mix of paper receipts, email forwarding, and screenshots.
>
> **Raw artifacts:** 6 customer interview notes (attached), a Zendesk ticket cluster tagged `expense-report`, and one analytics chart showing receipt-upload abandonment at 38%.
>
> **Named competitors (optional):** Expensify, SAP Concur, Ramp.

## Sample output

The skill produces a single markdown file structured as a filled-in [`product-discovery-template.md`](https://github.com/justingreglee/pm-templates/blob/main/product-discovery-template.md). Sketch of what comes back:

```markdown
# PRD Draft — Smart Receipt Categorizer

## 1. Define the Problem (Desirability)

**Customer Segment:** Frequent business travelers at mid-market companies (50–500 FTEs) filing 2+ expense reports/month. `[PM]`

**Problem Statement:** Receipts accumulate across paper, email, and photos during a trip; by the time the traveler files, items are lost or mis-categorized — 38% of upload attempts are abandoned. `[PM]` The friction compounds for travelers filing 2+ reports/month. `[INFERRED]`

**Competitors:**
- Expensify — [positioning + strengths + gaps, with source link] `[CITED]`
- SAP Concur — [...] `[CITED]`
- Ramp — [...] `[CITED]`
- [2–3 additional competitors discovered via WebSearch] `[CITED]`
- Common gap across incumbents: in-trip capture vs. post-trip filing. `[INFERRED]`

**Why Now?:** `[TBD — needs validation]` via market analyst report or customer survey. Candidate signals to investigate: post-pandemic business-travel rebound ([source](...)) `[CITED]`, recent expense-policy automation mandates ([source](...)) `[CITED]`.

**Evidence of the Problem:** 6 interview notes, Zendesk cluster tagged `expense-report`, 38% upload abandonment. `[PM]`

## 2. Define Outcomes (Impact)

**Desired Outcome:** `[TBD — needs validation]` via PM/stakeholder alignment. Candidate: reduce post-trip report-filing time by 50%. `[INFERRED]`
**North Star Metric:** `[TBD — needs measurement]` via analytics instrumentation.

## 3. Explore Solutions

**Riskiest Assumptions:**
- *Desirability:* We believe travelers will scan receipts in-the-moment. We'll know we're wrong if scan-rate during the trip stays below 30% in a concierge test. `[INFERRED]`
- *Viability:* [...] `[TBD]`
- *Usability:* [...] `[TBD]`
- *Feasibility:* [...] `[TBD]`

[...sections 4–5 continue, with TBDs where evidence is thin...]

## Self-Review Findings

- *(load-bearing PM assumption)* — "38% upload abandonment" is sourced only to PM-provided analytics `[PM]` and underwrites the problem statement — risk if wrong: the problem framing collapses — validation: independent analytics query against the source dataset.
- *(weak inference)* — "common gap across incumbents: in-trip capture" `[INFERRED]` rests on competitor marketing pages, none of which explicitly disclaim in-trip capture — risk if wrong: the wedge is non-differentiated — validation: hands-on competitor trial or analyst confirmation.

## Notes / Debriefs

[Sources list with every URL cited above.]
```

See [`examples/`](examples/) for a worked end-to-end example on a fictional product.

## What you'll be asked for

- Concrete customer evidence (interview notes, tickets, transcripts, analytics). The skill won't fabricate it.
- A target metric or business outcome, if you want sections 2 and 5 to come back with anything stronger than `TBD`.
- Named competitors you already know about — the skill will discover more, but yours are usually the most relevant.

## What you won't get

- Invented market-size numbers, hallucinated customer quotes, or competitor pricing the skill couldn't verify.
- An engineering spec, sprint plan, or rollout commitment — this is a discovery-stage artifact.
- A finished document. The output is a *draft* with explicit `TBD` markers and recommended validation methods. Treat it as a starting point for team review.

## See also

- [`SKILL.md`](SKILL.md) — the skill definition itself (inputs, reasoning steps, output format, constraints).
- [`examples/`](examples/) — a worked example: fictional product → market scan → competitor matrix → drafted PRD.
- [pm-templates / `product-discovery-template.md`](https://github.com/justingreglee/pm-templates/blob/main/product-discovery-template.md) — the scaffold this skill writes into.
- [pm-ai-agents / `discovery-agent`](https://github.com/justingreglee/pm-ai-agents/tree/main/discovery-agent) — the conversational counterpart. Use the agent when you want to talk through discovery one stage at a time; use this skill when you want a draft to react to.
