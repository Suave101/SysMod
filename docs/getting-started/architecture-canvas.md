# Architecture Canvas

Open **Architecture** from the project workflow. The **Components** sidebar contains the FRC palette, and the **Diagram** tab shows devices, subsystem frames, and wires.

![Architecture workbench showing the component palette, wiring diagram, and lower panel](../assets/architecture-workbench.png)

## Add and wire devices

1. Open **Components** in the left activity bar. Search for a part or expand its palette group, then select the part to add it.
2. Drag the device to place it. Drag from a source port to a compatible target port to draw a wire. For the main power path, start at the battery's output, wire it into the main breaker, then wire the breaker output into the REV PDH's power input.
3. Check the port labels before connecting the rest of the diagram. If a wire is rejected, the canvas explains the reason when you release it over the incompatible port.
4. Click a wire and confirm the deletion to remove it. Draw the replacement wire from its source port.

See the [hardware reference](../reference/hardware.md) for the handles shown on each device.

## Group devices into subsystems

Choose **Subsystem frame** in **Components** and type a name in the frame header. If the Decision Matrix already defines subsystems, **Add from Brainstorming** adds frames for those that are missing. Drag a device so its center is inside the frame to assign it. Drag it outside to ungroup it. Removing the frame from its header leaves its devices on the diagram.

Frames also define groups that the [Soar behavior editor](../robot-behavior.md) and generated robot code can use.

![Named subsystem frames grouping devices on the diagram](../assets/subsystem-frames.png)

## Review issues before exporting

Open **Problems** in the lower panel to review wiring and hardware checks. The score starts at 100. Each error deducts 25 points and each warning deducts 10, with a minimum of zero. Informational messages cost no points. The wiring check passes when there are zero errors, even if warnings remain.

See [Hardware Validation](../hardware-validation.md) for the live load, current and ID views, and [Verification rules](../reference/verification-rules.md) for what the checks mean. Use [Exports](exports.md) when the diagram is ready to share.
