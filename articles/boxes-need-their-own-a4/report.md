# Box-fit test: V-sizes vs other box systems

109 household objects: 103 fixed-shape objects plus 6 round containers (cans, jars, bottles, tubs) whose footprint must be square but whose proportions are free. Free-form packaging (cartons, bags, boxes, bottles) is excluded because it would simply be made to fit any system. Dimensions are estimates (see objects.csv). Rotation allowed.

## 1. Shape efficiency (unlimited sizes)

Fill = object volume ÷ smallest box of that shape that holds it, box scaled continuously. Isolates the *shape* from the size ladder. A round container fills π/4 of a square-based box at best, so its score depends only on how square the box's squarest face is.

| System | Mean | Median | Geo-mean | ≥50% fill | Round containers | Wins |
|---|---|---|---|---|---|---|
| V-sizes 1 : ∛2 : ∛4 | 40.7% | 44.9% | 27.8% | 40.4% | 62.3% | 8 |
| Cube 1 : 1 : 1 | 30.0% | 24.4% | 17.3% | 20.2% | 78.5% | 6 |
| Golden cuboid 1 : φ : φ² | 39.7% | 40.3% | 31.4% | 32.1% | 48.5% | 43 |
| Golden prism 1 : 1 : φ | 38.0% | 35.9% | 26.4% | 36.7% | 78.5% | 6 |
| A-box 1 : 1 : √2 | 38.4% | 35.6% | 25.9% | 36.7% | 78.5% | 3 |
| 2:3:4 shape | 42.7% | 43.9% | 31.3% | 45.0% | 58.9% | 37 |
| Best single shape (1 : 1.50 : 2.09) | 42.9% | 44.1% | 31.9% | 43.1% | 56.3% | – |

Wins = fixed-shape objects for which that shape is the best of the six named shapes.

### By object shape

Chunky = shortest side ≥ ¼ of longest (72). Flat/long = the rest (37).

| System | Chunky mean | Flat/long mean |
|---|---|---|
| V-sizes 1 : ∛2 : ∛4 | 55.8% | 11.3% |
| Cube 1 : 1 : 1 | 42.4% | 5.8% |
| Golden cuboid 1 : φ : φ² | 51.0% | 17.6% |
| Golden prism 1 : 1 : φ | 52.0% | 10.9% |
| A-box 1 : 1 : √2 | 52.8% | 10.3% |
| 2:3:4 shape | 57.2% | 14.5% |
| Best single shape (1 : 1.50 : 2.09) | 57.1% | 15.3% |

Best shape for chunky objects only: **1 : 1.32 : 1.85** (57.7%). For flat/long only: **1 : 4.20 : 6.04** (36.5%).

### By category (mean shape efficiency)

| Category | n | V-sizes | Cube | Golden cuboid | Golden prism | A-box | 2:3:4 | Best for category |
|---|---|---|---|---|---|---|---|---|
| bathroom | 4 | 20.5% | 13.4% | 26.3% | 16.3% | 17.0% | 25.0% | 1 : 2.42 : 3.38 (41.3%) |
| books_office | 9 | 13.7% | 7.5% | 21.3% | 13.1% | 12.6% | 17.5% | 1 : 4.81 : 6.84 (48.4%) |
| clothing | 10 | 41.9% | 23.7% | 49.6% | 33.7% | 35.8% | 49.0% | 1 : 1.83 : 2.50 (56.2%) |
| electronics | 25 | 37.2% | 23.8% | 42.9% | 32.6% | 32.2% | 42.9% | 1 : 1.83 : 2.50 (44.5%) |
| grocery | 8 | 58.9% | 72.6% | 46.9% | 71.9% | 71.5% | 55.3% | 1 : 1.00 : 2.35 (76.2%) |
| home | 12 | 40.6% | 25.9% | 40.6% | 42.6% | 39.8% | 47.2% | 1 : 1.45 : 2.07 (47.7%) |
| kitchen | 24 | 54.5% | 35.5% | 43.5% | 47.1% | 49.5% | 52.1% | 1 : 1.32 : 1.72 (55.0%) |
| tools_cleaning | 8 | 32.3% | 29.9% | 33.5% | 28.7% | 28.5% | 34.8% | 1 : 1.87 : 2.23 (40.4%) |
| toys_games | 9 | 39.6% | 36.8% | 31.6% | 40.5% | 41.7% | 33.4% | 1 : 1.11 : 1.66 (42.2%) |

## 2. How special is 1 : 1.26 : 1.59?

V shape mean efficiency 40.7% vs best possible single shape 42.9% (V reaches 94.8% of optimum).

Mean efficiency for shape 1 : a : b (rows a, columns b):

| a \ b | 1.26 | 1.33 | 1.5 | 1.59 | 2 | 2.5 | 3 | 4 |
|---|---|---|---|---|---|---|---|---|
| **1** | 36.5% | 37.5% | 38.6% | 38.2% | 36.5% | 33.9% | 31.0% | 27.3% |
| **1.26** | 34.4% | 36.0% | 39.4% | 40.7% | 41.4% | 38.0% | 34.4% | 29.9% |
| **1.33** | | 35.3% | 38.8% | 40.3% | 42.4% | 38.7% | 35.0% | 30.3% |
| **1.5** | | | 37.0% | 38.5% | 42.7% | 40.3% | 36.4% | 31.4% |
| **2** | | | | | 38.5% | 40.7% | 38.1% | 31.9% |
| **3** | | | | | | | 33.6% | 32.2% |

## 3. Real ladders (discrete sizes, 97% goods envelope)

Each object goes in the smallest size whose 97% goods envelope holds it. Single-shape systems get one size per volume doubling, like V-sizes. Results are averaged over every possible ladder anchor; the stated anchor is shown separately. The grid systems (listed last) break the one-size-per-doubling rule on purpose: they offer every box whose sides are multiples of their module, so they are compared as a different kind of system, between the ladders and made-to-measure boxes. On grids, reshapeable goods (round containers, packaged goods) get the smallest box whose longest side is at most 2× its shortest, so redesigned packs stay box-shaped rather than needle-shaped. Grids get no half-step carriers: they already have every size.

| System | As anchored | Avg over anchors | Best anchor | Worst anchor | Sizes from ~1 L to 1 m³ | Sizes used, as anchored |
|---|---|---|---|---|---|---|
| V-sizes, halving ladder (V0 = 794×1000×1260) | 27.1% | 26.8% | 28.3% | 25.2% | 11 | 14 |
| Cube 1 : 1 : 1 | 20.7% | 19.7% | 21.6% | 18.1% | 11 | 15 |
| Golden cuboid 1 : φ : φ² | 25.7% | 26.1% | 27.2% | 25.0% | 11 | 12 |
| Golden prism 1 : 1 : φ | 25.9% | 25.0% | 26.3% | 23.2% | 11 | 13 |
| A-box 1 : 1 : √2 | 25.0% | 25.3% | 26.4% | 23.9% | 11 | 14 |
| 2:3:4 shape | 27.8% | 28.1% | 29.7% | 26.5% | 11 | 14 |
| Best single shape (1 : 1.50 : 2.09) | 27.1% | 28.2% | 29.4% | 26.6% | 11 | 13 |
| 2:3:4 halving ladder (800×1200×1600 → 800×800×1200 → 600×800×800 → 400×600×800 …) | 24.9% | 25.6% | 28.2% | 23.2% | 10 | 12 |
| 2:3:4 shape, round sizes only (…200×300×400, 400×600×800…; 8× volume steps) | 16.3% | 16.4% | 18.9% | 14.5% | 3 | 5 |
| A-box on A-ladder (A4 box = 210×210×297; 2.83× volume steps) | 21.2% | 21.8% | 23.2% | 19.5% | 7 | 10 |
| Best halving ladder for this list (1 : 1.275 : 1.650) | 27.2% | 26.8% | 28.6% | 25.4% | 11 | 13 |
| V rounded to ISO R10 numbers (800×1000×1250 = 1 m³, 630×800×1000 …) | 26.7% | 26.7% | 26.7% | 26.7% | 11 | 14 |
| 100 mm grid (every side a multiple of 100 mm, up to 3 m) | 36.7% | 36.7% | 36.7% | 36.7% | 1573 | 37 |
| 100 mm grid, 25 mm steps up to 300 mm | 60.6% | 60.6% | 60.6% | 60.6% | 6792 | 95 |
| ×1.5 grid (sides from …296, 444, 667, 1000, 1500, 2250, 3375 mm) | 50.4% | 50.4% | 50.4% | 50.4% | 417 | 68 |
| ×∛2 grid (any three V lengths: …500, 630, 794, 1000, 1260 mm) | 66.1% | 66.1% | 66.1% | 66.1% | 1939 | 93 |
| Thinned V grid, K = 2 (gaps 0, 1, 2, 4, 7, 11, 17) | 56.4% | 56.4% | 56.4% | 56.4% | 259 | 77 |

Objects under 1 litre (34 of 109), mean fill as anchored: V-sizes, halving ladder (V0 = 794×1000×1260) 20.9%; 100 mm grid (every side a multiple of 100 mm, up to 3 m) 17.9%; 100 mm grid, 25 mm steps up to 300 mm 49.1%; ×1.5 grid (sides from …296, 444, 667, 1000, 1500, 2250, 3375 mm) 48.9%; ×∛2 grid (any three V lengths: …500, 630, 794, 1000, 1260 mm) 62.1%; Thinned V grid, K = 2 (gaps 0, 1, 2, 4, 7, 11, 17) 52.6%.

## 4. Packaging material

Cardboard needed to box every object on the list once, averaged over anchors. *Surface* = the box's six faces. *RSC board* = a regular slotted carton blank, 2(L+W)×(H+W), whose top and bottom flaps double up, in its cheapest orientation. *vs custom* = box surface ÷ surface of a snug made-to-measure box (a square prism for round containers).

Surface per litre of box, unit-volume shape vs cube: V 1.8%, 2:3:4 4.2%, golden cuboid 7.9%, A-box 1.3%, golden prism 2.5% more than a cube.

