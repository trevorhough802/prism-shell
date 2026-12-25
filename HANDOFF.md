# Handoff: finish on the Windows PC

Prism is a native Windows 11 shell layer in Rust: it draws the wallpaper, bar,
launcher, tray and quick settings over a hidden Explorer. It does not inject into
Explorer or depend on Wallpaper Engine, Rainmeter or Windhawk.

This file was written in a cloud session that had no access to the source. The
code is on the PC, in `prism` and `prism-demo`. Check the details below against
the code and `prism\README.md`.

## 1. Upload the code

1. Clone this repo next to the existing `prism` and `prism-demo` folders.
2. Copy both folders into the clone. Copy, don't move: the originals are the only
   other copy. Skip `target` and any nested `.git`.
3. Look through what will be committed for secrets, personal data and local paths.
   Check that `prism/dist/themes` and `Cargo.lock` are included.
4. Commit and push to `main`, before running the desktop test.

## 2. Desktop test

The latest round is built and its unit tests pass, but it has never run on the
real desktop. The test takes about a minute, briefly hides the taskbar and
simulates key presses. Fullscreen apps must be closed first. Tell the user before
starting, so they can stop typing.

- [ ] Windows key opens and closes the launcher
- [ ] Tray icons keep their order across restarts
- [ ] Force-closing Prism with the taskbar hidden brings the Windows taskbar back
- [ ] The developer switch that splits one screen into two fake monitors gives
      each its own wallpaper, bar and launcher
- [ ] "Start Prism at sign-in" works (test separately, then turn it back off)
- [ ] The normal Windows taskbar is back at the end

Don't turn Bluetooth off: it would disconnect the user's devices.

Fix what fails, then commit and push. Record results here, including anything
that was skipped.

## Known limits and untested areas

- The Windows key does nothing while an administrator app is in focus.
- Wi-Fi shows "Not available" on this PC.
- Brightness did not respond; the monitor may need DDC/CI enabled in its menu.
- Untested: Wi-Fi and Bluetooth switches, battery display, fullscreen games, a
  real second monitor, mixed scaling.
- The program is unsigned, so antivirus may warn.
- "Prism" is already the name of another app, so it needs a new name before
  it is shared.
