# DevLab I2C Buzzer Module Hardware

The **UE0175** uses an MLT-8530 passive buzzer with a low-side MOSFET driver. The drive signal can come from the onboard controller or from a host PWM output at J2.

## Connections

J1 is the primary castellated I2C position. J3 and J4 are optional 4-pin, 1 mm connector positions on the same bus. J2 pin 1 is `SIG`, pin 2 is `GND`, and pin 3 is `VCC` (schematic net `VSYS`). Use the pinout for physical orientation.

[English pinout](./unit_pinout_v_1_0_0_ue0175_i2c_buzzer_module_en.pdf) · [Spanish pinout](./unit_pinout_v_1_0_0_ue0175_i2c_buzzer_module_es.pdf) · [Electrical schematic](./unit_sch__v_1_0_0_ue0175_i2c_buzzer_module.pdf)

## Board Views

| Top | Bottom |
|---|---|
| ![UE0175 top](resources/unit_top_v_1_0_0_ue0175_i2c_buzzer_module_3d.png) | ![UE0175 bottom](resources/unit_btm_v_1_0_0_ue0175_i2c_buzzer_module_3d.png) |

[Topology](resources/unit_topology_v_1_0_0_ue0175_i2c_buzzer_module.png) · [Dimension drawing](./unit_dimensions_v_1_0_0_ue0175_i2c_buzzer_module.pdf) · [STEP model](mechanics/unit_3d_v_1_0_0_ue0175_i2c_buzzer_module.step)

## Product Reference

- [Functional overview](../tools/product-reference/chapters/03-functional-overview.md)
- [Board operation](../tools/product-reference/chapters/05-board-operation.md)
- [Manual source and build instructions](../tools/product-reference/README.md)