| System | Surface (m²) | RSC board (m²) | RSC vs V | Mean box surface vs custom |
|---|---|---|---|---|
| V-sizes, halving ladder (V0 = 794×1000×1260) | 80.93 | 97.63 | +0.0% | 3.07× |
| Cube 1 : 1 : 1 | 118.02 | 157.36 | +61.2% | 4.44× |
| Golden cuboid 1 : φ : φ² | 74.57 | 83.37 | -14.6% | 2.72× |
| Golden prism 1 : 1 : φ | 82.96 | 102.54 | +5.0% | 3.06× |
| A-box 1 : 1 : √2 | 84.66 | 106.77 | +9.4% | 3.18× |
| 2:3:4 shape | 74.18 | 85.59 | -12.3% | 2.79× |
| Best single shape (1 : 1.50 : 2.09) | 72.93 | 83.77 | -14.2% | 2.74× |
| 2:3:4 halving ladder (800×1200×1600 → 800×800×1200 → 600×800×800 → 400×600×800 …) | 86.09 | 104.06 | +6.6% | 3.23× |
| 2:3:4 shape, round sizes only (…200×300×400, 400×600×800…; 8× volume steps) | 126.25 | 145.67 | +49.2% | 4.75× |
| A-box on A-ladder (A4 box = 210×210×297; 2.83× volume steps) | 96.04 | 121.13 | +24.1% | 3.61× |
| Best halving ladder for this list (1 : 1.275 : 1.650) | 80.94 | 97.64 | +0.0% | 3.07× |
| V rounded to ISO R10 numbers (800×1000×1250 = 1 m³, 630×800×1000 …) | 82.29 | 99.27 | +1.7% | 3.07× |
| 100 mm grid (every side a multiple of 100 mm, up to 3 m) | 47.66 | 54.44 | -44.2% | 2.24× |
| 100 mm grid, 25 mm steps up to 300 mm | 39.00 | 43.55 | -55.4% | 1.37× |
| ×1.5 grid (sides from …296, 444, 667, 1000, 1500, 2250, 3375 mm) | 49.58 | 55.04 | -43.6% | 1.61× |
| ×∛2 grid (any three V lengths: …500, 630, 794, 1000, 1260 mm) | 39.59 | 44.13 | -54.8% | 1.31× |
| Thinned V grid, K = 2 (gaps 0, 1, 2, 4, 7, 11, 17) | 45.05 | 50.29 | -48.5% | 1.46× |
| Custom made-to-measure boxes | 29.94 | 33.50 | -65.7% | 1.00× |

For one box of fixed volume, an RSC uses the least board at 1 : 2.00 : 2.00 (the packaging rule of thumb L:W:H = 2:1:2). Relative board per litre: that optimum 1.00, V 1.031, 2:3:4 1.010, cube 1.120, golden cuboid 1.013.

## 5. Halving ladders

Any box whose longest side is at most 2× its shortest can be halved forever: halve the longest side, then the next, then the next, and after three cuts you are back to the starting shape at half the size. The ladder cycles through three shapes; V-sizes are the one case where all three are the same.

- **V**: 1 : 1.26 : 1.59 → 1 : 1.26 : 1.59 → 1 : 1.26 : 1.59 (geometric mean shape 1 : 1.260 : 1.587)
- **2:3:4**: 1 : 1.50 : 2.00 → 1 : 1.00 : 1.50 → 1 : 1.33 : 1.33 (geometric mean shape 1 : 1.260 : 1.587)
- **Best**: 1 : 1.27 : 1.65 → 1 : 1.21 : 1.55 → 1 : 1.29 : 1.57 (geometric mean shape 1 : 1.260 : 1.587)

Every halving ladder averages out to exactly 1 : ∛2 : ∛4 (1 : 1.260 : 1.587). V-sizes are that average with no variation.

2:3:4 ladder sizes from a Euro-pallet footprint:

1200×1600×1600 (3072.000 L) → 800×1200×1600 (1536.000 L) → 800×800×1200 (768.000 L) → 600×800×800 (384.000 L) → 400×600×800 (192.000 L) → 400×400×600 (96.000 L) → 300×400×400 (48.000 L) → 200×300×400 (24.000 L) → 200×200×300 (12.000 L) → 150×200×200 (6.000 L) → 100×150×200 (3.000 L) → 100×100×150 (1.500 L) → 75×100×100 (0.750 L) → 50×75×100 (0.375 L) → 50×50×75 (0.188 L) → 37.5×50×50 (0.094 L) → 25×37.5×50 (0.047 L)

## 6. Robustness to bad estimates

Every fixed-shape object's dimensions jittered (log-normal σ = 15%), 200 trials, ladder fill averaged over anchors. Rank of each system:

| System | #1 | #2 | #3 | #4 | #5 |
|---|---|---|---|---|---|
| V-sizes, halving ladder (V0 = 794×1000×1260) | 0.0% | 22.0% | 40.0% | 38.0% | 0.0% |
| Golden cuboid 1 : φ : φ² | 6.5% | 55.0% | 2.5% | 35.5% | 0.5% |
| 2:3:4 shape | 93.5% | 6.5% | 0.0% | 0.0% | 0.0% |
| 2:3:4 halving ladder (800×1200×1600 → 800×800×1200 → 600×800×800 → 400×600×800 …) | 0.0% | 0.0% | 0.0% | 0.5% | 99.5% |
| Best halving ladder for this list (1 : 1.275 : 1.650) | 0.0% | 16.5% | 57.5% | 26.0% | 0.0% |

V fill ÷ 2:3:4-ladder fill: median 1.057, range 1.029–1.093.

## 7. Multi-item orders

From here on items travel as they arrive in an order: the 9 flat devices with a listed retail box (phones, tablets, laptops, TV, keyboard…) ship in that box, which is much less flat than the device. Its volume counts as product, as a cereal box's does. Everything else ships bare.

600 random orders of 2–6 items drawn from the list (repeats allowed), the same orders for every system, averaged over 12 ladder anchors.

- **Packaged:** each item ships in its own goods pack (the smallest size of that system that holds it), and the packs go into the smallest carrier of the same system that holds them all. This is the V-size world. Fill = object volume ÷ carrier volume.
  - Halving ladders (V, 2:3:4 ladder) are exact: any packs whose volumes add up to a carrier fit inside it.
  - Other systems need a 3D packing search. *Best case* shows the result if any set of packs that fits by volume could always be packed, an optimistic upper bound: fitting by volume doesn't mean a packing exists.
- **Bare:** items go straight into a carrier in snug made-to-measure packs, packed by the same search for every system. This tests carrier shape alone.
- **Hybrid:** fixed-shape items in snug packs, reshapeable goods (round containers, packaged goods) in their system's standard packs, packed by search. This is the system the article proposes.
- The packer tries extreme-point first-fit passes, then a backtracking search over the same points. It packs every V order (each one is known to have a perfect packing), and a 10× larger search budget changes no result.

| System | Packaged fill | Packaged best case | Carrier filled by packs | Bare fill | Hybrid fill | Carrier board per order | Hybrid carrier board | Packaged, 2-item orders | Packaged, 6-item orders | Hybrid carrier sizes used |
|---|---|---|---|---|---|---|---|---|---|---|
| V-sizes, halving ladder (V0 = 794×1000×1260) | 17.3% | 17.3% | 67.6% | 33.4% | 33.4% | 3.42 m² | 2.12 m² | 18.0% | 16.7% | 10 |
| V-sizes, packed by the heuristic instead (sanity check) | 17.3% | 17.3% | 67.6% | 33.4% | 33.4% | 3.42 m² | 2.12 m² | 18.0% | 16.7% | 10 |
| Cube 1 : 1 : 1 | 4.0% | 10.3% | 26.8% | 23.3% | 23.1% | 10.45 m² | 3.36 m² | 4.5% | 4.2% | 11 |
| Golden cuboid 1 : φ : φ² | 12.0% | 18.0% | 45.6% | 34.0% | 33.9% | 3.81 m² | 1.84 m² | 13.4% | 11.7% | 10 |
| Golden prism 1 : 1 : φ | 8.4% | 15.1% | 37.7% | 30.6% | 30.5% | 5.34 m² | 2.21 m² | 9.3% | 8.0% | 11 |
| A-box 1 : 1 : √2 | 9.2% | 15.4% | 40.2% | 31.0% | 30.9% | 5.33 m² | 2.32 m² | 9.6% | 9.8% | 11 |
| 2:3:4 shape | 13.4% | 19.2% | 48.0% | 33.6% | 33.6% | 3.74 m² | 1.99 m² | 13.0% | 14.0% | 10 |
| Best single shape (1 : 1.50 : 2.09) | 13.7% | 19.5% | 48.1% | 34.1% | 34.0% | 3.65 m² | 1.94 m² | 13.2% | 14.6% | 10 |
| 2:3:4 halving ladder (800×1200×1600 → 800×800×1200 → 600×800×800 → 400×600×800 …) | 15.8% | 15.8% | 67.4% | 31.0% | 30.9% | 3.65 m² | 2.28 m² | 16.4% | 15.6% | 11 |
| 2:3:4 shape, round sizes only (…200×300×400, 400×600×800…; 8× volume steps) | 3.7% | 3.7% | 24.2% | 19.7% | 19.4% | 11.32 m² | 3.37 m² | 2.8% | 4.5% | 4 |
| A-box on A-ladder (A4 box = 210×210×297; 2.83× volume steps) | 5.7% | 10.7% | 30.2% | 26.7% | 26.6% | 7.41 m² | 2.63 m² | 6.1% | 6.0% | 8 |
| Best halving ladder for this list (1 : 1.275 : 1.650) | 17.5% | 17.5% | 67.7% | 33.7% | 33.7% | 3.45 m² | 2.15 m² | 18.1% | 17.0% | 10 |
| V rounded to ISO R10 numbers (800×1000×1250 = 1 m³, 630×800×1000 …) | 17.3% | 17.4% | 67.1% | 33.4% | 33.4% | 3.46 m² | 2.13 m² | 18.3% | 16.8% | 10 |
| 100 mm grid (every side a multiple of 100 mm, up to 3 m) | 42.0% | 44.7% | 90.3% | 51.7% | 51.6% | 1.54 m² | 1.34 m² | 38.7% | 43.8% | 134 |
| 100 mm grid, 25 mm steps up to 300 mm | 53.0% | 62.1% | 80.2% | 59.2% | 59.3% | 1.37 m² | 1.26 m² | 53.2% | 53.2% | 317 |
| ×1.5 grid (sides from …296, 444, 667, 1000, 1500, 2250, 3375 mm) | 34.0% | 39.1% | 69.2% | 45.3% | 45.1% | 1.97 m² | 1.58 m² | 34.7% | 33.7% | 84 |
| ×∛2 grid (any three V lengths: …500, 630, 794, 1000, 1260 mm) | 48.9% | 57.8% | 72.7% | 56.8% | 56.7% | 1.49 m² | 1.33 m² | 49.9% | 48.4% | 208 |
| Thinned V grid, K = 2 (gaps 0, 1, 2, 4, 7, 11, 17) | 38.4% | 46.8% | 66.0% | 51.0% | 50.7% | 1.83 m² | 1.44 m² | 38.9% | 38.2% | 104 |

