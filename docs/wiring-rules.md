# FRC Wiring Rules

SysMod checks your architecture diagram against 15 FRC wiring rules every time you change it. Each problem it finds is an error, a warning, or info, and together they give your design a score out of 100.

These rules are separate from the [hardware validation](hardware-validation.md) checks for CAN bus load, current limits and duplicate IDs, but they're listed and scored together.

## Where problems show up

- **Problems panel:** Every problem is listed under **Problems**, below the diagram, marked `[FRC Rules]`. See [Checking your design](architecture.md#checking-your-design).
- **Badges:** When an error or warning is about a specific component, that component gets a badge with a count. The badge is red if any of its problems is an error, and amber if they're all warnings. Hover the badge to read them. Problems about something missing, like a missing battery, have no component to badge, so they're only in the Problems panel.
- **Activity bar:** The **Model & Contracts** icon shows how many errors there are.

![A Kraken X60 with a red badge whose tooltip reads "Device Not On CAN Bus", an unwired Limit Switch with an amber badge, and the Problems panel listing both along with the missing battery, main breaker, robot controller and radio](assets/wiring-rules-badge.png)

Some wires are refused before they're drawn, so they never become problems. See [Wiring](architecture.md#wiring).

## Errors, warnings and info

| Kind | What it means | Example |
|---|---|---|
| **Error** | The robot breaks an FRC rule or can't work as drawn. Fix it. | A motor powered from a 15 A low-current channel |
| **Warning** | Something is probably wrong or unfinished. Check it. | A limit switch that isn't wired to anything |
| **Info** | Something to know or check on the real robot. It doesn't change the score. | Using a roboRIO, which is for 2026 and earlier |

## The score

The score starts at 100. Each error takes away 25 points, and each warning takes away 10, down to 0. Hardware validation problems count too.

| Problems | Score | Result |
|---|---|---|
| None | 100 | PASSED |
| 2 warnings | 80 | PASSED |
| 1 error and 2 warnings | 55 | ATTENTION REQUIRED |
| 4 errors | 0 | ATTENTION REQUIRED |

A design **passes** when it has no errors, even if it has warnings. The score and result are printed at the top of each sheet of the PDF schematic (**Export & Project → PDF schematic and BOM**), for example `Rules: 80/100 (PASSED)`.

## The rules

The rule numbers match the comments in `systemVerifier.ts`, so you can find each rule in the code.

### Main power

| Rule | Problem | Kind | When it appears |
|---|---|---|---|
| 3 | Missing 12V Battery | Error | There's no 12V FRC Battery on the diagram. |
| 3 | Missing 120A Main Circuit Breaker | Error | There's no 120A Main Breaker on the diagram. |
| 3 | 120A Main Breaker Unconnected | Error | The battery isn't wired directly to the main breaker. |
| 3 | PDH Missing 120A Breaker Input | Error | The main breaker isn't wired directly to the PDH. |
| 7 | Missing Power Distribution Hub | Error | There's no REV PDH on the diagram. |
| 7 | Multiple … Devices | Error | There's more than one battery, main breaker, PDH or FRC radio. |

### Device power

| Rule | Problem | Kind | When it appears |
|---|---|---|---|
| 8 | Unpowered Device | Error | A device that needs power has no power wire. |
| 8 | Multiple Power Feeds | Error | A device has more than one power wire. Each device takes one supply. |
| 9 | Motor Not Fed From PDH | Error | A motor controller is powered from something other than the PDH. |
| 9 | Motor On Undersized Channel | Error | A motor controller is on a 15 A channel instead of a 40 A high-current channel (Ports 0–19). |
| 9 | roboRIO Power Channel Violation | Error | The roboRIO isn't on a PDH low-current channel (Ports 20–22). |
| 9 | Unregulated Coprocessor Power | Warning | A Linux Coprocessor isn't powered from the regulated output of a buck converter or VRM. |

The devices that need power are the motor controllers, the robot controller, the FRC radio, the REV Pneumatic Hub, the Limelight, the Linux Coprocessor, the Ethernet switch, the buck converter, the VRM and the REV Mini Power Module.

SystemCore's power rules come out with the 2027 game manual, so rule 9 only checks the roboRIO's power for now.

### Robot controller and RSL

| Rule | Problem | Kind | When it appears |
|---|---|---|---|
| 4 | Missing Robot Controller | Error | There's no SystemCore or roboRIO 2.0 on the diagram. |
| 4 | Missing Robot Signal Light (RSL) | Error | There's a robot controller but no Robot Signal Light. |
| 4 | Unconnected RSL | Error | The RSL isn't wired to the controller's RSL port. |
| 15 | More Than One Robot Controller | Error | The diagram has more than one SystemCore or roboRIO. |
| 15 | roboRIO Is For 2026 And Earlier | Info | The robot uses a roboRIO. From 2027, FRC robots use SystemCore. |
| 15 | No MXP Port On SystemCore | Error | A navX2-MXP Gyro is on a SystemCore robot. Use SystemCore's built-in IMU or a Pigeon 2.0. |

### CAN bus

| Rule | Problem | Kind | When it appears |
|---|---|---|---|
| 1 | Illegal CAN Bus Connection at Radio | Error | A CAN wire is connected to the FRC radio. |
| 5 | CAN Bus Not Originated | Error | No wire starts at one of the controller's CAN ports. |
| 5 | CAN Bus Unterminated (120Ω Missing) | Error | On a roboRIO robot, nothing is wired into the PDH's **CAN Bus 120Ω Terminator**. |
| 10 | Broken CAN Chain | Error | On a roboRIO robot, the CAN wire into the PDH terminator isn't on the same chain as the roboRIO's **CAN Bus Start**. |
| 10 | Terminate CAN 0 to CAN 4 | Info | A SystemCore CAN bus doesn't end at the PDH terminator. Each bus needs a 120Ω terminator at its far end, either the PDH or one the diagram can't show. |
| 10 | Device Not On CAN Bus | Error | A CAN device isn't wired to a CAN bus. |
| 10 | CAN Bus Branch | Warning | Two CAN wires leave the same port of one device. CAN should be a single daisy chain unless it goes through a WCP CAN Bus Hub. |
| 11 | Device Not Supported On CANivore | Error | A device on a CTRE CANivore's bus isn't a CTRE Phoenix 6 device. Only the Kraken X60, Kraken X44, Falcon 500, CANcoder and Pigeon 2.0 belong there. |
| 11 | Terminate CAN FD Bus | Info | A wire leaves a CANivore's **CAN FD Bus Start**. That bus needs its own 120Ω terminator, which the diagram can't show, so check it on the robot. |

CAN Bus Not Originated, CAN Bus Unterminated, Broken CAN Chain and Terminate CAN 0 to CAN 4 only appear when the diagram has both a robot controller and a PDH.

The CAN devices are the motor controllers, the CTRE CANcoder, the Pigeon 2.0 IMU, the LaserCAN ToF Sensor and the REV Pneumatic Hub.

### Network

| Rule | Problem | Kind | When it appears |
|---|---|---|---|
| 7 | Missing FRC Radio | Error | There's no VH-109 FRC Radio on the diagram. |
| 2 | Radio RIO Port Violation | Error | Something other than the robot controller is on the radio's **RIO Port (Dedicated)**. |
| 13 | Controller Not Linked To Radio | Error | The controller's **Ethernet Port** isn't wired to the radio's RIO port. |
| 13 | Device Not On Network | Warning | A Limelight, Linux Coprocessor or Ethernet switch has no Ethernet wire. |
| 15 | Ethernet Switch Not Connected | Warning | Nothing is wired into an Ethernet switch's **Uplink**. Connect it to a radio AUX port. |

### Sensors and signals

| Rule | Problem | Kind | When it appears |
|---|---|---|---|
| 14 | Device Not Wired | Warning | A sensor or signal device isn't wired to its port. See the table below. |
| 14 | Too Many … Devices | Error | More devices are wired to a type of controller port than the controller has. |

| Device | Must connect to |
|---|---|
| Limit Switch, Beam-Break Sensor, REV Through Bore Encoder | A controller DIO or Smart I/O port |
| PWM Servo Motor | A controller PWM or Smart I/O port |
| REV Color Sensor V3 | A controller I2C port |
| navX2-MXP Gyro | The roboRIO MXP port |
| CTRE CANivore | A controller USB port |
| USB Camera (PhotonVision) | A coprocessor USB port |

| Controller | Port limits |
|---|---|
| SystemCore | 6 Smart I/O (DIO and PWM share them), 4 USB, 2 I2C |
| roboRIO 2.0 | 10 DIO, 10 PWM, 2 USB |

### Pneumatics

| Rule | Problem | Kind | When it appears |
|---|---|---|---|
| 12 | Missing Pneumatics Hub | Error | There are pneumatic devices but no REV Pneumatic Hub. |
| 12 | Missing Pressure Switch | Error | There's a compressor but no pressure switch to cut it off at 120 PSI. |
| 12 | Compressor Not Wired | Error | A compressor isn't wired to the Pneumatic Hub's compressor output. It doesn't run from the PDH. |
| 12 | Pressure Switch Not Wired | Error | A pressure switch isn't wired to the Pneumatic Hub's pressure switch input. |
| 12 | Solenoid Not Wired | Error | A solenoid valve isn't wired to a Pneumatic Hub solenoid channel. |
| 12 | Too Many Solenoids | Error | More than 16 solenoids are wired to one Pneumatic Hub. |
| 12 | No Air Source | Warning | There are solenoid valves but no compressor. |

### Wire types

| Rule | Problem | Kind | When it appears |
|---|---|---|---|
| 6 | Incompatible Wire Connection | Error | A wire joins two different kinds of port, like power and CAN. The wire is left out of the AADL model until it's fixed. |

You can't draw these wires on the diagram, so this rule only catches ones that got in another way.
