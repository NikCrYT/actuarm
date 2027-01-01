# Print guide

Made 29 December 2026 for a Creality K1 Max with a 0.4 mm nozzle. All times and weights are estimates from OrcaSlicer 2.3.1 with its own K1 Max profiles. They leave out heating, failed prints and test pieces.

## Totals

| Material | Filament used | Have ready | Print time |
|---|---|---|---|
| PETG | 2178 g | 2.5 kg | 73 h 12 min |
| ASA | 992 g | 1.2 kg | 41 h 05 min |
| TPU 95A | 34 g | 50 g | 2 h 24 min |
| **All** | **3204 g** | | **116 h 41 min** |

## Colors: Workshop orange

| Filament | Used | Time | Parts |
|---|---|---|---|
| Black PETG | 800 g | 28 h 30 min | Gripper, box, display housing, 230 V cover, supply clamp |
| Orange PETG | 447 g | 16 h 22 min | Upper arm, forearm, lids, elbow stop |
| Yellow PETG | 251 g | 7 h 26 min | Shoulder stop and spring track |
| Gray PETG | 681 g | 20 h 55 min | Base plate, turret, box lid |
| Gray ASA | 294 g | 12 h 27 min | Elbow housing, shoulder cover, end caps |
| Red ASA | 698 g | 28 h 38 min | All ASA parts of the base, shoulder motor plate and turning ring, parts inside the joints |
| Black TPU | 34 g | 2 h 24 min | Finger sleeves, feet, seals, display tray |

Each 3MF plate uses one color, and its name says which.

## Which files to use

- **3MF plates**: open these in Creality Print or OrcaSlicer. The parts are laid out for the 300 x 300 mm bed, with walls, infill, layer height and supports already set. Check that they show up, then pick your printer and filament.
- **STL**: single parts, already lying the right way down. An STL holds no settings, so use the table below. Don't turn the parts, because that changes their strength.
- To print only some parts of a plate, delete the others from the plate in the slicer first.
- Use 5 top and 5 bottom layers for everything.
- Motor plates (both reducers) need X-Y hole compensation 0.15 mm, outer wall speed 40 mm/s and inner wall speed 80 mm/s. The double eccentrics and fixed carriers need X-Y hole compensation 0.15 mm at normal speed. The 3MF plates already have this. An STL doesn't. Don't add the compensation to the turning rings or discs: it would also change their teeth and bearing seats.
- Keep the lid closed for ASA, air the room, and use a brim if corners lift.
- Dry the TPU and print it slowly.
- The forearm, gripper frame and sliding racks have pockets for nuts. Clear any print supports out of them before you put the parts together.
- The box lid is 285 x 231 mm. Use a brim of 5 mm at most.

## Print in this order

**0. Print the fit tests first.** Both plates in [`tests`](../tests): 99 g and about 5 hours. The [guide](../tests/README.md) there says what to try and which parts wait for which test.

**1. Can be printed now.** The fit tests for these are done. Each has its own file with everything set:
- `Print now - red ASA - top ring and shim.3mf` (136 g, 4 h 25 min)
- `Print now - gray PETG - turret.3mf` (204 g, 6 h 54 min, with supports)
- `Print now - gray ASA - elbow motor plate.3mf` (99 g, 3 h 37 min, with supports). Printed on 1 January 2027: pins 9.05 to 9.15 mm, good

Don't print the same parts again from the full plates.

**2. Wait for the screw kit and the belt:**
- Upper arm: its M4 nut pockets and screw threads (tests 10, 11 and 12)
- Pulley ring: its M3 nut pockets (test 15) and belt teeth (test 24)

Everything else waits for its fit test, and for the real part in the table below.

**3. Measure the real part first, then print:**

| Printed part | Measure first |
|---|---|
| Base plate, Motor bridge | Belt pulley and limit switch |
| Shoulder and Elbow Reducer, everything else | Fit of the double eccentric. For the shoulder also the motor shaft: 5 mm, about 24 mm long, with a flat |
| Forearm, Servo side arm | 25 kg servo and its metal arm |
| Shoulder stop, Elbow stop | Limit switch and spring |
| Wrist and Gripper | MG996R servos, round horns and camera board |
| Electronics Box, all of it | Power supply, mains inlet, stop button, converter, display and boards |

## Plates