### With half-step carriers

A V box plus the next size down, side by side, is still a box: the longest side × 1.5 (shape 1 : 1.26 : 2.38, 6.4% more surface per litre than a cube vs 1.8% for V). Its long side is 2.38× its short side, but the next V space up only allows 2×, so on a V shelf or in a V truck bay it needs the space two sizes up, or shares it with a second half-step carrier.

Adding these as carrier sizes (goods packs unchanged) puts a carrier at every 1× and 1.5× step. Halving ladders stay exact: packs adding up to 1.5 sizes always fit one full slot plus one half slot. Single-shape systems get the same help: a carrier of their shape at 1.5× the volume.

| System | Packaged fill | Packaged best case | Carrier filled by packs | Bare fill | Hybrid fill | Carrier board per order | Hybrid carrier board | Packaged, 2-item orders | Packaged, 6-item orders | Hybrid carrier sizes used |
|---|---|---|---|---|---|---|---|---|---|---|
| V-sizes, halving ladder (V0 = 794×1000×1260) | 20.9% | 20.9% | 81.7% | 39.6% | 39.5% | 2.95 m² | 1.75 m² | 22.8% | 20.1% | 19 |
| V-sizes, packed by the heuristic instead (sanity check) | 20.9% | 20.9% | 81.7% | 39.6% | 39.5% | 2.95 m² | 1.75 m² | 22.8% | 20.1% | 19 |
| Cube 1 : 1 : 1 | 4.6% | 12.4% | 31.3% | 27.2% | 27.0% | 9.23 m² | 2.98 m² | 5.2% | 4.8% | 19 |
| Golden cuboid 1 : φ : φ² | 14.2% | 21.7% | 54.1% | 39.7% | 39.5% | 3.33 m² | 1.63 m² | 15.3% | 14.0% | 18 |
| Golden prism 1 : 1 : φ | 9.7% | 18.3% | 43.9% | 35.6% | 35.6% | 4.72 m² | 1.96 m² | 10.5% | 9.6% | 19 |
| A-box 1 : 1 : √2 | 11.4% | 18.6% | 50.0% | 36.2% | 36.1% | 4.56 m² | 2.06 m² | 12.0% | 11.7% | 19 |
| 2:3:4 shape | 15.5% | 23.1% | 55.4% | 39.3% | 39.2% | 3.34 m² | 1.76 m² | 15.1% | 16.2% | 17 |
| Best single shape (1 : 1.50 : 2.09) | 16.0% | 23.5% | 56.2% | 39.7% | 39.6% | 3.24 m² | 1.73 m² | 15.8% | 16.8% | 17 |
| 2:3:4 halving ladder (800×1200×1600 → 800×800×1200 → 600×800×800 → 400×600×800 …) | 19.0% | 19.0% | 81.6% | 37.1% | 37.1% | 3.18 m² | 1.82 m² | 20.7% | 18.4% | 19 |
| 2:3:4 shape, round sizes only (…200×300×400, 400×600×800…; 8× volume steps) | 4.2% | 7.5% | 29.1% | 25.5% | 25.1% | 9.98 m² | 2.70 m² | 4.5% | 4.6% | 7 |
| A-box on A-ladder (A4 box = 210×210×297; 2.83× volume steps) | 7.7% | 14.8% | 40.4% | 33.3% | 33.1% | 5.89 m² | 2.21 m² | 8.2% | 8.0% | 14 |
| Best halving ladder for this list (1 : 1.275 : 1.650) | 21.0% | 21.0% | 81.8% | 39.9% | 39.8% | 2.98 m² | 1.73 m² | 22.9% | 20.3% | 19 |
| V rounded to ISO R10 numbers (800×1000×1250 = 1 m³, 630×800×1000 …) | 21.0% | 21.0% | 81.4% | 39.9% | 39.8% | 2.97 m² | 1.73 m² | 22.9% | 20.6% | 18 |
| 100 mm grid (every side a multiple of 100 mm, up to 3 m) | 42.0% | 44.7% | 90.3% | 51.7% | 51.6% | 1.54 m² | 1.34 m² | 38.7% | 43.8% | 134 |
| 100 mm grid, 25 mm steps up to 300 mm | 53.0% | 62.1% | 80.2% | 59.2% | 59.3% | 1.37 m² | 1.26 m² | 53.2% | 53.2% | 317 |
| ×1.5 grid (sides from …296, 444, 667, 1000, 1500, 2250, 3375 mm) | 34.0% | 39.1% | 69.2% | 45.3% | 45.1% | 1.97 m² | 1.58 m² | 34.7% | 33.7% | 84 |
| ×∛2 grid (any three V lengths: …500, 630, 794, 1000, 1260 mm) | 48.9% | 57.8% | 72.7% | 56.8% | 56.7% | 1.49 m² | 1.33 m² | 49.9% | 48.4% | 208 |
| Thinned V grid, K = 2 (gaps 0, 1, 2, 4, 7, 11, 17) | 38.4% | 46.8% | 66.0% | 51.0% | 50.7% | 1.83 m² | 1.44 m² | 38.9% | 38.2% | 104 |

### Realistic mix: everyday packaged goods included (no half-steps)

Orders drawn from all 130 items, including the 21 packaged goods (cereal, milk, pasta, toiletries, games…) left out above. In each system their pack is redesigned to fill its goods envelope exactly, as the brainstorm proposes. *Bare* keeps today's pack shapes, made snug.

| System | Packaged fill | Packaged best case | Carrier filled by packs | Bare fill | Hybrid fill | Carrier board per order | Hybrid carrier board | Packaged, 2-item orders | Packaged, 6-item orders | Hybrid carrier sizes used |
|---|---|---|---|---|---|---|---|---|---|---|
| V-sizes, halving ladder (V0 = 794×1000×1260) | 19.3% | 19.3% | 68.0% | 34.7% | 34.3% | 3.09 m² | 1.94 m² | 19.5% | 17.7% | 11 |
| V-sizes, packed by the heuristic instead (sanity check) | 19.3% | 19.3% | 68.0% | 34.7% | 34.3% | 3.09 m² | 1.94 m² | 19.5% | 17.7% | 11 |
| Cube 1 : 1 : 1 | 4.6% | 12.1% | 26.3% | 23.6% | 22.9% | 9.13 m² | 3.06 m² | 5.0% | 4.1% | 11 |
| Golden cuboid 1 : φ : φ² | 13.2% | 20.0% | 45.5% | 34.9% | 33.7% | 3.41 m² | 1.70 m² | 15.2% | 12.3% | 10 |
| Golden prism 1 : 1 : φ | 9.9% | 17.6% | 38.6% | 31.5% | 30.4% | 4.62 m² | 2.04 m² | 10.4% | 9.2% | 11 |
| A-box 1 : 1 : √2 | 10.2% | 17.7% | 39.8% | 31.9% | 30.9% | 4.73 m² | 2.14 m² | 10.3% | 9.9% | 11 |
| 2:3:4 shape | 14.7% | 21.1% | 48.2% | 34.6% | 33.8% | 3.32 m² | 1.83 m² | 14.4% | 14.4% | 11 |
| Best single shape (1 : 1.50 : 2.09) | 15.0% | 21.5% | 48.2% | 34.9% | 34.1% | 3.25 m² | 1.79 m² | 14.7% | 14.7% | 11 |
| 2:3:4 halving ladder (800×1200×1600 → 800×800×1200 → 600×800×800 → 400×600×800 …) | 17.9% | 17.9% | 67.5% | 31.9% | 31.7% | 3.29 m² | 2.08 m² | 18.6% | 16.6% | 11 |
| 2:3:4 shape, round sizes only (…200×300×400, 400×600×800…; 8× volume steps) | 3.8% | 3.8% | 23.5% | 20.2% | 18.2% | 10.37 m² | 3.21 m² | 3.1% | 4.3% | 4 |
| A-box on A-ladder (A4 box = 210×210×297; 2.83× volume steps) | 6.4% | 12.0% | 30.1% | 27.5% | 26.1% | 6.51 m² | 2.44 m² | 6.7% | 6.2% | 8 |
| Best halving ladder for this list (1 : 1.275 : 1.650) | 19.5% | 19.5% | 67.9% | 34.8% | 34.4% | 3.12 m² | 1.97 m² | 19.6% | 17.8% | 11 |
| V rounded to ISO R10 numbers (800×1000×1250 = 1 m³, 630×800×1000 …) | 19.3% | 19.4% | 67.3% | 34.9% | 34.1% | 3.10 m² | 1.96 m² | 19.9% | 17.3% | 11 |
| 100 mm grid (every side a multiple of 100 mm, up to 3 m) | 43.1% | 45.7% | 90.2% | 52.0% | 50.4% | 1.42 m² | 1.27 m² | 41.0% | 45.1% | 128 |
| 100 mm grid, 25 mm steps up to 300 mm | 54.7% | 64.0% | 80.6% | 59.9% | 60.2% | 1.26 m² | 1.17 m² | 55.0% | 55.5% | 321 |
| ×1.5 grid (sides from …296, 444, 667, 1000, 1500, 2250, 3375 mm) | 35.1% | 40.7% | 68.6% | 45.9% | 44.8% | 1.78 m² | 1.47 m² | 35.0% | 34.8% | 83 |
| ×∛2 grid (any three V lengths: …500, 630, 794, 1000, 1260 mm) | 50.7% | 59.9% | 73.1% | 58.2% | 57.9% | 1.37 m² | 1.22 m² | 54.2% | 49.9% | 195 |
| Thinned V grid, K = 2 (gaps 0, 1, 2, 4, 7, 11, 17) | 40.4% | 49.6% | 66.2% | 53.0% | 52.0% | 1.68 m² | 1.32 m² | 43.3% | 38.5% | 104 |

