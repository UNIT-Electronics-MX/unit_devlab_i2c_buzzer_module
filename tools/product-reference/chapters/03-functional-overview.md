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

The reviewed base firmware uses fixed address `0x38`, reports DDP ID `0x0118`, and configures 100 kHz I2C. It is marked unstable pending full on-board validation. Check the installed firmware before using the following profile.

| Selector | Request payload | Response |
|---|---|---|
| `0xA9` | Frequency (two bytes), duty percentage, duration (two bytes) | One status byte |
| `0xAA` | No payload | One status byte |
| `0xAB` | No payload | Active flag, frequency (two bytes), duty percentage |

Send the selector and payload together. The 16-bit fields are little-endian. Read the response in a separate transaction. A status of `0x00` indicates success and `0x02` indicates an invalid value.

For `PLAY` (`0xA9`), send the selector and all five payload bytes in one I2C write. Encode frequency and duration low byte first, with duty as one percentage byte between them. The documented profile accepts 100–10000 Hz, 1–99% duty, and 0–65535 ms duration. A duration of zero requests continuous playback. At address `0x38`, the frame `A9 B8 01 32 F4 01` requests 440 Hz at 50% for 500 ms. Read one status byte after approximately 10 ms for this write profile. The reported results are `0x00` for success and `0x02` for an invalid request.

### **3.3 Signal Path and Integration**

The buzzer circuit has a logic control node and a separate load current path. The controller can switch the control node through its solder link, or a host can supply the same waveform at J2 when the link is open. Use the schematic in Section 9 to follow each path.

| Path | Trace on the schematic | Expected observation |
| --- | --- | --- |
| Control from the MCU | IC1 PA2 → I2C link → SIGNAL → Q1 gate | A waveform on PA2 reaches the gate with the link closed. |
| Control from the host | Host PWM → J2 SIG → SIGNAL → Q1 gate | J2 waveform and gate waveform follow each other with a common ground. |
| Load current | VSYS → LS2 → Q1 → GND | The switch node at Q1 drain changes when the gate is driven. |
| Idle bias | R18 from SIGNAL to GND | The control node is held low when the signal path is undriven. |

Probe the logic and load paths separately. Q1 allows the host logic pin to control the buzzer without supplying the buzzer current.

#### **3.3.1 Choosing a Drive Source**

Choose the source before wiring the board. In controller mode the host communicates on SDA and SCL. In direct mode the host drives J2 SIG with a periodic signal.

| Mode | I2C link | Connection | First observable result |
| --- | --- | --- | --- |
| Controller | Closed | Connect the shared I2C bus and power. | A scan can report the configured address. |
| Direct PWM | Open | Connect J2 SIG to a compatible host PWM output and join the grounds. | A periodic waveform reaches Q1 when PWM starts. |
| Quiet standby | Matches the selected mode | Keep the active drive source idle. | The buzzer stays quiet while SIG remains low. |

Do not connect a host output to SIG while the controller output is still connected. Switch modes with power removed, then check for continuity through the solder link before powering up.

#### **3.3.2 Signal States at the Driver**

Q1 is a low-side switch. Its source is at ground and its drain is at the switched buzzer terminal. Compare the gate and drain waveforms at the same time so that a control problem can be separated from a load problem.

| Control state | Q1 behavior | What to look for |
| --- | --- | --- |
| SIG low | Driver is off | The buzzer is idle and the drain is no longer pulled low by Q1. |
| SIG high at a sufficient drive level | Driver conducts | The switching node moves toward ground while the buzzer is energized. |
| Periodic SIG | Driver alternates on and off | A periodic voltage is applied across the passive buzzer. |
| SIG undefined | R18 biases the gate low | Check common ground and external leakage if the gate does not settle. |

This table describes switching behavior. It does not establish guaranteed logic thresholds for the assembled module. Section 2 lists the limits that require verification.

### **3.4 PWM Drive and Waveform Verification**

#### **3.4.1 PWM Timing and the Passive Buzzer**

The waveform period sets the electrical excitation frequency. Duty cycle controls the on-time within each period, and the burst duration controls how long that waveform is applied. All three settings can be varied independently in a direct-PWM test.

