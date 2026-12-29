# Electronics

Everything sits in a printed box beside the arm, with a status screen and an emergency stop on top.

## Power

| Line | Feeds | Protection |
|---|---|---|
| 230 V | 24 V supply, LRS-100-24 | Slow 3.15 A fuse in the inlet |
| 24 V | Motor drivers | 5 A fuse and the stop button |
| 6 V, from the XL4016 | Three servos | 3 A fuse on its 24 V input, and a resettable fuse for each servo |

Set the converter to 6.0 V **before** you connect any servo.

The stop button cuts the 24 V line, so motors and servos lose power together. **The arm drops when that happens**, so it's for emergencies only. A normal stop lowers the arm first.

## Motors

| Joint | Motor | Current |
|---|---|---|
| Base | 42BYGH001 | 0.7 A |
| Shoulder | NEMA17, 60 mm, 2 A | 0.9 A |
| Elbow | 42BYGH001 | 0.9 A |

42BYGH001 coil pairs: red with yellow, and orange with black.

## ESP32 pins

| Pin | Use |
|---|---|
| 25 / 26 | Base motor STEP / DIR |
| 27 / 14 | Shoulder motor STEP / DIR |
| 33 / 32 | Elbow motor STEP / DIR |
| 13 | Motors on or off |
| 19, 21, 22 | Servo signals |
| 35, 36, 39 | Home switches |
| 34 | Watches the 24 V line, through 100 k and 15 k resistors |
| 17, 16, 18, 23 | Display CS, DC, SCK, MOSI |
| 4 | Spare |

## Before the first use

- Have someone qualified check the 230 V side before it's plugged in.
- The box is ordinary PETG, which can burn. Never leave it plugged in unattended, and keep a CO2 or dry powder extinguisher and a smoke alarm close by.
