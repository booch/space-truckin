# Claude Code Handoff

Use the planning docs in `docs/space-truckin-design-brief.md`,
`docs/space-truckin-technical-plan.md`, and
`docs/space-truckin-claude-handoff.md` as the source of truth.

## Naming

- The product name is exactly `Space Truckin'`.
- Keep the trailing apostrophe in all human-facing text.
- Use `space-truckin` only as the filesystem or repository slug unless there is a
  confirmed reason to change it.

## Project Direction

- Build a spiritual successor to `Space Taxi`, not a remake.
- The player transports `loads`, not passengers.
- Target `tvOS` first.
- Use `Swift + SpriteKit` unless a concrete implementation constraint forces a change.
- Optimize for `game controller` feel first.
- Keep `Siri Remote` and `keyboard` support viable as fallbacks.
- Keep the scope small until the arcade loop feels good.

## Immediate Goal

Create the initial tvOS project in this repository and deliver Milestone 1 from
the technical plan:

a movement prototype with thrust, rotation, gravity, landing behavior, and
controller input.

## Human Involvement

The human wants low-touch involvement.

- Make reasonable decisions without repeated planning prompts.
- Ask for playtesting at milestone checkpoints.
- Keep updates concise and focused on feel, risk, and blockers.

## Constraints

- Do not copy protected `Space Taxi` art, dialogue, sound, or level layouts.
- Prefer readability and maintainability over feature count.
- Defer future-platform concerns until the tvOS vertical slice works.
