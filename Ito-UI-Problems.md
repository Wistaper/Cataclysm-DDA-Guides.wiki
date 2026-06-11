# UI Problems

The following UX problems have been identified in the 0.I stable release, specifically regarding the terminal (`curses`) experience. 

- **Blinking animation is way too fast compared to Herbert** `[ImGui]`
  - See [Settings in Terminal Build](Settings-in-Terminal-Build) for details on animation behavior.
- **SCT animation fades too fast** `[ImGui]`
  - See [Settings in Terminal Build](Settings-in-Terminal-Build) for details on animation behavior.
- **Interface -> Mouse control option -> "Enable mouse" has no actual impact** `[ImGui]`
  - See [Settings in Terminal Build](Settings-in-Terminal-Build) for details on interface settings.
- **Mouse movement after scroll input also recognized as scroll input** `[ImGui]`
  - *Root Cause:* Caused by missing state release/break logic for `ScrollWheelUp`/`ScrollWheelDown` when constructing `ImTui::mouse_event` in the new ImGui input handling layer.
- **Random mouse leftclick after scroll input** `[ImGui]`
  - *Root Cause:* Also caused by the state retention bugs in the ImGui terminal input layer.
- **"Spawn an item" debug menu is entirely invisible** `[ImGui]`
  - *Symptom:* The debug menu for "Spawn an item" does not render any of its list content or side-panel information; only the search/filter box remains visible to the terminal build user.
  - *Root Cause:* The item wish menu utilizes `uilist` with a custom callback (`wish_item_callback`) that has been heavily migrated to use ImGui functions directly (e.g., `ImGui::BeginChild`, `ImGui::TextColored`). Because ImGui rendering is partially broken or unsupported natively in terminal builds, the entire ImGui-based window content fails to render, leaving only the legacy/ncurses-based search box visible.
