# Space Truckin' Claude Code Handoff

## Purpose

This note is for handing the project from planning into implementation work in
Claude Code with minimal additional human involvement.

## Current State

Planning is complete for the initial concept and vertical-slice direction.

Reference documents:

- `docs/space-truckin-design-brief.md`
- `docs/space-truckin-technical-plan.md`

These two documents are the source of truth for the first implementation pass.

## Naming

Use the product name exactly as:

- `Space Truckin'`

That means:

- title case
- trailing apostrophe included

Use `space-truckin` only as the filesystem or repository slug unless there is a
confirmed reason to change it.

## Locked Decisions

Claude Code should treat these as decided unless implementation exposes a concrete
problem:

- `Space Truckin'` is a spiritual successor to `Space Taxi`, not a remake.
- The player transports `loads`, not passengers.
- The first shipping target is `tvOS`.
- Future ports to iPhone, iPad, and macOS are desirable, but not part of the
  initial delivery scope.
- `Game controller` is the recommended input.
- `Siri Remote` and `keyboard` support are required as fallbacks.
- The game is `arcade-scored`, not campaign-driven.
- The visual style is `vector-clean 2D`.
- The recommended implementation stack is `Swift + SpriteKit`.

## Product Intent

The first objective is not content breadth. The first objective is to prove the
game feels good:

- thrust movement feels precise
- landing is challenging but fair
- pickup and delivery is satisfying
- score feedback creates replay motivation
- the game reads clearly on a television

If a feature does not help prove that loop, it should probably be deferred.

## What Claude Code Should Do Next

1. Turn the design brief and technical plan into a vertical-slice build spec with
   implementation tasks and acceptance criteria.
2. Create the initial tvOS project in this repository.
3. Build the project in milestones:
   `movement prototype` -> `core delivery loop` -> `vertical slice`.
4. Optimize for controller feel first, then make the remote fallback acceptable.
5. Use temporary placeholder vector art and simple audio early so implementation is
   not blocked on polish.

## Human Involvement Model

The human wants low-touch involvement.

Claude Code should:

- make reasonable implementation decisions without repeated approval requests
- batch questions instead of interrupting often
- ask for playtesting at milestone checkpoints
- present short, focused feedback requests about feel and fun

Human checkpoints should be:

- after movement prototype
- after first pickup and delivery loop
- after first vertical slice

## Suggested Prompt For Claude Code

Use the planning docs in `docs/space-truckin-design-brief.md` and
`docs/space-truckin-technical-plan.md` as the source of truth for the game
project `Space Truckin'`.

Create the initial tvOS project in this repository as `Swift + SpriteKit`. Start
with a vertical-slice build spec and then implement Milestone 1, the movement
prototype. Optimize for controller feel first, keep Siri Remote and keyboard
support viable, and minimize my involvement except at defined playtest
checkpoints. If you need to deviate from the plan, explain the specific reason and
choose the simplest option that preserves the arcade loop.

## Constraints To Preserve

- Do not copy protected `Space Taxi` expressive elements such as original level
  layouts, names, dialogue, art, or sound.
- Keep the first implementation small and playable.
- Prefer readability and maintainability over feature count.
- Defer future-platform polish until the tvOS vertical slice works.

## Definition Of A Good First Deliverable

A good first playable build has:

- one truck
- one level
- one load type
- one pickup and delivery cycle
- score
- fuel
- crash and restart loop
- controller support
- basic remote and keyboard fallback

Anything beyond that is secondary until the game feels right.
