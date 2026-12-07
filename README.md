# Sunrising Sculpture

[View the project on Rodrigo Gallardo’s website](https://www.rodrigogallardo.com/protolab) · [Grasshopper definition](<grasshopper/EPS_Phyllotaxis_231013.gh>)

Sunrising is a field of folded metal badges on a north-facing wall at the East Patrol Station in Wichita, Kansas. The layout draws on the spiral arrangement of sunflower seeds. Changing the point spacing and badge size alters the density of the field.

![Folded badges installed in the sunflower pattern at East Patrol Station.](images/sunrising-completed.webp)

The Grasshopper definition references points and boundary geometry in a separate Rhino model. The portfolio shows the native graph, an interactive density study, and the fabrication elevation with 282 folded badges. [Published definition as ZIP](https://9b04f8b5-a8b9-4481-a360-1cdcfbf1d72d.usrfiles.com/archives/8c6b75_f9f6a8c1f0aa4ab0801a3b7ae09d2c40.zip)

## How the sunflower spiral is drawn

Each index in `Series` controls one badge position. One branch turns the index into an angle, while a second raises it to a power to set the radius. The two branches meet at `Point Cylindrical`.

| Component output | Connected input |
| --- | --- |
| `Series · Series` | `Multiplication · B` |
| `Multiplication · Result` | `Radians · Degrees` |
| `Radians · Radians` | `Point Cylindrical · Angle` |
| `Power · Result` | `Point Cylindrical · Radius` |

Farther along the canvas, `Distance` feeds `Remap Numbers`, whose mapped output controls `Scale`. The file records Pufferfish 3.0.

## Open the definition

Download [EPS_Phyllotaxis_231013.gh](grasshopper/EPS_Phyllotaxis_231013.gh) and open it in Rhino 7 with Grasshopper. The SUNFLOWER group describes the point generator. The DENSITY and SIZE OF BADGES groups describe separate stages of the wall layout. The source canvas opens on its own. Reproducing the wall solve requires its external Rhino point set, boundary, and scale center.

This file matches the definition distributed on the portfolio and the October 2023 drive copy. Its SHA-256 is `5c77df5f2fde9d4e698686128946e6bfd4fa9af77ee7cf57c6a1129eede27753`.

**Artwork** · Shane Allbritton and Norman Lee, RE:site. **Parametric design and fabrication development** · Michael Gonzales and Rodrigo Gallardo, ProtoLab. Design in 2023, installed in 2025.

## Fabrication materials

The elevation locates **282 folded metal badges**. The parametric study controls their placement on the wall. The portfolio’s fabrication elevation is the reference for the badge layout.
