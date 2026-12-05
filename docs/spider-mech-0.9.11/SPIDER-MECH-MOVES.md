# Spider Mech — Moves & Mechanics

**Artifact reference:** Elysium Unbound 0.9.11  
**Entity:** `elysium_unbound:spider_mech`  
**Status:** Extracted from the 0.9.11 implementation. The handoff report notes that final visual gameplay verification was not completed.

## Core behavior

The Spider Mech has approximately **10 septillion maximum health** (`1.0E25`) and three health-based phases:

- **Phase 1:** above 66% health — Trample and Missiles.
- **Phase 2:** 33%–66% health — adds Laser; the eye is yellow.
- **Phase 3:** below 33% health — adds Machine Gun and Orbital Strike; the eye is red.
- If three of the six legs are broken, the mech falls, opens its eye weak spot, and remains fallen.
- Damage to the exposed eye is multiplied by **4×**.
- Defeat is persistent until the special-boss refresh pathway is used or the world is reset/newly created.
- If not engaged and without a target for roughly 20 seconds, the boss can despawn before defeat.

## Attacks

### Trample — Phase 1+

The target location is telegraphed while the mech tracks the target for **5 seconds** (100 ticks). The impact covers a **3-block radius** and deals **50 damage** to affected server players.

Animation: `animation.spider_mech.trample`

### Missiles — Phase 1+

The mech tracks the target for **2 seconds** (40 ticks), then fires **10 consecutive impacts**. Each impact covers a **2-block radius** and deals **28 damage**. The attack emits a visible flame-ring telegraph.

Animation: `animation.spider_mech.missiles`

### Laser — Phase 2+

The target is slowly tracked for **15 seconds** (300 ticks). Periodic impacts occur during the attack, with a **1.5-block radius** and **20 damage** per impact. The phase-two eye color is yellow.

Animation: `animation.spider_mech.laser`

### Machine Gun — Phase 3

The mech slowly tracks the target for **7 seconds** (140 ticks) and delivers rapid periodic impacts. Each impact covers a **1-block radius** and deals **12 damage**.

Animation: `animation.spider_mech.machine_gun`

### Orbital Strike — Phase 3

A large strike is telegraphed at the target location. The final impact covers a **7.5-block radius**, corresponding to a roughly **15 × 15 block** danger area, and uses effectively lethal damage (`Float.MAX_VALUE`). The attack is not continuously target-tracked after it begins; the target location is locked in.

Animation: `animation.spider_mech.orbital_strike`

## Leg damage and animations

The six independently damageable leg zones are:

1. Front left
2. Front right
3. Mid left
4. Mid right
5. Rear left
6. Rear right

Each leg reaches its broken state at 100 accumulated leg damage. The renderer has separate low, mid, and high step animations for each leg so uneven terrain can display different leg heights. Leg animation timing is offset per leg rather than synchronized.

The available leg animation families are named:

`animation.spider_mech.leg_step_<leg>_<low|mid|high>`

where `<leg>` is `front_left`, `front_right`, `mid_left`, `mid_right`, `rear_left`, or `rear_right`.

## General animation states

- `animation.spider_mech.idle`
- `animation.spider_mech.walk`
- `animation.spider_mech.turn`
- `animation.spider_mech.fallen`
- `animation.spider_mech.fallen_hold`

## Included files

- `model/spider_mech.geo.json` — GeckoLib geometry model.
- `texture/spider_mech.png` — Spider Mech texture.
- `animations/spider_mech.animation.json` — GeckoLib animation definitions for movement, attacks, turning, falling, and leg-height variants.

## Installation/use in a resource or development pack

These files are copied from the compiled 0.9.11 JAR and retain their original resource paths in the mod. For the complete mod behavior, use the Elysium Unbound JAR with Fabric API and GeckoLib 5.5.7; these assets alone do not register an entity or implement attacks.
