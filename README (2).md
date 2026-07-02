# The Rolling Board — Pathfinder Dice Tray

A physically simulated dice roller for Pathfinder (and D&D-style) tabletop play. Every die is a real rigid body that tumbles, bounces, and settles under gravity and friction — nothing about the roll outcome is scripted or randomly assigned after the fact. The result is read directly off however the die actually lands.

Single self-contained HTML file. Open it in a browser — no build step, no install.

---

## What it does

- All standard polyhedral dice: d4, d6, d8, d10, d12, d20
- True percentile rolls (d%), simulated as a linked tens-die + units-die pair, exactly like a physical percentile set
- Formula input (`2d6+1d4+3`) or click-to-add dice buttons, plus a separate flat modifier
- A wood-and-brass tray with felt floor that dice physically collide with (and each other)
- Critical hit/fail highlighting on a lone natural d20
- Roll history log
- Orbit/zoom camera (drag to rotate, scroll to zoom)

---

## Architecture: two objects per die

Every die that lands in the tray exists twice, in two libraries that don't know about each other:

| | Library | Job |
|---|---|---|
| **Visual mesh** | Three.js | What you see — a faceted `Mesh` plus small numbered "sprite" planes glued to each face |
| **Physics body** | Cannon.js | An invisible convex shape the physics engine simulates |

They share a size, but nothing else. Every animation frame, the visual mesh is simply told to match the physics body:

```js
d.group.position.copy(d.body.position);
d.group.quaternion.copy(d.body.quaternion);
```

The physics engine is the sole source of truth for where a die is. The renderer just paints whatever it's told. Nothing about a die's tumbling path is pre-scripted — it falls out of solving the physics each frame.

---

## Building the dice shapes

**d4, d6, d8, d12, d20** use Three.js's built-in regular-solid geometries (tetrahedron, box, octahedron, dodecahedron, icosahedron).

**d10** has no built-in equivalent, so it's constructed by hand as a pentagonal trapezohedron:
- 2 pole vertices (top and bottom)
- A 10-point ring around the equator, alternating height every other point (a "zigzag")
- Each of the 10 kite-shaped faces = one pole + three consecutive ring points, split into two triangles

The proportions were checked numerically — the two triangles making up each kite are planar to within ~0.14°, so it reads as one flat face rather than showing a crease.

For physics, Cannon.js gets fed the **exact same vertex list** as a `ConvexPolyhedron`. The collision shape is a true match for the rendered shape — not a bounding box or sphere standing in for it.

---

## Figuring out which number goes on which face

Faces aren't hand-labeled. At startup, for each die type:

1. Walk every triangle in the geometry.
2. Group triangles that share an identical outward normal — that's "one real face" (e.g. a cube's two triangles per side collapse into one square; a d10's two triangles per kite collapse into one face).
3. Compute each face's centroid and normal.
4. Assign values so opposite faces sum to *(sides + 1)* — the same fairness convention real dice use — by repeatedly taking an unassigned face and pairing it with whichever remaining face's normal points most directly opposite it.

Number textures are drawn onto small canvas planes, oriented to each face's normal, and parented to the die so they rotate with it.

---

## Rolling

`spawnRoll()` drops each requested die from a random height above the tray with:
- a randomized starting orientation
- a small random horizontal push
- a strong random spin (up to ~22 rad/s per axis)

so it tumbles convincingly instead of just falling flat.

---

## The physics loop

Every animation frame:

```js
world.step(1/60, dt, 5);
```

Cannon.js:
1. Integrates gravity (tuned to -20 m/s² — stronger than real gravity so rolls settle snappily instead of floating)
2. Resolves contacts against the felt floor and the four wooden rail walls, using tuned friction and restitution
3. Resolves die-vs-die collisions (a cluster of dice will actually knock each other around)
4. Applies linear/angular damping so nothing spins forever

## Knowing when a roll has settled

Each frame, every die's `velocity.length()` and `angularVelocity.length()` are checked. Once **all** dice are under a small threshold for ~22 consecutive frames, the roll is considered settled. A 6.5-second timeout is a safety net in case a die balances improbably on an edge.

## Reading the result

For each die: take every face's stored normal, rotate it by the die's *current* physics quaternion (reflecting exactly how it landed), and dot it against world-up `(0, 1, 0)`. Whichever face's rotated normal points most upward is showing — "which flat face is most nearly horizontal and on top," computed with vector math rather than guessed visually.

**Exception:** the d4 is read off its *bottom* face (most downward-pointing normal), matching how a real d4 is read in hand.

**Percentile rolls:** the tens-die and units-die are read independently, then recombined into a single 1–100 result (00 + 0 = 100, per standard percentile convention).

---

## Tray & scene

- Felt floor and wooden rail walls are separate static Cannon.js bodies (mass 0) matching the visible tray geometry
- Directional key light + rim light + point fill light, with soft shadow mapping
- Custom lightweight orbit camera (spherical coordinates driven by pointer drag + scroll) — no external controls library

## Formula parsing

The formula box accepts standard dice notation (`2d6+1d4+3`, `1d20-2`, `3d%+5`) via a single regex pass that extracts `NdS` dice terms and flat integer modifiers. Typing in the box and clicking the dice buttons stay in sync in both directions.

---

## Libraries used

- [Three.js](https://threejs.org/) r128 — rendering
- [Cannon.js](https://schteppe.github.io/cannon.js/) 0.6.2 — rigid-body physics
- Both loaded from cdnjs, no build tooling required
