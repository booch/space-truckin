# Space Truckin' Technical Plan

## Recommendation

Build `Space Truckin'` as a native `tvOS` game in `Swift` with `SpriteKit`.

This is the simplest path that still fits the design:

- 2D gameplay
- precise scene control
- built-in physics and particles
- controller support
- native Apple TV deployment
- a future path to iPhone, iPad, and macOS with shared gameplay code

`Godot` or another engine only becomes preferable if the project grows into a
larger multi-platform release with tooling needs beyond a focused arcade game.

## Platform Strategy

### Phase 1

- tvOS only
- game controller recommended
- Siri Remote and keyboard supported

### Phase 2

- extend to iOS and macOS using shared logic and assets where practical
- reconsider input affordances and UI scaling per platform

The initial code structure should separate platform concerns from game rules so
future ports are additive instead of invasive.

## Architecture

Keep the architecture small and intention-revealing.

### Core Modules

- `GameScene`
  Owns the current run, scene graph, update loop, and high-level orchestration.

- `TruckNode`
  Handles movement, thrust, rotation, collision state, cargo attachment state, and
  landing evaluation hooks.

- `CargoJob`
  Describes one pickup and delivery task, including pickup pad, destination pad,
  score values, and optional rule modifiers.

- `PadNode`
  Represents landing pads and docking metadata such as pad ID, role, and state.

- `RunState`
  Tracks score, fuel, timer, combo state, current job, and fail conditions.

- `HUDLayer`
  Renders score, fuel, target pad, warnings, and combo feedback.

- `InputController`
  Normalizes controller, Siri Remote, and keyboard input into the same command set.

- `LevelDefinition`
  Encodes terrain, pad placements, hazard placements, spawn point, and visual theme.

### Supporting Systems

- `LandingJudge`
  Evaluates landing speed, angle, pad overlap, and cargo state.

- `ScoringSystem`
  Calculates score events and combo chaining.

- `AudioDirector`
  Maps gameplay events to SFX, music transitions, and radio chatter.

- `GameCoordinator`
  Manages boot flow, menus, scene transitions, and persistence.

## Data Strategy

The game should be tuneable without rewriting core logic.

Parameters to externalize early:

- thrust power
- turn speed
- gravity strength
- safe landing speed
- safe landing angle
- fuel burn rate
- cargo mass modifier
- scoring values
- hazard timing values

Level data and tuning data can begin in Swift structs, then move to JSON or plist
only if iteration friction becomes real.

## Input Plan

### Controller

Preferred command model:

- left input for rotation or steering intent
- thrust button
- brake or stabilize button
- pause button

### Siri Remote

Support a simplified but fair mapping:

- left and right clickpad input for rotation
- click or hold for thrust
- optional down click for brake or stabilize

If the remote version proves frustrating, the game should communicate that a game
controller is the recommended experience.

### Keyboard

Keyboard exists mainly for development and simulator use.

Suggested mapping:

- left and right arrows or `A` and `D`
- space for thrust
- shift or down arrow for brake

## Physics and Feel

This project will succeed or fail on movement quality.

Rules for the movement model:

- use simple, legible physics
- prefer consistent handling over realism
- landing thresholds must be strict enough to reward skill
- truck rotation and thrust must be predictable frame to frame
- cargo modifiers should change feel in clear, understandable ways

The first version should avoid over-complicating the simulation.

Do first:

- constant gravity
- clear thrust vector
- simple angular rotation
- binary cargo attached state

Do later only if needed:

- cargo sway
- force fields
- moving pads
- local gravity anomalies

## Vertical Slice Scope

The first fully playable slice should include:

- one title screen
- one level
- one truck
- one cargo job type
- one pickup pad
- one destination pad
- one hazard type
- score and fuel
- crash state
- instant restart
- controller support
- minimal remote and keyboard support
- temporary vector placeholder art
- basic audio feedback

Anything beyond that should be treated as stretch work until the slice feels good.

## Milestones

