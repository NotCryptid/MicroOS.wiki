# NanoSDK Documentation - 2027.x

> [!Important]
> Apps compiled with an earlier version of NanoSDK will not run on NanoSDK Runtime 2027.x

> [!Tip]
> If you're using a Micro:bit and have access to a desktop computer you should check out the [Visual Studio Extension](https://marketplace.visualstudio.com/items?itemName=Cryptid.nanosdk-vscode) which bypasses all limitations of MicroOS.

## 📝 Introduction
NanoSDK is the software that allows you to create MicroOS applications locally using the NanoCode App built into every stock MicroOS installation. In this guide, you'll learn about different commands, basic and advanced logic, packaging, and optimizations.

### ⌨️ Syntax Conventions
* `COMMAND [parameter]` **Full Name**
* **Numbers**: Number parameters are plain numbers (e.g., `5`). Zero-padding such as `005` is still accepted but is no longer required.
* **Indexing**: Every index in NanoSDK is **0-based** (the first item is `0`). See [ListGUI Commands](#-listgui-commands).
* **Line Limits**: Each line is limited to 36 characters.

> [!Important]
> Currently due to the current design of the on-screen keyboard, each line is limited to 36 characters. Working around this limitation is explained in Advanced Logic.

> [!Note]
> NanoSDK apps are not compiled. The `.nsa` file is your source with the header baked in and blank lines and indentation stripped. The MicroOS runtime reads it directly when the app opens. See [Packaging](#-packaging).

> [!Warning]
> When writing code in a virtual machine, avoid using `~` and `§` as they will make your project save and package incorrectly.

---

## 📋 Basic Commands
Basic commands are the bare-bones features of NanoSDK, often required for the app to function.

### DAN [name]
* **Full Name:** Define Application Name
* **Description:** Defines the application name listed in the library and title bar. Must be placed on the **first line**.
* **Version:** 2026.1

### DAI [asset name]
* **Full Name:** Define Application Icon
* **Description:** Defines the application icon displayed in the library. Must be placed on the **second line**. In case of not having an icon asset, set it to `default` to use the default MicroOS application icon. To define an asset set the parameter to the name of a write file containing an icon **WITH** the file extension. To learn how to create assets refer to the [Creating Assets Section](https://github.com/NotCryptid/MicroOS/wiki/NanoSDK#-creating-assets)
* **Version:** 2026.3

### ASM [name]
* **Full Name:** Application Submenu
* **Description:** Defines the application submenu. Must be defined on the **third line**. Can also be called later in code to dynamically change submenus.
* **Version:** 2026.1

### PRN [string]
* **Full Name:** Print
* **Description:** Displays a pop-up window with the inputted string.
* **Version:** 2026.1

### END [error]
* **Full Name:** End
* **Description:** Force closes the application. An optional error message can be added.
* **Version:** 2026.1

---

## 🧠 Basic Logic
Basic logic mostly revolves around the `IFB` and `LOP` systems.

### IFB var [variable name] [comparison type] [comparison value]
* **Full Name:** If Bracket Variable
* **Description:** Triggers code if the variable condition is met (`eql`, `mor`, `les`, `moe`, `loe`).
* **Version:** 2026.3

### IFB btn [button] [button state]
* **Full Name:** If Bracket Button
* **Description:** Runs code based on button state (`btna`, `btnb`, `dpdl`, `dpdr`, `dpdu`, `dpdd`). States include `dwn` and `ndn`.
* **Version:** 2026.1

### IFB spr [variable] [comparison type] [comparison value]
* **Full Name:** If Bracket Sprite
* **Description:** Similar to `IFB var` but checks sprite data: `psx`, `psy`, `psz`, `vsb`. Includes `tch` for touch detection. The syntax is parsed, but the runtime does not evaluate it yet (see Sprite Commands).
* **Version:** 2027.2

### IFB els
* **Full Name:** If Bracket Else
* **Description:** Flips the current `IFB`. Code after it runs only if the condition was **not** met. Close the bracket with `IFB end`.
* **Version:** 2027.1

### IFB end
* **Full Name:** If bracket end
* **Description:** Defines the end of the If Bracket.
* **Version:** 2026.1

### LOP [number]
* **Full Name:** Loop
* **Description:** Beginning of a loop. Set to a number or `inf` for infinite. `LOP 0` (or anything that isn't a number) ignores the loop and skips straight past its `LOP end`. Any other number is the amount of **repeats**, so the body runs once and then repeats that many more times: `LOP 3` runs it 4 times in total.
* **Version:** 2026.1

### LOP EXT
* **Full Name:** Loop Exit
* **Description:** Escapes the loop it is currently in.
* **Version:** 2026.1

### LOP end
* **Full Name:** Loop End
* **Description:** Closes off the loop.
* **Version:** 2026.1

---

## 🎨 Creating Assets
Assets let you add visual spice to your application and let you set its icon in the Library.

### The Basics
To create an icon you use the Write app and write hexadecimal numbers that correspond to colors with each line corresponding to a row of pixels.

### Palette
The hexadecimal numbers correspond to the following colors.
```
0 = Transparency
1 = #FFFFFF
2 = #590094
3 = #7A00B3
4 = #0148EF
5 = #0091FF
6 = #803D00
7 = #B67CFE
8 = #008033
9 = #EF9EFF
A = #FF00AE
B = #FFAE00
C = #32008F
D = #969696
E = #373737
F = #000000

```

### Example App Icon (8x8)
```
0AAAABB0
AA1AB1B3
AA11B133
AA11B133
AB1B1132
BB131122
BB133122
03332220
```

---

## 🧮 Variables
Variables let you store information for later reuse.

### DVR [variable name] [value]
* **Full Name:** Define Variable
* **Description:** Defines a new variable and gives it a value. The value is required (a `DVR` with no value is ignored and the variable is not defined) and is a single word: anything after the first space is dropped. To build longer text, define the variable with one word and extend it with `VCJ`.
* **Version:** 2026.3

### SVR [variable name] [new value]
* **Full Name:** Set Variable
* **Description:** Sets the variables value. Like `DVR`, the value is a single word.
* **Version:** 2026.3

### VRM [variable name] [operation] [number]
* **Full Name:** Variable Math
* **Description:** Performs a mathematical operation on a variable and sets the variable to the result. Supported operations are `add`, `sub`, `mul` and `div`.
* **Version:** 2026.3

### VCJ [variable name] [text or variable]
* **Full Name:** Variable Content Join
* **Description:** Appends a string (or the value of another variable) onto the end of a variable, and sets the variable to the result. The second parameter is not padded or wrapped in quotes — just write the text directly, or a variable reference. Runs of spaces are collapsed into one and leading spaces are dropped, so you can't append a leading space.
* **Example:**
  ```ruby
  DVR greeting Hello
  VCJ greeting World
  ```
  Sets `greeting` to `HelloWorld`.
* **Version:** 2026.3

### 🔗 Variable Referencing (`!VARIABLE_NAME!`)
* **Description:** Any command that accepts a string or value can reference a variable's current value using `!VARIABLE_NAME!`.
  * **Inside a string:** wrap the name in `!` on both sides, e.g. `PRN Score: !score!` prints the live value of `score` inside the text.
  * **In place of a value:** when the entire parameter is just the variable reference, the closing `!` can be omitted, e.g. `SVR total !score`.
* **Version:** 2026.3

---

## 🚀 Advanced Logic
Tools to bypass hardware limitations and register background event handlers.

### [string]:BLW
* **Full Name:** Below
* **Description:** Allows writing longer commands/strings by extending to the line below (bypasses the 36-character limit). The next line is appended to this one with a space in between.
* **Version:** 2026.1

### LOP :BLW
* **Full Name:** Loop Below
* **Description:** Creates a conditional loop. Expects an `IFB` condition on the line immediately following it (e.g., `IFB btn btna dwn`). The condition is re-checked at each `LOP end` and the loop runs until it evaluates to false. Supports `btn` and `var` conditions (`spr` is parsed but not evaluated yet).
* **Version:** 2026.1

### WHN [condition_type] [parameters...]
* **Full Name:** When
* **Description:** Registers an **asynchronous background event listener**. During initial execution, NanoSDK skips past `WHN` blocks. Once registered, the runtime checks these blocks continuously in the background whenever the condition evaluates to true. A `WHN` is only registered once, even if it sits inside a loop. Only one `WHN` body runs at a time, and registered blocks are checked in the order they were written, so a block whose condition stays true (for example a held button or a variable comparison) delays the ones after it.
* **Supported Conditions:**
  * `WHN sel [0-based index]`: Triggers when the specified ListGUI menu option is clicked (`0` = 1st item, `1` = 2nd item). Fires once per click.
  * `WHN btn [button] [state]`: Triggers on button state (`btna`, `btnb`, `dpdu`, `dpdd`, `dpdl`, `dpdr` with state `dwn`/`ndn`).
  * `WHN var [variable] [cmp] [value]`: Triggers on variable comparison (`eql`, `mor`, `les`, `moe`, `loe`).
  * `WHN spr ...`: Parsed, but not evaluated by the runtime yet.
* **Version:** 2026.1

### WHN end
* **Full Name:** When End
* **Description:** Closes off a `WHN` event listener block.
* **Version:** 2026.1

---

## 👾 Sprite Commands
* **Status:** Work in progress
* **Version:** 2027.2

---

## 📃 ListGUI Commands
Commands for managing list-based graphical interfaces.

> [!Important]
> ### 🔢 Indexing Rules
> All ListGUI indexes (`LGS`, `LGV`, `LGR`, `LGH`, `WHN sel`) are **0-based**. The first menu item is index `0`, the second is `1`, and so on.

### CLG [preset]
* **Full Name:** Create ListGUI
* **Description:** Initializes a ListGUI menu. Optional presets:
  * *(None)*: Uses manual dimensions or system defaults ($X: 80, Y: 58, W: 160, H: 97$).
  * `ful`: Fullscreen preset ($X: 80, Y: 58, W: 160, H: 97$).
  * `scl`: Scrollable preset ($X: 76, Y: 58, W: 151, H: 97$).
* **Version:** 2026.2

### LGP [X] [Y]
* **Full Name:** ListGUI Position
* **Description:** Sets the center position of the ListGUI menu on screen.
* **Version:** 2026.1

### LGD [Width] [Height]
* **Full Name:** ListGUI Dimensions
* **Description:** Sets width and height dimensions of the ListGUI menu.
* **Version:** 2026.1

### LGO [Amount]
* **Full Name:** ListGUI Options
* **Description:** Populates menu options from the next `[Amount]` lines directly below the command. `[Amount]` is a plain number (e.g., `LGO 3`). Lines may contain variable references.
* **Version:** 2026.1

### LGS [Index] [Value]
* **Full Name:** ListGUI Set
* **Description:** Overwrites item text at the specified **0-based index** (`0` = 1st item). The value may contain variable references.
* **Version:** 2026.1

### LGV [Index] [Variable]
* **Full Name:** ListGUI Value
* **Description:** Writes item text at specified **0-based index** (`0` = 1st item) to target variable.
* **Version:** 2026.3

### LGR [Index]
* **Full Name:** ListGUI Remove
* **Description:** Removes menu item at specified **0-based index** (`0` = 1st item).
* **Version:** 2026.1

### DLG
* **Full Name:** Destroy ListGUI
* **Description:** Clears items and destroys active ListGUI interface element.
* **Version:** 2026.1

### LGH [Mode]
* **Full Name:** ListGUI Highlight
* **Description:** Sets item selection mode (`off`, `auto` to highlight under the cursor, or an explicit 0-based index).
* **Version:** 2026.1

### LGT [Theme]
* **Full Name:** ListGUI Theme
* **Description:** Sets ListGUI color theme (`d` for dark, `l` for light, `m` for match system theme).
* **Version:** 2026.2

### LSB [on/off]
* **Full Name:** ListGUI Scroll Bar
* **Description:** Toggles visibility of the scroll bar indicator (`on`/`off`).
* **Version:** 2026.2

---

## 📻 Radio Commands
* **Status:** Work in progress
* **Version:** 2027.2

---

## 🔌 Device Management Commands
* **Status:** Work in progress
* **Version:** 2027.2

---

## 🎨 Assets
* **Status:** Work in progress
* **Version:** 2027.2

---

## 📦 Packaging
* **Version:** 2027.1

NanoSDK doesn't compile your code anymore. Packaging requires the three header lines (`DAN`, `DAI`, `ASM`, in that order), bakes the `DAI` icon pixels into the file, calculates the title X position from the app name's width, and strips blank lines and indentation to save storage. The runtime reads the rest of your source directly when the app opens.

Packaging a NanoSDK app is simple:
1. Hit the `Compile` button in the NanoCode top bar (it runs the packager).
2. Enter your desired name of the app file.
3. Find your packaged `.nsa` app in **User Files**.

A package has the format `name~icon~submenu~titleX~<source line>~<source line>...`. If the header is missing or incomplete, packaging fails with an error.

---

## ⚡ Optimizations
* **Version:** 2027.1

NanoSDK apps run on a Micro:bit-class device, so storage and speed are both tight. These tips cost nothing to follow.

* **Indent and space out your code freely.** Packaging strips blank lines and indentation, so readable source takes no extra storage.
* **Keep names and strings short.** Every character of every line is stored in the `.nsa` file, so short variable names (`sc` over `playerscore`) and short list text add up.
* **Let `WHN` do the waiting.** An app with at least one `WHN` stays open on its own, so you don't need an idle `LOP inf` that does nothing. Use `WHN sel` for list clicks since it fires once per click.
* **Put `WHN` blocks at the top level.** A `WHN` only registers once, but registering it inside a loop still makes the runtime step over it on every pass.
* **Don't leave a `WHN` condition true.** `WHN btn` and `WHN var` run every tick while they are true, and only one `WHN` body runs at a time in the order written, so a stuck condition delays the blocks after it. Reset the variable inside the body (e.g. `SVR flag 0`) so it only fires once.
* **Use `LOP [number]` instead of copy-pasting lines.** It keeps the file small. Remember `LOP 3` runs the body 4 times, and `LOP 0` skips the loop.
* **Change a list, don't rebuild it.** `CLG` and `LGO` rebuild the whole list. To update text use `LGS`, and to drop an item use `LGR`.
* **Only update the screen when something changed.** Put `LGS` and `PRN` inside the handler that changed the value, not in a loop that runs all the time.
* **Skip work with `IFB`.** Wrap expensive blocks in an `IFB` so they only run when needed, and use `IFB els` instead of two separate `IFB` checks on the same variable.

---

## 📚 Examples
* **Version:** 2027.1

### Counter
A counter with a scrolling list menu. It shows `DVR`, `CLG`, `LGT`, `LSB`, `LGH`, `LGO`, `WHN sel`, `VRM`, `LOP`, `IFB els`, `PRN`, `LGS` and `END`, plus `!variable!` references.

```ruby
DAN Counter
DAI counter.wrt
ASM main
DVR count 0
CLG scl
LGT m
LSB on
LGH auto
LGO 6
Count: !count!
Add 1
Add 5
Subtract
Reset
Quit
WHN sel 1
VRM count add 1
LGS 0 Count: !count!
WHN end
WHN sel 2
LOP 4
VRM count add 1
LOP end
LGS 0 Count: !count!
WHN end
WHN sel 3
IFB var count mor 0
VRM count sub 1
IFB els
PRN Already at zero
IFB end
LGS 0 Count: !count!
WHN end
WHN sel 4
SVR count 0
LGS 0 Count: 0
WHN end
WHN sel 5
END
```

How it works:
* The first six lines under `LGO 6` are the menu items, so index `0` is the `Count` row and `WHN sel 1` is `Add 1`.
* `CLG scl` leaves room for the scroll bar that `LSB on` turns on, and `LGT m` matches the system theme.
* `Add 5` uses `LOP 4`, which repeats 4 times on top of the first run (5 total).
* `Subtract` uses `IFB els` to show a pop-up instead of going below zero.
* There is no `LOP inf` at the end: the `WHN` blocks keep the app open by themselves.
