# Space Truckin' Design Brief

## Overview

`Space Truckin'` is a vector-clean 2D arcade game for Apple TV inspired by the feel
and structure of `Space Taxi`, but built as a distinct spiritual successor.

The player pilots a small cargo truck through hazardous 2D levels, lands on pads,
collects loads, and delivers them to destination pads under fuel and time pressure.
The game should feel precise, readable from couch distance, and fast to restart.

## Product Goals

- Deliver a tight arcade loop that is satisfying in short sessions.
- Preserve the core fantasy of piloting an unstable thrust vehicle with inertia.
- Replace passengers with loads while keeping dispatch personality through radio
  chatter, dock workers, and load requests.
- Make the game feel best with a game controller while remaining playable with the
  Siri Remote and keyboard.
- Build the tvOS version first without blocking future ports to iPhone, iPad, or
  macOS.

## Non-Goals

- Not a direct remake of `Space Taxi`
- Not a story-heavy campaign
- Not a physics sandbox
- Not a simulation-heavy logistics game

## Player Fantasy

The player is an independent space hauler taking urgent cargo jobs in dangerous
industrial zones, asteroid docks, and orbital truck stops. Dispatchers call in
loads, dock crews flag pickup pads, and each run is about speed, control, and
survival rather than narrative progression.

## Pillars

### 1. Precise Handling

The truck must feel responsive but not easy. Inertia, thrust, and landing control
are the heart of the game.

### 2. Readable at TV Distance

The world, UI, hazards, and objective states must remain legible from across the
room on a television.

### 3. Fast Arcade Loop

The player should be able to start a run quickly, fail quickly, restart instantly,
and chase a higher score without friction.

### 4. Distinct Theme

The tone should be blue-collar trucking in space, not generic sci-fi. Radio calls,
cargo labels, dock signage, and industrial silhouettes should carry the identity.

## Core Game Loop

1. Receive a load request from dispatch or a dock caller.
2. Navigate to the pickup pad.
3. Land safely within the allowed speed and angle thresholds.
4. Attach or load the cargo.
5. Fly to the destination pad while managing fuel, hazards, and time pressure.
6. Land cleanly and unload.
7. Earn score from successful delivery, speed, fuel efficiency, and landing quality.
8. Continue until the run ends due to crash, timeout, or fuel loss.

## Inputs

### Primary Input

Game controller is the recommended way to play.

### Required Fallbacks

- Siri Remote
- Keyboard for development and simulator play

### Input Principles

- The same game rules apply for every control scheme.
- Assistive behaviors for remote input are acceptable if they preserve challenge.
- Menus and tutorials should always reflect the active input device.

## Scoring Model

Arcade scoring should reward execution and efficiency.

Base scoring categories:

- successful pickup
- successful delivery
- remaining fuel
- fast completion
- smooth landings
- chained deliveries without crashing

Penalties:

- crashes
- hard landings
- cargo loss
- excessive delay
- fuel waste

## Cargo System

Loads replace passengers as the main objective unit.

Possible load types:

- industrial crates
- fuel cells
- fragile instruments
- salvage canisters
- hazardous material pods

Gameplay variation can come from modifiers rather than deep simulation:

- fragile loads reduce safe landing speed
- unstable loads increase drift or sway
- urgent loads reduce available time
- heavy loads reduce acceleration

The first playable version should use exactly one load type with no special rules.

## World and Level Design

Levels should be compact enough for a short arcade run but varied enough to create
route-planning and landing challenges.

Foundational level ingredients:

- landing pads with labels
- static terrain
- moving hazards
- narrow spaces
- fuel pickups or refuel pads
- environmental force zones later if needed

Early visual themes:

- orbital loading docks
- asteroid mining depots
- neon freight yards
- derelict salvage corridors

## Visual Direction

The look should be vector-clean 2D, not pixel art.

Visual principles:

- strong silhouettes
- bright pad labels and route markers
- restrained palette with high contrast
- clean HUD typography readable on television
- particles and lighting accents used sparingly for feedback

Inspirations to lean toward:

- broadcast motion graphics clarity
- industrial signage
- retro-futurist trucking decals

## Audio Direction

Audio should do a lot of identity work.

Key elements:

- engine thrust layers
- landing scrape and impact feedback
- dispatch voice or radio-text stingers
- dock worker callouts
- pickup and dropoff confirmations
- score and combo audio cues

Voice can begin as text-only with radio-style sound design underneath.

## Accessibility and Usability

- support reduced motion where reasonable
- avoid UI that depends on tiny text
- rely on shape and icon differences, not color alone
- keep restart and retry flows extremely fast
- include clear landing and hazard feedback

## Differentiation From Space Taxi

This project should preserve the genre feel without copying specific protected
expression.

Deliberate differences:

- cargo hauling instead of passenger transport
- trucking and freight identity rather than taxi identity
- new level layouts
- original art, labels, dialogue, and sound
- delivery and load modifiers tailored to cargo handling

## Notes From Elm Prototype

The earlier Elm prototype is worth treating as a source of design signals, not a
source of implementation direction.

Useful signals from that attempt:

- the cargo-truck framing already works for the concept
- keyboard-first prototyping was enough to prove basic movement ideas early
- landing pads, routes, obstacles, and screen-by-screen variation were the next
  missing systems
- per-level gravity variation is a good candidate for later differentiation

The Elm code itself should not drive the new architecture.

## Success Criteria For Vertical Slice

The first playable build is successful if it proves:

- the truck feels good to control with a game controller
- the game remains playable with the Siri Remote
- landing is challenging but fair
- one pickup and delivery cycle is fun enough to repeat
- the score loop creates immediate replay motivation
- the game reads clearly on a TV screen

## User Involvement Plan

The project should minimize required human decision-making after this planning pass.

Playtest checkpoints:

- after movement prototype
- after first full pickup and delivery loop
- after first hazard-complete vertical slice
- after score tuning and presentation pass

Each checkpoint should focus on feel and enjoyment, not implementation details.