### Milestone 0: Preproduction

Deliverables:

- game design brief
- technical plan
- visual direction reference notes

Exit criteria:

- clear agreement on spiritual successor direction
- controller-first input strategy
- cargo-based objective loop

### Milestone 1: Movement Prototype

Deliverables:

- truck movement in a blank test scene
- gravity, thrust, rotation, and landing surface
- controller input
- keyboard input in simulator

Exit criteria:

- movement feels promising
- crashes and soft landings are distinguishable
- tuning values can be adjusted quickly

User checkpoint:

- short playtest focused only on movement feel

### Milestone 2: Core Delivery Loop

Deliverables:

- pickup pad and destination pad
- one cargo job
- attach and unload flow
- fuel consumption
- score events
- restart loop

Exit criteria:

- a complete pickup and delivery cycle is playable
- score feedback creates replay value
- landing remains readable and fair

User checkpoint:

- short playtest focused on loop fun and clarity

### Milestone 3: Vertical Slice

Deliverables:

- one fully themed level
- one hazard type
- HUD pass
- radio-style dispatch feedback
- remote fallback support
- basic menu flow

Exit criteria:

- good TV readability
- remote support is functional
- the game is fun for repeated short sessions

User checkpoint:

- focused playtest on overall appeal and friction points

### Milestone 4: Production Foundation

Deliverables:

- level loading pattern
- more cargo job variants
- more hazards
- score balancing
- progression hooks for future expansion

Exit criteria:

- content can be added without rewriting systems
- tuning process is efficient

## Risk Register

### 1. Remote Controls May Feel Bad

Mitigation:

- tune for controller first
- support remote with lightweight assists
- keep messaging clear that controller is recommended

### 2. TV Readability May Be Worse Than Expected

Mitigation:

- test from couch distance early
- use fewer, larger HUD elements
- prioritize shape and contrast over detail

### 3. Physics May Drift Into Complexity

Mitigation:

- keep cargo simulation minimal in early builds
- reject realism unless it improves play feel

### 4. Future Ports Could Leak Into Current Scope

Mitigation:

- keep platform abstraction clean
- avoid spending time on non-tvOS polish until the arcade loop works

## Asset Strategy

Begin with deliberately simple temporary assets:

- vector truck silhouette
- pad labels
- cargo crate shape
- one hazard marker style
- clean HUD typography

Do not block engineering on final art. The initial goal is readable placeholders
that support feel tuning and TV usability checks.

## Notes From Elm Prototype

The earlier Elm version of `Space Truckin'` is useful as evidence about scope,
not as a template for the new codebase.

Carry forward:

- start with a minimal movement prototype before building content
- keep keyboard input available for simulator and development workflows
- model levels as screen-sized challenge spaces with distinct pads and hazards
- leave room for per-level gravity and dynamic obstacle variation later

Do not carry forward:

- the Elm/Electron stack
- image-driven truck rendering as a dependency for early gameplay work
- the old framing as a close clone

## Audio Strategy

Ship audio in layers:

### First pass

- thrust loop
- impact
- pickup sound
- delivery confirmation
- warning beep

### Second pass

- radio-text stingers
- announcer personality
- score chain flourish
- environmental ambience

## Testing Strategy

The most valuable early testing is experiential rather than broad automation.

Manual testing priorities:

- movement feel on real hardware
- controller latency and mapping
- remote fallback playability
- readability from TV distance
- restart speed

Automation priorities:

- scoring logic
- cargo job state transitions
- landing threshold calculations
- level data validation

## Execution Model

To keep human involvement low, implementation should run in bounded phases with
playtest checkpoints instead of frequent decision requests.

Decision defaults:

- choose the simplest design that preserves the core arcade loop
- prefer readability over feature count
- prefer controller quality over remote elegance
- defer cross-platform concerns unless they materially improve structure now

## Proposed Next Artifact

The next useful document is a vertical-slice build spec that turns Milestones 1
through 3 into concrete implementation tasks and acceptance criteria.
