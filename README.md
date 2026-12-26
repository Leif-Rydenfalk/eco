# eco

2d organic particle world

A native Blood simulation of soft bodies sharing a moving fluid. Every visible
object in the world is a hollow ring. The links that hold an animal together
exist in the solver. No lines, fills, trails or glow are drawn.

## Run

Use Blood 0.0.23 and its native UI dependencies. The release was developed
on Apple Silicon with Xcode Command Line Tools.

```sh
blood pkg fetch
blood build eco.main --release -o eco
./eco
./eco --dense --seed 300
```

**New world** changes the seed. **Flow** cycles the current and restarts the
dish. **Reset** replays the displayed seed. **Stir** adds a local vortex.
Pause and step to inspect a single update. Switch between 2,500 and 10,000
rings or between PIC and a 94% FLIP blend. **Show grid** represents grid
nodes with rings too. Orange indicates compression. **Save PNG** writes
`eco_snapshot.png` in the working directory. Escape closes the window.

## Life in the dish

| Color | Role | Behavior |
| --- | --- | --- |
| Mint | Nutrient | Drifts, matures, feeds grazers and supplies building material |
| Green | Plant | Collects light, shares energy through springs and sprouts |
| Blue | Grazer | Seeks nutrients and plants, flees hunters |
| Coral | Hunter | Attacks grazers and scavengers, taking recoil damage |
| Violet | Scavenger | Eats detritus |
| Brown | Detritus | Recycles into nutrients over time |

An animal starts with a core. When it has energy and a nearby nutrient
slot it can add a jaw, a fin and armor. Its jaw can reach prey outside
the core's bite radius. Its fin beats against a damped joint. Armor
reduces damage and increases recoil on a biting opponent. Separated
organs become detritus.

Meals enter a gut reserve. Digestion takes time, costs energy and supplies
the material budget for offspring. A mature animal needs at least two
attached parts, enough energy, enough digested food and a free local slot
to reproduce. Descendants inherit an eight-bit strain with occasional
single-bit mutations. Strain influences body radius, thrust, armor,
digestion, lifespan and the number of parts. Reproduction and survival
determine which strains persist. The rules are artificial and deterministic.

Particle slots carry unit mass and are recycled. A birth changes the role
of an existing slot. Energy is a gameplay quantity with external inputs
from light and replenishing nutrients. The system does not conserve energy.

## Engine

The solver uses bilinear transfers to a sparse velocity grid. It combines
compression stress with local smoothed particle hydrodynamics (SPH).
The neighbor search enumerates half of a 3×3 cell neighborhood and computes
a dimensionless poly6 density. Pair pressure, contact resistance, viscosity
and cohesion act on pairs with equal and opposite impulses. Organ movement,
feeding and the ambient current apply additional forces. This is a stylized,
weakly compressible solver with a soft radial boundary.

The headless API and the window share the same simulation step. With the
eco package available, a Blood caller can use the following functions.

```blood
let .Some(w) = eco.create(2500, 300) else { return }
let _ = eco.impulse(mut w, 10, 0.01, 0.0)
eco.advance(mut w, 60)
if eco.particle(w, 10) is .Some(p) {
    dbg(p.generation)
}
```

Use particle indices from zero through count minus one. A root points to
itself. Indices persist but can change occupants. The shared package still
depends on Blood's UI library even for headless use.

## Procedural controls

Seeds select 25 currents, 20 spring geometries and eight traits with eight
settings each. That gives **8,388,608,000 parameter combinations**. Different
parameters can produce similar outcomes. Only a sample has been simulated.
For direct selection, use `seed = flow + 25 * shape + 500 * traits`.
The eight base-eight digits of traits, least significant first, control
current strength, drag, stiffness, viscosity, cohesion, swimming, light and
hunger. Seeds wrap at 8,388,608,000.

The first 24 particles form a plant scaffold in worlds of at least 96 slots.
The shape is a rest configuration. Food, contact, spring breakage and feeding
change it. See [the feature index](FEATURES.md) for mode numbers.

## Verification

```sh
blood check
blood test
./eco --bench --particles 10000 --steps 600 --seed 0
./eco --bench --particles 2500 --steps 3600 --seed 0
./eco --dense --selfie
```

The benchmark times simulation updates, including behavior, excluding
initialization, final statistics and graphics. Speed is in world units per
step multiplied by 1,000. Crowded pairs have separation below 0.3 grid
spacings. Offspring counts animal births. Families count surviving animal
lineages. Generation is the deepest surviving generation. The selfie writes
`eco_selfie.png` after 150 frames. The original dam-break experiment is
available separately via `blood run eco.basin.main`.

[MIT license](LICENSE). External dependencies retain their own licenses.
