# Robotic Arm CAD Project

A personal mechanical engineering CAD project developed in Autodesk Fusion. The model demonstrates articulated arm motion, assembly constraints, a synchronized two-finger gripper, and iterative interference checking.

![Robotic arm in a bent configuration](renders/Robotic_Arm_Render_02.webp)

## Design overview

The assembly contains eight component instances representing seven unique part designs.

| Component | Quantity |
| --- | ---: |
| Base plate | 1 |
| Rotating platform | 1 |
| Shoulder mount | 1 |
| Upper arm | 1 |
| Forearm | 1 |
| Gripper base | 1 |
| Gripper finger | 2 |

## Motion and assembly

- Four revolute joints provide base, shoulder, elbow, and wrist rotation.
- One rigid relationship connects the shoulder mount to the rotating platform.
- Two slider joints control the gripper fingers.
- A 1:1 motion link coordinates the fingers in opposite directions for opening and closing.
- Joint limits constrain the modeled range of motion.

## Engineering workflow and validation

1. Created individual components using dimensioned sketches, extrusions, holes, and fillets.
2. Assembled the parts and assigned appropriate motion relationships.
3. Animated the joints and linked gripper fingers to check the intended motion.
4. Used Fusion's Interference tool to identify overlapping geometry, then adjusted joint offsets and wrist limits.
5. Rechecked two sampled configurations with all eight components selected; no interferences were detected in those configurations.
6. Applied visual finishes and rendered the assembly in two poses.

The interference results apply only to the tested poses, not every possible joint combination.

![Robotic arm showing the two-finger gripper](renders/Robotic_Arm_Render.webp)

## Project files

| File | Description |
| --- | --- |
| [Fusion assembly](cad/Robotic%20Arm%20Assembly.f3z) | Native Fusion archive with linked component designs and assembly relationships |
| [STEP assembly](cad/Robotic%20Arm%20Assembly.step) | Neutral CAD geometry for use in other CAD programs; does not retain the original joint behavior |
| [Render 1](renders/Robotic_Arm_Render.webp) | Three-quarter view |
| [Render 2](renders/Robotic_Arm_Render_02.webp) | Bent-arm configuration |

## Scope and future improvements

This is a conceptual mechanical CAD and kinematics project, not a manufactured or load-tested robot. Future development could include physical pivot hardware, gripper guide geometry, actuator selection, torque calculations, full-range collision validation, and prototyping.

**Software:** Autodesk Fusion

**Skills demonstrated:** Parametric modeling, mechanical assembly, joint constraints, motion linking, interference analysis, CAD export, and technical visualization.
