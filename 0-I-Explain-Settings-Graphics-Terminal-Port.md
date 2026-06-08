# Explain Settings: Graphics Settings for Terminal Port

If you are playing the Cataclysm-DDA **Terminal port** (the text-only `curses` build running natively in a shell terminal, rather than the graphical `SDL` build), you may wonder how certain options in the **Graphics** menu behave. 

In general, the terminal port delegates much of its rendering control directly to your host terminal emulator (such as gnome-terminal, xterm, or PuTTY). As a result, several built-in graphics settings have no effect and are actually hidden from the options menu in the curses build.

Here is an explanation of the specific graphics options and how they affect the terminal port:

### 1. Terminal display options (`Terminal width` / `Terminal height`)
* **Effect in SDL build:** Controls the precise grid size (in characters) of the game window.
* **Effect in Terminal port:** **None.** 
* **Details:** These options (internally `TERMINAL_X` and `TERMINAL_Y`) use the `COPT_POSIX_CURSES_HIDE` flag, meaning they are explicitly hidden in POSIX terminal builds. The game cannot dictate the window size of your host terminal emulator. Instead, the game dynamically resizes to match whatever dimensions your terminal window currently has. If you want a larger play area, simply resize your terminal window and the game will adjust automatically.

### 2. Tileset options (`Use tiles`)
* **Effect in SDL build:** Toggles between graphical tiles and graphical ASCII mode.
* **Effect in Terminal port:** **None.** 
* **Details:** The `USE_TILES` option carries the `COPT_CURSES_HIDE` flag. Graphical tiles are completely omitted from the curses compilation to keep the binary lightweight and terminal-native. You cannot enable graphical tiles in the terminal port.

### 3. Pixel minimap options
* **Effect in SDL build:** Renders a high-density, pixel-level map on the sidebar, showing a much larger area of the surrounding overmap/reality bubble than standard character rendering allows.
* **Effect in Terminal port:** **None.** 
* **Details:** The `PIXEL_MINIMAP` suite of options requires SDL-level pixel manipulation. Terminals operate strictly on a rigid character grid and cannot draw individual sub-pixels natively. Consequently, these settings are flagged with `COPT_CURSES_HIDE` and skipped entirely in terminal builds. The game will automatically fall back to the standard ASCII character-grid minimap.

---
**Summary:** If you are playing the terminal/curses port, none of these three settings affect your game. They are hidden by the engine, as the terminal emulator itself manages your display grid and font rendering.
