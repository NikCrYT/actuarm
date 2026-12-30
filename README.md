# Actuarm

A 3D-printed desktop robot arm that sees objects on a table and moves them, using AI that runs on your own computer.

![The Actuarm with its electronics box](docs/images/actuarm.png)

**Status: designed, not built yet.** All parts are drawn and sliced, and about half of the hardware is ordered. The fit tests get printed next. The numbers below are design targets and estimates, not measurements.

## At a glance

| | |
|---|---|
| Moves | Base, shoulder, elbow, wrist tilt, wrist turn, and grip |
| Reach | About 46 cm from the center of the base, 42 cm with the hand tilted 45° |
| Lifts | About 350 g comfortably, 600 g in good positions |
| Base turn | 300° |
| Eyes | One camera over the table, one on the gripper |
| Brain | An ESP32 moves the arm. A PC or Mac runs the vision and AI |
| Bought parts | About 457 ₾ (177 $). See [costs](docs/costs.md) |
| Plastic | 3.2 kg, about 117 hours of printing |

## How it's built

![Side view with the main parts labeled](docs/images/side.png)

| Joint | Motor | Gearing |
|---|---|---|
| Base | NEMA17, 42BYGH001 | 8:1 belt |
| Shoulder | NEMA17, 60 mm, 2 A | 21:1 printed cycloidal drive, with a helper spring |
| Elbow | NEMA17, 42BYGH001 | 30:1 printed cycloidal drive |
| Wrist tilt | 25 kg servo | Direct |
| Wrist turn | MG996R servo | Direct |
| Grip | MG996R servo | A spring closes the fingers, the servo only opens them |

[Read more about the design](docs/design.md)

## What's in here

| Folder | What it holds |
|---|---|
| [`print`](print) | Print guide, 17 ready plates (3MF) and all 58 parts (STL) |
| [`tests`](tests) | Small fit tests to print first, with a results table |
| [`cad`](cad) | STEP files for any CAD program, and the source of each design |
| [`docs`](docs) | [Design](docs/design.md), [costs](docs/costs.md), [electronics](docs/electronics.md) and [software plan](docs/software.md) |

## Build order

1. **Print the [fit tests](tests/README.md)** (99 g, about 5 hours) and note which sizes fit.
2. **Correct any size** that doesn't fit.
3. **Print the parts** in the order of the [print guide](print/README.md).
4. **Test each reducer alone** before it goes into the arm.
5. **Wire the box** and have the 230 V side checked.
6. **Write the motor control**, then add the cameras and AI.

## Progress

- [x] Arm, gripper and electronics box designed
- [x] Stress estimates for the main loaded parts
- [x] Hardware list
- [ ] Fit tests printed
- [ ] Arm printed
- [ ] Arm assembled
- [ ] Motor control
- [ ] Cameras and AI

## Safety

This is a hobby design that nobody has built yet. It has pinch points, a strong spring, and a mains-powered supply in a box printed from ordinary PETG, which can burn. Have someone qualified check the arm and the 230 V wiring before you use them. Never leave it plugged in unattended.

## Contributors

- [NikCrYT](https://github.com/NikCrYT): idea, requirements, design decisions, hardware and build
- Claude: CAD, calculations and documentation

## License

[MIT](LICENSE). It covers everything here: the CAD and print files, the documents, and any code added later.
