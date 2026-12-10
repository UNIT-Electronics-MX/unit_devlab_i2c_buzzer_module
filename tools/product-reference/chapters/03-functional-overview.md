## **3 Functional Overview**

### **3.1 Functional Block Diagram**


```text
Host I2C -> IC1 PA2 -> I2C link --+
                                 +-> Q1 -> MLT-8530
Host PWM -> J2 SIG --------------+
```

| Block | Reference | Function |
|---|---|---|
| Controller | IC1, PY32F003 | Routes controller-generated drive to the signal node through the solder link |
| Direct input | J2 `SIG` | Lets a host supply the drive waveform with the controller signal isolated |
| Driver | Q1 (AON1606), R18, D1 | Low-side switching stage with gate pull-down and clamp diode |
| Buzzer | LS2 (MLT-8530) | Produces sound when driven with a periodic waveform |

### **3.2 Operating Modes**

For controller operation, leave the link marked `I2C` closed. For direct PWM control, open it with power disconnected, then connect the host output to J2 `SIG` with a common ground. This isolates the controller output so the two sources cannot drive the same node. The link does not interrupt SDA or SCL.

The factory address, device ID, and buzzer command set are not established by the released schematic and pinout. Confirm the firmware revision before writing I2C control commands.
