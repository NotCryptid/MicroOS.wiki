# Introduction
This page talks about the different precompiled builds of MicroOS and their applications

# Modern Versions
Every device and its compatible build is listed in the table below

## Build Compatibility Table
| Vendor             | Product                       | Group        | Compatible File      |
|--------------------|-------------------------------|--------------|----------------------|
| Adafruit           | PyBadge                       | D5           | MicroOS-D5.uf2       |
| Adafruit           | PyBadge LC                    | D5           | MicroOS-D5.uf2       |
| Adafruit           | EdgeBadge                     | D5           | MicroOS-D5.uf2       |
| Adafruit           | Adafruit M4³                  | D5           | MicroOS-D5.uf2       |
| Adafruit           | PyGamer⁵                      | D5           | MicroOS-D5.uf2       |
| Calliope           | Calliope GameKit Shield³      | F5           | MicroOS-F5.hex       |
| Deltabotix         | Game Designer's Kit⁶          | micro:bit v2 | MicroOS-microbit.hex |
| ELECFREAKS         | Retro Arcade for Education    | F4           | MicroOS-F4.uf2       |
| ELECFREAKS         | micro:bit Retro Shield        | micro:bit v2 | MicroOS-microbit.hex |
| ELECFREAKS         | micro:bit Arcade Pro³⁴        | micro:bit v2 | MicroOS-microbit.hex |
| Forward Education  | CodeCTRL                      | micro:bit v2 | MicroOS-microbit.hex |
| GHI                | BrainPad Arcade               | F4           | MicroOS-F4.uf2       |
| iCShop             | micro:bit Game:Bit Shield     | micro:bit v2 | MicroOS-microbit.hex |
| Kitronik           | ARCADE                        | D5           | MicroOS-D5.uf2       |
| Kitronik           | ARCADE Max                    | D5           | MicroOS-D5.uf2       |
| Kitronik           | Kitronik Arcade for micro:bit | micro:bit v2 | MicroOS-microbit.hex |
| KittenBot          | Meowbit                       | F4           | MicroOS-F4.uf2       |
| KittenBot          | Newbit Arcade Shield²         | micro:bit v2 | MicroOS-microbit.hex |
| Microchip          | D5³                           | D5c          | MicroOS-D5c.uf2¹     |
| MyRobotTime (MRT)  | MRT Game Maker Kit            | F4           | MicroOS-F4.uf2       |
| Nordic             | N3³                           | N3           | MicroOS-N3.hex¹      |
| Ovobot             | Xtron Pro³                    | F4           | MicroOS-F4.uf2       |
| Raspberry Pi       | RP2040 / Pi Pico (RP2040)²⁴   | R2           | MicroOS-R2.zip¹      |
| Raspberry Pi       | Pi Zero                       | pi0          | binary.js¹           |
| STMicroelectronics | F4³                           | F4xx         | MicroOS-F4xx.uf2¹    |
| TinkerGen          | GameGo                        | F4           | MicroOS-F4.uf2       |
| TomatoCube         | TomatoCube Arcade Console³    | R2           | MicroOS-R2.uf2       |
| TomatoCube         | TomatoCube Display Shield     | micro:bit v2 | MicroOS-microbit.hex |

---

¹ - Requires custom firmware beforehand

² - Compatibility guaranteed

³ - Device preset used to compile group

⁴ - Recommended device

⁵ - Discontinued

⁶ - Untested

## Additional Info
### Pi Zero
I don't know how to run MicroOS on the Pi Zero so please do not open issues asking for help.
### D5 and F4
I don't own a device from the D5 and F4 groups so if you're reporting a bug from one please keep in mind that i can't exactly test on one.
### F4xx and D5c
These are custom boards that require custom firmware, please do not open issues regarding custom firmware.

# v0.0.4 and Below
## microbit.hex
This one is pretty self explanatory, its a build for Arcade shields for the Micro:Bit, the Newbit Arcade Shield to be precise, it should work with other shields but i have not tested that.
## arcade.uf2
This build is dedicated for the F4 group and will not work on a device from any other group.

# Issues
If you encounter an issue on your device feel free to create an [issue](https://github.com/NotCryptid/MicroOS/issues/new?template=bug_report.md)