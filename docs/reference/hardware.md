# Hardware Reference

These are the handles modeled in the [Architecture Canvas](../getting-started/architecture-canvas.md). Input and output describe the direction of the wire on the canvas. Some handles represent several physical ports or channels.

Prices are **estimated USD unit costs from SysMod's palette defaults**, checked against [`FRC_DEVICE_DEFAULTS`](https://github.com/Suave101/SysMod/blob/93e019f5a3468b87d17a45e72e260c3d263ef6c8/sysmod-studio/src/renderer/src/views/store/useRobotStore.ts) on November 22, 2026. They are planning estimates from the application. Confirm actual costs with your supplier before purchasing. **TBD** means the app has no estimate.


## Power & Protection

| Component | Canvas ports | Estimated unit cost |
| --- | --- | ---: |
| 12V FRC Battery | 12 V out | $50.00 |
| 120A Main Breaker | Battery in, PDH power out | $35.00 |
| REV PDH | 12 V in, CAN termination in, high-current (0–19), low-current (20–22) and switchable (23) power out | $240.00 |
| CTRE Voltage Regulator Module | 12 V in, regulated power out | $45.00 |
| REV Mini Power Module | 12 V in, fused power out | $25.00 |
| 5V/12V Buck Converter | 12 V in, regulated power out | $15.00 |

## Control & Communication

| Component | Canvas ports | Estimated unit cost |
| --- | --- | ---: |
| SystemCore | 12 V in, Smart I/O (DIO in or PWM out), I²C in, RSL out, CAN 0–4 out, Ethernet out, USB host | TBD |
| roboRIO 2.0 | 12 V in, DIO in, I²C in, MXP in, PWM out, RSL out, CAN out, Ethernet out, USB host | $450.00 |
| VH-109 FRC Radio | 12 V in, Ethernet RIO in, AUX1 and AUX2 out | $150.00 |
| Robot Signal Light (RSL) | RSL in | $35.00 |
| CTRE CANivore | USB in, CAN FD out | $299.99 |
| Ethernet Switch | 12 V in, Ethernet uplink in, Ethernet device ports out (four) | $30.00 |
| WCP CAN Bus Hub | 12 V in, CAN in/out (modeled branch point) | $25.00 |

## Motors & Controllers

| Component | Canvas ports | Estimated unit cost |
| --- | --- | ---: |
| Kraken X60 Motor | 12 V in, CAN in/out | $217.99 |
| Kraken X44 Motor | 12 V in, CAN in/out | $217.99 |
| Falcon 500 Motor | 12 V in, CAN in/out | $180.00 |
| NEO + SPARK MAX | 12 V in, CAN in/out | $125.00 |
| NEO Vortex + SPARK Flex | 12 V in, CAN in/out | $180.00 |
| NEO 550 + SPARK MAX | 12 V in, CAN in/out | $45.00 |
| Brushed Motor + SPARK MAX | 12 V in, CAN in/out | $50.00 |
| PWM Servo Motor | PWM in | $20.00 |

## Pneumatics

| Component | Canvas ports | Estimated unit cost |
| --- | --- | ---: |
| REV Pneumatic Hub | 12 V in, CAN in/out, pressure switch in, compressor out, solenoid channels out (0–15) | $120.00 |
| Pneumatic Compressor | Compressor power in | $110.00 |
| Pneumatic Pressure Switch | Pressure signal out | $15.00 |
| Solenoid Valve | Solenoid channel in | $45.00 |

## Sensors

| Component | Canvas ports | Estimated unit cost |
| --- | --- | ---: |
| CTRE CANcoder | 12 V in, CAN in/out | $65.00 |
| REV Through Bore Encoder | DIO out | $45.00 |
| Pigeon 2.0 IMU | 12 V in, CAN in/out | $199.99 |
| navX2-MXP Gyro | MXP out | $100.00 |
| Limit Switch | DIO out | $10.00 |
| Beam-Break Sensor | DIO out | $15.00 |
| LaserCAN ToF Sensor | 12 V in, CAN in/out | $35.00 |
| REV Color Sensor V3 | I²C out | $20.00 |

## Vision & Coprocessors

| Component | Canvas ports | Estimated unit cost |
| --- | --- | ---: |
| Limelight 3/3G/4 | 12 V in, Ethernet in | $400.00 |
| USB Camera (PhotonVision) | USB camera out to coprocessor | $120.00 |
| Linux Coprocessor | 12 V in, Ethernet in, USB camera in | $120.00 |
