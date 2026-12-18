# Team A: Mechanical

Mechanical design of the **CO2-Monitoring Quadcopter**, a Young Engineers Club project held at HSBI (Hochschule Bielefeld), November 2026 to January 2027. Project overview: [docs](https://github.com/AkeinYahampath/docs).

**Team A:** Momen Sharief (coordinator), Isaac Arthur, Yara Ajak, Maha Huseiny

**CAD (Onshape):** [electronics compartment](https://cad.onshape.com/documents/3f994ee9a1817fd81c20395c/w/64d6065c36bcaf3656fd5e94/e/a73eaf28f7194130124fb6f7?renderMode=0&uiState=6b23ee0d7614a70eeb8adf20)

## Electronics compartment (week 3, 09.12.2026)

![Electronics compartment, week 3](electronics_compartment_week3.png)

The model is almost finished and has slots for all major parts:
- **Square pattern of standoffs:** mounts for the ESC
- **Rectangular pattern of standoffs:** mounts for the ESP32
- **Rectangle in the centre:** slot for the IMU

Still to add: a slot in the floor for the battery cables, ventilation and small details. These depend on feedback from the electronics team.

## Positions decided
- **GPS + compass:** about 15 cm away from the battery, so the battery's magnetic field does not disturb the compass
- **CO2 sensor intake:** more than 15 cm above the propellers, so the propeller downwash does not affect the measurement

## What we learned
- How the parts in the compartment affect each other and the drone, both for the wiring and mechanically.
- The GPS/compass and the CO2 sensor must be placed away from the battery and the propellers (see above).

## Blockers
- Final exact part decisions from the electronics team, to check the positions in the compartment and to plan the ventilation and the battery connection. The current parts list is in [electronics/parts](https://github.com/AkeinYahampath/electronics/tree/main/parts).

## Plan for next week
| # | Task | Responsible |
|---|---|---|
| 1 | Finish the electronics compartment | Momen Sharief |
| 2 | Choose the printing materials | Yara Ajak |
| 3 | Meet the professor | All |
| 4 | Check the full design | All |

## Notes from the electronics team (design v5, 18.12.2026)
Sizes of the parts that go in or on the compartment (mm):

| Part | Size | Mounting | Weight |
|---|---|---|---|
| Flight controller (MicoAir H743 V2) | 36 x 36 x 8 | 30.5 x 30.5 holes, M3 | 9 g |
| 4-in-1 ESC (FlyingRC AM32 45 A) | 45 x 45 x 5.5 | 30.5 x 30.5 holes, M4 (M3 with softmount) | 16.6 g |
| ESP32 DevKitC | about 52 x 28 (check the real board) | check if the board has holes | about 10 g |
| microSD module | 45 x 24 x 8 | | about 5 g |
| 5 V regulator (Pololu D24V10F5) | 18 x 13 x 3.5 | | 1 g |
| RC receiver (RadioMaster RP1) | 13 x 11 x 3, + 65 mm antenna | | 2.2 g |
| GPS + compass (HGLRC M100-5883) | 21 x 21 x 8 | | 7.7 g |
| CO2 sensor (Sensirion SCD30) | 35 x 23 x 7 (check datasheet) | | about 4 g |
| Battery (3S 5000 mAh, XT60) | 130 x 45 x 28 | strap | 346 g |

Points to check together:
- **Flight controller and ESC as one stack:** both use the same 30.5 x 30.5 mm hole pattern, so the flight controller sits on top of the ESC on the same standoffs (about 10–15 mm higher). The square standoffs should be 30.5 mm apart.
- **IMU:** the IMU (gyro and accelerometer) is built into the flight controller, so it does not need its own slot. The flight controller should sit near the centre of the drone, pointing forward, on soft mounts against vibration.
- **Battery cables:** the battery's XT60 lead (12 AWG) goes to the ESC, and one thin wire (22 AWG) goes from the ESC to the 5 V regulator for the ESP32 and SCD30.
- **Frame weight:** the frame can weigh up to about 745–900 g and still keep a 2:1 thrust-to-weight ratio. Every 100 g less gives about 2 more minutes of flight. See [electronics/calculations](https://github.com/AkeinYahampath/electronics/tree/main/calculations).
