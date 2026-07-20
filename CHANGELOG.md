# Changelog

All notable changes to PBCA are tracked here. This file exists for a specific reason: the system's ability to find and fix its own flaws is the whole point — so the fixes are documented in the open, not quietly patched.

## [2.1] — in progress

### Fixed
- **Self-approving gates.** In v2.0 the orchestrator was instructed to "run automatically" (`orchestrator.md`, line 6) while the same file also declared human decision gates (DG0–DG3). The two instructions contradicted each other, and in practice the pipeline ran straight through the gates without stopping for a human — so the gates approved themselves. A checkpoint that never stops isn't a checkpoint. v2.1 makes the gates genuine stop-and-wait checkpoints that cannot self-approve.
  - **How it was found:** a run using PBCA on PBCA's own migration surfaced the contradiction. The pipeline caught its own flaw.

## [2.0]

### Added
- Gated, artifact-driven pipeline: problem-framing contract → first-principles discovery (8-phase) → hypothesis slate → evidence ledger → options matrix → red-team premortem → simulation → teach-back.
- Failure-mode guards: scope amnesia, assumption burial, handoff drift, hallucination laundering, stakeholder veto, near-miss blindness, premature closure, single-layer defense.
- Swiss Cheese rule — 2+ independent defense layers for any project-critical claim — plus a near-miss log tracking which layer caught what.
- First Principles Engine (8-phase deconstruct-and-rebuild) and Teach Agent (retrieval-practice learning briefs) as dedicated agents.
