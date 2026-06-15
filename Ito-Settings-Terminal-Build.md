# Settings in Terminal Build

If you are playing the Cataclysm-DDA **Terminal build** (the text-only `curses` build running natively in a shell terminal, rather than the graphical `SDL` build), you may wonder how certain options in the **Graphics**, **Interface**, and **Animation** menus behave. 

In general, the terminal build delegates much of its rendering control directly to your host terminal emulator (such as gnome-terminal, xterm, or PuTTY). As a result, several built-in graphics settings have no effect and are actually hidden from the options menu in the curses build.

Here is an explanation of the specific graphics options and how they affect the terminal build:

## Graphics Settings

### 1. Terminal display options (`Terminal width` / `Terminal height`)
* **Effect in SDL build:** Controls the precise grid size (in characters) of the game window.
* **Effect in Terminal build:** **None.** 
* **Details:** These options (internally `TERMINAL_X` and `TERMINAL_Y`) use the `COPT_POSIX_CURSES_HIDE` flag, meaning they are explicitly hidden in POSIX terminal builds. The game cannot dictate the window size of your host terminal emulator. Instead, the game dynamically resizes to match whatever dimensions your terminal window currently has. If you want a larger play area, simply resize your terminal window and the game will adjust automatically.
* [source: `src/options.cpp`]

### 2. Tileset options (`Use tiles`)
* **Effect in SDL build:** Toggles between graphical tiles and graphical ASCII mode.
* **Effect in Terminal build:** **None.** 
* **Details:** The `USE_TILES` option carries the `COPT_CURSES_HIDE` flag. Graphical tiles are completely omitted from the curses compilation to keep the binary lightweight and terminal-native. You cannot enable graphical tiles in the terminal build.
* [source: `src/options.cpp`]

### 3. Pixel minimap options
* **Effect in SDL build:** Renders a high-density, pixel-level map on the sidebar, showing a much larger area of the surrounding overmap/reality bubble than standard character rendering allows.
* **Effect in Terminal build:** **None.** 
* **Details:** The `PIXEL_MINIMAP` suite of options requires SDL-level pixel manipulation. Terminals operate strictly on a rigid character grid and cannot draw individual sub-pixels natively. Consequently, these settings are flagged with `COPT_CURSES_HIDE` and skipped entirely in terminal builds. The game will automatically fall back to the standard ASCII character-grid minimap.
* [source: `src/options.cpp`]

## Interface Settings

### 1. Mouse control (`Enable mouse`)
* **Effect in SDL build:** Enables or disables mouse input.
* **Effect in Terminal build:** **None.**
* **Details:** With the introduction of the ImGui/ImTui interface layer in the 0.I build, the terminal unconditionally captures mouse events from the curses input stream to drive the ImGui UI. Disabling the "Enable mouse" setting currently has no actual impact, as ImGui continues to process mouse events.
* [source: `src/third-party/imtui/imtui-impl-ncurses.cpp`]

## Animation Settings

### 1. Animation Delay & Speed
* **Details:** The new ImGui rendering loop changes how terminal frames are refreshed. Consequently, animations that rely on standard delays—such as the **blinking animation** and **SCT (Scrolling Combat Text) animation**—fade or blink much faster compared to the 0.H (Herbert) release. The terminal build's refresh rate does not currently respect the standard animation delay settings correctly due to the ImTui integration.
* [source: `src/options.cpp`, `src/third-party/imtui/imtui-impl-ncurses.cpp`]

---
**Summary:** If you are playing the terminal/curses build, none of these three settings affect your game. They are hidden by the engine, as the terminal emulator itself manages your display grid and font rendering.
