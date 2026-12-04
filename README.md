# Mobile Robot for Multi-Shape Object Handling

A competition robot designed to pick up and transport objects of different shapes. The prototype combined a mobile chassis, a three-degree-of-freedom arm, and a gripper with interchangeable support modules.

<p align="center">
  <img src="media/robot-overview.jpg" width="720" alt="Assembled mobile robot with manipulator and onboard trays" />
</p>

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

## Video and control project

- [Original robot video](media/demo.mp4)
- [Gongxun control project (ZIP)](control/Gongxun_Control.zip)
