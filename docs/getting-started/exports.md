# Exports

From **Architecture**, open **Export & Project** in the left activity bar.

## PDF schematic and bill of materials

Under **Export**, choose **PDF schematic and BOM**. Review the preview for the wiring schematic, bill of materials (BOM), wiring schedule, and verification results. Select **Print / Save PDF** and choose your system's PDF destination in the print dialog. A price marked **TBD** is excluded from the BOM total.

## Java and Python robot code

Under **Generated code**, select `Robot.java` for WPILib Java or `robot.py` for RobotPy. The file opens in a read-only editor and updates as the diagram changes. Use the save icon next to the file to export a copy. Review the generated device assignments, install the relevant WPILib or RobotPy vendor dependencies for your hardware, and integrate the starter code into your team's robot project.

![Generated Robot.java open in the Architecture workbench](../assets/generated-java.png)

## AADL and Soar files

Select `FRC_Robot_Architecture.aadl` to preview the Architecture Analysis & Design Language (AADL) model, then use its save icon. Start with the robot system implementation, then read its subcomponents to see the modeled devices and connections to see how the diagram links them. AGREE annexes contain the contracts used for proofs.

To open the saved file in OSATE, create an AADL project, add the file to it, and open it in the AADL editor. The [OSATE and AGREE walkthrough](../verification/aadl-agree-for-frc.md#using-osate-and-agree) explains how to verify `FRC_Robot.impl` with the AGREE plugin.

The same sidebar saves `agent.soar` and `Soar_Agent.aadl` for [robot behavior](../robot-behavior.md). Use **Judge report (proofs)** to export a separate [proof summary](../verification/judge-report.md).
