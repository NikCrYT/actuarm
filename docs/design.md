# Design

## The goal

Pick up everyday objects on a table and put them somewhere else, for example "put box 1 on top of box 2". The arm is screwed to the table. The target was about 600 g at 35 cm for about 150 $.

## What it can do

These are estimates from the drawings.

| | |
|---|---|
| Reach, hand level | 46 cm from the center of the base |
| Reach, hand tilted 45° | 42 cm |
| Reach, hand pointing straight down | 32 cm |
| Closest grip | 13 cm, or 16 cm on the side of the base motor |
| Highest point | About 59 cm |
| Comfortable load | 350 g anywhere in reach |
| 600 g | Only with the forearm steep, or the object within about 21 cm sideways of the elbow |

**The gripper sets a limit too.** Dry objects: 600 g from 70 mm wide, 400 g at 50 mm, 300 g at 40 mm and 200 g at 30 mm. Half of that when the object is wet or slippery.

## Main choices

**Cycloidal drives for the shoulder and elbow.** Two discs roll inside a ring of teeth and slow the motor by 21:1 or 30:1. They print well, carry shocks over many teeth, and need only two bearing sizes for the whole arm.

**A helper spring at the shoulder.** The shoulder lifts the whole arm, so a spring takes part of the weight from the motor.

**A belt for the base.** The base carries the arm on eight 608 bearings, so its motor only has to turn it. It turns 150° each way, enough to take something from one side of the table to the other.

**A gripper that closes by spring.** The servo only opens the fingers. If the power goes, the spring is meant to keep hold of the object.

**Nuts in the joints that carry the load.** The main joints have trapped nuts, because threads cut in plastic wear out. A few screws still go into plastic, such as the roller axles, small servos and lids.

## Materials

| Material | Where | Why |
|---|---|---|
| ASA | Reducers, base rings, motor mounts | Handles the motors' heat better |
| PETG | Arm links, gripper, box | Tough and easy to print |
| TPU | Finger sleeves, feet, seals | Soft and grips well |

## Strength estimates

The target safety factor is 2. These come from computer stress tests of single parts. They don't cover the bolts, or loosening over time.

| Test | Safety factor |
|---|---|
| Gripper frame pushed | 4.18 |
| Base roller hub, arm leaning | 3.24 |
| Forearm holding a load for a long time at 45 °C | 2.72 |
| Gripper frame, nuts pulled | 2.71 |
| Rack pulled by the spring | 2.04 |
| Forearm pushed sideways | 2.03 |

The rack and the sideways push on the forearm pass only just, so check those parts after the first lifts.

## CAD files

Each folder in [`cad`](../cad) has a STEP file that opens in any CAD program. The `.part.txt` and `.asm.txt` files are the source, written in Partdown, the language of Claude's 3D Builds.
