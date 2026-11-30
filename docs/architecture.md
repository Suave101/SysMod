# Architecture

The Architecture page is where you design your robot's electrical system. You add FRC components to a diagram and wire them together, and SysMod checks the wiring against FRC rules as you go. The same diagram becomes your AADL model, your robot code and your PDF schematic.

To get here, select `Save & Continue to FRC System Canvas →` on the Decision Matrix page.

![The SysMod Studio workbench: the component palette on the left, a wired SystemCore robot with Ground Intake and Shooter subsystems on the architecture diagram, and the Problems panel below](assets/architecture-workbench.png)

!!! warning "Your diagram isn't saved yet"
    SysMod keeps your diagram while the app is open, including when you go back to earlier pages. It isn't saved to your computer, so closing the app clears it. Only the Design Brief, MoSCoW and Decision Matrix pages are saved for now.

## Finding your way around

The Architecture page has five areas:

| Area | Where | What it holds |
|---|---|---|
| **Activity bar** | The icons on the far left | Switches the side bar between **Components**, **Model & Contracts**, **Behavior** and **Export & Project**. The arrow at the bottom, **Back to Brainstorming**, returns to the Decision Matrix. |
| **Side bar** | Next to the activity bar | The component palette, the AADL model and contracts, the behavior editor, or the export buttons |
| **Editor** | The middle | Tabs for the **Architecture** diagram and any file, contract or report you open |
| **Panel** | Below the editor | **Problems**, **Hardware** and **Proofs** |
| **Status bar** | The bottom edge | Error and warning counts, CAN bus load and proof status. Select them to open the panel. |

Select the active activity bar icon again to hide the side bar. **Ctrl+B** toggles the side bar and **Ctrl+J** toggles the panel. Drag the edge of the side bar or panel to resize it.

The **Architecture** tab is always open. Close other tabs with their **×**, or by middle-clicking them.

## Moving around the diagram

- **Pan:** drag an empty part of the diagram.
- **Zoom:** scroll with the mouse wheel.
- **Move a component:** drag it.

The buttons in the bottom-left corner zoom in, zoom out, fit the whole diagram on screen, and lock the diagram so nothing moves by accident.

## Adding components

Select **Components** in the activity bar. The **FRC Components** palette lists every component SysMod supports, in six groups:

| Group | Examples |
|---|---|
| **Power & Protection** | 12V FRC Battery, 120A Main Breaker, REV PDH, CTRE Voltage Regulator Module |
| **Control & Communication** | SystemCore, roboRIO 2.0, VH-109 FRC Radio, Robot Signal Light (RSL), CTRE CANivore |
| **Motors & Controllers** | Kraken X60 Motor, Falcon 500 Motor, NEO + SPARK MAX, PWM Servo Motor |
| **Pneumatics** | REV Pneumatic Hub, Pneumatic Compressor, Solenoid Valve |
| **Sensors** | CTRE CANcoder, Pigeon 2.0 IMU, Limit Switch, Beam-Break Sensor |
| **Vision & Coprocessors** | Limelight 3/3G/4, USB Camera (PhotonVision), Linux Coprocessor |

1. **Find it:** Type in **Search components** to filter the list, or select a group's name to collapse it.
2. **Add it:** Select the component. It appears on the diagram, named after its type and a short ID, such as `Kraken X60 Motor (krakenx601)`.
3. **Place it:** New components are placed in rows of three. Drag each one where you want it.

