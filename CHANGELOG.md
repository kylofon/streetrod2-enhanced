# Changelog

## 0.2.0 (2026-11-30)
- Key bindings: the launcher's Game settings > Key bindings (in place of "Keys and gamepad") changes the driving
  keys (gas, brake, steer, shift, shift up / down) and the music and sound keys: click a key, press the new one;
  Default / Apply / Cancel; saved in the launcher's settings and passed with `--keys` (also with `--classic`). The
  driving keys change only while driving; Esc, Alt+Enter, the mouse and the pointer keys of the garage and menus keep
  their job. The shift up / down choices and the "Gear keys in races" box are now part of it (v0.1.0 settings are
  taken over); `--key-shift-up` / `--key-shift-down` set the same bindings. Without `--keys` the game is as before.
- Launcher layout: the window shows only the game files and Play; Options, Graphics (window, picture and video),
  Sound and Key bindings are pages of the Game settings menu, each with Apply / Cancel (Esc), all as wide as the main
  page. The game's command line is unchanged.

## 0.1.0 (2026-11-18)
- First release, built on the Street Rod 2 SDL3 port v0.1.0.
- Enhanced races (town, street drag, drag strip, Mulholland, Aqueduct): high resolution, anti-aliasing, smooth
  motion, draw distance up to 120 segments, haze, enhanced mirror.
- `--aspect`, `--integer-scale`; gamepad; configurable gear keys.
- Launcher `Street Rod 2 Enhanced.exe`.
- `--classic`: the faithful port, unchanged.
