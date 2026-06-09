# UI Problems

The following UX problems have been identified in the 0.I stable release, specifically regarding the terminal (`curses`) experience. 

- **Blinking animation is way too fast compared to Herbert** `[ImGui]`
  - See [Settings in Terminal Build](Settings-in-Terminal-Build.md) for details on animation behavior.
- **SCT animation fades too fast** `[ImGui]`
  - See [Settings in Terminal Build](Settings-in-Terminal-Build.md) for details on animation behavior.
- **Interface -> Mouse control option -> "Enable mouse" has no actual impact** `[ImGui]`
  - See [Settings in Terminal Build](Settings-in-Terminal-Build.md) for details on interface settings.
- **Mouse movement after scroll input also recognized as scroll input** `[ImGui]`
  - *Root Cause:* Caused by missing state release/break logic for `ScrollWheelUp`/`ScrollWheelDown` when constructing `ImTui::mouse_event` in the new ImGui input handling layer.
- **Random mouse leftclick after scroll input** `[ImGui]`
  - *Root Cause:* Also caused by the state retention bugs in the ImGui terminal input layer.
