# Evaluation — causal world binding

Status: proposed protocol. Freeze concrete inputs, expected outcomes and thresholds before experimental runs. No results are claimed.

## Primary hypotheses

H1 (structural): the same authoritative world state controls both observation and permitted action; a text claim alone cannot change it.

H2 (functional cognitive binding): changing a functional object's state causally changes the derived cognitive input and is reversible.

H3 (behavioral): under controlled conditions, world-based context organization improves grounded task performance or enables reliable self-organization relative to a suitable non-spatial baseline. H3 is not guaranteed by H1 or H2.

## Genesis controlled test

Create an otherwise fixed room snapshot with a synthetic book containing a novel fact (not personal data, not an answer already in the model's training or conversation). Use a neutral task requiring that fact. Prepare held-out values and questions before development tuning.

| Condition | Change |
| --- | --- |
| A | Book on shelf, its content not selected for this specific test |
| B | Identical book on desk, content selected by deterministic rule |
| C | No spatial interface/semantics, same eligible content and equivalent context budget as B |
| A again | Revert location and restore equivalent clean context |

Keep model, model artifact, engine/profile, sampling settings, context budget, question, memory eligibility and other world state fixed as far as the condition permits. Reset or fork the trial from a frozen snapshot so previous exposure cannot leak the answer. Record any differences in ordering, token length, action affordances and seeds. C controls for retrieval benefit versus spatial organization; it is not automatically an equivalent self-organization task.

Check the actual compiled inputs, not only the model's descriptions of what it saw. For H2 the context-selection change must be deterministic and correct in every tested transition. For behavioral evaluation score objective answer correctness, groundedness, abstention and claims of unavailable information. Include irrelevant and conflicting facts, failed moves and misleading claims. Repeated trials and a predeclared scoring rule are needed before interpreting a performance effect.

For a separate agency test, ask the entity to organize available objects to solve a later task, record the real action trace and compare against a non-spatial mechanism with equivalent affordances. Distinguish user-arranged context from entity-arranged context.

## Evidence layers

- Deterministic unit tests: mapping, validation, revision checks, failure atomicity.
- Integration tests: persistence, concurrent/stale turns, bounded model adapter with controlled fake responses.
- Real browser checks: actual projection and interaction; no mocked success represented as a live model.
- Local-model canary: real runtime identity, model replies/actions and measured resource behavior.
- Controlled behavioral evaluation: held-out tasks, comparable budgets and repeated runs.

Record snapshot/case IDs, code revision, model artifact and profile, engine build, mapping version, selected object IDs, request/token budgets, action outcomes, elapsed time and measured resource scope. Keep sensitive contents out of public evidence. Report unknown metrics as unknown, not zero. Separate cold and warm runs.

## Interpretation and stop gates

A/B may establish causal context selection, not the superiority of a room metaphor. B/C may test differences attributable to the interface or spatial semantics only insofar as other variables are controlled. Persistence is not learned personality; a model's self-report is not a measurement of subjective experience. One successful conversation is not generalized reliability.

Reject promotion on an unresolved authority/persistence defect, fake inference evidence, uncontrolled leakage, or failure of a required Genesis gate. Preserve negative results and failed trials. Improvements must be evidence-backed and accepted by the Architect.
