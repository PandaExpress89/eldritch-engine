# ENG-001 — First Windows build

The user's existing Windows portable Luanti install and Project Eldritch game are already working. **Do not overwrite that install.** Build and run the fork separately.

## Install build prerequisites

Follow the fork's upstream document `doc/compiling/windows_msys2.md`:

1. Install MSYS2 from https://www.msys2.org/.
2. Open the **MSYS2 CLANG64** terminal (not the plain MSYS terminal).
3. Update: `pacman -Syu`; reopen CLANG64 if requested, repeat update.
4. Install:

```sh
pacman -S --needed git mingw-w64-clang-x86_64-{clang,cmake,ninja,curl-winssl,libpng,libjpeg-turbo,freetype,libogg,libvorbis,sqlite3,openal,zstd,gettext,luajit,SDL2,libzip}
```

## Clone and compile

Run in MSYS2 CLANG64:

```sh
cd /c/Users/gba/Downloads/Personal
git clone --branch eldritch/ui-foundation https://github.com/PandaExpress89/eldritch-engine.git
cd eldritch-engine
cmake -S . -B build -G Ninja
cmake --build build --parallel 4
```

The upstream MSYS2 instructions expect `bin/luanti.exe` under the repository checkout. Run it **inside CLANG64** initially so the runtime DLLs can be found:

```sh
./bin/luanti.exe
```

If CMake reports a missing dependency, record the exact message rather than installing random packages. `--parallel 4` is conservative for an older laptop; adjust if appropriate.

## Connect the existing game

First close Luanti. In **Windows Command Prompt** (not PowerShell), set up a directory junction if the checkout contains a `games` directory:

```bat
mklink /J "C:\Users\gba\Downloads\Personal\eldritch-engine\games\project_eldritch" "C:\Users\gba\Downloads\Personal\project-eldritch\game"
```

If the `games` directory doesn't exist, create it first. Do not delete the previous portable installation's `games\project_eldritch` junction. The two clients may have different user/world directories: **make a separate Development-test world in the fork**, or back up and deliberately point to the existing world after testing compatibility. Avoid accidentally creating a new character under a different name.

## Baseline acceptance

- Engine compiles without errors.
- New fork launches from CLANG64.
- Project Eldritch appears in game selection.
- A fresh test world loads and the game's startup HUD appears.
- Inventory menu and character windows work in their current modal form.
- Standard WASD controls work.
- Existing portable Luanti remains unaffected.

Only after these tests pass should we modify GUI or key handling. No Windows binaries have been built in the ChatGPT environment.
