# Quantum Mechanical Keyboard Firmware

[![Current Version](https://img.shields.io/github/tag/qmk/qmk_firmware.svg)](https://github.com/qmk/qmk_firmware/tags)
[![Discord](https://img.shields.io/discord/440868230475677696.svg)](https://discord.gg/Uq7gcHh)
[![Docs Status](https://img.shields.io/badge/docs-ready-orange.svg)](https://docs.qmk.fm)
[![GitHub contributors](https://img.shields.io/github/contributors/qmk/qmk_firmware.svg)](https://github.com/qmk/qmk_firmware/pulse/monthly)
[![GitHub forks](https://img.shields.io/github/forks/qmk/qmk_firmware.svg?style=social&label=Fork)](https://github.com/qmk/qmk_firmware/)

This is a keyboard firmware based on the [tmk\_keyboard firmware](https://github.com/tmk/tmk_keyboard) with some useful features for Atmel AVR and ARM controllers, and more specifically, the [OLKB product line](https://olkb.com), the [ErgoDox EZ](https://ergodox-ez.com) keyboard, and the Clueboard product line.

## Documentation

* [See the official documentation on docs.qmk.fm](https://docs.qmk.fm)

The docs are powered by [VitePress](https://vitepress.dev/). They are also viewable offline; see [Previewing the Documentation](https://docs.qmk.fm/#/contributing?id=previewing-the-documentation) for more details.

You can request changes by making a fork and opening a [pull request](https://github.com/qmk/qmk_firmware/pulls).

## Keyboards available on this fork:
       
* [8-bit retro keyboard](/keyboards/commodore/8bit) converting Commodore 8-bit keyboards to USB *and* *PS/2*
    * Works with either the C64/V20 or the C16 matrix.
    * See [this blog entry](https://wereallgeeks.wordpress.com/2026/10/21/8bitkeyboardcontroller/) on the matter.

* [Model H](/keyboards/ibm/modelh/) and IBM Model M replacement controller
    * particularly [an added ISO variant](/keyboards/ibm/modelh/keymaps/iso_vial/)
    * See [this blog entry](https://wereallgeeks.wordpress.com/2023/08/25/modelm/) where I explain the whole process.
 
* [Model C16](/keyboards/modelc/) Using the Model H controller to interface Commodore 8-bit trough USB.
     * Simple remapping for those with extra Model H controllers & old C16 keyboard matrix.
     * see [this blog entry](https://wereallgeeks.wordpress.com/2026/09/30/modelc/) for the whole picture.

* [KeebForMom_Numpad](/keyboards/keebformom_numpad/) Driver to use same PCB as sandipratama's [KeebForMom](/keyboards/keebformom/) PCB as a numeric pad
     * The initial 20 percent keyboard is correctly sized for a Tenky.
     * See [this blog entry](https://wereallgeeks.wordpress.com/2026/11/20/byotenkey/) for more details.

My keyboards are all compatible with [Vial](https://vial.rocks/)

The main project also includes community support for [lots of other keyboards](/keyboards/).

## Maintainers

QMK is developed and maintained by Jack Humbert of OLKB with contributions from the community, and of course, [Hasu](https://github.com/tmk). The OLKB product firmwares are maintained by [Jack Humbert](https://github.com/jackhumbert), the Ergodox EZ by [ZSA Technology Labs](https://github.com/zsa), the Clueboard by [Zach White](https://github.com/skullydazed), and the Atreus by [Phil Hagelberg](https://github.com/technomancy).

## Official Website

[qmk.fm](https://qmk.fm) is the official website of QMK, where you can find links to this page, the documentation, and the keyboards supported by QMK.
