# Sunrising Sculpture

At Wichita’s East Patrol Station, 282 folded metal badges follow the spiral arrangement of sunflower seeds.

![Folded badges installed in the sunflower pattern at East Patrol Station.](images/sunrising-completed.webp)

## Badge layout

Open the [Grasshopper definition](<grasshopper/EPS_Phyllotaxis_231013.gh>) in Rhino 7 with Pufferfish 3.0. `SUNFLOWER` sets the spiral, `DENSITY` controls spacing, and `SIZE OF BADGES` scales the units. The wall solve also needs the Rhino point set, boundary, and scale center.

| Component output | Connected input |
| --- | --- |
| `Series · Series` | `Multiplication · B` |
| `Multiplication · Result` | `Radians · Degrees` |
| `Radians · Radians` | `Point Cylindrical · Angle` |
| `Power · Result` | `Point Cylindrical · Radius` |

[Portfolio](https://www.rodrigogallardo.com/protolab)

**Artwork** · Shane Allbritton and Norman Lee, RE:site. **Parametric design and fabrication development** · Michael Gonzales and Rodrigo Gallardo, ProtoLab. Design in 2023, installed in 2025.
