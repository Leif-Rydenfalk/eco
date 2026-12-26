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

## Cold Blood

The native build links OpenCL, including when running the default CPU path.
On Linux the OpenCL headers and loader are required alongside the UI dependencies.
The GPU path was tested on Apple M1. Add `--cold` to select an OpenCL GPU.

```sh
./eco --cold --level 6
./eco --bench --atlas --cold --level 6 --steps 100
./eco --bench --atlas --level 6 --steps 100
```

[Cold Blood](https://github.com/Leif-Rydenfalk/coldblood) runs the shared
[SPH and contact solve](https://github.com/Leif-Rydenfalk/cold-physics), [ray queries](https://github.com/Leif-Rydenfalk/coldblood/blob/main/rays.blood)
and [ring rasterization](https://github.com/Leif-Rydenfalk/cold-rings).
The host handles world streaming, organism behavior, integration, the dense
dish solver and isolated group inspection. Particle responses and the RGBA
image return to the CPU each frame. The first window image uses the CPU.

Each reef fish checks the closest edible body part along one segment.
Another body can hide it. A frond samples the moving sun from its tip and
stores energy more slowly in shade. Each query skips the observer’s own
rings and stays within its reef. The rays are invisible. Meals enter the
gut and supply energy over time, with digestion rates varying by strain.
Prolonged starvation reduces swimming speed. The CPU uses analytic circles
and the GPU uses coplanar rays through spheres. Grazing hits can differ at
floating-point precision. The GPU packs up to 131,072 reef parts per pass.

The GPU path exits on initialization, solve or rasterization failure (codes
4, 5 and 6). It reserves 131072 particles and ring commands per batch. The CPU
atlas stores up to 500000 contact pairs per tick. Further pairs contribute to
density only. The GPU does not produce a CPU pair list. Both methods can slow
down with concentrated clusters. The headless benchmark measures simulation
and rasterization together, excluding queue setup and window presentation.

## Grow

Launch without flags for three founding cells in a field of surrounding
colonies. Drag to pull nearby bodies, right-drag to pan and scroll to zoom
around the pointer. **Fit** recenters the current view. **Dish** switches to
the fixed-size experiment. **Grow** returns to the hierarchy. Switching
modes restarts the simulation.

The display reports visible rings, frames per second, the estimated width
of the viewport and simulated time per second. The clock uses a square-root
length rule. Narrowing the field slows world time. This is a choice for
exploration, not a physical law for entropy. A 60 FPS frame controller
measures the cost through presentation and varies the number of nearby
regions resolved in detail. It cannot guarantee a particular rate.

The **Start** button cycles through a quadrillion (10^15), a septillion
(10^24), a googol (10^100) and three founders. Each starts a new world.
The corresponding launch flags are `--quadrillion`, `--septillion` and
`--googol`. Large worlds start with 1,000 active groups. Counts are
represented populations. The screen reports the current view.

Scroll in over a ring to inspect its interior, or use **Dive** on the
nearest structure. **Back** restores the enclosing camera. The two
numbered level buttons also travel inward and outward. A region inherits
a seed, role and strain from its enclosing particle. Descendants feed
pressure and motion back through linked ancestors, scaled by length. The parent stays in its own
coordinate system. For example, a fish is part of a habitat carried by
a planet, so the planet's orbit is outside the fish view.

In the founding colony **Dive** first inspects a merged or weighted group
if available. Outer siblings drift and age once every eight focused
ticks. Distant regions continue on their own slower clocks.
The parent receives updated population, energy and gut on return. Unexplored
groups generate up to 100 children per level. Up to 80,000 enclosing members
can be retained. A fresh googol takes 49 dives along a pristine path.

Signed region coordinates allow exploration in any direction. The focus
and its ancestors have priority. Up to 144 resident regions share the
simulation, with a reduced update rate outside the focus. A further 256
recent snapshots hold particle state without the scratch grids. Older
regions regenerate from their addresses. Travel history lives in memory
for the current run. Coordinates have finite precision.

Every division adds a ring or a copy of the active group. A basal supply
allows continued growth, and digestion shortens the division interval.
The first division starts after about two seconds at 30 steps per second.
Later divisions usually take four to nine seconds. Compatible living cores
attract as they approach. When the neighbor search detects touching surfaces, the connected
set becomes one moving body in that same step. In crowded bins the sampling
limit can defer a contact. The new ring combines
their areas up to a radius of 0.36. Separating daughters, organs, prey and
dead matter follow their own rules. The ecology also reuses food slots for specialized organs.

Reaching the 10,000-body working budget of the founding colony combines
spatial neighbors. Children follow their parent's bin where possible. Each group
moves as one ring with a mass-weighted center, velocity, energy and gut.
A representative child provides its role and strain. The grid treats
each active body as one sample. Inspecting a group restores local offsets and
relative velocities around the moving parent. The camera can also pack
distant groups to make room near the pointer.

The population counts represented units, including nutrients and debris.
Only the active rings solve contacts and metabolism. The archive retains
up to 80,000 child records before discarding fine history. Older groups
reconstruct statistically. Zoom changes simulation detail and can change
subsequent evolution. Dense buckets sample up to twelve candidates per
particle per neighbor bucket. Counts above exact floating-point precision
are estimates. Extremely large simulations rescale the population in
powers of ten. Coordinate precision and available memory are finite.

## Controls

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

In Dish mode, particle slots carry unit mass and are recycled. A birth changes the role
of an existing slot. Energy is a gameplay quantity with external inputs
from light and replenishing nutrients. The system does not conserve energy.

## Engine

The solver uses bilinear transfers to a sparse velocity grid. It combines
compression stress with local smoothed particle hydrodynamics (SPH).
The neighbor search enumerates half of a 3×3 cell neighborhood and computes
a dimensionless poly6 density. Pair pressure, contact resistance, viscosity
and cohesion act on pairs with equal and opposite impulses. Organ movement,
feeding and the ambient current apply additional forces. This is a stylized,
weakly compressible solver with a soft radial boundary in Dish mode.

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
blood test --engine vm -k contact
./eco --bench --grow --googol --steps 600
./eco --bench --grow --steps 3350
./eco --bench --particles 10000 --steps 600 --seed 0
./eco --bench --particles 2500 --steps 3600 --seed 0
./eco --dense --selfie
```

The fixed-size benchmark times simulation updates, including behavior, excluding
initialization, final statistics and graphics. Speed is in world units per
step multiplied by 1,000. Crowded pairs have separation below 0.3 grid
spacings. Offspring counts animal births. Families count surviving animal
lineages. Generation is the deepest surviving generation. The selfie writes
`eco_selfie.png` after 150 frames. The original dam-break experiment is
available separately via `blood run eco.basin.main`.

[MIT license](LICENSE). External dependencies retain their own licenses.

## Numbered simulation levels

The index in the window describes the current physical scale. The
original command-line model IDs are retained for existing experiments.
Some levels share local equations with different coefficients and scales.

| Display | Material or activity | Model ID |
|---|---|---|
| 0 | Atoms with softened Lennard-Jones forces | 0 |
| 1 | Molecules with bond and angle constraints | 1 |
| 2 | Elastic lattice with diagonal springs | 2 |
| 3–4 | Projected paired chains at DNA and chromatin scales | 3 |
| 5 | Organelles with linked membranes | 5 |
| 6 | Cells with nutrients, digestion, fluid flow and division | 4 |
| 7 | Tissue with motile cores and membranes | 5 |
| 8 | Fish with articulated spines, feeding and rooted plants | 6 |
| 9 | Pedestrians, gathering points and local habitats | 7 |
| 10–11 | Towns and regions exchanging goods | 8 |
| 12 | Planetary systems with softened Newtonian gravity | 9 |

Run `./eco --level 6` for the aquarium. Use `./eco --bench --atlas --level 6 --steps 150`
to include physics and rasterization without the window. The original
`./eco --bench --level 9 --steps 600` isolates the orbital model.

The simulation uses reduced models and nominal lengths in meters. A zoom
transition samples a procedural interior, with a local origin anchored to
a parent. Its contents are not an exhaustive decomposition of that
particle's mass. The hierarchy is an illustration of changing scales.
It does not predict real chemistry, genetics, ecology or planetary motion.
