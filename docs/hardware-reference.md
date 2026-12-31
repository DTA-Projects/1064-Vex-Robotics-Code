# Hardware and competition program reference

[Back to the project list](../README.md#projects) · [Build instructions](../README.md#building)

These tables record device declarations in each program's `src/main.cpp`. They are not wiring diagrams or confirmation of the currently assembled robots. Port numbers are V5 Smart Ports unless a Three Wire letter is shown. Left and right drivetrain numbers are in front, middle, back order.

## Drivetrain and sensors

| Program | Left drivetrain | Right drivetrain | Inertial | Other switch |
| --- | --- | --- | --- | --- |
| [1064-Worlds](../1064-Worlds/src/main.cpp) | 7, 8, 9 | 13, 12, 11 | 16, 15 | — |
| [1064-Create](../1064-Create/src/main.cpp) | 7, 8, 9 | 13, 12, 11 | 16, 17 | — |
| [1064G-PushBack](../1064G-PushBack/src/main.cpp) | 11, 13, 14 | 20, 17, 18 | 1, 10 | Brain B |
| [1064A-Code](../1064A-Code/src/main.cpp) | 15, 18, 19 | 11, 14, 16 | 9 | — |
| [1064B-PushBack](../1064B-PushBack/src/main.cpp) | 11, 12, 13 | 20, 18, 19 | 9 | — |
| [1064X-High](../1064X-High/src/main.cpp) | 4, 5, 6 | 11, 2, 3 | 12 | Brain B |

All six sources declare six drivetrain motors. Motor reversal settings differ; verify the declarations and actual orientation rather than assuming a standard left/right reversal.

## Additional devices

| Program | Mechanism motors | Three Wire outputs |
| --- | --- | --- |
| Worlds | Intake 6; lever 1 | Expander on Smart Port 10: A, B, C, D, E |
| CREATE | Intake 6; lever 1 | Expander on Smart Port 10: A, B, C, D, E |
| 1064G PushBack | Intake motors 12, 19 | Brain A, C, D, G |
| 1064A | Intake motors 4, 2, 20 | Brain A, B, C |
| 1064B | Intake motors 5, 10 | Brain A, B, C |
| 1064X | Conveyor 8; intake 7 | Brain A |

Worlds and CREATE use a similar drivetrain and mechanism layout, but their second inertial sensor port differs. The earlier 1064G program uses different Smart Ports and a different mechanism arrangement. The 1064A and 1064B variants use distinct intake configurations. Do not transfer settings between them without checking the source.

## Before testing

- Compare the selected source's device declarations and controller callbacks with the physical robot.
- Check gear ratios, motor reversal, wheel size and inertial calibration.
- Confirm the selected autonomous mode and controller bindings.
- Build first; only test powered motion in a clear, controlled environment with a safe stop method.
- Record the SDK version and verified hardware results separately from these historical source declarations.

The current hardware and build compatibility have not been independently tested in this repository audit.
