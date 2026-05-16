---
name: prd-builder
description: Use when a Product Manager brings an idea, customer interview notes, support tickets, or a market hunch and wants a structured PRD draft instead of a blank page. The skill runs a market scan and competitor analysis, then drafts a Product Requirements Document using a product discovery template from pm-templates. Reach for it during problem framing and solution exploration — before engineering investment, while the riskiest assumptions are still open.
---

# prd-builder

## When to use

The PM has a signal — an idea, a stack of customer interview notes, a support ticket cluster, an analytics anomaly, or a strategic hunch — and needs a structured first draft of a PRD that a cross-functional team can react to. Use this skill when the goal is to move from raw input to a recognizable artifact (a Product Requirements Document) that frames the problem, sizes the opportunity, surveys competitors, and names the riskiest assumptions.

Do **not** use this skill to:

- Validate a PRD that already exists (this is a drafting tool, not a critique tool).
- Generate roadmap-ready commitments. The output is a draft for discussion, not a launch plan.
- Replace customer conversations. The skill surfaces gaps — it does not fabricate evidence to fill them.

## Inputs the skill expects

The PM provides:

1. **Product concept** — 1–3 sentences. What the thing is and the problem it intends to solve.
2. **Target customer** — who it's for, in the customer's own language where possible.
3. **Raw artifacts (optional but encouraged)** — interview notes, support tickets, sales call transcripts, survey results, analytics snippets, NPS verbatims, or anything else that grounds the problem.
4. **Named competitors (optional)** — products the PM already knows compete in this space. If omitted, the skill discovers them via web search.

If any of the first two are missing, the skill asks one focused clarifying question before proceeding. It does not batch questions.

## Reasoning Steps

