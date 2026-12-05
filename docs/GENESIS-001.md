# Genesis 001 — interactive grounded existence

Status: proposed implementation slice; not authorized by this document. This is the first complete user-facing slice, not a sequence of backend-only releases.

## Goal

A human opens a browser room, sees one persistent entity and its objects, sends a message to the entity, receives a real local-model response grounded in its current state, and sees allowed changes committed and rendered. At least one object changes subsequent cognitive input through real code.

## Before implementation

Inspect the existing Factory's current source and approved runtime boundary using authorized access. Record repository/commit, available inference contract, runtime identity, request limits, trust model and target host evidence separately. Choose a minimal deployment arrangement and verify who owns durable state, which process may call inference, how an admitted runtime is identified, and whether the chosen engine can return usable action proposals. Do not assume a generic compatible endpoint grants authority. A local model such as Qwen3-Coder is a candidate; verify the exact model and runtime rather than hardcode host-specific configuration.

Present an integration decision and concrete test plan to the Architect. If no approved inference path exists, stop at that blocker instead of bypassing controls. No production service or schema changes without approval.

## Proposed vertical flow

1. Initialize one room, one stable entity, a body position, desk, shelf, one or more books and a message channel. Use a single durable source of truth.
2. Expose a local browser view showing actual room, entity, objects, real runtime availability and last committed event. Allow the user to select/inspect objects, make one bounded permitted layout change and send messages without a terminal.
3. Admit a message as an entity event. Capture a consistent snapshot; derive the bounded world perception, selected knowledge and available actions.
4. Invoke the approved local model with explicit identity and budgets. Display actual text and meaningful running/error state; a structured proposal is not yet a successful action.
5. Support a minimal typed action vocabulary (inspect, move self, move eligible object; exact shape and semantics to be frozen before coding). Validate and apply at most a bounded number of actions per turn. Record explicit outcome; any follow-up inference is bounded and sees the committed result.
6. Render the committed revision, persist entity-specific conversation/history, and reload the same state after browser and process restart. Runtime replacement must not silently erase the entity.
7. Demonstrate the desk/shelf knowledge-selection rule and inspect which inputs were selected. Keep private model content out of public evidence.

The room may be visually simple but must not be a static mockup. No arbitrary proximity constraint is required for cognition; add one only if it serves a defined experiment. The entity can be asked how it perceives the room and what it would change. Suggestions are reported model output, not proof of introspection.

## Acceptance checks

| ID | Evidence required |
| --- | --- |
| G01 | Browser opens a functioning room with real state; no terminal required for normal interaction. |
| G02 | A message receives a real local inference reply, with proven model/runtime identity; no scripted fallback. |
| G03 | Controlled object changes are reflected in the next perception; UI and model use the same authoritative revision. |
| G04 | At least one model-proposed permitted action commits a real state change; the browser shows the result. |
| G05 | Invalid, unauthorized, stale or duplicate actions cannot mutate state; a false success claim cannot replace committed evidence. |
| G06 | Book placement changes context selection by a deterministic rule; removing it reverses the selection. |
| G07 | Entity ID, room layout, eligible history and event outcomes survive process restart and separately tested model unload/reload. |
| G08 | Runtime refusal, timeout, malformed output and interrupted generation produce explicit bounded failure, not fake success or hidden retry loops. |
| G09 | Entity history is isolated from existing human chat; input/output, persistence and access limits are tested. |
| G10 | A real browser and target-host smoke test demonstrate the whole flow with resource measurements appropriate to the host. |

G01–G10 are proposed release gates. Fake-model and unit tests establish contract behavior but cannot satisfy G02 or G10. Host canary requires authorization. Record failures and uncertainty.

## Out of scope

Complex 3D physics, continuous autonomous missions, external actions, internet/email, multi-agent collaboration, capability rewards, personality training, activation steering, mood dynamics and dreaming. No general platform or future feature scaffolding unless required for the actual vertical flow.

## Definition of review-ready

Code and tests, documentation of actual data ownership and inference integration, reproducible evidence for each applicable check, limitations, and an explicit list of unmet gates. A working development branch is not production deployment. The Architect decides whether to promote the slice.
