# Mobile Robot for Multi-Shape Object Handling

[![Release](https://img.shields.io/github/v/release/jielirousui/mobile-robot-gripper)](https://github.com/jielirousui/mobile-robot-gripper/releases/latest)
[![Project files](https://github.com/jielirousui/mobile-robot-gripper/actions/workflows/project-files.yml/badge.svg)](https://github.com/jielirousui/mobile-robot-gripper/actions/workflows/project-files.yml)

A competition robot designed to pick up and transport objects of different shapes. The prototype combined a mobile chassis, a three-degree-of-freedom arm, and a gripper with interchangeable support modules.

<p align="center">
  <img src="media/robot-overview.jpg" width="720" alt="Assembled mobile robot with manipulator and onboard trays" />
</p>

## 交接指南 / Handoff

第一次接手机器人，请先看[机械、电控和视觉交接指南](docs/交接指南.md)。里面有视觉板桌面启动、相机标定、STM32 串口接线和分段联调的步骤。


## My contribution

I led the team and independently designed the robot's mechanical system in SolidWorks, including the mecanum-wheel chassis, swing-arm suspension, and manipulator. I designed the gear-driven gripper and its interchangeable supports to accommodate differences in object shape and contact geometry.

I used 3D-printed prototypes to check fit and refine the design, taking into account print shrinkage, assembly clearance, and interference during motion. I then worked with the controls team to integrate the mechanism with the STM32F407 and RT-Thread control system and debug the transport sequence on the assembled robot.

## Design choices

- **Interchangeable supports.** The support geometry can be changed for different object shapes while retaining the same gripper drive.
- **Prototype iteration.** Printed parts made it possible to check assembly clearances and moving-part interference before integrating the mechanism on the chassis.
- **System integration.** Mechanical assembly and controls were brought together on the full robot for transport-task debugging.

The project received a provincial second prize.

<p align="center">
  <img src="media/chassis.jpg" width="720" alt="Close-up of the mecanum-wheel chassis" />
</p>

## Mechanical models

- [Mechanical CAD files and model index](mechanical/README.md)

## Video and control project

- [Original robot video](media/demo.mp4)
- [Gongxun control project (ZIP)](control/Gongxun_Control.zip)

## Quick start

Clone the repository to browse the project locally.

```sh
git clone https://github.com/jielirousui/mobile-robot-gripper.git
```

Watch the [robot demonstration](https://github.com/jielirousui/mobile-robot-gripper/blob/main/media/demo.mp4) and download the [control project](control/Gongxun_Control.zip).

## Installation and build

1. Extract the control ZIP into a writable folder.
2. Install Keil MDK-ARM and the STM32F4 device pack.
3. Open `MDK-ARM/STM32F407VET6.uvprojx` within the extracted project and build it in µVision.

The firmware targets an STM32F407VET6 and uses RT-Thread. The repository checks validate the archive and media files. A firmware build requires the Keil environment.

## Configuration reference

- The CubeMX `.ioc` file records the pin and peripheral configuration.
- `thread_user.c` contains competition and subsystem debug modes.
- The README and Chinese operation manual inside the archive describe the startup controls and telemetry.

## Troubleshooting

- **Target device missing in Keil:** Check that the STM32F4 device pack is installed and that the project is open from the extracted folder.
- **GitHub cannot preview the archive:** Download the ZIP and extract it locally.
- **Looking for mechanical CAD:** See the [mechanical model index](mechanical/README.md).