| Quantity | Definition | Use at the bench |
| --- | --- | --- |
| Frequency | Reciprocal of one period | Measure rising edge to rising edge at SIG. |
| Duty cycle | High time divided by period | Compare high time and period on the same capture. |
| Tone duration | Time from the first to the last drive cycle | Use an envelope or gated PWM to end the tone. |
| Idle interval | Time held low between bursts | Use it to distinguish separate cues. |

A steady GPIO level supplies no periodic excitation. For a first test, choose a short burst within the verified operating limits of the installed buzzer and measure the actual waveform before adjusting the tone.

#### **3.4.2 Interpreting a PWM Capture**

The arithmetic below illustrates how to read a scope capture. The example values describe hypothetical waveforms, not UE0175 tone limits or recommendations.

| Observed period | Observed high time | Derived frequency | Derived duty |
| --- | --- | --- | --- |
| 1.00 ms | 0.50 ms | 1 kHz | 50% |
| 0.50 ms | 0.25 ms | 2 kHz | 50% |
| 0.50 ms | 0.125 ms | 2 kHz | 25% |
| 2.00 ms | 1.00 ms | 500 Hz | 50% |

If the measured frequency differs from the host setting, confirm the hardware timer, pin multiplexing, and timebase before troubleshooting the module. If frequency is correct but the sound is weak, next compare the actual voltage across the buzzer and the supply behavior under load.

#### **3.4.3 Control and Load Waveforms**

A two-channel oscilloscope can correlate the controller or host signal with the driver output. Clip the references to module GND and use a common timebase. Measure directly across the buzzer with a suitable differential setup if the two terminals must be compared.

| Capture | Reference | What it answers |
| --- | --- | --- |
| SIG at J2 | Module GND | Is the expected drive present at the board? |
| Q1 drain | Module GND | Does the driver switch in step with the control signal? |
| VSYS during a burst | Module GND | Does the board rail sag or bounce during the load change? |
| SIG after burst | Module GND | Does the source return to a defined low idle state? |

Save one known-good trace with the supply, frequency, duty cycle, and burst duration recorded. Repeat the same capture if firmware, host, or wiring changes.

#### **3.4.4 Power and Signal Return**

J2 and the I2C positions share VSYS and GND. The power LED may remain lit even when a brief load transient affects the controller, so verify the rail while a tone is playing.

| Check | Why it matters | Evidence |
| --- | --- | --- |
| Single supply path | Two independently powered cables may tie their rails together. | Trace which connector provides VSYS before connecting the second cable. |
| Common ground | The MOSFET gate drive is referenced to the module ground. | Measure the logic waveform relative to J2 GND. |
| Rail at the module | Cable and connector resistance can affect the load voltage. | Measure VSYS both idle and during a burst. |
| Return routing | The buzzer load and logic share a return on the module. | Check for simultaneous rail disturbance and I2C errors. |

If a reset follows a tone, compare the voltage at the host and at the module. This separates wiring losses from disturbances already present at the power source.

### **3.5 Startup Behavior and Tone Control**

#### **3.5.1 Choosing a Quiet Startup State**

The driver should remain quiet while the host initializes. R18 biases the control node low when undriven, but firmware or external wiring can override it.

| Startup phase | Controller mode | Direct PWM mode |
| --- | --- | --- |
| Before applying power | Leave the controller link in place and disconnect any external SIG driver. | Leave the link open and prepare the host output to idle low. |
| Host initialization | Establish the bus and confirm the target before issuing a tone request. | Configure the PWM pin and keep the timer output inactive. |
| Start of the first tone | Use a known firmware command with a bounded duration. | Enable PWM for the chosen test burst. |
| After reset or communication loss | Verify the module returns to the expected idle behavior. | Disable PWM and explicitly return the pin to its idle state. |

Test startup by capturing SIG from power application through the first valid command. This can reveal a short transient that a multimeter or audible test misses.

#### **3.5.2 Designing Audible Patterns**

