# Astra 6.3 Quadcopter Project

An independent, modular true-X quadcopter design for indoor, low-speed racing practice. The Quad170 frame is intended to use onboard stabilization and a dedicated manual radio link, with a laptop for vision processing.

![Quad170 revision B](Quad170_B.png)

## Design targets

The project brief specifies 170 mm opposite-motor spacing, nominal 3-inch propellers, and a target ready-to-fly mass under 250 g with one battery, guards, and hardware. The printed-parts goal is 55 g including guards, subject to slicer verification. These are targets and starting dimensions, not measured results.

## Repository contents

- [Quad170_B.step](Quad170_B.step) — revision B frame model.
- [Quad170.step](Quad170.step) and [Quad170 (1).step](Quad170%20%281%29.step) — additional STEP files.
- [Quad170_Codex_Brief.md](Quad170_Codex_Brief.md) — design inputs, assumptions, dimensions, and CAD instructions.
- [Quad170_Shopping.csv](Quad170_Shopping.csv) and [Quad170_Shopping_Updated.html](Quad170_Shopping_Updated.html) — project shopping lists.
- [Quad170_B.png](Quad170_B.png) — revision B image.
- [Total deformation.png](Total%20deformation.png) — static analysis result image.
## Analysis

The total-deformation image shows a static-analysis result for the modeled conditions. It is not a flight test or a dynamic simulation. The ANSYS project files are not included in this repository.

![Static total deformation result](Total%20deformation.png)

## Development

Fewer than 500,000 AI tokens were used to create the project.