| 3MF file | Filament | Time |
|---|---|---|
| Turning Base - gray PETG | 378 g | 12 h 27 min |
| Turning Base - red ASA - rings | 283 g | 9 h 42 min |
| Turning Base - red ASA - motor bridge | 35 g | 1 h 34 min |
| Turning Base - red ASA - hub and bushings | 125 g | 4 h 49 min |
| Shoulder Reducer - gray ASA | 78 g | 3 h 13 min |
| Shoulder Reducer - red ASA | 183 g | 9 h 02 min |
| Elbow Reducer - gray ASA | 216 g | 9 h 14 min |
| Elbow Reducer - red ASA | 72 g | 3 h 31 min |
| Upper Arm and Forearm - orange PETG 1 | 268 g | 9 h 50 min |
| Upper Arm and Forearm - orange PETG 2 | 179 g | 6 h 32 min |
| Upper Arm and Forearm - yellow PETG | 251 g | 7 h 26 min |
| Wrist and Gripper - black PETG | 232 g | 9 h 44 min |
| Wrist and Gripper - black TPU | 12 g | 0 h 55 min |
| Electronics Box - gray PETG - lid | 303 g | 8 h 28 min |
| Electronics Box - black PETG - box | 430 g | 14 h 31 min |
| Electronics Box - black PETG - small parts | 137 g | 4 h 15 min |
| Electronics Box - black TPU | 22 g | 1 h 29 min |

## Settings for each part

Weight and time are for all copies of that part.

### Turning Base

| Part | Material | Color | Copies | Walls | Infill | Layer | Supports | Weight | Time |
|---|---|---|---|---|---|---|---|---|---|
| Base plate | PETG | Gray | 1 | 6 | 50% | 0.2 mm | No | 172 g | 5 h 34 min |
| Roller hub | ASA | Red | 1 | 8 | 100% | 0.2 mm | No | 123 g | 4 h 37 min |
| Pulley ring | ASA | Red | 1 | 8 | 100% | 0.2 mm | No | 147 g | 5 h 17 min |
| Shim | ASA | Red | 1 | 3 | 100% | 0.2 mm | No | 3 g | 0 h 09 min |
| Top ring | ASA | Red | 1 | 8 | 100% | 0.2 mm | No | 132 g | 4 h 13 min |
| Turret | PETG | Gray | 1 | 6 | 50% | 0.2 mm | Yes | 193 g | 6 h 30 min |
| Motor bridge | ASA | Red | 1 | 6 | 50% | 0.2 mm | Yes | 33 g | 1 h 29 min |
| Roller bushing | ASA | Red | 8 | 8 | 100% | 0.2 mm | No | 2 g | 0 h 18 min |

### Shoulder Reducer

| Part | Material | Color | Copies | Walls | Infill | Layer | Supports | Weight | Time |
|---|---|---|---|---|---|---|---|---|---|
| Motor plate | ASA | Red | 1 | 6 | 60% | 0.2 mm | Yes | 71 g | 2 h 58 min |
| Turning ring | ASA | Red | 1 | 6 | 60% | 0.2 mm | No | 39 g | 2 h 17 min |
| Thrust washer | ASA | Red | 1 | 8 | 100% | 0.2 mm | No | under 1 g | 0 h 01 min |
| Double eccentric | ASA | Red | 1 | 8 | 100% | 0.2 mm | Yes | 4 g | 0 h 13 min |
| Cycloidal disc A | ASA | Red | 1 | 6 | 80% | 0.2 mm | No | 19 g | 0 h 57 min |
| Cycloidal disc B | ASA | Red | 1 | 6 | 80% | 0.2 mm | No | 18 g | 0 h 53 min |
| Fixed carrier | ASA | Red | 1 | 8 | 100% | 0.2 mm | No | 30 g | 1 h 22 min |
| Bearing spacer | ASA | Red | 1 | 8 | 100% | 0.2 mm | No | under 1 g | 0 h 01 min |
| Turning cover | ASA | Gray | 1 | 6 | 60% | 0.2 mm | Yes | 76 g | 3 h 05 min |
| End cap | ASA | Gray | 1 | 8 | 100% | 0.2 mm | No | 2 g | 0 h 08 min |

### Elbow Reducer

| Part | Material | Color | Copies | Walls | Infill | Layer | Supports | Weight | Time |
|---|---|---|---|---|---|---|---|---|---|
| Motor plate | ASA | Gray | 1 | 8 | 100% | 0.2 mm | Yes | 99 g | 3 h 17 min |
| Turning ring | ASA | Gray | 1 | 6 | 60% | 0.2 mm | No | 39 g | 2 h 23 min |
| Thrust washer | ASA | Red | 1 | 8 | 100% | 0.2 mm | No | under 1 g | 0 h 01 min |
| Double eccentric | ASA | Red | 1 | 8 | 100% | 0.2 mm | Yes | 4 g | 0 h 13 min |
| Cycloidal disc A | ASA | Red | 1 | 6 | 60% | 0.2 mm | No | 19 g | 0 h 58 min |
| Cycloidal disc B | ASA | Red | 1 | 6 | 60% | 0.2 mm | No | 18 g | 0 h 55 min |
| Fixed carrier | ASA | Red | 1 | 8 | 100% | 0.2 mm | No | 30 g | 1 h 22 min |
| Bearing spacer | ASA | Red | 1 | 8 | 100% | 0.2 mm | No | under 1 g | 0 h 01 min |
| Turning cover | ASA | Gray | 1 | 6 | 60% | 0.2 mm | Yes | 76 g | 3 h 05 min |
| End cap | ASA | Gray | 1 | 8 | 100% | 0.2 mm | No | 2 g | 0 h 08 min |

