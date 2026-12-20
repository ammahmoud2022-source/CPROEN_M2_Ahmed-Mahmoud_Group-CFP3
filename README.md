# Mixed-Use Parametric Building – Option 3 (simple RC frame)

**CPROEN – Module 2 · Ahmed Mahmoud · Group CFP3**

A Rhino 8 + Grasshopper algorithm that takes a plot curve, generates a two-storey podium with three office blocks, checks every rule of the brief and writes the result to **Revit as native elements** through **Rhino.Inside.Revit**.

▶ **[Open the presentation](https://ammahmoud2022-source.github.io/CPROEN_M2_Ahmed-Mahmoud_Group-CFP3/)**

![Final Revit model](images/09_Revit_3D_Final.jpg)

## Key numbers

| | |
|---|---|
| Plot | 6,786 m² |
| Podium (GF + L1) | 4,736 m² · 2 floors · 9.0 m |
| Implantation | 2,560 m² (38 %) |
| Double-height hall | 24 × 16 m = 384 m² |
| Offices | 3 blocks × 16 × 16 m × 12 floors = 9,216 m² |
| Outside spaces | roof terrace 1,792 m² + 72 balconies 259 m² = 2,051 m² |
| Structure | RC frame on one 8 × 8 m grid – columns 450×600, beams 300×600, 225 mm slabs |

## Compliance with the brief

| Requirement | Target | Result | Check in Grasshopper |
|---|---|---|---|
| Lower part floors / height | ≤ 2 floors, ≤ 9 m | 2 × 4.5 = 9.0 m | `Podium <= 9 m` ✅ |
| Lower part gross area | ≈ 5,000 m² | 4,736 m² | `Podium GFA ~5000` ✅ |
| Implantation | ≤ 60 % | 38 % | `Footprint OK` ✅ |
| Double-height convex space | ≥ 300 m² in GF | 384 m² | `Hall >= 300 m2`, `Hall Not On Facade` ✅ |
| Offices | ≤ 10,000 m² | 9,216 m² | `Office GFA OK` ✅ |
| Outside spaces (parametric) | balconies / terraces | 2,051 m² | `Has Outside Spaces` ✅ |
| Movable upper volumes | position + shape | bay sliders | `No Block Overlap`, `Blocks Inside Podium` ✅ |
| Slabs inside / outside | differentiated | 38 inside · 76 outside | two Revit floor types ✅ |
| Columns + envelope | opaque + transparent | 428 columns · 1,201 walls | spandrels / parapets + curtain walls ✅ |
| One or more input curves | BIM per input | 3 plots tested | `Site Index`, `Podium Inside Site` ✅ |
| Native Revit output | Rhino.Inside.Revit | 0 Revit warnings | Stages 10 + 11 ✅ |

## The algorithm – 11 stages

1. **Site** – select the plot (`Site Index`), closed-curve check, area, 60 % limit
2. **Podium outline** – bays × 8 m grid centred on the plot
3. **Hall** – 24 × 16 m double-height hall, inside the plan
4. **Podium floors** – GF, L1 with the hall void, podium roof, GFA
5. **Podium structure** – columns and beams on the grid, none inside the hall
6. **Blocks** – three blocks moved / sized with integer bay sliders
7. **Block floors + terrace** – floor plates, office GFA, roof terrace
8. **Envelope** – spandrel + glass preview
9. **Checks** – ten True / False tests, one per rule
10. **Revit** – levels, slabs, columns, beams, walls (Rhino.Inside.Revit)
11. **Outside spaces + envelope detail** – balconies with sliding doors and glass guards, inside / outside slabs, parapets

## Variations of the same algorithm

| | | | |
|---|---|---|---|
| ![](images/01_Base_Design_Site1.jpg) | ![](images/03_Blocks_Moved.jpg) | ![](images/04_Blocks_Different_Shape.jpg) | ![](images/05_More_Balconies.jpg) |
| Base design | Blocks moved | Different block shape | More balconies |
| ![](images/06_South_Balconies_Only.jpg) | ![](images/07_Test_Site_2_Rectangle.jpg) | ![](images/08_Test_Site_3_Pentagon.jpg) | ![](images/02_Base_Design_From_North.jpg) |
| South balconies only | Test plot 2 | Test plot 3 | Seen from the north |

## Revit model

| | |
|---|---|
| ![](images/10_Revit_Balcony_Closeup.jpg) | ![](images/11_Revit_Block_Roof_Corner.jpg) |
| Balcony: 3.0 m sliding door, glass guard, rail | Block corner: spandrels, glazing, parapet |

![Double-height hall](images/16_Revit_Double_Height_Hall.jpg)

## Files

| File | Content |
|---|---|
| `MixedUse_Simple_Option3.gh` | Grasshopper algorithm (11 stages, pseudo-code panels) |
| `MixedUse_Sites_Option3.3dm` | Plot curve + two test plots |
| `MixedUse_Simple_Option3.rvt` | Revit model written by the algorithm |
| `index.html` + `images/` | Presentation |

## How to run

1. Revit 2024 → Rhino.Inside → Rhino, open `MixedUse_Sites_Option3.3dm`.
2. Open `MixedUse_Simple_Option3.gh` and set `Site Index` and the block / balcony sliders.
3. Read the ten checks in Stage 9, then press **F5** to write the model to Revit.
