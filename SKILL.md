---
name: grill-with-docs
description: Grill the user about a plan or design in a repository and, at the end, capture the vocabulary and hard decisions that emerged as CONTEXT.md glossary entries and ADRs, alongside the decision record. Use when the user asks to grill, stress-test, or clarify a change in a repo and also keep the project's terms and decisions documented. Not for an interview with no repo files written (use requirements-grilling) or for documenting a repo with no plan to discuss (use domain-context).
---

# Grill with docs

One session, two outputs: a decision record for the change, and durable project
context for whoever works here next.

Load both skills and follow them; this skill only says how they fit together.

1. **`requirements-grilling`** runs the interview: rounds over the design tree,
   lookups by sub-agent or `noisy-reader`, and the decision record at the end.
2. **`domain-context`** governs what is worth keeping and how it is written.

If either cannot be loaded, say so and stop rather than improvising its rules.

## Before the first round

Read the repository's `CONTEXT.md`, `docs/adr/`, and agent instructions file.
If they do not exist but design docs do, build a provisional glossary in memory
from the design docs as `domain-context` describes, and treat it as evidence,
not as agreed. Challenge any word the user uses that the glossary defines
differently.

## During the interview

Keep a running ledger, and do not write files while the interview is going:

- **Terms**: each word the session settles, its definition, and its source (an
  answer in this session, a design doc, or the code).
- **ADR candidates**: decisions that look hard to reverse, surprising without
  context, and a real trade-off.
- **Inconsistencies**: doc, code, and user disagreeing.

Show the ledger's new entries briefly after each round so the user can correct
a definition while the conversation is fresh.

## At the end

1. Deliver the decision record per `requirements-grilling`. Every decision
   belongs there, including the many that never earn an ADR.
2. Propose one batch of documentation edits per `domain-context`: `CONTEXT.md`
   changes, any ADRs, and the pointer in the agent instructions file if it is
   absent. Skip `requirements-grilling`'s closing offer of `domain-context`;
   this step replaces it.
3. Write the batch only after the user approves it, then re-read and report
   what changed. Do not commit unless asked.
