# Project Eldritch — client fork

This is an experimental engine fork of Luanti. The game content and mechanics live separately in `PandaExpress89/project-eldritch`.

## Objective

Provide three independent, simultaneous, movable RPG windows, each backed by Lua-managed game state:

- Character (default **C**; **S** remains backward movement): attributes, unspent AP, stat summary. Level-up must not force this panel open.
- Inventory (**I**): four categories, item slots, carrying capacity.
- Equipment (**E**): currently equipped items and slots.

Each window can be opened, closed, moved and focused independently. Escape should close the focused window before opening pause. Keybindings must be configurable. Avoid claiming Lua formspecs can already do this; they currently use a modal workflow.

## Baseline and approach

Upstream is `luanti-org/luanti`, under LGPL-2.1-or-later. Preserve upstream license and notices, publish modified engine source when distributing binaries as required, and keep the proprietary game content in its separate repository.

**ENG-001**: Compile and run this unmodified fork on Windows, against the existing Project Eldritch game. No changes to the game or its existing world. Keep the existing portable Luanti installation as a fallback.

**ENG-002**: Add configurable native character/equipment/inventory key actions without removing movement bindings. Initially allow a temporary bridge to existing Lua interfaces; do not make a hard-coded chat-command transport permanent.

**ENG-003**: Introduce a non-modal, independently positioned client window manager (separate windows, focus, z-order, dragging, closing, Escape policy).

**ENG-004**: Expose a narrow authenticated client/server UI protocol so game Lua can update window contents and receive actions. Validate all inventory/AP operations server-side. Do not trust client-calculated combat stats.

**ENG-005**: Integrate character, inventory and equipment modules, remove the temporary combined navigation menu, regression-test old saves and UI. Real-time updates should be event-driven where possible.

## Source-code entry points inspected

- `src/client/keys.h` — `KeyType` actions.
- `src/client/inputhandler.cpp` — mapping `keymap_*` settings to input actions.
- `src/defaultsettings.cpp` — default controls (I currently inventory, E aux1, C camera mode, S backwards).
- `src/client/game.cpp` — `Game::processKeyInput()` and `handleClientEvent_ShowFormSpec()`.
- `src/client/inputhandler.h` — key press state.
- `doc/compiling/windows_msys2.md` — preferred first Windows build route.

These are candidate entry points, not proof that the final GUI architecture is complete. Native interface code has not been built or tested.

## Branch policy

Do not rewrite `master` for early experiments. Work on `eldritch/ui-foundation`, compile locally, then merge through a PR after an acceptance test.