### Upper Arm and Forearm

| Part | Material | Color | Copies | Walls | Infill | Layer | Supports | Weight | Time |
|---|---|---|---|---|---|---|---|---|---|
| Upper arm | PETG | Orange | 1 | 8 | 60% | 0.2 mm | No | 171 g | 6 h 15 min |
| Upper arm lid | PETG | Orange | 1 | 4 | 40% | 0.2 mm | No | 5 g | 0 h 09 min |
| Forearm | PETG | Orange | 1 | 8 | 70% | 0.2 mm | Yes | 202 g | 7 h 43 min |
| Forearm lid | PETG | Orange | 1 | 4 | 40% | 0.2 mm | No | 7 g | 0 h 14 min |
| Wrist pivot bushing | PETG | Orange | 1 | 8 | 100% | 0.2 mm | No | under 1 g | 0 h 04 min |
| Shoulder stop and spring track | PETG | Yellow | 1 | 10 | 100% | 0.2 mm | Yes | 246 g | 7 h 15 min |
| Elbow stop | PETG | Orange | 1 | 8 | 80% | 0.2 mm | No | 11 g | 0 h 39 min |
| Spring shoe | PETG | Orange | 1 | 8 | 100% | 0.2 mm | Yes | 3 g | 0 h 14 min |

### Wrist and Gripper

| Part | Material | Color | Copies | Walls | Infill | Layer | Supports | Weight | Time |
|---|---|---|---|---|---|---|---|---|---|
| Wrist hub | PETG | Black | 1 | 6 | 60% | 0.2 mm | No | 23 g | 1 h 03 min |
| Bearing side arm | PETG | Black | 1 | 6 | 50% | 0.2 mm | No | 11 g | 0 h 26 min |
| Servo side arm | PETG | Black | 1 | 6 | 50% | 0.2 mm | No | 12 g | 0 h 29 min |
| Retaining ring | PETG | Black | 1 | 6 | 80% | 0.2 mm | No | 4 g | 0 h 09 min |
| Gripper frame | PETG | Black | 1 | 4 | 30% | 0.2 mm | Yes | 52 g | 2 h 10 min |
| Slide plate | PETG | Black | 1 | 6 | 100% | 0.2 mm | Yes | 54 g | 1 h 49 min |
| Front strip | PETG | Black | 1 | 4 | 60% | 0.2 mm | No | 7 g | 0 h 16 min |
| Camera mount | PETG | Black | 1 | 4 | 40% | 0.2 mm | Yes | 8 g | 0 h 56 min |
| Drive gear | PETG | Black | 1 | 6 | 100% | 0.12 mm | Yes | 5 g | 0 h 34 min |
| Gear driver | PETG | Black | 1 | 6 | 100% | 0.12 mm | No | 1 g | 0 h 08 min |
| Sliding rack | PETG | Black | 2 | 5 | 100% | 0.16 mm | No | 15 g | 0 h 56 min |
| Finger | PETG | Black | 2 | 6 | 60% | 0.2 mm | No | 32 g | 1 h 27 min |
| Soft finger sleeve | TPU | Black | 2 | 3 | 30% | 0.2 mm | No | 12 g | 0 h 54 min |

### Electronics Box

| Part | Material | Color | Copies | Walls | Infill | Layer | Supports | Weight | Time |
|---|---|---|---|---|---|---|---|---|---|
| Box | PETG | Black | 1 | 4 | 25% | 0.2 mm | No | 430 g | 14 h 31 min |
| Supply clamp | PETG | Black | 1 | 6 | 60% | 0.2 mm | No | 7 g | 0 h 15 min |
| 230 V cover | PETG | Black | 1 | 4 | 60% | 0.2 mm | No | 63 g | 1 h 46 min |
| Lid | PETG | Gray | 1 | 4 | 40% | 0.2 mm | No | 303 g | 8 h 27 min |
| Display tray | TPU | Black | 1 | 3 | 100% | 0.2 mm | No | 11 g | 0 h 43 min |
| Display housing | PETG | Black | 1 | 4 | 30% | 0.2 mm | No | 68 g | 2 h 16 min |
| Glass gasket | TPU | Black | 1 | 3 | 100% | 0.2 mm | No | 1 g | 0 h 04 min |
| Stop button seal | TPU | Black | 1 | 3 | 100% | 0.2 mm | No | under 1 g | 0 h 02 min |
| Foot | TPU | Black | 4 | 4 | 60% | 0.2 mm | No | 9 g | 0 h 40 min |

Have someone qualified check the arm and the 230 V side before you use them.