A host can build patterns from separate tone bursts and silent gaps. Keep these timing concepts distinct from the electrical PWM period. One application can use the same verified tone for all cues and vary only the envelope.

| Cue design | Envelope example | Evaluation |
| --- | --- | --- |
| Single confirmation | One finite burst, then idle | Check that exactly one burst occurs per action. |
| Repeated alert | Equal bursts separated by a silent interval | Count bursts and confirm the intervals stay consistent. |
| Escalation | Change the number of bursts or the interval | Verify that the pattern is still identifiable in the enclosure. |
| Stop condition | End the active burst and hold SIG idle | Confirm the device remains quiet after cancel or timeout. |

Capture both a full envelope and a short segment of one burst. The first confirms application timing. The second confirms the underlying PWM signal.

#### **3.5.3 Direct Control State Machine**

A nonblocking host design keeps I2C, user inputs, or other work responsive while a PWM timer generates the carrier. Advance the tone envelope from elapsed time, and leave the timer responsible for individual cycles.

| State | Action on entry | Transition |
| --- | --- | --- |
| Idle | Disable PWM and keep SIG low. | On a validated request, enter Tone. |
| Tone | Set frequency and duty, then enable the timer. | When the burst expires, enter Gap or Idle. |
| Gap | Disable PWM for the interval between bursts. | Start the next burst or return to Idle. |
| Abort | Disable PWM immediately. | Clear the sequence and return to Idle. |

Keep one owner for the PWM pin. If two application components request sound, let a single scheduler choose replacement, queueing, or cancellation so a late callback cannot restart a stopped tone.

### **3.6 I2C Discovery and Firmware Integration**

#### **3.6.1 I2C Address Discovery**

A scanner checks which 7-bit addresses acknowledge. It does not establish a buzzer command or show whether the PA2 link is closed. Start with one module so the result can be attributed to the board at hand.

| Test | Expected evidence | Next step |
| --- | --- | --- |
| Scan host only | Baseline list of existing addresses | Record the addresses before connecting the buzzer. |
| Scan with one buzzer | One new acknowledgment if the installed firmware exposes I2C | Record the observed address and firmware revision. |
| Add other modules | Each expected address remains distinct | Investigate conflicts before sending actuator commands. |
| Scan after modifying the drive link | The bus can still respond because the link isolates SIGNAL | Check SIG or Q1 separately to verify acoustic output. |

On hardware running the reviewed base firmware, check for `0x38` and verify the device ID before using the tone commands in Section 3.2.

#### **3.6.2 Firmware Interface Bring-Up**

When the installed firmware contract is available, record the address, identity, command, units, response size, and any start/stop behavior. Verify each item before enabling an application to generate tones automatically.

| Item | Record from firmware | Bench verification |
| --- | --- | --- |
| Identification | Expected address and product identity | Compare with scan and identity read where available. |
| Tone parameters | Accepted units, ranges, and duration semantics | Confirm the resulting gate waveform and envelope. |
| Completion | Whether tone completion is reported or timed locally | Verify the observed stop time. |
| Error response | Acknowledgment or status behavior | Verify how the application reports a failed request. |

Bus transport and acoustic behavior are separate checks. A valid transaction can coexist with a quiet buzzer if the drive link is open or the load stage is not switching.

#### **3.6.3 Interpreting I2C and Acoustic Results**

Use the pair of I2C and acoustic observations to choose a measurement, rather than replacing several parts at once.

| I2C observation | Sound or waveform | Next measurement |
| --- | --- | --- |
| No acknowledgment | No controller-driven sound | Check board power and SDA/SCL at the connector. |
| Acknowledgment | No gate waveform after a verified command | Check command compatibility, firmware and the control link. |
| Acknowledgment | Gate toggles but Q1 drain does not | Check gate level, module ground, and driver continuity. |
| Acknowledgment | Q1 drain toggles but sound is weak | Check VSYS under load and acoustic clearance. |
| No acknowledgment | Direct PWM still produces sound | Keep the verified load path and diagnose the I2C connection separately. |

Record the observed waveform with each diagnosis. The same symptom, such as no sound, can come from wiring, firmware, driver operation, or how the buzzer is mounted.

