# Exporting

SysMod turns your architecture diagram into robot code, an AADL model and a printable schematic with a bill of materials (BOM). Everything is on the Architecture page: select **Export & Project** in the activity bar.

| Section | What's in it |
|---|---|
| **Generated code** | `robot.py`, `Robot.java`, `FRC_Robot_Architecture.aadl`, `agent.soar` and `Soar_Agent.aadl` |
| **Export** | **Judge report (proofs)** and **PDF schematic and BOM** |
| **Workspace** | **Clear diagram**. See [Removing wires and components](architecture.md#removing-wires-and-components). |

## Generated code

| File | What it is | More |
|---|---|---|
| `robot.py` | Robot code for RobotPy (Python) | [Using the robot code](#using-the-robot-code) |
| `Robot.java` | Robot code for WPILib (Java) | [Using the robot code](#using-the-robot-code) |
| `FRC_Robot_Architecture.aadl` | The AADL model of your diagram | [What is AADL?](verification/what-is-aadl.md) |
| `agent.soar` | Your robot behavior as Soar rules | [The generated agent](robot-behavior.md#the-generated-agent) |
| `Soar_Agent.aadl` | The model SysMod uses to prove facts about your behavior | [Proving robot behavior](verification/proving-robot-behavior.md) |

- **Open a file:** Select its name. It opens as a tab and updates as you change the diagram. The tab is read only, so change the diagram instead of the code. Select **Copy** to copy the whole file.
- **Save a file:** Select the save icon to the right of its name. A Save dialog opens in your Documents folder with the file's name filled in.

![Robot.java open as a tab, with a GroundIntake class that extends SubsystemBase, creates its Kraken X60 and beam break, and has a setState switch with a case for "closed"](assets/generated-java.png)

### Using the robot code

`Robot.java` and `robot.py` create the devices on your diagram, with the CAN IDs, ports and current limits you set on each component. Devices in a [subsystem frame](robot-behavior.md#subsystems) are created in a class for that subsystem.

| Created in | Devices |
|---|---|
| Both files | Every motor and motor controller, the PWM Servo Motor, CTRE CANcoder, Pigeon 2.0 IMU, Limit Switch, Beam-Break Sensor, REV Through Bore Encoder, Pneumatic Compressor and Solenoid Valves |
| `robot.py` only | navX2-MXP Gyro, Limelight 3/3G/4 and USB Camera (PhotonVision) |

Other components, like the PDH, radio and REV Color Sensor V3, are on the schematic but not in the code.

| File | Robot class | Subsystem classes |
|---|---|---|
| `Robot.java` | `Robot`, in package `frc.robot`, extends `TimedRobot` | Extend `SubsystemBase` |
| `robot.py` | `MyRobot`, extends `wpilib.TimedRobot` | Extend `commands2.Subsystem` |

To use it, put the file in your WPILib Java or RobotPy project and install the vendor libraries it imports. `Robot.java` can import CTRE Phoenix 6 and REVLib, and `robot.py` can import `phoenix6`, `rev`, `photonlibpy` and `navx`. Each file only imports the libraries your devices need: for example, a robot with Kraken X60s and no SPARK MAXes doesn't import REVLib.

If your robot has behavior rules, the code also runs `agent.soar` on the robot. See [Running the agent on the robot](robot-behavior.md#running-the-agent-on-the-robot).

## PDF schematic and BOM

Select **PDF schematic and BOM**. A preview of the printout opens. Select **Print / Save PDF**, then print it or save it as a PDF from the print dialog. Close the preview with **Close Preview**, the **×**, or by clicking outside it.

The printout has two landscape, letter-size sheets. The top of each sheet shows the date and your [wiring rules score](wiring-rules.md#the-score), such as `Rules: 100/100 (PASSED)`.

![The PDF preview showing sheet 1, the FRC Robot Electrical Schematic, with "Rules: 50/100 (ATTENTION REQUIRED)" at the top, the component, CAN device, wire and BOM totals, the CAN daisy chain, and the drawing of the example robot](assets/exporting-pdf-preview.png)

**Sheet 1, FRC Robot Electrical Schematic,** is a drawing of the whole electrical system. Above it are a count of components, CAN devices and wires, the BOM total, and the order of the devices on each CAN bus with its 120Ω ends.

**Sheet 2, BOM & Wiring Documentation,** has four sections:

1. **Component Inventory & Bill of Materials:** each part with its reference designator, quantity, interface, address and cost.
2. **Wire & Cable Run Schedule:** each wire from pin to pin, with its signal, wire gauge (AWG) and insulation color.
3. **REV PDH Channel Map (0–23):** what's on each PDH channel, with its breaker or fuse.
4. **System Rules & Compliance Verification:** every problem from the [wiring rules](wiring-rules.md), or `[PASSED]` if there are none.

!!! note "Check before you buy or wire"
    - **Costs** are SysMod's estimates for each part. A part without a price shows `TBD` and is left out of the total.
    - **Breaker and fuse ratings** on the PDH channel map are SysMod's recommendations. High-current channels are sized to each motor's current limit, other high-current devices get 20 A, and low-current and switchable channels get 10 A. Wire gauge follows the breaker or fuse.
    - **A wire marked `*`** in the wire schedule had no clear path on the drawing, so sheet 1 shows it as net flags instead of a line.

## Judge report

The Judge report explains each of your proofs in plain language for judges and mentors. Select **Judge report (proofs)** to open it. See [Showing judges your proofs](verification/judge-report.md).
