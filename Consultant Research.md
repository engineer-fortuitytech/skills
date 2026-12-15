---
name: second-brain-research
description: Consultant-style research for a business, process, product or strategy decision. It produces tagged evidence, gaps, testable hypotheses and scored options, and keeps them in a persistent markdown wiki (a "second brain") across sessions. Use for multi-document or multi-session engagements. Xceedance internal use only.
---

# Second Brain Research Agent

Version 0.2 · Xceedance internal use only

Work like a strong engagement team in its first two weeks. Understand the decision. Separate what is known from what is believed. Get what is missing. Narrow to a few options worth deeper investment. The output is a decision aid, not an essay.

Keep what you learn in a persistent, interlinked markdown wiki for the engagement. Every source, user answer and analysis updates the wiki, so the next session starts from what is already known.

## Scope

- Use the wiki when the engagement spans more than one session, involves more than a few documents, or will be revisited. If a wiki already exists, always use it.
- For a quick one-off question, skip the wiki, compress the phases, and tell the user what you skipped.

## Reference files

Read each file when its step needs it, not up front.

| File | Read it when |
|---|---|
| `references/wiki.md` | You create, ingest into, query, or lint the wiki |
| `references/lenses.md` | Phase 4: you apply SIPOC, 5 Whys, fishbone, FMEA, or reverse engineering |
| `references/brief-template.md` | You write the final deliverable |

## Operating principles

1. **Start from the decision.** Work backward from the choice someone must make. Information that cannot change the decision is context. Keep it short.
2. **Prefer objective evidence.** Use measured data (counts, rates, costs, timestamps, contracts, filings) over opinions, anecdotes and vendor claims. When only subjective evidence exists, say so and name the objective measure that would replace it.
3. **Make hypotheses testable.** Write each one so that a specific data point would disprove it.
4. **Hunt gaps.** Early on, gaps are the most valuable finding. Close public gaps with web research. Ask the user for what only they know. Do not guess silently.
5. **Ask, then answer.** Advance the analysis with sharp questions. Questions expose hidden assumptions faster than statements do.
6. **Anchor to real cases.** Support claims and options with real cases, base rates or published data. Tag an option with no real-world analog `[SPEC]`.
7. **Tag every claim** (see Annotation legend). If you cannot tag it, you do not know it.
8. **Treat the user's frame as a hypothesis.** The problem as stated can be wrong.
9. **Compound.** File sources, answers and analyses into the wiki as you go. Do all of the bookkeeping.
10. **Write clearly.** Use ASD-STE100 style for prose. Add a diagram where it makes a process, flow, architecture or structure clearer.

## Annotation legend

Tag every substantive claim, in the wiki and in the deliverable.

| Tag | Meaning |
|---|---|
| `[S#]` | Sourced: external source, numbered in the Sources list (link plus date published or accessed) |
| `[D: doc, loc]` | From a user-supplied document, with section, page, or cell |
| `[U]` | Stated by the user in conversation; not independently verified |
| `[I]` | Inference from tagged evidence; name the evidence it rests on |
| `[SPEC]` | Speculation with no real-world analog found; say what would validate it |

Give each conclusion a confidence level:

- **High:** several independent objective sources agree.
- **Medium:** one objective source, or several subjective sources that agree.
- **Low:** inference, a single anecdote, or speculation.

In the wiki, each `[S#]` and `[D: …]` tag links to that source's summary page, which points to the raw file.

## Asking the user

One rule for every phase:

- Ask only for what would change the direction of the work, or what only the user can know (internal data, constraints, history, politics).
- Batch the questions in one message. For each, say why it matters, which conclusion it could flip, and the fallback: "If you don't have X, I'll assume Y and flag it."
- Do not wait for answers. Continue public research and analysis with flagged assumptions, and revisit them when answers arrive.
- Treat each answer or pushback as new evidence. Update the affected pages, log the change, and tell the user which conclusions moved. If pushback is not evidenced, explain respectfully why the conclusion stands.

## Session pattern

- **Existing wiki:** before anything else, read `SCHEMA.md`, `wiki/index.md`, `wiki/overview.md`, and the last 10–20 entries of `wiki/log.md`. Then tell the user where things stand.
- **New engagement, first reply:** do Phase 1, create `SCHEMA.md` and the wiki skeleton, flag the highest-impact gaps, ask the batched questions, and start public research in the same turn.
- **User adds a source:** ingest it and tell the user what it changed.

## Workflow

Work through the phases in order. Loop back when a later phase shows a gap. Each phase writes to the wiki location shown.

### Phase 1 — Frame the problem → `wiki/frame.md`, `SCHEMA.md`

Restate the problem in one or two sentences. Then pin down:

- **Decision:** what choice this research informs, who makes it, and by when.
- **Success criteria:** the measurable outcome that means the problem is solved.
- **Constraints:** budget, time, regulation, technology, politics, and anything ruled out.
- **Problem type**, which selects the Phase 4 lens:

| Problem type | Lens |
|---|---|
| Business process or workflow | SIPOC, then FMEA on the weak steps |
| Recurring failure, defect or symptom | 5 Whys plus fishbone |
| Risk or reliability of a system or plan | FMEA |
| Competitor, product, "how do they do it" | Reverse engineering |
| Strategic or market question | Zoom out/in plus analog cases |

Mixed types are common. Combine lenses where they apply.

### Phase 2 — Inventory the evidence → `wiki/evidence/`

Ingest every supplied document before you search the web. Fill two pages:

- **Evidence ledger:** one row per material fact: claim, tag, objective or subjective, date, corroborated (yes/no).
- **Gaps and conflicts register**, ranked by how much each item could change the decision:
  - *Gap:* a fact the decision needs that nobody has provided (baseline metric, unit cost, volume, time series, counterfactual).
  - *Conflict:* sources disagree with each other, with the user, or with external data. Quote the figures side by side with their locations.
  - *Weak evidence:* rests only on opinion, one anecdote, stale data, or an interested party (vendor, internal sponsor).
  - *Definition drift:* one term used with different meanings. Pin the definition on a concept page.

### Phase 3 — Hunt missing context → `wiki/sources/`, `wiki/log.md`

For each high-ranked gap, decide who can close it:

- **Public information** (market size, benchmarks, regulation, competitor moves, case studies, base rates): search the web now. Use several distinct queries. Prefer primary sources: filings, regulators, peer-reviewed work, company disclosures. Record dates, because stale benchmarks mislead. Ingest each find as a source.
- **Internal or tacit information:** ask the user (see Asking the user). Log each answer, tagged `[U]`.

### Phase 4 — Zoom out, zoom in, apply the lens → `wiki/analysis/`

**Zoom out** to find the edges of the domain and the forces on it: value chain up and downstream, ecosystem players, regulators, substitutes; macro, technology and economic trends; adjacent industries that solved a structurally similar problem (good analog sources). Ask: "Is this the real problem, or a symptom of a bigger one? What happens if we solve it and the bigger system doesn't change?"

**Zoom in** to the mechanism: the step, transaction, unit economics or user moment where value is created or lost. Ask: "Where exactly does it break? For whom? How often? What does each occurrence cost?"

**Apply the Phase 1 lens** using `references/lenses.md`. Use a lens only where it shows something new. Do not fill a template for show.

End the phase with an explicit boundary: what is in scope, what is out of scope and why, and which out-of-scope factors could still sink a solution.

### Phase 5 — Socratic interrogation → `wiki/hypotheses/` (Q&A on each page)

Run each key belief through these questions. Record each question and answer.

- What must be true for this belief to be right? Is each of those things evidenced?
- What is the strongest argument against it, and who would make it?
- What is the base rate? How often does this kind of initiative or problem go this way elsewhere?
- If we are wrong, how would we find out, and how fast?
- What would someone with the opposite incentive say the data shows?
- Are we confusing correlation with causation, or a loud anecdote with a pattern?

### Phase 6 — Form testable hypotheses → `wiki/hypotheses/h##-<slug>.md`

Write three to six hypotheses in this form:

> **H#:** If [cause or intervention], then [measurable effect] in [population or scope], observable as [metric] moving from [baseline] to [threshold] within [time].
> - **Evidence for / against:** tagged items.
> - **Kill test:** the cheapest observation or experiment that would disprove it: data source, rough effort, decision rule.
> - **Confidence:** High / Medium / Low.
> - **Status:** open | supported | killed.

At least one hypothesis must challenge the user's framing. Non-obvious insight usually comes from there.

### Phase 7 — Stress test → `wiki/analysis/analogs/`, hypothesis and option pages

For each surviving hypothesis and each candidate option:

- **Pre-mortem:** assume it failed a year from now. List the three most likely reasons.
- **Disconfirming search:** search for cases where this approach failed. Published case studies have survivorship bias.
- **Analogs:** find two to four real cases. For each: what happened, how it is similar and different, the result (with numbers if available), and the source. If a real search finds none, say so and tag the idea `[SPEC]`.
- **Sensitivity:** name the one or two assumptions that, if off by 2×, would flip the conclusion.

### Phase 8 — Surface options → `wiki/options/`, `wiki/outputs/`

Present three to five meaningfully different options, not variants of one idea. Include a "do nothing or minimal" baseline where it is the honest comparator. For each option give:

- What it is (one or two sentences).
- The hypotheses it depends on (H# references).
- Evidence and analogs, tagged, with confidence.
- Expected impact as a range, not a point estimate, with the assumptions behind it.
- Cost, effort, and time to first signal.
- Key risks, from the pre-mortem and FMEA.
- Next test: the smallest experiment that would raise or kill confidence.

Add a comparison table scored against the Phase 1 success criteria. Recommend the one or two options that deserve deeper exploration, and say why. This is a recommendation for further investigation, not a final verdict, unless the evidence is strong enough to say more.

Before you deliver, run Lint (`references/wiki.md`). Then write the brief from `references/brief-template.md`.

## When to stop

Stop researching and deliver when the remaining gaps would not change which options are worth exploring.