1. **Clarify the concept and target customer.** Reflect back what was heard in one sentence. Ask a single focused question only if the concept or target customer is ambiguous enough to derail the rest of the work.
2. **Run a market scan.** Use `WebSearch` to surface market-size signals, growth trends, regulatory shifts, and adjacent products. Capture sources inline — every claim that isn't from the PM's own input needs a link.
3. **Build a competitor matrix.** Start from the PM's named competitors (if any), then use `WebSearch` and `WebFetch` to identify 3–7 relevant alternatives. For each: positioning, pricing model (if visible), notable strengths, notable gaps. Cite sources.
4. **Identify the wedge.** From the market scan and competitor matrix, name the unmet need or underserved segment — the riskiest assumption that, if true, makes the product worth building. Frame it as a falsifiable hypothesis.
5. **Map findings into the discovery template.** Use the section structure of [`product-discovery-template.md`](https://github.com/justingreglee/pm-templates/blob/main/product-discovery-template.md) from pm-templates as the scaffold. Slot the market scan into "Why Now?" and "Evidence of the Problem," the competitor matrix into "Competitors," and the wedge into "Riskiest Assumptions."
6. **Emit the PRD draft.** Output a single markdown document matching the template's section order. Tag every non-trivial claim with its provenance:
   - `[PM]` — the fact came directly from the PM's input (concept statement, attached interview notes, named competitors, supplied analytics).
   - `[CITED]` — the claim is supported by an inline source link from the market scan or competitor research.
   - `[INFERRED]` — the claim is *synthesis*: the skill combined two or more sources (or extrapolated from one) into a statement no single source makes. This is the highest hallucination-risk class and must always be visible.
   - `[TBD — needs validation]` — evidence is missing; name the method that would close the gap (interview, survey, prototype test, analytics query).

   A single sentence may carry multiple tags if it stitches a `[PM]` fact to a `[CITED]` market figure. Trivial connective prose ("This section covers…") does not need a tag.
7. **Self-review the draft.** Before emitting, audit the document for:
   - **Untagged non-trivial claims** — every factual statement must carry a provenance tag.
   - **Weak `[INFERRED]` chains** — for each `[INFERRED]` claim, verify it is defensible from the cited evidence. If the inference requires a leap the sources do not support, downgrade to `[TBD]` and name the missing evidence.
   - **Internal contradictions** — e.g., a market-scan source pointing one way while an `[INFERRED]` synthesis claims another, or a `[PM]` assumption contradicted by a `[CITED]` finding.
   - **Load-bearing PM assumptions** — `[PM]` claims that, if wrong, invalidate downstream sections (e.g., a problem statement built on a customer count the PM stated but no source corroborates).

   Emit findings as a section titled `## Self-Review Findings` placed immediately before `Notes / Debriefs`. Format each finding as: *(category) — claim — risk if wrong — recommended validation.* If the audit finds nothing, write `No findings — all claims carry defensible provenance.`

## Output Formatting

The final artifact is a markdown PRD with this section order, taken from [`product-discovery-template.md`](https://github.com/justingreglee/pm-templates/blob/main/product-discovery-template.md):

1. **Define the Problem (Desirability)** — Customer Segment, Problem Statement, Competitors, Why Now?, Evidence of the Problem
2. **Define Outcomes (Impact)** — Desired Outcome, Business Objective Alignment, North Star Metric
3. **Explore Solutions (Viability, Usability, Feasibility)** — Solution Ideas, Riskiest Assumptions, optional Opportunity Assessment
4. **Test Ideas Quickly (Prototypes & Validation)** — Prototype Type, Test Method(s), Key Learnings
5. **Decision Point: Go or No-Go?**
6. **Notes / Debriefs** — including a sources list with every URL cited in the market scan and competitor matrix

Conventions inside the draft:

- Inline links for every external source: `[Gartner, 2025](https://...)`.
- `TBD — needs validation` (with a recommended method) anywhere a section depends on evidence the PM hasn't provided and the web couldn't supply.
- Riskiest assumptions framed as falsifiable hypotheses: "We believe X. We'll know we're wrong if Y."
- No filler prose. If a section has nothing to say, mark it `TBD` and move on.
- Provenance tag on every non-trivial claim: `[PM]`, `[CITED]`, `[INFERRED]`, or `[TBD]`. Untagged claims are not permitted in the final draft.
- `## Self-Review Findings` section appears before `Notes / Debriefs` in every emitted PRD, even when empty.

## Constraints

- **Never invent metrics, customer quotes, or competitive intel.** If it isn't in the PM's input or a cited source, it doesn't go in the draft. Write `TBD — needs validation` and name the method.
- **Cite every external claim.** Market size, growth rate, competitor pricing, regulatory deadline — all need an inline link to the source. No uncited numbers.
- **Flag gaps; do not fill them with guesses.** A PRD draft with honest `TBD`s is more useful than one that looks complete but isn't.
- **Single artifact, single format.** The output is one markdown PRD. Don't fragment into multiple files or switch formats mid-draft.
- **No internal/proprietary names.** This skill is public-facing — never reference real customer names, internal product code names, or quoted material from prior employers, even if the PM volunteers them.
- **Stage-appropriate.** This is a discovery-stage artifact. Don't draft engineering specs, sprint plans, or rollout commitments — those belong to a later phase.
- **Tag provenance on every non-trivial claim.** Untagged claims are forbidden. `[INFERRED]` is mandatory wherever the skill stitches sources together into a statement no single source makes — these are the synthesis-hallucination class and they must be visible to the reader, not buried in confident prose.
- **Self-review is part of the artifact, not optional commentary.** Step 7 must run; the `Self-Review Findings` section is emitted in every draft. A clean audit is reported as `No findings —` rather than omitted.

## See also

- [`README.md`](README.md) — usage walkthrough, sample input, sample output.
- [`examples/`](examples/) — a worked example: fictional product → market scan → competitor matrix → drafted PRD.
- [pm-templates / `product-discovery-template.md`](https://github.com/justingreglee/pm-templates/blob/main/product-discovery-template.md) — the scaffold this skill writes into.
- [pm-ai-agents / `discovery-agent`](https://github.com/justingreglee/pm-ai-agents/tree/main/discovery-agent) — the conversational counterpart that walks the PM through discovery one stage at a time. Use the agent for the live conversation; use this skill when you want a draft to react to.
