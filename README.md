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

## Grow

Launch without flags for three founding cells. The camera follows their
expansion. Drag to pull nearby bodies, right-drag to pan and scroll to zoom
around the pointer. **Fit** recenters the colony and resumes tracking.
**Dish** switches to the fixed-size experiment. **Grow** returns to a new
colony. Switching modes restarts the simulation.

The **Start** button cycles through a quadrillion (10^15), a septillion
(10^24), a googol (10^100) and three founders. Each starts a new world.
The corresponding launch flags are `--quadrillion`, `--septillion` and
`--googol`. Large worlds start with 1,000 active groups. Counts are
represented populations. The screen reports the current view.

Scroll into a group or use **Dive** to enter the nearest visible group
to the center. **Back** returns to the previous view. Outer siblings
pause during a dive and the parent receives the updated population,
energy and gut on return. Unexplored groups generate up to 100 children
per level. The navigation stack holds up to 80,000 suspended members.
A fresh googol takes 49 dives to reach single units along a pristine path.

The open plane has no radial wall. Ending a pan in empty space discovers
another three-cell pocket with coordinate-dependent strains. These pockets
join the simulation when discovered. The engine does not precompute an
infinite background.

Every division adds a ring or a copy of the active group. A basal supply
allows continued growth, and digestion shortens the division interval.
The first division starts after about two seconds at 30 steps per second.
Later divisions usually take four to nine seconds. Compatible living cores
attract as they approach. When the neighbor search detects touching surfaces, the connected
set becomes one moving body in that same step. In crowded bins the sampling
limit can defer a contact. The new ring combines
their areas up to a radius of 0.36. Separating daughters, organs, prey and
dead matter follow their own rules. The ecology also reuses food slots for specialized organs.

Zooming out or reaching the 10,000-body working budget combines spatial
neighbors. Children follow their parent's bin where possible. Each group
moves as one ring with a mass-weighted center, velocity, energy and gut.
A representative child provides its role and strain. The grid treats
each active body as one sample. Zooming in restores local offsets and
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

In Grow, **−** and **+** start a new world at the adjacent level. The
number is an abstraction index. It does not specify a length in meters.
Use **Dive** on a numbered example to follow one body to a finer level
and **Back** to return. The three-founder world and the large population
presets stay in the cell model during ordinary cell inspection.
The preset ladder is an illustrative mapping. Each unexplored body in the numbered examples
represents 100 subunits per remaining level. A fish does not have a
biologically measured cell count here.

| Level | What moves | Model |
|---|---|---|
| 0 | Atoms | Truncated, softened Lennard-Jones pair forces |
| 1 | Molecules | Three-body clusters with two spring bonds and an angular distance constraint |
| 2 | Metal lattice | Triangular elastic network with damped longitudinal waves |
| 3 | DNA | Driven projection of two spring chains with paired sites |
| 4 | Cells | Fluid transfers, contact, fusion, digestion and division |
| 5 | Organisms | Propelled cores and pulsating membranes of linked rings |
| 6 | Fish and plants | Steering, flexible spines, fins, feeding, rooted fronds and steady plant energy replenishment |
| 7 | Humans | Pedestrian separation and routes to less congested gathering points |
| 8 | Civilization | Five settlements, production, consumption and couriers carrying surplus to deficits |
| 9 | Planets | A star and orbiting bodies with pairwise softened Newtonian gravity |

Run `./eco --level 6` for the aquarium or `./eco --bench --level 9 --steps 600`
for orbital dynamics. The headless benchmark reports the longest measured
solver step in microseconds. It excludes drawing, input and presentation.
The models use dimensionless units. Physics is integrated locally at the
active level. The material and orbital laws are simplified and the living
and social behavior is procedural. These examples do not predict real
chemistry, genetics, ecology, societies or astronomical systems.