Start with one robot controller: **SystemCore** for 2027 robots, or the **roboRIO 2.0** for 2026 robots and offseason events. See [SystemCore and roboRIO](hardware-validation.md#systemcore-and-roborio) for how they differ.

New components get the lowest free CAN ID or port number, and motor controllers start with a 40 A current limit. To change one, click the number on the component and type a new one. See [Editing IDs and limits](hardware-validation.md#editing-ids-and-limits).

## Wiring

Each component lists its ports. Inputs are on the left edge, and outputs are on the right. To wire two components, drag from a port on one to a port on the other.

While you drag, the wire turns red over a port it can't connect to, like power into a CAN port. If you let go there, a message explains why. See [Wires you can't draw](hardware-validation.md#wires-you-cant-draw).

![A wire from the PDH's high-current output dragged onto a Kraken X60's CAN In, drawn as a red dashed line, and the message "A power port can't connect to a CAN port."](assets/architecture-refused-wire.png)

A few FRC rules are also checked when you let go. These wires are refused with a pop-up message:

| Refused | Why |
|---|---|
| The 12V battery wired to anything but the 120A main breaker | All robot power must pass through the main breaker |
| The 120A main breaker wired to anything but the PDH's **120A Main Breaker Input** | The breaker feeds the PDH, which feeds everything else |
| Anything but the robot controller on the radio's **RIO Port (Dedicated)** | The RIO port is reserved for the robot controller |
| A PDH output when every channel of that type is taken | The PDH has 20 high-current, 3 low-current and 1 switchable channel |

### PDH channels

When you wire a device to a PDH output, SysMod gives it the lowest free channel of that type:

| PDH output | Channels | Use it for |
|---|---|---|
| **20x High-Current (Ports 0–19)** | 0–19, 40 A | Motor controllers |
| **3x Low-Current (Ports 20–22)** | 20–22, 15 A | The roboRIO, and other low-power devices |
| **1x Switchable (Port 23)** | 23, 15 A | A device your code turns on and off |

The wire is labeled with its channel, such as `Port #0 (High)`, and the device shows the same label next to its power input. Deleting the wire frees the channel.

### Wire labels

SysMod labels some wires so you can tell them apart:

| Wire | Label |
|---|---|
| Battery to main breaker | `12V Main Battery Link` |
| Main breaker to PDH | `Protected 120A Bus` |
| From a PDH output | Its channel, such as `Port #4 (High)` |
| From a robot controller's CAN port | `CAN Bus [RIO Start]` on a roboRIO, or `CAN Bus [Bus 0 Start]` to `[Bus 4 Start]` on SystemCore |
| Into the PDH's **CAN Bus 120Ω Terminator** | `CAN Bus [120Ω Terminated]` |
| Other CAN wires | `CAN Bus [Loop]` |
| Ethernet | `Ethernet Link` |

### Example: a powered motor on CAN

This builds the start of a roboRIO robot:

1. Add a **12V FRC Battery**, a **120A Main Breaker**, a **REV PDH**, a **roboRIO 2.0** and a **Kraken X60 Motor**.
2. **Main power:** Wire the battery's **12V SB50 Output** to the breaker's **12V Battery Input**. Then wire the breaker's **Protected 120A Bus Out** to the PDH's **120A Main Breaker Input**.
3. **Motor power:** Wire the PDH's **20x High-Current (Ports 0–19)** output to the motor's **12V Power In**. The motor shows `Port #0 (High)`.
4. **Controller power:** Wire the PDH's **3x Low-Current (Ports 20–22)** output to the roboRIO's **12V Power In**.
5. **CAN bus:** Wire the roboRIO's **CAN Bus Start** to the motor's **CAN In**. Then wire the motor's **CAN Out** to the PDH's **CAN Bus 120Ω Terminator**, so the bus ends at the PDH.

The **Problems** panel then lists what the robot still needs, such as an FRC radio and a Robot Signal Light. Add each one and wire it up until the list is empty.

![The example robot: a battery, main breaker and PDH powering a Kraken X60 on Port #0 (High) and a roboRIO on a low-current channel, with the CAN bus ending at the PDH terminator. The Problems panel lists the missing radio and Robot Signal Light.](assets/architecture-example.png)

## Removing wires and components

| To remove | Do this |
|---|---|
| **A wire** | Click the wire, then confirm. |
| **A component** | Select the trash icon in its header. Its wires are removed with it. |
| **A subsystem frame** | Select the trash icon in its header, then confirm. The devices inside stay on the diagram. |
| **Everything** | Select **Export & Project** in the activity bar, then **Clear diagram**, then confirm. |

Removing a component doesn't ask first, and there's no undo, so check before you select the trash icon.

## Subsystems

A subsystem frame groups the devices that do one job, like an intake or a shooter. Under **Subsystems** in the Components side bar, select **Subsystem frame**, then drag devices into it. See [Robot Behavior with Soar](robot-behavior.md#subsystems) for how frames work and what they become in the robot code.

## Checking your design

SysMod checks the diagram every time you change it. The panel below the diagram has three tabs:

| Tab | What it shows |
|---|---|
| **Problems** | Every FRC wiring rule your diagram breaks, plus errors in your contracts and behavior. Each is marked as an error, a warning or info. |
| **Hardware** | Live gauges for CAN bus load and current, and a table of every ID and port. See [Hardware Validation](hardware-validation.md). |
| **Proofs** | The results of proving your AGREE contracts. See [AADL and AGREE for FRC](verification/aadl-agree-for-frc.md). |

The **Model & Contracts** icon in the activity bar shows how many errors there are.

## What's next

- [Robot Behavior with Soar](robot-behavior.md): describe what your robot decides to do.
- [AADL and AGREE for FRC](verification/aadl-agree-for-frc.md): prove your design is safe.
- [Showing judges your proofs](verification/judge-report.md): explain the proofs at judging.
