# Mechanical CAD

| Folder | Contents |
| --- | --- |
| [chassis](chassis/) | Existing SolidWorks 2024 AP214 exports from 2026-08-26. Start with the larger `第二版 三底盘12.STEP` for the broader assembly. `第二版 三底盘 true.STEP` is a smaller variant. |
| [solidworks](solidworks/) | Editable team model set. `1JR.SLDASM` is the top-level entry point. |
| [gripper](gripper/) | Split and final-round gripper SolidWorks files, printable STL parts, and STEP variants for the end jaw and contact pad. |
| [machining](machining/) | Plate and chassis-part STEP files from the machining folder. |
| [printing](printing/) | Existing STEP and 3MF files for trays, gripper parts, mounts, and related iterations. Original variant filenames are retained. |
| [standard-parts](standard-parts/) | STEP models of standard components. |

The STEP files are existing exports. The two chassis files contain assembly and solid entities. Geometry and SolidWorks external references have not been verified in CAD. If a referenced part cannot be located, open the available STEP for that model. Check the fit and revision against the physical build before using a model for fabrication.
