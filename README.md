# Robotic gripper

> Concept model. Nothing here has been built or certified. A qualified person must check the design before any use.

![Frame from the simulation](images/overview.png)

Electric parallel gripper for a robot flange. A servo motor drives a planetary gear set, whose pinion moves two opposed racks, so both jaws stay centred. A simple four-axis arm is included to demonstrate it.

**[Film (MP4)](https://github.com/sergiudanstan/robotic-gripper/releases/download/film-1/robotic-gripper.mp4)**, recorded from the interactive simulation.

![Views](images/views.png)

## Main data

| Item | Value |
|---|---|
| Opening between pads | about 1 to 71 mm |
| Jaw travel | 35 mm each |
| Gearing | planetary 5:1 (12, 18 and 48 teeth), then a 16-tooth pinion, module 1.5 |
| Robot side | 63 mm flange, 4 × M6 on a 50 mm circle |
| Model | 34 bodies, about 31 kg including the arm (motor and arm use estimated masses) |

## Working cycle

It stacks a cup on a block, then sets an egg on the cup with a lower grip force. The physics engine works out the gripping, lifting and stacking.

![Cycle](images/cycle.png)

The 12- and 16-tooth gears need undercut roots or profile shift, which are not drawn. The cable is not modelled.

## What was checked

- Start position: no parts overlap (exact check by the CAD kernel).
- Each axis moved on its own through its travel, sampled at intervals. No clashes were found.
- The full cycle ran in the physics simulation and every axis reached its target.

Not checked: strength, stiffness, vibration, welds, bolts, anchoring, grip force, and combinations of axis positions outside the cycle.

## Unresolved hazards

- **Pinching** between the fingers, and between the jaws and the body.
- **The robot arm can strike or crush people.** It needs its own risk assessment, speed limits and guarding.
- **Dropped parts** on power loss. The motor is specified with a holding brake, but its holding force has not been calculated.

## Files

- `robotic-gripper.step`: full assembly, in mm
- `model/`: parametric Partdown source (`main.asm.txt` is the assembly, `try_it.tab.txt` the scene)
