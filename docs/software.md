# Software plan

Nothing is written yet. This is what it has to do.

## Two parts

- **ESP32:** moves the motors and servos, reads the switches and runs the screen. Movement runs on its own core, so a slow screen can't disturb it.
- **PC or Mac:** looks at the cameras, understands the request and plans the moves. It sends short moves over USB. If the messages stop, the arm stops.

## Rules for the arm

- Never start moving by itself, also not after a restart or a stop.
- Find the home positions in this order: shoulder, elbow, base.
- Stop if a motor stalls.
- Keep the gripper under 250 mm/s.
- Block poses where the arm would hit itself, the table or its own base motor.
- Lower the arm before a normal stop.

| Joint | Limits |
|---|---|
| Base | 150° each way |
| Shoulder | -10° to 110° |
| Elbow | 115° down to 110° up |
| Wrist tilt | 85° each way |

## Order of work

1. Turn one motor at a time.
2. Home all joints and move to a given position.
3. Open and close the gripper.
4. Find objects with the table camera.
5. Aim with the gripper camera.
6. Follow a request such as "put box 1 on top of box 2".
