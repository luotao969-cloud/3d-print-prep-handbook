# Fixing Non-Manifold STL Edges & Two-Tone 3MF Desk Signs (Bambu Studio / PrusaSlicer Checklist)

Updated: 2026-12-23

## 1. Pre-Slice Non-Manifold STL Repair Checklist

Before importing a mesh into Bambu Studio, OrcaSlicer, or PrusaSlicer:
- **Weld split UV vertices**: Convert disconnected shells into a closed-manifold volume (`0 open edges`).
- **Prune zero-area slivers & duplicate faces**: Eliminate micro-triangles that trigger floating perimeter warnings.
- **Align flat base at `Z = 0.0 mm`**: Prevent first-layer gaps and automatic floating support towers.
- **Online browser verification**: Use [AI3DMesh STL Repair Online](https://ai3dmesh.com/stl-repair) to inspect Before/After manifold status locally in browser RAM (zero server upload).

## 2. Two-Tone 3MF Desk Signs & Nameplates (1-Swap Bambu AMS Settings)

| Parameter | Recommended Range | Notes |
|---|---|---|
| Base thickness | `2.4 mm - 3.0 mm` | Rigid desk stand or keychain base |
| Raised letter height | `1.0 mm - 1.2 mm` | Clean top contrast in 1 color swap |
| Layer height | `0.20 mm` standard / `0.16 mm` fine | Align swap layer right above base top |
| Wall generator | Arachne | Sharper small serif/sans corners |
| Export format | Binary `.3MF` (`unit="millimeter"`) | Keeps AMS color slots & `Z=0.0 mm` bed alignment |

- Browser generator with live preview & 1-swap two-tone `.3MF` / `.STL` export: [AI3DMesh 3D Text Generator](https://ai3dmesh.com/3d-text-generator)
- Unit-cost & Etsy pricing verification: [3D Print Cost Calculator](https://ai3dmesh.com/3d-print-cost-calculator)
