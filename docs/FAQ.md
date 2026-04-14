# FAQ

## QWIIC connectors

* J6: I2C1 SDA on A6, SCL on D7
* J7: I2C2 SDA on D8, SCL on B8

## OSPI

* Device name: ISSI IS25WX256-JHLE
* Capacity: 256Mbit
* Pins:
  - CK: pull-down
  - CS#: OSPI0 CSN0 on C20
  - INT#: GPIO on D18
  - RESET#: GPIO on D20
  - DQ0: OSPI0 D0 on C22
  - DQ1: OSPI0 D1 on D21
  - DQ2: OSPI0 D2 on E23
  - DQ3: OSPI0 D3 on D23
  - DQ4: OSPI0 D4 on F21
  - DQ5: OSPI0 D5 on F19
  - DQ6: OSPI0 D6 on G20
  - DQ7: OSPI0 D7 on F20
  - DS: OSPI0 DQS on E22
* Power: VDD_1V8 is provided by PMIC B2 channel

## Boot mode

By default, the board will attempt booting from OSPI. If that fails, it will attempt to boot over the UART connected to the USB-to-UART adapter.

If the SEL button is pressed, the board will attempt booting from the microSD card. If that fails, it will attempt to boot over the USB using DFU mode.

Pressing the button before applying power is the normal way to recover from bad OSPI content.

| Boot Mode      | Select button status | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| -------------- | -------------------- | -- | -- | -- | -- | -- | -- | - | - | - | - | - | - | - | - | - | - |
| OSPI -> UART   | Not-pressed          | 0  | 0  | 0  | 0  | 1  | 1  | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 1 |
| SD Card -> USB | Pressed              | 0  | 0  | 0  | 0  | 0  | 1  | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 |
