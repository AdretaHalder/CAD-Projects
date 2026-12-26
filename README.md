# Adreta Halder | CAD Portfolio

First-year engineering student at McMaster University, building mechanical design skills through personal and course CAD projects. This portfolio covers mechanisms, power transmission and enclosure design, modelled as assemblies in Autodesk Inventor.

📧 halderadreta@gmail.com · 💼 www.linkedin.com/in/adreta-halder-694688423

## Skills

- **CAD:** Autodesk Inventor (part and assembly modelling)
- **Programming:** Python, MATLAB, Arduino
- **Design:** Mechanisms, gear trains, enclosures, design for manufacturing

## Projects

1. [Two-Stage Spur Gearbox](#1-two-stage-spur-gearbox)
2. [Hinged Vented Enclosure](#2-hinged-vented-enclosure)
3. [Bench Vise](#3-bench-vise)
4. [Q-Arm / ENG 1P13 Project](#4-q-arm--eng-1p13-project)

---

## 1. Two-Stage Spur Gearbox

![Gearbox isometric view](01-gearbox/Image/Screenshot%202026-12-25%20123648.png)

| Front | Right | Top |
|:---:|:---:|:---:|
| ![Gearbox front view](01-gearbox/Image/Screenshot%202026-12-25%20123632.png) | ![Gearbox right view](01-gearbox/Image/Screenshot%202026-12-25%20123637.png) | ![Gearbox top view](01-gearbox/Image/Screenshot%202026-12-25%20123642.png) |

- **Design intent:** Reduce speed and increase torque through a compound spur gear train on three parallel shafts.
- **Key features:** Two gear stages, a shared intermediate shaft and a wider gear face on the second stage, where torque is higher.
- **Proposed materials:** Steel shafts with acetal (POM) gears for light loads.
- **Manufacturing considerations:** Gears can be hobbed, or 3D printed for a prototype. Meshing gears need matching module and pressure angle, plus suitable centre distance and backlash.
- **Next steps:** Add a housing, bearings, and keys or set screws to locate the gears.

## 2. Hinged Vented Enclosure

![Enclosure isometric view](02-enclosure/Image/Screenshot%202026-12-25%20123601.png)

| Front | Right | Top |
|:---:|:---:|:---:|
| ![Enclosure front view](02-enclosure/Image/Screenshot%202026-12-25%20123543.png) | ![Enclosure right view](02-enclosure/Image/Screenshot%202026-12-25%20123550.png) | ![Enclosure top view](02-enclosure/Image/Screenshot%202026-12-25%20123556.png) |

- **Design intent:** Provide a general-purpose protective enclosure with access through a hinged cover and airflow through side vents.
- **Key features:** Five-segment knuckle hinge with a pin, slotted vents, rounded bends and a thin-walled body.
- **Proposed materials:** Bent aluminum sheet, or PETG for a printed prototype.
- **Manufacturing considerations:** A sheet metal version needs consistent thickness, suitable bend radii and a separately formed or attached hinge. A printed version needs hinge clearance and an orientation that limits supports.
- **Next steps:** Add a latch and confirm component fit and mounting points.

## 3. Bench Vise

![Bench vise isometric view](03-bench-vise/Image/Screenshot%202026-12-25%20123349.png)

| Front | Right | Top |
|:---:|:---:|:---:|
| ![Bench vise front view](03-bench-vise/Image/Screenshot%202026-12-25%20123323.png) | ![Bench vise right view](03-bench-vise/Image/Screenshot%202026-12-25%20123336.png) | ![Bench vise top view](03-bench-vise/Image/Screenshot%202026-12-25%20123342.png) |

- **Design intent:** Clamp a workpiece between parallel jaws, driven by a central screw and sliding T-handle.
- **Key features:** Two guide rods to keep the moving jaw aligned, stepped jaws and a base with mounting holes.
- **Proposed materials:** Cast iron or steel body and jaws, with steel screw, rods and handle.
- **Manufacturing considerations:** Jaw faces and guide bores would be machined for alignment. Round parts can be turned on a lathe.
- **Next steps:** Model the screw threads and nut, and add replaceable jaw plates.

---

## 4. Q-Arm / ENG 1P13 Project

*McMaster course project · [team of 5]*

![Q-Arm isometric view](04-Q-Arm/Image/Screenshot%202026-12-25%20140013.png)

| Front | Right | Top |
|:---:|:---:|:---:|
| ![Q-Arm front view](04-Q-Arm/Image/Screenshot%202026-12-25%20135956.png) | ![Q-Arm right view](04-Q-Arm/Image/Screenshot%202026-12-25%20140002.png) | ![Q-Arm top view](04-Q-Arm/Image/Screenshot%202026-12-25%20140007.png) |

- **Design intent:** Grip objects such as a sponge or bottle using a single motor, with the gripper pointing downward and attached to the Q-Arm's end effector platform.
- **Mechanism:** Two meshed spur gears turn the two arms in opposite directions, so the jaws open and close together.
- **My contribution:** Modelled the gears and gripper arms in Autodesk Inventor and assembled them with the end effector platform.
- **Gear ratio:** 1:1, keeping the motion of both arms symmetrical.
- **Materials:** 3D-printed PLA, chosen for low weight and quick prototyping.
- **Manufacturing considerations:** Print parts flat where possible, allow clearance at gear teeth and pivots, and match the platform's Ø3.4 mm holes on a 7 mm grid.
- **Next steps:** Test grip strength on each object and add soft pads to the jaws to reduce slipping.
---

## Repository Structure

```text
cad-portfolio/
├── README.md
├── 01-gearbox/
│   ├── images/        # Screenshot_2026-12-25_123632/37/42/48.png
│   ├── cad/           # 2nd gear*.ipt, motor gear*.ipt, OldVersions/
│   └── exports/       # 2nd gear*.stl, motor gear*.stl
├── 02-enclosure/
│   ├── images/        # Screenshot_2026-12-25_123543/50/56/123601.png
│   ├── cad/           # Enclosure.iam, Lid_Unit.iam, .ipt parts
│   └── exports/       # Enclosure_*.stl, Hinge_*.stl, Nut_M3.stl, Screw_M3x6.stl
├── 03-bench-vise/
│   ├── images/        # Screenshot_2026-12-25_123323/36/42/49.png
│   ├── cad/           # Bench_Vise.iam, Fixed_Base.ipt, Screw_Handle.ipt, Sliding_Jaw.ipt
│   └── exports/       # Fixed_Base.stl, Screw_Handle.stl, Sliding_Jaw.stl
└── 04-Q-Arm/
    ├── images/        # Screenshot 2026-12-25 135956/140002/140007/140013.png
    ├── cad/
    └── exports/
