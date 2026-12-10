## **2 Ratings**

### **2.1 Electrical Interface**

The schematic shows 10 kΩ pull-ups on SDA and SCL (R2 and R3), and a 10 kΩ pull-down on the buzzer control node (R18). The J2 supply contact and the I2C positions share the board supply rail.

### **2.2 Integration Limits**

Use a common ground and verify that the host logic levels and board supply are compatible before applying power. The released board files do not specify a complete module-level supply range, maximum I/O voltage, or current consumption.