### **3.7 Mechanical Integration and Acceptance Tests**

#### **3.7.1 Acoustic Integration in an Enclosure**

Evaluate output in the intended mounting position. A cover, adhesive, foam, or a nearby wall can affect what a user hears even when the electrical drive remains unchanged.

| Variable | Hold constant | Compare |
| --- | --- | --- |
| Enclosure open vs. closed | Same board, waveform, supply and distance | Audibility and tonal character. |
| Buzzer opening clearance | Same enclosure and drive | Whether sound changes with the obstruction removed. |
| Mechanical attachment | Same support geometry except the fastening method | Rattles or resonances during a burst. |
| Listener position | Same tone and ambient conditions | Audibility from the expected user position. |

These comparisons provide application-specific evidence. Sound pressure and frequency-response limits are not specified for the assembled module by the released board documents.

#### **3.7.2 Direct PWM Acceptance Test**

Run this sequence after changing a host, harness, or installed buzzer. Set acceptance limits from the application and verified component data before testing.

| Step | Procedure | Evidence to retain |
| --- | --- | --- |
| 1 | Confirm J2 orientation and open drive link with power off. | Continuity reading and wiring photo. |
| 2 | Check VSYS and SIG with the host configured idle. | Idle voltages and quiet state. |
| 3 | Apply one bounded test burst. | Gate waveform, drain waveform, and observed output. |
| 4 | Command idle and reset the host. | The driver returns low and no unintended restart occurs. |
| 5 | Repeat in the final enclosure. | Audibility and any supply change during the burst. |

If a step fails, keep later results separate until the failing condition has been corrected. This keeps setup failures from being mistaken for acoustic limitations.

#### **3.7.3 Controller-Mode Acceptance Test**

Use a known firmware release and one board for this sequence. Confirm the supported command definitions before testing the sound output.

| Step | Procedure | Evidence to retain |
| --- | --- | --- |
| 1 | Verify the controller signal link is closed with power removed. | Continuity check across the link. |
| 2 | Connect the host and scan the bus. | Configured 7-bit address and bus settings. |
| 3 | Record identity or firmware information when available. | Device and release details used to select the command set. |
| 4 | Send one documented test command. | Bus transaction, observed gate waveform, and audible result. |
| 5 | Verify completion and idle. | Stop time on SIG and sound outcome. |

Repeat the check at the final bus topology if other I2C devices will share the bus. Reproduce the same tone before comparing timing or audibility.

#### **3.7.4 Support Capture and Handoff**

Identify the drive mode and the first failed stage. Label each measured node using the schematic in Section 9 and include the ground reference and time scale.

| Record | Example of what to include |
| --- | --- |
| Hardware | UE0175, schematic revision, and solder-link position. |
| Host | Board, pin, bus instance, and whether PWM or I2C was used. |
| Stimulus | PWM frequency, duty and duration, or documented firmware command. |
| Electrical evidence | VSYS at idle and under load, SIG, and Q1 drain trace. |
| Mechanical conditions | Open bench or installed enclosure, and buzzer opening clearance. |
| Outcome | Whether address scan, driver switching, and acoustic output each passed. |

### **3.8 Tone Transition Verification**

A tone can work in a steady-state test and still produce a chirp during startup or a frequency change. Capture the PWM signal from before the transition through the first stable cycles. If the host controls PWM directly, compare the timer update with the physical output.

| Transition | What to Compare | What to Check |
| --- | --- | --- |
| Reset to idle | Host reset and the driver input | Look for an unintended pulse while the GPIO is being configured. |
| Idle to tone | Start request and first complete PWM period | Compare the first period and pulse width with the settled waveform. |
| Tone A to tone B | Final period of A and first period of B | Check whether frequency and duty-cycle updates take effect on the same period. |
| Tone to idle | Stop request, last pulse, and idle level | Check whether a partial pulse or a delayed stop explains an audible click. |

If the waveform at the driver input is correct but the sound changes when the enclosure is fitted, repeat the test with the same waveform and supply in both mechanical configurations.
