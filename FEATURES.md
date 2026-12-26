# eco feature index

The index counts each selectable field or rest shape separately. Modes in
each table start at zero. The remaining entries are individual mechanisms.

## 1–25 · Current fields

See [fields.blood](fields.blood). Mode is the row start plus the column offset.

| Start | +0 | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| 0 | Ambient waves | Single eddy | Radial ripples | Rotating saddle | Sliding layers |
| 5 | Meandering jet | Vortex dipole | Orbiting pair | Taylor–Green cells | Double gyre |
| 10 | Tidal channel | Annular current | Source and sink | Spiral drain | Standing wave |
| 15 | Wobbling rotation | Counter-rotating bands | Six-sector strain | Alternating shear | Travelling rolls |
| 20 | Travelling compression | Blinking vortices | Nozzle | Plume | Multiscale drift |

## 26–45 · Spring rest shapes

See [structures.blood](structures.blood). Each shape provides both positions
and a parent tree. Circular layouts have no additional closing spring.

| Start | +0 | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| 0 | Filament | Sine chain | Zigzag | Crescent | Ring |
| 5 | Ellipse | Rosette | Gear | Spiral | Sunflower |
| 10 | Twin curls | Spokes | Binary tree | Fishbone | Square lattice |
| 15 | Triangular lattice | Honeycomb | Nested rings | Twin ribbons | Fan |

## 46–65 · Fluid and particle mechanics

See [hybrid.blood](hybrid.blood) and [sph.blood](sph.blood).

46. Sparse hash grid with signed coordinates
47. Generation-stamped slot reuse
48. Bilinear mass deposition
49. Momentum-weighted nodal velocity
50. Compression-only grid stress
51. Zero normal derivative at grid knots
52. Low-mass stabilization
53. PIC velocity interpolation
54. FLIP velocity increments
55. Ambient velocity relaxation
56. Soft radial containment
57. Displacement limiter
58. Half-neighborhood pair search
59. Compact poly6 density kernel
60. Symmetric pair pressure
61. Size-dependent contact radius
62. Minimum separation force
63. Pairwise shear damping
64. Same-role cohesion
65. Local vortex impulse

## 66–100 · Structures, behavior and inheritance

See [bodies.blood](bodies.blood) and [ecology.blood](ecology.blood).

66. Rest-length springs
67. Axial spring damping
68. Stretch fracture
69. Parent-loss detachment
70. Nutrient maturation
71. Spontaneous germination
72. Photosynthetic growth
73. Periodic lighting
74. Density-dependent shading
75. Plant energy sharing
76. Budding at local nutrient sites
77. Nearest edible target selection
78. Hunger-dependent pursuit
79. Predator avoidance
80. Grazing
81. Scavenging
82. Animal predation
83. Bite cooldown
84. Recoil impulses
85. Damage and health
86. Armor mitigation and backlash
87. Metabolic healing cost
88. Delayed digestion
89. Appendage upkeep
90. Jaw extension
91. Oscillating fin thrust
92. Organ regrowth
93. Starvation
94. Age-dependent death
95. Detritus recycling
96. Food-funded reproduction
97. Parent-to-offspring trait transfer
98. Single-bit mutation
99. Lineage tracking
100. Surviving generation depth
