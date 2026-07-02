# docs/ — Berkeley Humanoid Lite Reference Tree

Self-contained reference for debugging the Berkeley Humanoid Lite (BHL) hardware/software stack. Everything here can be read offline; the only optional online dependency is the MCP server for live docs queries.

## Map

```
docs/
├── Berkeley-Humanoid-Lite/              [submodule, upstream HybridRobotics/Berkeley-Humanoid-Lite]
│   ├── source/berkeley_humanoid_lite/           IsaacLab environment + task definitions
│   ├── source/berkeley_humanoid_lite_assets/    [nested submodule] URDF/MJCF/USD + Onshape export
│   ├── source/berkeley_humanoid_lite_lowlevel/  [nested submodule] on-robot low-level control
│   ├── scripts/                                 entry points for all flows
│   ├── docker/                                  containerization
│   └── motor_configuration.json                 joint actuator map
│
├── Recoil-Motor-Controller-BESC/        [submodule, T-K-233/Recoil-Motor-Controller-BESC]
│   └── motor controller firmware (B-G431B-ESC1, STM32G431CB)
│
├── hardware_manuals/
│   ├── canable/                         [submodule @ b5c7a39, makerbase-mks/CANable-MKS]
│   │   └── Makerbase USB-CAN adapter HW + firmware + manuals
│   └── BESC/                            ST B-G431B-ESC1 datasheets and UM2516 user manual
│
├── berkeley_humanoid_lite_docs/         local mirror of the gitbook site (snapshot 2026-05-27)
│   ├── getting-started-with-hardware/   BOM, tools, 3D printing, actuator/robot assembly
│   ├── getting-started-with-software/   dev env, training, sim2sim, on-board computer, mocap
│   ├── in-depth-contents/               FOC, firmware timing, IMU, CAN, joint IDs, Onshape export
│   └── _assets/                         62 inline images (PNG/JPG)
│
├── debug_idea_from_discord/             conceptual folder for ideas/repos surfaced from Discord; each idea is a subfolder
│   ├── humanoid_studio/                 [submodule, topolski852/humanoid-studio, tracks latest] flashing/commissioning/calibration app
│   └── humanoid_studio_wiki/            [submodule, topolski852/humanoid-studio.wiki, tracks latest] GitHub wiki source (Installation, Hardware Setup, Flash Wizard, CAN Monitor, etc.)
│
└── paper/
    └── demonstrating-berkeley-humanoid-lite.pdf    arXiv:2504.17249, downloaded for offline use
```

## Navigate by intent

| If you're working on... | Start here |
|---|---|
| RL training / policy | `Berkeley-Humanoid-Lite/source/berkeley_humanoid_lite/`, `scripts/`, docs `getting-started-with-software/training-environment.md` |
| Sim2sim validation | docs `getting-started-with-software/sim2sim-validation.md`, `scripts/` |
| URDF/MJCF/USD generation | `Berkeley-Humanoid-Lite/source/berkeley_humanoid_lite_assets/`, docs `in-depth-contents/exporting-robot-description-files-from-onshape.md` |
| On-robot deploy / CAN / IMU | `Berkeley-Humanoid-Lite/source/berkeley_humanoid_lite_lowlevel/`, docs `in-depth-contents/can-communication.md`, `imu-comparision.md` |
| Motor controller firmware | `Recoil-Motor-Controller-BESC/`, docs `in-depth-contents/field-oriented-control-foc-operation.md`, `motor-controller-firmware-execution-timing-information.md` |
| Joint ID / wiring / BOM | docs `in-depth-contents/joint-id-mapping.md`, `getting-started-with-hardware/materials-and-parts-bom.md` |
| Flashing / commissioning / calibration app | `debug_idea_from_discord/humanoid_studio/` |
| Vendor hardware spec | `hardware_manuals/` (CANable, B-G431B-ESC1) |
| Paper / methodology | `paper/demonstrating-berkeley-humanoid-lite.pdf` |

## Submodule pins

| Path | Pinned revision |
|---|---|
| `Berkeley-Humanoid-Lite` | `984741a` (v1.1.0-4) |
| `Recoil-Motor-Controller-BESC` | `3571ab6` |
| `hardware_manuals/canable` | `b5c7a39` |
| `debug_idea_from_discord/humanoid_studio` | tracks latest upstream (re-sync periodically) |
| `debug_idea_from_discord/humanoid_studio_wiki` | tracks latest upstream (re-sync periodically) |

`Berkeley-Humanoid-Lite`'s own nested submodules (`source/berkeley_humanoid_lite_assets`, `source/berkeley_humanoid_lite_lowlevel`) are registered but not checked out by default — run `git submodule update --init` inside `Berkeley-Humanoid-Lite/` if you need them.

## Live documentation (MCP)

The `berkeley-humanoid-lite-docs` MCP server provides live access to the upstream gitbook documentation:

- `mcp__berkeley-humanoid-lite-docs__searchDocumentation` — keyword search
- `mcp__berkeley-humanoid-lite-docs__getPage` — fetch a page by URL

Use these when the local mirror (`berkeley_humanoid_lite_docs/`, snapshot 2026-05-27) may be stale.

## External resources (not mirrored here)

Linked from official docs but hosted on third-party platforms:

- **Onshape CAD**: main robot, 6512 actuator, 5010 actuator, USB-CAN adapter case
- **MakerWorld 3D-print files**: main robot, 6512 actuator, 5010 actuator
- **Project site**: <https://lite.berkeley-humanoid.org/>
- **Video**: <https://youtu.be/dIdJGkMDFl4>

## Conventions

- Nested submodules under `Berkeley-Humanoid-Lite` use SSH URLs upstream; if you initialize them, override to HTTPS via local `.git/config` so the working tree stays clean.
- Each gitbook page supports `?ask=<question>` for dynamic Q&A; the MCP tools wrap this.
- CAD and 3D-print files are NOT in this repo — link out to Onshape/MakerWorld.
- `debug_idea_from_discord/humanoid_studio` tracks the upstream default branch (no fixed pin) since it's an actively-developed community tool, not an official BHL repo.
