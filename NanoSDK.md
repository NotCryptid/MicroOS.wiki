# NanoSDK Documentation

---

## 📝 Introduction
NanoSDK is the software that allows you to create MicroOS applications locally using the NanoCode App built into every stock MicroOS installation. In this guide, you'll learn about different commands, basic and advanced logic, compiling, and optimizations.

### ⌨️ Syntax Conventions
* `COMMAND [parameter]` **Full Name**
* **Number Padding**: All number parameters must be at least 3 characters long (e.g., 005).
* **Line Limits**: Each line is limited to 36 characters.

> [!Important]
> Currently due to the current design of the on-screen keyboard, each line is limited to 36 characters. Working around this limitation is explained in Advanced Logic.

> [!Warning]
> When writing code in a virtual machine, avoid using `~` and `§` as they will make your project save and compile incorrectly.

---

## 📋 Basic Commands
Basic commands are the bare-bones features of NanoSDK, often required for the app to function.

### DAN [name]
* **Full Name:** Define Application Name
* **Description:** Defines the application name listed in the library and title bar. Must be placed on the **first line**.
* **Version:** 2026.1

### DAI [asset name]
* **Full Name:** Define Application Icon
* **Description:** Defines the application icon displayed in the library. Must be placed on the **second line**. In case of not having an icon asset, set to `default` to use the default MicroOS application icon.
* **Version:** 2026.1

### ASM [name]
* **Full Name:** Application Submenu
* **Description:** Defines the application submenu. Must be defined on the **third line**. Can also be called later in code to dynamically change submenus.
* **Version:** 2026.1

### TXP [x position]
* **Full Name:** Title X Position
* **Description:** Defines the application title X position. Must be defined on the **fourth line**.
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
* **Version:** 2026.1

### IFB btn [button] [button state]
* **Full Name:** If Bracket Button
* **Description:** Runs code based on button state (`btna`, `btnb`, `dpdl`, `dpdr`, `dpdu`, `dpdd`). States include `dwn` and `ndn`.
* **Version:** 2026.1

### IFB spr [variable] [comparison type] [comparison value]
* **Full Name:** If Bracket Sprite
* **Description:** Similar to `IFB var` but checks sprite data: `psx`, `psy`, `psz`, `vsb`. Includes `tch` for touch detection.
* **Version:** 2026.1

### IFB end
* **Full Name:** If bracket end
* **Description:** Defines the end of the If Bracket.
* **Version:** 2026.1

### LOP [number]
* **Full Name:** Loop
* **Description:** Beginning of a loop. Set to a number or `inf` for infinite.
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

## 🧮 Variables
Variables let you store information for later reuse.

### DVR [variable name] [value]
* **Full Name:** Define Variable
* **Description:** Defines a new variable. With the option to include a value.
* **Version:** 2026.3

### SVR [variable name] [new value]
* **Full Name:** Set Variable
* **Description:** Sets the variables value.
* **Version:** 2026.3

### VRM [variable name] [operation] [number]
* **Full Name:** Variable Math
* **Description:** Performs a mathematical operation on a variable and sets the variable to the result. Supported operations are `add`, `sub`, `mul` and `div`.
* **Version:** 2026.3

---

## 🚀 Advanced Logic
Tools to bypass hardware limitations and register background event handlers.

### [string]:BLW
* **Full Name:** Below
* **Description:** Allows writing longer commands/strings by extending to the line below (bypasses the 36-character limit)[cite: 1].
* **Version:** 2026.1

### LOP :BLW
* **Full Name:** Loop Below
* **Description:** Creates a conditional loop[cite: 1]. Expects an `IFB` condition on the line immediately following it (e.g., `IFB btn btna dwn`)[cite: 1]. Runs continuously until the condition evaluates to false[cite: 2].
* **Version:** 2026.1

### WHN [condition_type] [parameters...]
* **Full Name:** When
* **Description:** Registers an **asynchronous background event listener**[cite: 2]. During initial execution, NanoSDK skips past `WHN` blocks[cite: 2]. Once registered, the runtime checks these blocks continuously in the background whenever the condition evaluates to true[cite: 2].
* **Supported Conditions:**
  * `WHN sel [1-based index]`: Triggers when specified ListGUI menu option is selected (`001` = 1st item, `002` = 2nd item)[cite: 2].
  * `WHN btn [button] [state]`: Triggers on button state (`btna`, `btnb`, `dpdu`, `dpdd`, `dpdl`, `dpdr` with state `dwn`/`ndn`)[cite: 1, 2].
  * `WHN var [variable] [cmp] [value]`: Triggers on variable comparison (`eql`, `mor`, `les`, `moe`, `loe`)[cite: 1, 2].
