# Street Rod 2 Enhanced (the launcher)

`Street Rod 2 Enhanced.exe` starts `sr2-enhanced`, the enhanced SDL3 port of Street Rod 2: The Next Generation
(California Dreams, 1991), with the options chosen in its window. It is the faithful port's launcher
(`../StreetRod2/sr2port/launcher`, same design, see its README) with the Enhanced options added. Built with
[wxWidgets](https://www.wxwidgets.org/) 3.2.

## The window

The window shows only the game files and Play. **Game settings** has, in this order: **Options…**, **Graphics…**,
**Sound…**, **Key bindings…**; each opens its page in the window's place (the controls, then Apply /
Cancel, Key bindings also Default; Apply is the default button, Esc = Cancel). Only a page of several sections
(Graphics: Window, Picture and Video boxes; Key bindings) has a bold heading, with a blue (i) after it holding its
intro; Options and Sound start with their controls, Sound with an (i) at the end of the first row. There is no grey text.
Opening a page keeps a copy of the options; Cancel puts them back, Apply saves them to `settings.ini`. Every Game
settings item is greyed out while a page is open. Every page is 520 DIP wide (`FitWidth`; Key bindings 780, it
can't fit in 520) and the window takes the height of the page shown.

* **Game files**: **Folder** (`--game-dir`, default `Game` beside the launcher; needs `SR.EXE`, `LIB1`, `LIB2`,
  `LIB3`, `SR2_DATA`) and **Program** (`sr2-enhanced.exe`, default beside the launcher); the Folder's tooltip says
  it must be writable (saved games). Play stays greyed out until both are there.
* **Game settings > Options**: the game's switches **Demo**, **No mouse**, **No upper memory** (`demo`, `nomouse`,
  `nouemem`).
* **Game settings > Graphics**: **Window** box: **Window size** (`--scale` 1..6), **Start in full screen**
  (`--fullscreen`), **Aspect** 4:3 / 16:10 / 16:9 / fill the window (`--aspect`), **Whole-number scaling**
  (`--integer-scale`). **Picture** box: **Picture** Enhanced / Original (Enhanced, ENHANCED.md 3.9; `--classic`:
  every enhancement off, the Enhanced controls on this page, and the gamepad's extras on Key bindings, greyed out),
  **Resolution** (`--res-scale` 1..8), **Anti-aliasing** (`--aa`, only the values with `res-scale x aa <= 16`),
  **Motion** smooth / the game's frames (`--motion-delay 0`), **Draw distance** (`--draw-distance` 14..120), **Haze**
  (`--haze` 0..100). **Video** box: the original's video menu (EGA / VGA), passed as `e` / `v`.
* **Game settings > Sound**: the original's sound options menu (AdLib / PC speaker), passed as `adlib` / `speaker`.
  With both menus answered the game skips its text menus.
* **Game settings > Key bindings** (as the faithful port's launcher, `keys.cpp`): one key button per action; click it
  and press the new key (Esc cancels, **No key** leaves the action without one). A key already used by another action
  asks first and takes it from that action. Keys not on their default show in bold. **Default** puts every key back,
  **Apply** keeps the keys (saved in `settings.ini`, `[Keys]`, only then), **Cancel** or Esc goes back without
  changing them. Rebindable: **Driving** (gas, brake, steer left / right, shift, shift up, shift down; only while
  driving, so the arrows and Space still move the pointer and click in the garage and menus) and **Game** (music on /
  off, sound on / off). A key is one physical key (Ctrl, Shift and Alt can be keys of their own); the lock keys can't
  be used. "Keys that keep their job": arrows / keypad and Space / Ins / keypad 0 for the pointer, Ins and keypad 0
  also shift, the mouse, Esc and Alt+Enter. **Gamepad**: the stick, D-pad and A button, and the Enhanced
  **Shoulders, triggers and Start** (`--no-pad-extras` when off; greyed out with the original picture). The shift
  up / down keys of v0.1.0 (`ShiftUp`, `ShiftDown`, `GearKeys` in `[Game]`) are taken over until the keys are applied.
* **File > Preferences**: always on top. **About**: version, author and links.

Command line: `--game-dir D --scale N [--fullscreen] {e|v} {adlib|speaker} [nomouse] [demo] [nouemem] [--keys LIST]`,
then either `--classic` or `--res-scale N --aa N [--motion-delay 0] --draw-distance N --haze N [--aspect A]
[--integer-scale] [--no-pad-extras]`. `--keys` (also with `--classic`) lists only the actions not on their default
keys, `name=code` (XT make code, `0x100` = grey key, `0` = no key), e.g. `--keys gas=0x11,brake=0x1F`; nothing is
passed with the default keys. The launcher no longer passes `--no-gear-keys` / `--key-shift-up` / `--key-shift-down`
(the game still takes them).
`"Street Rod 2 Enhanced.exe" --print-command` prints the line the saved settings would run and exits.

Everything is remembered in `%APPDATA%\Street Rod 2 Enhanced\settings.ini` (`~/.config/street-rod-2-enhanced` on
Linux). Delete the file to go back to the defaults.

## Building

Built by the game's build beside `sr2-enhanced.exe` when wxWidgets 3.2 is found (MSYS2:
`mingw-w64-x86_64-wxwidgets3.2-msw`; Debian / Ubuntu: `libwxgtk3.2-dev`); `-DSR2E_LAUNCHER=ON` requires it, `OFF`
leaves it out. Standalone: `cmake -S launcher -B launcher/build -G Ninja`. On Windows the build copies the DLLs it
needs beside it (`../tools/copy_dlls.cmake`).

## Files

* `app.cpp`: the wxWidgets application and `--print-command`.
* `launcher.h`, `launcher.cpp`: the window (the main page, the Game settings pages, menus, Preferences) and the
  About box.
* `game.h`, `game.cpp`: the file checks, the options, the command line and starting the game.
* `keys.h`, `keys.cpp`: the rebindable actions, the keys that keep their job, key names, `--keys` and the "Press new
  key" prompt.
* `settings.h`, `settings.cpp`: `settings.ini`.
* `icon.h`, `icon.cpp`, `make_icon.py`, `app.rc`, `app.manifest`, `app.ico`, `version.h`: icon, visual styles, DPI
  awareness, version info.
* `CMakeLists.txt`: the build, standalone or from the main project.