### Realistic mix: everyday packaged goods included (half-step carriers)

Orders drawn from all 130 items, including the 21 packaged goods (cereal, milk, pasta, toiletries, games…) left out above. In each system their pack is redesigned to fill its goods envelope exactly, as the brainstorm proposes. *Bare* keeps today's pack shapes, made snug.

| System | Packaged fill | Packaged best case | Carrier filled by packs | Bare fill | Hybrid fill | Carrier board per order | Hybrid carrier board | Packaged, 2-item orders | Packaged, 6-item orders | Hybrid carrier sizes used |
|---|---|---|---|---|---|---|---|---|---|---|
| V-sizes, halving ladder (V0 = 794×1000×1260) | 23.3% | 23.3% | 82.3% | 41.0% | 40.8% | 2.65 m² | 1.60 m² | 25.0% | 20.9% | 18 |
| V-sizes, packed by the heuristic instead (sanity check) | 23.3% | 23.3% | 82.3% | 41.0% | 40.8% | 2.65 m² | 1.60 m² | 25.0% | 20.9% | 18 |
| Cube 1 : 1 : 1 | 5.5% | 14.6% | 31.2% | 27.6% | 26.6% | 8.05 m² | 2.72 m² | 6.0% | 4.9% | 20 |
| Golden cuboid 1 : φ : φ² | 15.7% | 24.1% | 54.1% | 40.7% | 39.5% | 2.98 m² | 1.51 m² | 17.4% | 14.9% | 19 |
| Golden prism 1 : 1 : φ | 11.4% | 21.2% | 44.4% | 36.7% | 35.5% | 4.12 m² | 1.81 m² | 12.0% | 10.7% | 19 |
| A-box 1 : 1 : √2 | 12.8% | 21.3% | 49.6% | 37.3% | 36.1% | 4.05 m² | 1.90 m² | 13.2% | 12.1% | 19 |
| 2:3:4 shape | 16.9% | 25.4% | 55.3% | 40.4% | 39.4% | 3.00 m² | 1.62 m² | 16.4% | 16.6% | 19 |
| Best single shape (1 : 1.50 : 2.09) | 17.5% | 25.8% | 56.3% | 40.7% | 39.7% | 2.90 m² | 1.59 m² | 17.5% | 17.1% | 20 |
| 2:3:4 halving ladder (800×1200×1600 → 800×800×1200 → 600×800×800 → 400×600×800 …) | 21.6% | 21.6% | 82.0% | 38.1% | 38.2% | 2.85 m² | 1.66 m² | 23.5% | 19.4% | 19 |
| 2:3:4 shape, round sizes only (…200×300×400, 400×600×800…; 8× volume steps) | 4.5% | 8.5% | 28.9% | 26.2% | 23.3% | 8.83 m² | 2.60 m² | 4.6% | 4.5% | 8 |
| A-box on A-ladder (A4 box = 210×210×297; 2.83× volume steps) | 8.7% | 16.9% | 40.4% | 34.3% | 32.5% | 5.20 m² | 2.05 m² | 9.2% | 8.1% | 13 |
| Best halving ladder for this list (1 : 1.275 : 1.650) | 23.5% | 23.5% | 82.4% | 41.1% | 41.0% | 2.68 m² | 1.59 m² | 25.1% | 21.0% | 19 |
| V rounded to ISO R10 numbers (800×1000×1250 = 1 m³, 630×800×1000 …) | 23.3% | 23.4% | 81.5% | 40.9% | 40.6% | 2.66 m² | 1.61 m² | 25.4% | 20.7% | 18 |
| 100 mm grid (every side a multiple of 100 mm, up to 3 m) | 43.1% | 45.7% | 90.2% | 52.0% | 50.4% | 1.42 m² | 1.27 m² | 41.0% | 45.1% | 128 |
| 100 mm grid, 25 mm steps up to 300 mm | 54.7% | 64.0% | 80.6% | 59.9% | 60.2% | 1.26 m² | 1.17 m² | 55.0% | 55.5% | 321 |
| ×1.5 grid (sides from …296, 444, 667, 1000, 1500, 2250, 3375 mm) | 35.1% | 40.7% | 68.6% | 45.9% | 44.8% | 1.78 m² | 1.47 m² | 35.0% | 34.8% | 83 |
| ×∛2 grid (any three V lengths: …500, 630, 794, 1000, 1260 mm) | 50.7% | 59.9% | 73.1% | 58.2% | 57.9% | 1.37 m² | 1.22 m² | 54.2% | 49.9% | 195 |
| Thinned V grid, K = 2 (gaps 0, 1, 2, 4, 7, 11, 17) | 40.4% | 49.6% | 66.2% | 53.0% | 52.0% | 1.68 m² | 1.32 m² | 43.3% | 38.5% | 104 |

### Half-step trade-off (hybrid system, realistic mix)

Spaces (shelves, racks, lockers, truck bays) only come in ladder sizes. *Space, alone* = object volume ÷ the smallest space the carrier fits in. *Space, shared* = the same if copies of that carrier always share the space (best case for half-steps).

| System | Carriers | Half-step share | Product ÷ carrier | Product ÷ space, alone | Product ÷ space, shared | Carrier board per order |
|---|---|---|---|---|---|---|
| V-sizes, halving ladder (V0 = 794×1000×1260) | full sizes only | 0.0% | 34.3% | 34.3% | 34.3% | 1.94 m² |
| V-sizes, halving ladder (V0 = 794×1000×1260) | with half-steps | 56.1% | 40.8% | 27.3% | 35.4% | 1.60 m² |
| 2:3:4 halving ladder (800×1200×1600 → 800×800×1200 → 600×800×800 → 400×600×800 …) | full sizes only | 0.0% | 31.7% | 31.7% | 31.7% | 2.08 m² |
| 2:3:4 halving ladder (800×1200×1600 → 800×800×1200 → 600×800×800 → 400×600×800 …) | with half-steps | 57.9% | 38.2% | 27.1% | 32.9% | 1.66 m² |
| V rounded to ISO R10 numbers (800×1000×1250 = 1 m³, 630×800×1000 …) | full sizes only | 0.0% | 34.1% | 34.1% | 34.1% | 1.96 m² |
| V rounded to ISO R10 numbers (800×1000×1250 = 1 m³, 630×800×1000 …) | with half-steps | 58.0% | 40.6% | 26.7% | 34.5% | 1.61 m² |

## 8. Made-to-measure overflow

Realistic mix, V-sizes, full sizes only. A fixed-shape item whose *V fit* (product ÷ the smallest V carrier that holds it alone, snug) is under the threshold leaves the V system: it ships alone in a made-to-measure box (its snug box plus the 3% goods allowance). The rest of the order ships in a V carrier as in the hybrid system. Shaped goods always stay in V. Volumes are totals (ratio of sums) over 12 anchors, so big orders count for more than in section 7, which averages per order.

Trucks get two zones, one for V carriers and one for made-to-measure boxes. Both are loaded the same simulated way: boxes arrive on a belt in random order, the loader can reach the next 10, puts the biggest one that fits into the lowest, furthest-back gap of a V−1 bay (2 m³), and closes the bay when none fits (20 bays per zone). V bays filled by arithmetic instead (carriers of a halving ladder can always complete a bay, like buddy allocation) would run at 97.0%, the carrier's share of its space.

| Made-to-measure if V fit under | Items diverted | Orders with a made-to-measure box | Product ÷ V carrier | Product ÷ all boxes | V zone density | Made-to-measure zone density | Truck space for made-to-measure | Product ÷ truck space | …with V bays by arithmetic | Boxes per order | Board per order | V carrier sizes used |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| never (hybrid V) | 0.0% | 0.0% | 23.9% | 23.9% | 87.7% | – | 0.0% | 20.9% | 23.2% | 1.00 | 1.94 m² | 11 |
| 5% | 7.3% | 25.2% | 27.2% | 27.6% | 86.6% | 69.1% | 0.7% | 23.9% | 26.7% | 1.29 | 1.79 m² | 12 |
| 10% | 15.2% | 45.8% | 32.6% | 34.9% | 76.3% | 64.8% | 4.6% | 26.4% | 33.2% | 1.60 | 1.67 m² | 11 |
| 15% | 24.6% | 63.6% | 38.3% | 43.7% | 76.3% | 68.3% | 11.3% | 32.9% | 40.6% | 1.97 | 1.58 m² | 12 |
| 20% | 33.3% | 76.0% | 39.5% | 47.1% | 75.9% | 75.6% | 14.7% | 35.7% | 43.9% | 2.29 | 1.55 m² | 11 |
| 25% | 39.6% | 81.9% | 40.3% | 50.1% | 75.1% | 77.0% | 18.9% | 37.8% | 46.3% | 2.52 | 1.53 m² | 12 |
| 30% | 46.2% | 87.8% | 41.2% | 54.3% | 75.5% | 76.1% | 26.0% | 41.1% | 49.2% | 2.77 | 1.50 m² | 12 |
| 40% | 59.7% | 95.1% | 42.0% | 63.2% | 79.1% | 75.3% | 44.3% | 48.9% | 54.5% | 3.22 | 1.44 m² | 12 |
| every fixed-shape item | 78.8% | 99.2% | 46.7% | 87.2% | 79.4% | 74.4% | 91.4% | 65.3% | 66.3% | 3.73 | 1.29 m² | 9 |