* **Version:** 2026.1

### WHN end
* **Full Name:** When End
* **Description:** Closes off a `WHN` event listener block[cite: 2].
* **Version:** 2026.1

---

## 👾 Sprite Commands
* **Status:** Work in progress
* **Version:** 2026.1

---

## 📃 ListGUI Commands
Commands for managing list-based graphical interfaces.

> [!Important]
> ### 🔢 Indexing Rules
> NanoSDK uses two different indexing systems depending on the command:
> * **Item Data Commands (`LGS`, `LGV`, `LGR`):** Use **0-based indexing**. The first menu item is index `000`, the second is `001`, and so on.
> * **Selection Events (`WHN sel`):** Uses **1-based indexing**. Option `001` targets the first menu item, `002` targets the second menu item, etc.

### CLG [preset]
* **Full Name:** Create ListGUI
* **Description:** Initializes a ListGUI menu[cite: 1]. Optional presets:
  * *(None)*: Uses manual dimensions or system defaults ($X: 80, Y: 58, W: 160, H: 97$)[cite: 1, 2].
  * `ful`: Fullscreen preset ($X: 80, Y: 58, W: 160, H: 97$)[cite: 1, 2].
  * `scl`: Scrollable preset ($X: 76, Y: 58, W: 151, H: 97$)[cite: 1, 2].
* **Version:** 2026.2[cite: 1]

### LGP [X] [Y]
* **Full Name:** ListGUI Position
* **Description:** Sets the center position of the ListGUI menu on screen[cite: 2].
* **Version:** 2026.1

### LGD [Width] [Height]
* **Full Name:** ListGUI Dimensions
* **Description:** Sets width and height dimensions of the ListGUI menu[cite: 2].
* **Version:** 2026.1

### LGO str[Amount]
* **Full Name:** ListGUI Options
* **Description:** Populates menu options from strings listed directly below the command[cite: 1].
* **Version:** 2026.1

### LGS [Index] [Value]
* **Full Name:** ListGUI Set
* **Description:** Overwrites item text at the specified **0-based index** (`000` = 1st item)[cite: 1, 2].
* **Version:** 2026.1

### LGV [Index] [Variable]
* **Full Name:** ListGUI Value
* **Description:** Reads item text at specified **0-based index** (`000` = 1st item) into target variable[cite: 1, 2].
* **Version:** 2026.1

### LGR [Index]
* **Full Name:** ListGUI Remove
* **Description:** Removes menu item at specified **0-based index** (`000` = 1st item)[cite: 1, 2].
* **Version:** 2026.1

### DLG
* **Full Name:** Destroy ListGUI
* **Description:** Clears items and destroys active ListGUI interface element[cite: 2].
* **Version:** 2026.1

### LGH [Mode]
* **Full Name:** ListGUI Highlight
* **Description:** Sets item selection mode (`off`, `auto`, or explicit 0-based index)[cite: 1, 2].
* **Version:** 2026.1

### LGT [Theme]
* **Full Name:** ListGUI Theme
* **Description:** Sets ListGUI color theme (`d` for dark, `l` for light, `m` for match system theme)[cite: 1, 2].
* **Version:** 2026.2[cite: 1]

### LSB [on/off]
* **Full Name:** ListGUI Scroll Bar
* **Description:** Toggles visibility of the scroll bar indicator (`on`/`off`)[cite: 1, 2].
* **Version:** 2026.2[cite: 1]

---

## 📻 Radio Commands
* **Status:** Work in progress
* **Version:** 2026.1

---

## 🔌 Device Management Commands
* **Status:** Work in progress
* **Version:** 2026.1

---

## 🎨 Assets
* **Status:** Work in progress
* **Version:** 2026.1

---

## 📦 Compiling
* **Version:** 2026.1
Compiling a NanoSDK app is simple:
1. Hit the `Compile` button in the NanoCode top bar.
2. Enter your desired name of the app file.
3. Find your compiled app in **User Files**.

---

## ⚡ Optimizations
* **Status:** Work in progress
* **Version:** 2026.1

---

## 📚 Examples
* **Version:** 2026.2
This is an example of a simple counter app thing.

```ruby
DAN Counter
DAI default
ASM main
TXP 020
CLG ful
LGH auto
LGO str3
Count: 0
Add
Reset
WHN sel 002
LGS 000 Count: 1
WHN end
WHN sel 003
LGS 000 Count: 0
WHN end
LOP inf
LOP end
```