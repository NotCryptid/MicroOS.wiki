# Introduction
This page talks about the different precompiled builds of MicroOS and their applications

# Modern Versions
Every device and its compatible build is listed in the table below
### Build Compatibility Table
| Vendor             | Product                       | Group        | Compatible File        |
|--------------------|-------------------------------|--------------|------------------------|
| Adafruit           | PyBadge                       | SAMD51       | MicroOS-SAMD51.uf2     |
| Adafruit           | PyBadge LC                    | SAMD51       | MicroOS-SAMD51.uf2     |
| Adafruit           | EdgeBadge                     | SAMD51       | MicroOS-SAMD51.uf2     |
| Adafruit           | PyGamer                       | SAMD51       | MicroOS-SAMD51.uf2     |
| ELECFREAKS         | Retro Arcade for Education³   | STM32F4      | MicroOS-STM32F4.uf2    |
| ELECFREAKS         | micro:bit Retro Shield        | micro:bit v2 | MicroOS-microbit.hex   |
| GHI                | BrainPad Arcade               | STM32F4      | MicroOS-STM32F4.uf2    |
| iCShop             | micro:bit Game:Bit Shield     | micro:bit v2 | MicroOS-microbit.hex   |
| Kitronik           | ARCADE                        | SAMD51       | MicroOS-SAMD51.uf2     |
| Kitronik           | ARCADE Max³                   | SAMD51       | MicroOS-SAMD51.uf2     |
| Kitronik           | Kitronik Arcade for micro:bit | micro:bit v2 | MicroOS-microbit.hex   |
| KittenBot          | Meowbit                       | STM32F4      | MicroOS-STM32F4.uf2    |
| KittenBot          | Newbit Arcade Shield²³        | micro:bit v2 | MicroOS-microbit.hex   |
| Microchip          | D5                            | SAMD51       | MicroOS-SAMD51.uf2¹    |
| MyRobotTime (MRT)  | MRT Game Maker Kit            | STM32F4      | MicroOS-STM32F4.uf2    |
| Nordic             | N3³                           | nRF52833     | MicroOS-N3.uf2¹        |
| Ovobot             | Xtron Pro                     | STM32F4      | MicroOS-STM32F4.uf2    |
| Raspberry Pi       | RP2040 / Pi Pico (RP2040)²³   | RP2040       | MicroOS-RP2040.uf2¹    |
| STMicroelectronics | F4³                           | STM32F4xx    | MicroOS-STM32F4.uf2¹   |
| TinkerGen          | GameGo                        | STM32F4      | MicroOS-STM32F4.uf2    |


¹ - Requires custom firmware beforehand

² - Compatibility guaranteed

³ - Device preset used to compile group

# v0.0.4 and Below
### microbit.hex
This one is pretty self explanatory, its a build for Arcade shields for the Micro:Bit, the Newbit Arcade Shield to be precise, it should work with other shields but i have not tested that.
### arcade.uf2
This build is dedicated for the STM32F4 group and will not work on a device from any other group.

# Issues
If you encounter an issue on your device feel free to create an [issue](https://github.com/NotCryptid/MicroOS/issues/new?template=bug_report.md)