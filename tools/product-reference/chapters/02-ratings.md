## **2 Ratings**

The electrical characteristics below come from the module schematic, the PY32F003L24D6TR component datasheet, and the reviewed firmware profile. See Chapter 8 for the source references.

### **2.1 Board Supply and Signal Levels**

| Board parameter | Schematic implementation |
|---|---|
| Supply rail | `VSYS` feeds the PY32F003, indicators, pull-ups, and MLT-8530 load. The direct and I2C connections share this rail. |
| SDA and SCL | R2 and R3, 10 kΩ to `VSYS` on each line |
| Direct drive | J2 `SIG` drives Q1 (AON1606). R18 supplies a 10 kΩ gate pull-down. |
| Load stage | Q1 switches LS2 on the low side. D1 clamps the switching transient. |

Check the load supply, MOSFET gate drive, and supply current together when selecting the operating point. The load current comes from `VSYS`. Measure the rail during a tone burst and verify host compatibility with the bus and `SIG` levels.

### **2.2 PY32F003 Controller Characteristics**

| Parameter | PY32F003L24D6TR |
|---|---|
| Core and memory | Arm Cortex-M0+, 16 KB Flash and 2 KB SRAM |
| Controller operating supply | 1.7 to 5.5 V for the x6 device |
| Controller ambient operating temperature | −40 to +85 °C for the x6 device |
| I2C peripheral | Standard-mode 100 kHz and Fast-mode 400 kHz, 7-bit addressing |
| Application path | PA2 drives the buzzer control node through the `I2C` solder link. The base firmware uses TIM3_CH1 PWM. |

The supply and temperature limits above apply to the controller. The schematic, sensor or load limits, and board qualification determine the conditions for the assembled module.

### **2.3 Digital Interface and Firmware Characteristics**

| Parameter | Base firmware profile |
|---|---|
| I2C address | Fixed `0x38` (7-bit). Address reassignment is unsupported in this firmware. |
| Device protocol and ID | DDP 1.0, `0x0118` |
| Firmware / reported hardware version | 1.0 / 1.0 |
| Configured I2C clock | 100 kHz |
| Configurable PWM frequency | 100 to 10,000 Hz |
| Configurable duty cycle | 1 to 99% |
| Tone duration argument | 1 to 65,535 ms, or 0 for a continuous tone |
| Tone selectors | `0xA9` play, `0xAA` stop, `0xAB` state |

The base firmware is marked **unstable**, with full validation on the physical board pending. The configurable PWM values describe accepted firmware parameters. Buzzer current, acoustic output, useful frequency range, and continuous-drive limits require qualification with the installed load.

### **2.4 Arduino Host Interface and Module Limits**

The common DevLab Arduino stack uses `DevLabDDP` for device identity, capabilities, and command encoding, and `DevLab_Interface` for the host transport over Arduino `Wire`. Use the module library when one is provided. Standalone sketches can also issue the same DDP commands through `Wire`. A host clock setting or an address acknowledgment does not qualify the board or identify the firmware. See Chapter 8 for the host libraries and the firmware revision used for the profile.

The assembled module supply range, load current, and operating temperature are pending board qualification. Open the `I2C` signal link with power removed before driving J2 `SIG` from a host PWM pin.
