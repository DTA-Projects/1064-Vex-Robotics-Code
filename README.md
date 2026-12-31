# 1064 VEX Robotics Code

I wrote these programs for North High Robotics between 2023 and 2026. If you're looking for the final 1064G competition code, start with [the Worlds program](1064-Worlds/src/main.cpp). To see what changed before Worlds, compare it with [the March version](1064G-PushBack/src/main.cpp).

## Projects

| Folder | Team | Season | Notes |
| --- | --- | --- | --- |
| `1064G-PushBack` | 1064G | 2025–2026 | Main competition program (Push Back), used until March 2026 |
| `1064-Worlds` | 1064G | 2025–2026 | Final competition version of `1064G-PushBack` |
| `1064-Create` | 1064G | 2025–2026 | New-robot variant of `1064G-PushBack` for the CREATE Foundation ruleset |
| `1064A-Code` | 1064A | 2025–2026 | Basic starter code written to help another team |
| `1064B-PushBack` | 1064B | 2025–2026 | Push Back variant |
| `1064X-High` | 1064X | 2023–2025 | Earlier seasons. Contains known errors. |

## Requirements

- [Visual Studio Code](https://code.visualstudio.com/) with the [VEX Visual Studio Code extension](https://kb.vex.com/hc/en-us/articles/8608960771092-VS-Code-Installation-Guide-for-V5) and a V5 C++ SDK.
- A suitable VEX V5 robot and controller for hardware testing. You do not need a robot to read the source.

These programs were developed using the VEX VS Code extension. The repository preserves the C++ source and supporting VEX build files. The `.vscode/` directory and generated `build/` artifacts are ignored, so a clone may not contain all your original IDE settings. VEXcode Pro V5 is legacy software; follow [VEX's current project setup documentation](https://kb.vex.com/hc/en-us/articles/8608806329364-VS-Code-New-Project-for-V5) instead.

## Building

1. Choose one program from the table above. Do not combine files from different robots.
2. Open the corresponding folder in VS Code with the VEX extension. If the extension does not recognize the folder as a configured project, create a separate V5 C++ project using the extension, then compare the selected source and headers with that scaffold. Keep the original repository intact.
3. Select an appropriate V5 SDK in the extension and build the selected project. Check the build output for errors. A successful build should produce build artifacts in the working project.
4. Review the [hardware and variant reference](docs/hardware-reference.md) and check the actual wiring, motor definitions, pneumatics, sensors, calibration and controller bindings before downloading anything to a robot.

> [!WARNING]
> Each program was written for a specific robot. Hardware mappings and motion behavior differ. Do not run autonomous routines on unfamiliar or unsecured hardware. Test in a clear, controlled area with a safe way to stop the robot.

The competition history in the table describes previous use. Current SDK compatibility, clean-checkout builds and hardware operation have not been independently reverified for this documentation update. `1064X-High` contains known errors; treat it as historical reference rather than a tested starting point.

## License

The original robot code in `*/src/main.cpp` is licensed under [GNU GPLv3](LICENSE) (`GPL-3.0-only`).

Original documentation, including this README, guides and diagrams, is licensed under [CC BY-SA 4.0](LICENSE-DOCS). Credit [DTA-Projects](https://github.com/DTA-Projects/1064-Vex-Robotics-Code), link to the license, indicate changes and share adaptations under the same or a compatible license.

VEX SDK components, generated build files and vendor templates are excluded. Check the vendor terms before distributing a linked binary.

Third-party materials retain their own terms. Earlier versions distributed under the [MIT license](https://github.com/DTA-Projects/1064-Vex-Robotics-Code/blob/e6ae274ec67118031dbc218017797d193a9aae79/LICENSE) retain those terms.
