# Proposed foundation architecture

Status: HYPOTHESIS / design proposal. No implementation or accepted interface implied.

## System boundary

Hiraeth owns the virtual-world domain. Existing authorized local infrastructure should remain responsible for model discovery, runtime lifecycle, execution admission and physical resource limits where applicable. Integrate via a narrow adapter only after inspecting the actual upstream contract and runtime evidence. A public repo must not embed private upstream internals or depend on undocumented privileged access.

A viable initial candidate is a small Python web application, transactional SQLite persistence and a simple browser-based 2D room. These are reversible choices, not a mandate to create a duplicate control plane. Decide the authoritative state owner, process placement and runtime adapter at the Genesis implementation gate. Only one owner may commit any given domain transition.

## Minimal domain model (logical, not a database schema)

| Component | Responsibility |
| --- | --- |
| World / Room | Stable identity, object membership, layout, revision, rules |
| Entity | Stable ID, world binding, body state and lifecycle; not a credential |
| Object | Stable ID, kind, location, permitted interactions, optional functional payload reference |
| Memory | Bounded entity-specific records with provenance and context eligibility |
| Event | Authoritative committed observation or action outcome; separate from claims |
| Turn | User event or bounded entity step, input revision, model execution identity, outcome |
| Cognitive configuration | Versioned model/profile selection, context-selection rules and budgets |

Keep entity identity independent of model activation and human chat sessions. Identity continuity is a technical invariant; behavioral continuity across engine changes is an experiment. A room may exist without active inference. Initial lifecycle can be idle, generating, blocked or failed; do not imply continuous thought.

## World-to-cognition mapping (WCC)

The proposed WCC is initially a small deterministic function, not a new service or general compiler. It derives a bounded execution input from a consistent world snapshot, entity identity, incoming message, eligible memory and trusted policy. Record the rule version, selected object IDs and context digest or other privacy-preserving evidence.

```text
World snapshot + Entity + Incoming event + Trusted policy
                       |
                       v
            World-to-cognition mapping
           /         |            \
 perception     context selection   available actions
                       |
                       v
             Approved inference adapter
                       |
                       v
            Reply / typed action proposal
                       |
           Validate identity, revision,
             parameters, policy, budget
                       |
                       v
            Atomic world transition + event
                       |
                       v
              Fresh perception / UI
```

Textual model input is acceptable: it is the transport, not the enforcement mechanism. Functional binding depends on world-derived inputs and externally enforced actions. Do not represent context selection as direct neural control. Future supported inference parameters and neural interventions may extend this mapping only after independent research and approval.

## Example: cognitive desk

A desk and shelf share a world object model. A book contains a bounded knowledge record (or a reference to one). Its location determines a documented context-selection rule. Moving a book onto the desk deterministically includes its eligible content in the active work context; moving it away removes that priority on subsequent turns. Other eligible information may still be retrieved according to explicit policy. Prevent previous transcript or hidden retrieval from contaminating controlled experiments.

The entity may request a typed move action. Validate object membership, allowed destination, bounds, permissions and expected revision. The server commits the new state and event in one transaction. A subsequent turn derives context from the committed snapshot. The user sees the same object location. A free-text claim has no effect.

## Authority and reliability

- The model cannot grant itself access, create a privileged object, change runtime configuration or execute arbitrary code.
- The server constructs the actual action allowlist as the intersection of world affordances and trusted authorization. Enforce it at execution, not just in a prompt.
- Bind every action to the server-known entity and expected world revision; reject stale, duplicate, malformed and unauthorized actions without partial mutation.
- Serialize or explicitly coordinate conflicting turns. Use bounded requests, timeouts, context and action counts. Runtime unavailability is visible, not a fabricated answer.
- Persist explicitly accepted entity messages and outcomes separately from private human chat. Define retention, reset, deletion, storage bounds and handling of interrupted generations before deployment.
- UI renders untrusted content as text or safely sanitized markup, never as executable authority. Use local access and explicit authentication appropriate to the deployment boundary.
- Real operational identity, resource admission and security are independent of game-like state. Objects can represent granted authority, never mint it.
- Distinguish actual measurements from simulated quantities and allocated budgets. Shared runtime memory is not duplicated as a per-room physical cost.

## Initial implementation boundary

No external tools, shell, unrestricted file access, multi-agent network, continuous autonomous loop, self-modifying code, activation steering or model training in Genesis. Keep seams narrow and justified by the first real vertical workflow. Refer to GENESIS-001.md for the proposed scope and gates.
