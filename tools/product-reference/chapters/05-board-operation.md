## **5 Board Operation**

### **5.1 Hardware Setup**

With power off, identify the intended connector or contacts in Section 4. Connect a compatible host and common ground, then confirm supply and signal levels before applying power.


### **5.2 Direct PWM Bring-Up**

1. With power off, open the solder link marked `I2C` to isolate the controller drive.
2. Connect the compatible host PWM output to J2 `SIG`, connect common ground, and supply the module at the verified voltage.
3. Set the host output inactive before applying a short periodic tone. The board's MOSFET drives the buzzer from the module supply.
4. If there is no sound, check the PWM signal at J2, supply voltage, and link continuity with the module powered off before changing connections.

### **5.3 I2C Bus Check**

Use the repository's Arduino or MicroPython scanner to find the module's configured address. A bus acknowledgment confirms connectivity. Use the installed firmware's documentation for tone commands, timing, and response format.