**Reference, no V-sizes at all:** every item (packaged goods in today's pack shapes) in its own made-to-measure box: product ÷ boxes 91.2%, zone density 76.1%, product ÷ truck space 69.4%, 4.01 boxes and 1.26 m² board per order.

Hybrid V carriers averaged per order (the section 7 measure) hold 34.3% product; as a total, 0.0% of V carrier volume is in boxes too big for the 2 m³ bay, left out of the zone density.

Loader reach, zone density (V carriers, hybrid / made-to-measure, every item): reach 1 48.2% / 48.2%; reach 3 69.7% / 65.1%; reach 10 87.7% / 76.1%; reach 30 95.5% / 83.1%.

One item per box (fixed-shape and round items, averaged over 120 anchors), V only / V with made-to-measure under 10% / 15%: bare 26.8% / 49.3% / 54.7%; as shipped 27.6% / 44.4% / 52.3%.

V fit of every fixed-shape item as shipped, worst first (V0 = 1 m³ anchor): Full-size umbrella 0.6%; Pen 0.7%; Chef's knife 1.1%; Magazine 2.2%; Tennis racket 2.2%; Screwdriver 3.1%; Cutting board 3.6%; Skateboard 3.7%; Hammer 4.1%; Compact umbrella 4.5%; A5 notebook 4.8%; Picture frame 8x10 5.2%; Keyboard 5.6%; Baking sheet 6.1%; Frying pan 28 cm with handle 6.8%; TV 55 in (no stand) 8.4%; Folded T-shirt 8.8%; Razor 9.2%; Reusable water bottle 9.4%; Flashlight 9.4%; Stapler 9.8%; Rolled yoga mat 11.0%; Paperback book 12.3%; Folded jeans 12.5%; Electric toothbrush 12.9%; Tablet 11 in 13.5%; Smartphone 13.9%; Sunglasses (folded) 14.8%; Wallet 15.2%; Extension cord (coiled) 15.4%; Power bank 15.7%; Laptop 16 in 16.5%; Dumbbell 5 kg 16.6%; Folded bath towel 16.8%; Game console 16.9%; Hardcover book 17.2%; Ring binder 17.8%; Robot vacuum 18.6%; Dinner plates (stack of 4) 18.7%; Smoke detector 19.5%; Stick vacuum 19.8%; Ream of A4 paper 20.0%; Bed pillow 20.2%; Deck of cards 21.0%; Wi-Fi router 22.1%; Monitor 27 in on stand 22.1%; Bluetooth speaker 22.6%; Laptop 14 in 22.8%; Cereal bowl 22.9%; Folded throw blanket 23.0%; Vase 23.0%; Small toolbox 23.0%; Desk lamp 23.3%; Saucepan with handle 24.1%; Throw pillow 24.3%; Cordless drill 24.6%; Paper towel roll 25.8%; Countertop blender 26.9%; Earbuds case 27.0%; Game controller 28.0%; Folded winter coat 30.2%; Mouse 30.6%; Toilet paper roll 31.0%; Over-ear headphones (folded) 32.1%; Iron 32.3%; Candle in jar 32.8%; Soccer ball 34.1%; Hair dryer 35.0%; Kitchen trash can 35.1%; Dish rack 35.6%; Inkjet printer 35.9%; Pod coffee machine 36.0%; Potted houseplant 36.3%; 10 L bucket 36.3%; Backpack 36.7%; Alarm clock 37.3%; Desk fan 38.4%; Drinking glass 39.3%; Light bulb 40.6%; Baseball cap 40.9%; Air fryer 41.5%; Food container 1 L 41.8%; Slow cooker 43.3%; Smart speaker 43.5%; Charger brick 44.2%; Basketball 44.2%; Tape measure 46.1%; Mug 49.6%; Stand mixer 49.8%; Space heater 50.4%; Pair of sneakers 50.7%; Handbag 50.7%; Toaster oven 53.2%; Drip coffee maker 56.0%; Camera with lens 56.4%; Laundry basket 56.4%; Electric kettle 58.9%; Pair of boots 59.1%; 2-slice toaster 66.8%; Stock pot 68.8%; Teddy bear 69.1%; Bike helmet 71.0%; Microwave 79.6%.

### Free goods snapped to V lengths

The hybrid system with one change: a fixed-shape item's pack is no longer made to measure. It is the smallest box whose sides are allowed lengths and whose 97% goods envelope holds the item (the same rule as a V pack), so free-goods packs line up with V shelves. *V lengths* allows any three V lengths (the ×∛2 grid); *thinned V grid, K = 2* allows only its shapes. Both are anchored with the V ladder, so every anchor uses its own V lengths. Shaped goods keep their V packs and carriers are V-sizes. *Per order* is the section 7 measure; *total* is the ratio of sums.

| Orders | Carriers | Free-goods packs | Product ÷ carrier, per order | Product ÷ carrier, total | Carrier board per order | Carrier sizes used | Free-goods pack sizes used |
|---|---|---|---|---|---|---|---|
| fixed-shape only | full sizes only | snug, made to measure | 33.4% | 23.6% | 2.12 m² | 10 | 102 |
| fixed-shape only | full sizes only | snapped to V lengths | 21.0% | 14.1% | 2.97 m² | 11 | 91 |
| fixed-shape only | full sizes only | snapped to thinned V grid, K = 2 | 18.3% | 8.5% | 3.78 m² | 11 | 73 |
| fixed-shape only | with half-steps | snug, made to measure | 39.5% | 32.3% | 1.75 m² | 19 | 102 |
| fixed-shape only | with half-steps | snapped to V lengths | 25.1% | 20.5% | 2.38 m² | 19 | 91 |
| fixed-shape only | with half-steps | snapped to thinned V grid, K = 2 | 21.8% | 13.9% | 2.89 m² | 19 | 73 |
| realistic mix | full sizes only | snug, made to measure | 34.3% | 23.9% | 1.94 m² | 11 | 102 |
| realistic mix | full sizes only | snapped to V lengths | 22.5% | 14.4% | 2.69 m² | 12 | 91 |
| realistic mix | full sizes only | snapped to thinned V grid, K = 2 | 20.1% | 8.7% | 3.39 m² | 12 | 73 |
| realistic mix | with half-steps | snug, made to measure | 40.8% | 32.8% | 1.60 m² | 18 | 102 |
| realistic mix | with half-steps | snapped to V lengths | 27.0% | 20.9% | 2.16 m² | 20 | 91 |
| realistic mix | with half-steps | snapped to thinned V grid, K = 2 | 23.9% | 14.2% | 2.61 m² | 21 | 73 |

How full the free-goods packs are, item ÷ pack, mean over the 103 fixed-shape items and 12 anchors: snug, made to measure 91.3% (total 91.3%); snapped to V lengths 64.8% (total 65.0%); snapped to thinned V grid, K = 2 54.7% (total 52.8%).

With made-to-measure overflow at 10% V fit (as in the table above, with the same items diverted: V fit is measured on the snug pack, and a pack snapped to V lengths always fits the same smallest V carrier):

| Free-goods packs in V carriers | Product ÷ V carrier | Product ÷ all boxes | V zone density | Made-to-measure zone density | Product ÷ truck space | …with V bays by arithmetic | Board per order | V carrier sizes used |
|---|---|---|---|---|---|---|---|---|
| snug, made to measure | 32.6% | 34.9% | 76.3% | 64.8% | 26.4% | 33.2% | 1.67 m² | 11 |
| snapped to V lengths | 19.9% | 21.6% | 79.0% | 64.8% | 17.0% | 20.7% | 2.24 m² | 12 |
| snapped to thinned V grid, K = 2 | 13.9% | 15.3% | 78.8% | 64.8% | 12.0% | 14.7% | 2.53 m² | 12 |

## 9. Tuned boxes (Amazon's method)

A shipper with its own catalogue doesn't need a shared ladder. It picks K box sizes, each of any shape, that suit its own products, as Amazon did for one network in 2019: 14 hand-picked boxes left 60.5% air; boxes found by its scientists left 58.3% with 14 sizes and 54.4% with 18 ([Gurumoorthy & Hinge, 2022](https://arxiv.org/abs/2202.04277)). Here the same is done for this list. Boxes are tuned by coordinate descent on their sides. To keep them from being fitted to 109 exact items, they are tuned on a catalogue of 40 copies of every item, each side jittered (log-normal σ = 15%), and scored on fresh copies or on the original items.

Amazon's measure differs from the rest of this report in two ways: it is a total (all product volume ÷ all box volume), so big items count for more, and its products are those that ship in a box. So the comparison is run on two lists: every item as shipped (devices in their retail boxes), and an *Amazon-like* list without the 19 soft or flat items that would usually go in a mailer or envelope (clothes, towels, pillows, bags, books, paper, frames, cards) and the 5 big or long ones that usually ship in their own box (TV, stick vacuum, skateboard, full-size umbrella, tennis racket). Product volume is the bounding box, as in a catalogue. Boxes fit snugly (no 3% allowance) unless marked.

| List (Amazon's measure: product ÷ box, total) | Items | V-sizes | V-sizes, 3% allowance | V shape, 14 tuned sizes | Tuned, 8 boxes | Tuned, 11 | Tuned, 14 | Tuned, 18 |
|---|---|---|---|---|---|---|---|---|
| Every item, as shipped | 109 | 17.5% | 16.0% | 19.7% | 28.0% | 35.2% | 38.5% | 41.0% |
| Amazon-like | 85 | 29.3% | 26.7% | 35.1% | 36.7% | 40.9% | 44.8% | 47.4% |
| *Amazon, one network, 2019* | *~75,000 products* | – | – | – | – | – | *39.5% hand-picked, 41.7% tuned* | *45.6%* |

Tuned boxes are scored on a fresh catalogue of jittered copies. *V shape, 14 tuned sizes* keeps the V shape but puts its sizes where the products are, so the gap between it and *V-sizes* is the cost of a fixed ladder, and the gap from it to *Tuned, 14* is the cost of one shape. Amazon's 45.6% is at 18 boxes.

In this report's own measure (mean fill of one bare item per box, 97% goods allowance, as in section 3), tuned for that measure. Cans and jars keep today's shape in a tuned system, since nothing asks them to change.

| System | One item per box | …on jittered copies | RSC board to box every item | Sizes used | Earbuds case | Sneakers | Kettle | 14" laptop |
|---|---|---|---|---|---|---|---|---|
| V-sizes (averaged over anchors) | 26.8% | – | 97.6 m² | – | – | – | – | – |
| Tuned, 8 boxes | 26.8% | 24.9% | 120.4 m² | 8 | 11.6% | 64.9% | 34.2% | 9.1% |
| Tuned, 11 boxes | 31.7% | 29.2% | 87.0 m² | 11 | 13.1% | 69.2% | 37.2% | 41.4% |
| Tuned, 14 boxes | 33.6% | 31.5% | 86.5 m² | 14 | 11.4% | 46.2% | 53.7% | 41.4% |
| Tuned, 18 boxes | 36.6% | 34.3% | 71.8 m² | 18 | 13.2% | 53.8% | 40.7% | 44.1% |

*One item per box* scores the 109 original items; *…on jittered copies* scores a fresh jittered catalogue, which the boxes have never seen. Tuned 14 boxes, smallest first: 37.3×45.8×235.4, 46.9×71.9×171.5, 76.2×82.6×131.3, 96.6×118.1×146.2, 77.9×93×335.2, 23.7×279.7×403.2, 110.1×167.3×217.5, 122.2×219.4×315.8, 66.5×352.4×528.8, 185.1×254.1×364.5, 230.9×292.7×421.4, 266.8×360.7×501, 310.5×513.6×709.2, 424.7×982.4×1697.3.

## 10. Designed goods in V, everything else made to measure

Section 8 put free goods in V carriers and sent only misfits out. Here the split is by kind instead: shaped goods (packaged goods, cans, jars) ride in V packs and V carriers, and every fixed-shape item ships alone in a made-to-measure box. *Designed* means a shaped good is redesigned so the product fills its V pack's goods envelope (product = 97%³ of the pack, or the biggest square-footprint cylinder in it for a can or jar: a cereal box made to the size, not today's cereal in the next size up). Made-to-measure for everything gives each designed good its V pack as its box. Trucks are loaded as in section 8: a simulated loader (reach 10) fills 2 m³ bays, or V bays are filled by arithmetic (V carriers at 97.0% of their space). With half-steps, arithmetic assumes V½ carriers complete bays alongside full sizes, which is optimistic (section 7 half-step trade-off). Totals over 600 orders and 12 anchors.

| Realistic mix, same 600 orders | V share of van | Product ÷ V carrier | Product ÷ van, loader | Product ÷ van, V bays by arithmetic | Boxes per order | Board per order |
|---|---|---|---|---|---|---|
| Section 8 plan: free goods in V carriers, misfits under 10% made to measure | 95.4% | 32.6% | 26.4% | 33.2% | 1.60 | 1.67 m² |
| Same, shaped goods designed | 95.4% | 33.3% | 27.0% | 33.9% | 1.60 | 1.67 m² |
| Shaped goods in V, today's products | 8.6% | 46.7% | 65.3% | 66.3% | 3.73 | 1.29 m² |
| Shaped goods in V, designed | 8.6% | 66.5% | 66.6% | 67.7% | 3.73 | 1.29 m² |
| Shaped goods in V, designed, half-steps | 7.5% | 77.6% | 67.4% | 68.4% | 3.73 | 1.27 m² |
| Shaped goods in V, designed, up to 2 boxes | 6.8% | 85.8% | 68.0% | 68.8% | 3.90 | 1.28 m² |
| Shaped goods in V, today's products, up to 2 boxes | 6.8% | 60.2% | 66.6% | 67.4% | 3.90 | 1.28 m² |
| Everything made to measure, today's products | 0% | – | 69.4% | – | 4.01 | 1.26 m² |
| Everything made to measure, shaped goods designed | 0% | – | 67.1% | – | 4.01 | 1.28 m² |

By order mix. Each item in an order is a shaped good with the given chance (27 shaped goods, 103 fixed-shape items to draw from); shaped goods designed; fixed-shape items made to measure.

| Shaped goods, share of items | V share of van (half-steps) | Product ÷ van, loader (half-steps) | …V bays by arithmetic, full sizes | …V bays by arithmetic, half-steps | Everything made to measure | Boxes per order, V plan | Boxes per order, made to measure |
|---|---|---|---|---|---|---|---|
| 25% | 8.2% | 67.7% | 67.9% | 68.7% | 68.4% | 3.66 | 4.03 |
| 50% | 23.7% | 65.6% | 66.2% | 68.8% | 68.6% | 2.91 | 4.04 |
| 75% | 46.3% | 62.2% | 63.8% | 69.3% | 68.7% | 2.02 | 3.94 |
| 90% | 74.7% | 58.4% | 60.5% | 69.5% | 68.9% | 1.40 | 3.97 |
| 100% | 100.0% | 54.3% | 58.3% | 70.2% | 68.7% | 1.00 | 4.01 |

Shaped goods only, half-steps, V bays by arithmetic, today's products in the next V size up instead of designed: product ÷ van 49.2% (V carriers 50.7% product).

### Half-steps or split boxes

An order's V packs rarely add up to one whole size, so one box rounds it up. Half-steps (a size plus the next one down, side by side) halve the worst of that rounding, but they aren't V-sizes. The other way is to ship the order in several full-size boxes whose sizes add up: a total of ⅝ goes as ½ + ⅛. Packs always split exactly this way, since they are V sizes too (buddy allocation). *Up to k boxes* rounds the total up to at most k binary digits. Shaped goods designed; fixed-shape items made to measure; V bays filled by arithmetic unless marked.

Product ÷ van, V bays by arithmetic:

| Box policy | Realistic mix | 25% shaped | 50% shaped | 75% shaped | 90% shaped | 100% shaped |
|---|---|---|---|---|---|---|
| One box, full sizes | 67.7% | 67.9% | 66.2% | 63.8% | 60.5% | 58.3% |
| One box, half-steps | 68.4% | 68.7% | 68.8% | 69.3% | 69.5% | 70.2% |
| Up to 2 boxes | 68.8% | 69.3% | 70.3% | 72.4% | 74.6% | 77.4% |
| Up to 3 boxes | 68.8% | 69.3% | 70.9% | 73.9% | 77.8% | 82.6% |
| Any number of boxes | 68.8% | 69.3% | 70.9% | 74.2% | 78.5% | 83.9% |
| Everything made to measure | 67.1% | 68.4% | 68.6% | 68.7% | 68.9% | 68.7% |

Up to 2 boxes: V share of van 7.3% / 21.5% / 42.7% / 72.2% / 100.0%; boxes per order 3.89 / 3.35 / 2.60 / 2.02 / 1.61.

Grocery orders (shaped goods only):

| Box policy | Product ÷ V carrier | Product ÷ van, V bays by arithmetic | Product ÷ van, loader | Boxes per order | Board per order | Box sizes used | Every box a V-size |
|---|---|---|---|---|---|---|---|
| One box, full sizes | 60.0% | 58.3% | 45.4% | 1.00 | 0.53 m² | 8 | yes |
| One box, half-steps | 72.3% | 70.2% | 54.3% | 1.00 | 0.47 m² | 14 | no |
| Up to 2 boxes | 79.8% | 77.4% | 61.7% | 1.61 | 0.49 m² | 9 | yes |
| Up to 3 boxes | 85.1% | 82.6% | 66.5% | 2.20 | 0.51 m² | 9 | yes |
| Any number of boxes | 86.5% | 83.9% | 68.7% | 2.75 | 0.54 m² | 9 | yes |
| Everything made to measure | – | – | 68.7% | 4.01 | 0.63 m² | – | – |

Grocery orders, up to 2 boxes, today's products in the next V size up instead of designed: product ÷ van 54.3% by arithmetic, 43.3% by loader.

## 11. Every object

Boxes from the V ladder (V0 = 1 m³) and the 2:3:4 ladder as anchored. Shape columns are section-1 efficiencies.

| Object | Dims (mm) | V box | V fill | 2:3:4 box | 2:3:4 fill | V-sizes | Cube | Golden cuboid | Golden prism | A-box | 2:3:4 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Electric kettle | 160×230×250 | V6 | 58.9% | 200×300×400 | 38.3% | **75.6%** | 58.9% | 53.0% | 46.7% | 53.5% | 74.9% |
| 2-slice toaster | 180×200×290 | V6 | 66.8% | 200×300×400 | 43.5% | **85.6%** | 42.8% | 42.3% | 80.7% | **85.6%** | 59.7% |
| Countertop blender | 200×200×420 | V4 | 26.9% | 400×400×600 | 17.5% | 45.4% | 22.7% | 49.6% | 59.4% | 45.4% | **60.5%** |
| Stand mixer | 240×360×360 | V4 | 49.8% | 300×400×400 | 64.8% | 66.7% | 66.7% | 53.1% | 41.2% | 47.1% | **75.0%** |
| Microwave | 280×370×480 | V4 | 79.6% | 400×400×600 | 51.8% | **89.9%** | 45.0% | 53.5% | 60.7% | 69.4% | 75.5% |
| Drip coffee maker | 200×250×350 | V5 | 56.0% | 300×400×400 | 36.5% | **81.6%** | 40.8% | 51.6% | 69.2% | 79.2% | 72.9% |
| Pod coffee machine | 150×250×300 | V5 | 36.0% | 200×300×400 | 46.9% | 72.0% | 41.7% | 72.0% | 44.5% | 50.9% | **81.0%** |
| Air fryer | 270×300×320 | V4 | 41.5% | 300×400×400 | 54.0% | 65.8% | **79.1%** | 31.1% | 59.3% | 67.9% | 43.9% |
| Toaster oven | 240×330×420 | V4 | 53.2% | 400×400×600 | 34.6% | **89.8%** | 44.9% | 56.8% | 57.2% | 65.5% | 80.2% |
| Slow cooker | 260×260×400 | V4 | 43.3% | 400×400×600 | 28.2% | 76.9% | 42.2% | 36.3% | **95.1%** | 84.5% | 51.3% |
| Dinner plates (stack of 4) | 80×270×270 | V5 | 18.7% | 200×300×400 | 24.3% | 29.6% | 29.6% | 29.6% | 18.3% | 21.0% | **33.3%** |
| Cereal bowl | 70×160×160 | V7 | 22.9% | 150×200×200 | 29.9% | 43.8% | 43.8% | 43.8% | 27.0% | 30.9% | **49.2%** |
| Mug | 85×95×120 | V9 | 49.6% | 100×100×150 | 64.6% | 78.9% | 56.1% | 37.2% | 69.8% | **79.9%** | 52.6% |
| Drinking glass | 80×80×120 | V9 | 39.3% | 100×100×150 | 51.2% | 75.0% | 44.4% | 35.4% | **92.7%** | 88.9% | 50.0% |
| Frying pan 28 cm with handle | 60×285×500 | V3 | 6.8% | 400×400×600 | 8.9% | 13.7% | 6.8% | **29.0%** | 17.9% | 13.7% | 18.2% |
| Saucepan with handle | 110×180×380 | V5 | 24.1% | 200×300×400 | 31.4% | 27.4% | 13.7% | **58.1%** | 35.9% | 27.4% | 36.6% |
| Stock pot | 240×280×320 | V5 | 68.8% | 300×400×400 | 44.8% | **77.8%** | 65.6% | 36.7% | 60.5% | 69.3% | 51.9% |
| Chef's knife | 20×50×330 | V5 | 1.1% | 200×300×400 | 1.4% | 1.8% | 0.9% | **3.9%** | 2.4% | 1.8% | 2.4% |
| Cutting board | 20×280×400 | V4 | 3.6% | 400×400×600 | 2.3% | 7.0% | 3.5% | **10.2%** | 6.3% | 7.0% | 9.3% |
| Baking sheet | 25×330×460 | V4 | 6.1% | 400×400×600 | 4.0% | 7.8% | 3.9% | **10.6%** | 6.5% | 7.5% | 10.4% |
| Food container 1 L | 80×120×170 | V8 | 41.8% | 100×150×200 | 54.4% | 66.4% | 33.2% | 75.2% | 58.4% | 66.4% | **88.6%** |
| Reusable water bottle | 75×75×260 | V6 | 9.4% | 200×200×300 | 12.2% | 16.6% | 8.3% | **35.2%** | 21.8% | 16.6% | 22.2% |
| Dish rack | 150×330×450 | V4 | 35.6% | 400×400×600 | 23.2% | 48.9% | 24.4% | 62.0% | 38.3% | 43.8% | **65.2%** |
| Kitchen trash can | 300×450×650 | V2 | 35.1% | 400×600×800 | 45.7% | 63.9% | 32.0% | 76.7% | 59.5% | 63.9% | **85.2%** |
| Soup can (round) | 67×67×100 | V10 | 36.1% | 75×100×100 | 47.0% | 62.3% | **78.5%** | 48.5% | **78.5%** | **78.5%** | 58.9% |
| Soda can (round) | 66×66×122 | V10 | 42.7% | 75×100×100 | 55.7% | 62.3% | **78.5%** | 48.5% | **78.5%** | **78.5%** | 58.9% |
| Wine bottle (round) | 76×76×300 | V8 | 34.8% | 100×150×200 | 45.4% | 62.3% | **78.5%** | 48.5% | **78.5%** | **78.5%** | 58.9% |
| Spice jar (round) | 45×45×100 | V11 | 32.6% | 50×75×100 | 42.4% | 62.3% | **78.5%** | 48.5% | **78.5%** | **78.5%** | 58.9% |
| Peanut butter jar (round) | 90×90×120 | V9 | 39.1% | 100×100×150 | 50.9% | 62.3% | **78.5%** | 48.5% | **78.5%** | **78.5%** | 58.9% |
| Ice cream tub 1.5 L (round) | 110×170×170 | V7 | 32.0% | 150×200×200 | 41.6% | 62.3% | **78.5%** | 48.5% | **78.5%** | **78.5%** | 58.9% |
| Paper towel roll | 120×120×280 | V6 | 25.8% | 200×200×300 | 33.6% | 36.7% | 18.4% | **55.1%** | 48.1% | 36.7% | 49.0% |
| Toilet paper roll | 100×110×110 | V8 | 31.0% | 150×200×200 | 20.2% | 60.5% | **90.9%** | 28.6% | 56.2% | 64.3% | 40.3% |
| Smartphone | 8×72×147 | V9 | 4.3% | 100×150×200 | 2.8% | 5.3% | 2.7% | **11.3%** | 7.0% | 5.3% | 7.1% |
| Tablet 11 in | 6×179×248 | V6 | 1.7% | 200×200×300 | 2.2% | 3.5% | 1.7% | 4.6% | 2.9% | 3.3% | **4.7%** |
| Laptop 14 in | 16×221×313 | V5 | 3.5% | 200×300×400 | 4.6% | 7.2% | 3.6% | **10.3%** | 6.3% | 7.2% | 9.6% |
| Laptop 16 in | 17×248×356 | V5 | 4.8% | 200×300×400 | 6.3% | 6.7% | 3.3% | **9.8%** | 6.1% | 6.7% | 8.9% |
| Monitor 27 in on stand | 200×450×615 | V2 | 22.1% | 400×600×800 | 28.8% | 47.6% | 23.8% | 60.7% | 37.5% | 43.0% | **63.5%** |
| TV 55 in (no stand) | 60×710×1230 | V-1 | 2.6% | 800×1200×1600 | 3.4% | 5.6% | 2.8% | **11.9%** | 7.4% | 5.6% | 7.5% |
| Game console | 104×260×390 | V4 | 16.9% | 400×400×600 | 11.0% | 35.6% | 17.8% | **60.0%** | 37.1% | 35.6% | 47.4% |
| Game controller | 65×105×160 | V8 | 28.0% | 100×150×200 | 36.4% | 53.3% | 26.7% | **93.9%** | 58.3% | 53.3% | 71.1% |
| Wi-Fi router | 50×150×230 | V7 | 22.1% | 200×200×300 | 14.4% | 28.4% | 14.2% | **51.1%** | 31.6% | 28.4% | 37.8% |
| Smart speaker | 85×100×100 | V9 | 43.5% | 100×150×200 | 28.3% | 69.2% | **85.0%** | 32.7% | 52.5% | 60.1% | 46.1% |
| Bluetooth speaker | 70×70×180 | V8 | 22.6% | 100×150×200 | 29.4% | 30.2% | 15.1% | **60.7%** | 39.6% | 30.2% | 40.3% |
| Over-ear headphones (folded) | 80×165×190 | V7 | 32.1% | 150×200×200 | 41.8% | 55.8% | 36.6% | 55.8% | 34.5% | 39.5% | **62.8%** |
| Earbuds case | 22×50×60 | V12 | 27.0% | 50×75×100 | 17.6% | 52.8% | 30.6% | 52.8% | 32.6% | 37.3% | **59.4%** |
| Keyboard | 30×135×440 | V4 | 2.9% | 400×400×600 | 1.9% | 4.2% | 2.1% | **8.9%** | 5.5% | 4.2% | 5.6% |
| Mouse | 40×65×115 | V10 | 30.6% | 100×100×150 | 19.9% | 39.3% | 19.7% | **83.3%** | 51.5% | 39.3% | 52.4% |
| Inkjet printer | 170×330×400 | V4 | 35.9% | 400×400×600 | 23.4% | 62.4% | 35.1% | 62.4% | 38.6% | 44.2% | **70.2%** |
| Desk lamp | 180×180×450 | V4 | 23.3% | 400×400×600 | 15.2% | 32.0% | 16.0% | **59.0%** | 41.9% | 32.0% | 42.7% |
| Power bank | 15×70×150 | V9 | 8.1% | 100×150×200 | 5.2% | 9.3% | 4.7% | **19.8%** | 12.2% | 9.3% | 12.4% |
| Camera with lens | 105×140×150 | V8 | 56.4% | 150×200×200 | 36.8% | **80.4%** | 65.3% | 45.0% | 49.7% | 56.8% | 63.5% |
| Charger brick | 30×60×60 | V12 | 44.2% | 50×75×100 | 28.8% | 50.0% | 50.0% | 50.0% | 30.9% | 35.4% | **56.2%** |
| Alarm clock | 70×80×130 | V9 | 37.3% | 100×100×150 | 48.5% | 66.3% | 33.1% | 50.1% | **86.8%** | 66.3% | 70.7% |
| Robot vacuum | 95×350×350 | V4 | 18.6% | 300×400×400 | 24.2% | 27.1% | 27.1% | 27.1% | 16.8% | 19.2% | **30.5%** |
| Stick vacuum | 200×250×1100 | V0 | 5.5% | 800×800×1200 | 7.2% | 8.3% | 4.1% | **17.5%** | 10.8% | 8.3% | 11.0% |
| Desk fan | 200×300×400 | V4 | 38.4% | 400×400×600 | 25.0% | 75.0% | 37.5% | 70.8% | 54.9% | 62.9% | **100.0%** |
| Space heater | 180×250×350 | V5 | 50.4% | 200×300×400 | 65.6% | 73.5% | 36.7% | 63.8% | 62.3% | 71.3% | **90.0%** |
| Hair dryer | 95×230×250 | V6 | 35.0% | 200×300×400 | 22.8% | 44.9% | 35.0% | 44.9% | 27.7% | 31.7% | **50.5%** |
| Electric toothbrush | 25×25×250 | V6 | 1.0% | 200×200×300 | 1.3% | 2.0% | 1.0% | **4.2%** | 2.6% | 2.0% | 2.7% |
| Folded bath towel | 60×250×350 | V5 | 16.8% | 200×300×400 | 21.9% | 24.5% | 12.2% | **33.6%** | 20.8% | 23.8% | 32.7% |
| Razor | 30×40×150 | V9 | 9.2% | 100×150×200 | 6.0% | 10.7% | 5.3% | **22.6%** | 14.0% | 10.7% | 14.2% |
| Folded T-shirt | 20×230×300 | V6 | 8.8% | 200×300×400 | 5.8% | 10.2% | 5.1% | 11.3% | 7.0% | 8.0% | **12.8%** |
| Folded jeans | 40×280×350 | V5 | 12.5% | 200×300×400 | 16.3% | 17.9% | 9.1% | 17.9% | 11.0% | 12.6% | **20.1%** |
| Pair of sneakers | 120×220×300 | V6 | 50.7% | 200×300×400 | 33.0% | 58.7% | 29.3% | 74.4% | 46.0% | 52.6% | **78.2%** |
| Pair of boots | 220×280×300 | V5 | 59.1% | 300×400×400 | 38.5% | **84.2%** | 68.4% | 41.0% | 52.0% | 59.5% | 57.9% |
| Folded winter coat | 120×350×450 | V4 | 30.2% | 400×400×600 | 19.7% | 41.5% | 20.7% | 44.1% | 27.2% | 31.2% | **49.6%** |
| Baseball cap | 120×190×280 | V6 | 40.9% | 200×200×300 | 53.2% | 58.2% | 29.1% | **87.2%** | 57.5% | 58.2% | 77.6% |
| Backpack | 170×300×450 | V4 | 36.7% | 400×400×600 | 23.9% | 50.4% | 25.2% | **85.0%** | 52.5% | 50.4% | 67.2% |
| Handbag | 120×220×300 | V6 | 50.7% | 200×300×400 | 33.0% | 58.7% | 29.3% | 74.4% | 46.0% | 52.6% | **78.2%** |
| Wallet | 15×90×110 | V10 | 15.2% | 100×100×150 | 9.9% | 20.4% | 11.2% | 20.4% | 12.6% | 14.4% | **22.9%** |
| Sunglasses (folded) | 40×50×145 | V9 | 14.8% | 100×100×150 | 19.3% | 19.0% | 9.5% | **40.3%** | 24.9% | 19.0% | 25.4% |
| Paperback book | 25×108×178 | V8 | 12.3% | 100×150×200 | 16.0% | 17.0% | 8.5% | **36.1%** | 22.3% | 17.0% | 22.7% |
| Hardcover book | 35×160×240 | V7 | 17.2% | 200×200×300 | 11.2% | 19.4% | 9.7% | **32.8%** | 20.3% | 19.4% | 25.9% |
| Magazine | 6×210×275 | V6 | 2.2% | 200×300×400 | 1.4% | 3.3% | 1.7% | 3.7% | 2.3% | 2.6% | **4.2%** |
| Ring binder | 60×290×320 | V5 | 17.8% | 200×300×400 | 23.2% | 22.8% | 17.0% | 22.8% | 14.1% | 16.1% | **25.7%** |
| A5 notebook | 12×148×210 | V7 | 4.8% | 200×200×300 | 3.1% | 8.1% | 4.0% | **11.5%** | 7.1% | 8.1% | 10.7% |
| Ream of A4 paper | 50×210×297 | V6 | 20.0% | 200×300×400 | 13.0% | 23.8% | 11.9% | **33.7%** | 20.8% | 23.8% | 31.7% |
| Stapler | 40×60×160 | V8 | 9.8% | 100×150×200 | 12.8% | 18.8% | 9.4% | **39.7%** | 24.5% | 18.8% | 25.0% |
| Pen | 10×10×140 | V9 | 0.7% | 100×100×150 | 0.9% | 1.0% | 0.5% | **2.2%** | 1.3% | 1.0% | 1.4% |
| Picture frame 8x10 | 15×210×260 | V6 | 5.2% | 200×300×400 | 3.4% | 8.8% | 4.7% | 8.8% | 5.5% | 6.3% | **9.9%** |
| Deck of cards | 18×64×89 | V11 | 21.0% | 50×75×100 | 27.3% | 29.1% | 14.5% | **39.1%** | 24.2% | 27.7% | 38.8% |
| Teddy bear | 180×200×300 | V6 | 69.1% | 200×300×400 | 45.0% | 80.0% | 40.0% | 43.7% | **83.4%** | 80.0% | 61.7% |
| Basketball | 240×240×240 | V5 | 44.2% | 300×400×400 | 28.8% | 50.0% | **100.0%** | 23.6% | 61.8% | 70.7% | 33.3% |
| Soccer ball | 220×220×220 | V5 | 34.1% | 300×400×400 | 22.2% | 50.0% | **100.0%** | 23.6% | 61.8% | 70.7% | 33.3% |
| Tennis racket | 30×270×685 | V2 | 2.2% | 400×600×800 | 2.9% | 3.5% | 1.7% | **7.3%** | 4.5% | 3.5% | 4.6% |
| Rolled yoga mat | 150×150×610 | V3 | 11.0% | 400×600×800 | 7.1% | 12.1% | 6.0% | **25.6%** | 15.8% | 12.1% | 16.1% |
| Dumbbell 5 kg | 100×100×260 | V6 | 16.6% | 200×200×300 | 21.7% | 29.6% | 14.8% | **61.4%** | 38.7% | 29.6% | 39.4% |
| Skateboard | 110×210×800 | V1 | 3.7% | 800×800×1200 | 2.4% | 7.2% | 3.6% | **15.3%** | 9.4% | 7.2% | 9.6% |
| Bike helmet | 180×220×280 | V6 | 71.0% | 200×300×400 | 46.2% | **95.1%** | 50.5% | 44.9% | 64.4% | 73.6% | 63.4% |
| Throw pillow | 150×450×450 | V3 | 24.3% | 400×600×800 | 15.8% | 33.3% | 33.3% | 33.3% | 20.6% | 23.6% | **37.5%** |
| Bed pillow | 150×510×660 | V2 | 20.2% | 400×600×800 | 26.3% | 35.1% | 17.6% | 38.1% | 23.5% | 26.9% | **42.8%** |
| Folded throw blanket | 120×300×400 | V4 | 23.0% | 400×400×600 | 15.0% | 45.0% | 22.5% | 53.3% | 33.0% | 37.7% | **60.0%** |
| Candle in jar | 80×80×100 | V9 | 32.8% | 100×100×150 | 42.7% | 62.5% | 64.0% | 29.5% | 77.3% | **88.4%** | 41.7% |
| Vase | 120×120×250 | V6 | 23.0% | 200×200×300 | 30.0% | 46.1% | 23.0% | 49.2% | 60.3% | 46.1% | **61.4%** |
| Potted houseplant | 180×180×350 | V5 | 36.3% | 200×300×400 | 47.2% | 52.9% | 26.4% | 45.9% | **69.2%** | 52.9% | 64.8% |
| Laundry basket | 280×420×600 | V3 | 56.4% | 400×600×800 | 36.8% | 65.3% | 32.7% | 75.9% | 58.9% | 65.3% | **87.1%** |
| Iron | 120×150×280 | V6 | 32.3% | 200×200×300 | 42.0% | 45.9% | 23.0% | **68.9%** | 60.1% | 45.9% | 61.2% |
| Compact umbrella | 50×50×280 | V6 | 4.5% | 200×200×300 | 5.8% | 6.4% | 3.2% | **13.5%** | 8.3% | 6.4% | 8.5% |
| Full-size umbrella | 60×60×900 | V1 | 0.6% | 800×800×1200 | 0.4% | 0.9% | 0.4% | **1.9%** | 1.2% | 0.9% | 1.2% |
| Smoke detector | 45×130×130 | V8 | 19.5% | 100×150×200 | 25.4% | 34.6% | 34.6% | 34.6% | 21.4% | 24.5% | **38.9%** |
| Light bulb | 60×60×110 | V10 | 40.6% | 100×100×150 | 26.4% | 59.5% | 29.8% | 43.3% | **77.9%** | 59.5% | 61.1% |
| Cordless drill | 80×200×240 | V6 | 24.6% | 200×300×400 | 16.0% | 48.0% | 27.8% | 48.0% | 29.7% | 33.9% | **54.0%** |
| Hammer | 30×130×330 | V5 | 4.1% | 200×300×400 | 5.4% | 7.2% | 3.6% | **15.2%** | 9.4% | 7.2% | 9.6% |
| Screwdriver | 35×35×200 | V7 | 3.1% | 200×200×300 | 2.0% | 6.1% | 3.1% | **13.0%** | 8.0% | 6.1% | 8.2% |
| Tape measure | 40×75×75 | V11 | 46.1% | 75×100×100 | 30.0% | 53.3% | 53.3% | 53.3% | 33.0% | 37.7% | **60.0%** |
| Small toolbox | 180×200×400 | V4 | 23.0% | 400×400×600 | 15.0% | 45.0% | 22.5% | 58.3% | 58.9% | 45.0% | **60.0%** |
| Flashlight | 35×35×150 | V9 | 9.4% | 100×150×200 | 6.1% | 10.9% | 5.4% | **23.1%** | 14.3% | 10.9% | 14.5% |
| Extension cord (coiled) | 60×200×200 | V6 | 15.4% | 200×300×400 | 10.0% | 30.0% | 30.0% | 30.0% | 18.5% | 21.2% | **33.8%** |
| 10 L bucket | 270×290×290 | V4 | 36.3% | 300×400×400 | 47.3% | 57.7% | **93.1%** | 27.2% | 57.5% | 65.8% | 38.5% |
