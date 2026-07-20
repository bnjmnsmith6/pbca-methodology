# PBCA — a methodology for making AI-agent R&D trustworthy

**PBCA** (Problem-framing, Bedrock-analysis, Checkpoint-gated, Artifact-driven) is not a tool you install. It's a **methodology** for directing AI agents through real R&D without the failure modes that make AI output look finished when it isn't.

It's implemented here as a set of prompts and agent configurations (currently for ChatGPT custom GPTs). The value isn't runnable code — it's the discipline the files encode.

## The problem it exists to solve

Point an AI agent at a hard problem and it will happily produce something that *looks* complete: confident prose, a tidy plan, a finished-looking artifact. The trouble is what you can't see:

- **Hallucination laundering** — an assumption stated once becomes a "fact" three steps later.
- **Scope amnesia** — the agent quietly solves a different problem than the one you posed.
- **Assumption burial** — the load-bearing guess never gets surfaced or tested.
- **Handoff drift** — each stage warps the intent of the last.
- **Premature closure** — the first plausible answer gets locked in.
- **Single-layer defense** — one check stands between you and a wrong, expensive decision.

PBCA is built to block each of these by construction, not by hoping the model behaves.

## Start here: the system caught its own flaw

Before the architecture, the honest part — because it's the whole point.

This repo contains **v2.0**, which has a real, visible design flaw. Open [`orchestrator.md`](./orchestrator.md) and read line 6:

> *"Run automatically. Only ask questions if missing detail is material."*

Now notice that the same file declares human decision gates — **DG0, DG1, DG2, DG3** — checkpoints that are supposed to *stop and wait for a human*. Those two instructions contradict each other. In practice, "run automatically" won: the pipeline ran straight through the gates, and **the gates approved themselves.** A checkpoint that never stops isn't a checkpoint.

I didn't catch this by reading the file. The pipeline caught it — a run using PBCA on PBCA itself surfaced the contradiction. **v2.1 (in progress) makes the gates genuine human stops.**

That's the thesis in one story: *a system that finds its own flaws beats a system that looks polished.* It's also why v2.0 is worth publishing as-is — the flaw is evidence, not embarrassment.

## What's in here

| File | What it is |
|------|-----------|
| [`orchestrator.md`](./orchestrator.md) | The v2.0 pipeline: stages, gates, artifacts, failure-mode guards |
| [`agents/first-principles-engine.json`](./agents/first-principles-engine.json) | The 8-phase first-principles agent — strips a problem to bedrock, rebuilds from fundamentals |
| [`agents/teach-agent.json`](./agents/teach-agent.json) | Turns pipeline output into a retrieval-practice learning brief |
| [`docs/failure-modes.md`](./docs/failure-modes.md) | The research behind the design — the failure modes and the workflow built to block them |
| [`docs/pipeline-guide.md`](./docs/pipeline-guide.md) | A step-by-step runbook for using the pipeline on a project |
| [`CHANGELOG.md`](./CHANGELOG.md) | The v2.0 → v2.1 story — the self-correction, tracked in the open |

## The ideas that actually matter

If you take nothing else from this repo, take these. They're the parts that are hard to replicate and don't depend on any particular tool:

- **Failure modes as the design driver, not a retrospective checklist.** The pipeline is built *backwards* from the specific ways AI-directed work fails.
- **Gates as genuine human checkpoints** — stop-and-wait, no self-approval. (See the scar above for what happens when this breaks.)
- **The assumption register with "consequence if false"** as a first-class artifact — every guess is logged with what breaks if it's wrong.
- **The Swiss Cheese rule** — any project-critical claim must be defended by 2+ independent layers (evidence, logic, red-team, simulation, stakeholder check), with a near-miss log tracking which layer caught what.
- **Multi-engine anti-laundering** — running critical steps across different model families so one model's blind spot doesn't propagate unchecked.
- **Artifacts as contracts** — each stage hands the next a structured file, not a copy-paste blob, so intent can't quietly drift.

## Honest status

- This is **v2.0**; v2.1 is in progress (see the scar and the [CHANGELOG](./CHANGELOG.md)).
- It's a **methodology implemented as prompts + ChatGPT custom-GPT configs** — not a package you can install or run end-to-end from this repo. The agent configs reference tools (`list_files`, `read_file`, and so on) that live inside a specific GPT environment; a reader can't execute them directly.
- The value is the **structure and the discipline** — portable to any capable model or agent setup.
- Built and run as my own primary R&D process across multiple projects. Single author.

## Why I built it

I'm a domain expert who directs AI agents to build real systems. PBCA is how I keep that work honest — how I get AI to do serious R&D without fooling me, or itself. The one rule underneath all of it:

> *Find the rule beneath work people do by feel, make it run — and prove it works before you trust it.*
