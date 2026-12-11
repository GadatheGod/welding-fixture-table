# Welding Fixture Table

A parametric industrial **welding fixture table / work cell** modelled in [SolidCraft](https://github.com/tangency-labs/solidcraft): welded SHS frame, hole-grid fixture top, hold-down clamps, a parts shelf, and a blocky ergonomic mannequin to check reach and working height. Every part is a separate body, every contact is a clean butt joint, and the assembly passes a clash-free interference check.

![Welding fixture table with mannequin](docs/screenshot.png)

## What's in the model

| Body | Size (mm) | Notes |
|---|---|---|
| Top plate | 800 × 500 × 25 | R20 corners, 21 × Ø22 clamp holes on a 100 mm grid, top at 889 (35 in) |
| Legs ×4 | 50 × 50 × 3 SHS, h 864 | EN 10219 corner radii: outer r6 / inner r3 |
| Apron rails ×4 | 50 × 50 × 3 SHS | butt joints to legs, sealed hollow section |
| Lower tubes ×2 | 50 × 50 × 3 SHS | aligned with leg columns, carry the shelf |
| Shelf | 750 × 370 × 10 | 12 × Ø20 lightening/drain holes, bears on lower tubes |
| Workpiece | 450 × 60 × 60 × 3 tube | demo part lying on the table |
| Hold-down clamps ×2 | Ø20 stud in Ø22 hole | arm + pressure foot on the workpiece, M16-pin D22 convention |
| Mannequin | 1750 tall | blocky ergonomic reference, hands at ~931 mm |

Materials: steel (7.85 g/cm³) for structure, plastic for the mannequin. Total table mass ≈ 122 kg.

## Parametric

The design is driven by user parameters — change any of them and the whole cell follows:

`L` `W` `H` `plate_t` `tube` `wall` `shelf_z` `shelf_t` `hole_d` `pitch` `corner_r`

Example: `H = 889` (35 in work height) re-seats legs, apron, clamps and workpiece in one rebuild.

## Engineering checks performed

- Exact volume verification of every body against analytic values (to <0.01 %)
- Hole grid verified by position and diameter (21 × Ø22 through, 12 × Ø20)
- Wall thickness proven by section volumes (3 mm SHS)
- Parameter sweep: `L` 800 → 900 → 800 rebuilds clean
- `inspect.interference`: 44 candidate pairs, **0 interferences** — all contacts are face/butt joints, no interpenetration

## Credits

- **SolidCraft** — parametric CAD app and MCP tooling used to build and verify the model (Tangency Labs)
- **Industry references** for realistic dimensions: Siegmund trick-tools tables, BuildPro catalog (hole patterns D16/D22/D28), DIN 650 / ISO 299 T-slot conventions, European welding-table heights 850 ± 30 mm (Demmel, Lemar)
- **Mannequin**: original blocky figure in the style of blocky game avatars; Roblox is a trademark of Roblox Corporation and this project is not affiliated with it
- Built with an AI agent workflow (OpenCode) with a research subagent supplying the industry spec

## License

MIT — see [LICENSE](LICENSE).