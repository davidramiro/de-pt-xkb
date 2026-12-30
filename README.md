# de-pt-xkb

`de-pt-xkb` adds Portuguese characters to the German keyboard layout in KDE Plasma on Wayland. It uses a layout for `libxkbcommon`.

## Bindings

| Keys | Character |
| --- | --- |
| AltGr+C | ç |
| Shift+AltGr+C | Ç |
| AltGr+A | ã |
| Shift+AltGr+A | Ã |
| AltGr+O | õ |
| Shift+AltGr+O | Õ |

## Install

Run these commands from the repository directory.

**CAUTION:** If `~/.config/xkb/rules/evdev.xml` exists, keep its entries and add the layout entry from this repository. A replacement deletes the other entries from the keyboard layout list.

1. Create the XKB directories:

   ```sh
   mkdir -p ~/.config/xkb/symbols ~/.config/xkb/rules
   ```

2. Copy the layout file:

   ```sh
   cp xkb/symbols/de-pt ~/.config/xkb/symbols/de-pt
   ```

3. Copy the layout list entry:

   ```sh
   cp xkb/rules/evdev.xml ~/.config/xkb/rules/evdev.xml
   ```

4. Log out and log in.

5. Select the layout:

   - In System Settings, open `Keyboard`, then `Layouts`. Add `German (Portuguese keys)`. Move the new layout to the first position. Remove the old `German` layout if you do not use it.
