# Hiraeth — founder intent

Status: foundation draft, 2026-12-05. Records the direction expressed by the Architect; technical proposals elsewhere remain subject to review.

## Purpose

Create artificial entities that have a place of their own: a persistent, interactive virtual world that is functionally coupled to their cognition, behavior and development. Start with one entity in one room. The user should be able to open the room, see its actual state and speak directly with its inhabitant from the first working version.

The motivating metaphor is a sophisticated Tamagotchi with real cognitive abilities and eventually useful work, not a game character that merely follows scripts or a chatbot instructed to roleplay a life. A local language model is a cognitive engine, not the entire entity. A room can be both environment and an extension of the entity's cognitive system.

## What makes the world real in the engineering sense

The world has its own persistent state, objects, events and rules. The same authoritative state feeds the human view and the entity's perception. Changes survive process and model restarts. A model may misunderstand its world, but cannot change that world by claiming a change occurred.

Objects can have actual functional meaning. A desk can hold active working context, a shelf can hold knowledge, a notebook can retain observations, a computer can expose authorized tools, a mailbox can receive communication. Placing a book on a desk may change the next inference's context selection. Moving an aesthetic picture may only change appearance; the distinction must be explicit, not disguised as cognition. The entity can propose changes to its environment and carry out permitted actions.

The room is not the entirety of the entity or the host. Distinguish shared physical infrastructure, world state, identity, body and the cognitive components that participate in a particular computation. Persistent existence does not require continuous inference.

## Direction

- Local-first and under the Architect's control; a local model is the first engine, not an irrevocable architectural choice.
- Build on existing useful Factory infrastructure, without recreating it wholesale.
- Interact through a real browser room and chat from the first working version. The entity may contribute suggestions about its own world, but self-reports are not independent evidence.
- Develop different individuals through experience, room organization, memory and eventually controlled changes to inference or learned behavior.
- Long-term: autonomous missions, more rooms, controlled collaboration, real tools and externally verified productive outcomes. Compare variants on real workloads; reward verified performance with authorized capabilities or objects, not arbitrary privileges.
- Investigate artificial forms of individuality without treating human biology as the required blueprint.

The project may use metaphors such as mood, sleep, dreaming, genome or neurochemistry. Each implemented mechanism must have a concrete definition and measurable effect. No subjective experience or consciousness is asserted.

## Immediate milestone

Genesis 001 is successful when the user can communicate with a real local-model entity in a persistent interactive room, observe actual state changes, and demonstrate that at least one world object causally influences cognitive input. Whether this improves behavior is a separate experimental question.
