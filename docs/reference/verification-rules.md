# Verification Rules

The 2026 comparisons below were checked against the **REBUILT game manual, Team Update 22**, on **November 22, 2026**. SystemCore checks are preview guidance for 2027. Check the manual and inspection checklist for your event before building or inspecting your robot.

The table describes [the checks in SysMod](https://github.com/Suave101/SysMod/blob/main/sysmod-studio/src/renderer/src/views/utils/systemVerifier.ts). Some implement a narrower convention than the 2026 manual allows. The [Architecture Canvas guide](../getting-started/architecture-canvas.md#review-issues-before-exporting) explains severity and scoring.

| SysMod check | What the app checks | 2026 manual comparison |
| --- | --- | --- |
| CAN connection at radio | Flags CAN wiring originating at the radio. | Best practice and connector compatibility. |
| Radio RIO port / controller link | Reserves the radio's RIO port for the controller and requires its Ethernet connection. | [R703][network]. SysMod models the RIO-port arrangement. Check the rule for VH-109 v1.0 alternatives. |
| Battery, breaker and power distribution | Requires one battery, one 120 A breaker and one REV PDH, wired in that order. | [R601][battery], [R609][main-power] and [R612][breaker]. The manual permits additional approved power distribution models. |
| Controller presence and count | Requires one controller. The app supports roboRIO and previews SystemCore. | [R701][control] specifies a roboRIO for 2026. |
| Radio presence and count | Requires one VH-109 radio. | [R702][control]. |
| Robot Signal Light | Looks for an RSL connected to the controller's RSL output. | [R709][rsl]. The manual allows one or two approved lights. |
| CAN start and termination | Checks for a controller CAN start and, on the roboRIO diagram, a chain ending at the PDH. Checks that the modeled endpoints are on the same chain and reminds users to terminate SystemCore and CAN FD buses. | [R714–R715][can] cover controller-originated control signals. Ending at a PDH and topology/termination checks are modeled wiring practices. |
| CAN devices, branches and CANivore | Looks for a CAN connection on modeled CAN devices, warns about branches outside a CAN hub, and checks the app's list of devices supported on a CANivore. | [R714–R717][can] cover CAN control, interference and USB CAN adapters. Device compatibility and topology checks are modeling practices. |
| Wire type | Flags incompatible modeled endpoints and omits the wire from AADL. | Best practice and connector compatibility. |
| Device power | Looks for one modeled feed to each device that requires power. | Related to [R610][breaker] and [R621][branch]; voltage and other power-source exceptions need separate review. |
| Motor protection | Expects motor power from a high-current PDH channel. | Related to [R621][branch]. SysMod uses a 40 A modeled channel convention. |
| roboRIO protection | Expects a non-switched low-current PDH channel. | [R615][power-channels] gives the approved power arrangements. |
| Coprocessor power | Warns about raw battery power on a coprocessor. | Best practice for avoiding brownouts. |
| Pneumatics | Looks for a hub, compressor, pressure switch and solenoid wiring as applicable, and checks the modeled 16-channel limit. | [R715][can], [R805–R806][pneumatics] and [R812][pressure]. SysMod models a PH and digital switch. The manual allows other arrangements, including an approved analog pressure sensor. |
| Network peripherals | Warns when Ethernet devices are disconnected or an Ethernet switch lacks an uplink. | Best practice for reaching peripherals on the robot network. |
| Signal wiring and controller ports | Flags missing sensor/servo wiring, over-capacity ports and the lack of an MXP port on SystemCore. | Best practice and hardware limits. [R712–R713][signals] cover applicable actuator control. |
| CAN load, current and assignment conflicts | Estimates bus and current loads and checks for duplicate or out-of-range CAN IDs and ports. See [Hardware Validation](../hardware-validation.md). | Best practices and hardware limits. [R618][pd] and [R621][branch] also cover PD terminal use and branch protection. |

## Annual review

1. At kickoff, open the newly published manual and review the robot construction rules, Team Updates, and inspection checklist.
2. Compare them with `systemVerifier.ts`, `hardwareValidation.ts`, and `connectionRules.ts`. Record changed rule numbers and exceptions, and distinguish hardware limits and SysMod conventions from manual requirements.
3. Update affected checks and tests, then record the reviewed season, manual revision, date, and rule links here. Revisit the mappings when a Team Update changes a referenced rule.

[battery]: https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf#page=96
[main-power]: https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf#page=98
[breaker]: https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf#page=99
[power-channels]: https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf#page=100
[pd]: https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf#page=101
[branch]: https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf#page=101
[control]: https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf#page=104
[network]: https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf#page=105
[rsl]: https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf#page=106
[signals]: https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf#page=108
[can]: https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf#page=109
[pneumatics]: https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf#page=111
[pressure]: https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf#page=112
