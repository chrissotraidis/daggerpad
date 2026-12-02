# iPad setup and controls

This is the canonical handoff for building DaggerPad, installing it on an iPad, preserving an existing installation, and using the current version 10 input layout.

## What DaggerPad requires

- macOS with Xcode. The current verified device build used Xcode 26.6.
- Unity Hub with Unity `2022.3.62f3` and iOS Build Support installed.
- An iPad running iPadOS 15 or later with Developer Mode enabled.
- An Apple ID selected as the Xcode development team.
- A legally obtained Daggerfall folder containing `ARENA2` and `FALL.EXE` at the same level.

DaggerPad does not include Bethesda game data. The Unity project, touch interface, and iPad platform code are in this repository; the classic game files stay local.

## Fresh setup

Clone and validate the source:

```bash
git clone https://github.com/chrissotraidis/daggerpad.git
cd daggerpad
bash scripts/prepare-game-data.sh "/path/to/DAGGER"
bash scripts/verify-source.sh "/path/to/DAGGER"
```

`prepare-game-data.sh` creates `Builds/TestData/daggerfall.zip`. The ZIP is ignored by Git and must not be committed or distributed.

Open the repository in Unity Hub with exactly `2022.3.62f3`. Let Unity finish its first import before building.

## Build and install on a physical iPad

1. Connect and trust the iPad, then enable Developer Mode if iPadOS requests it.
2. In Unity, choose **DaggerPad > Build > iPadOS Device**.
3. Open `Builds/iOS/Device/Unity-iPhone.xcodeproj`.
4. Select the `Unity-iPhone` target in Xcode.
5. Under **Signing & Capabilities**, enable automatic signing and select your development team.
6. Select the connected iPad as the run destination and press **Run**.
7. Make `Builds/TestData/daggerfall.zip` available through Files, iCloud Drive, AirDrop, or another local transfer.
8. In DaggerPad, tap **Import**, select the ZIP, finish the setup pages, and tap **Play**.

Imported data, settings, layouts, and saves are available in **Files > On My iPad > DaggerPad > DaggerfallUnity**.

### Updating an existing iPad installation

Build and run the same bundle identifier, `com.chrissotraidis.daggerpad`, over the installed app. Do not uninstall the app and do not use a clean-install command if its imported data or saves matter.

An in-place Xcode or `devicectl` install replaces the application bundle while retaining the app data container. Back up `DaggerfallUnity/Saves` through Files before any signing, bundle-identifier, or provisioning change.

The version 10 build was exported with Unity, signed by Xcode, installed over the existing physical-iPad app, and launched. The existing app container and all three save slots were retained. Built-in layouts migrate when gameplay initializes; user-created layouts remain untouched. Tapping a writable Daggerfall text field explicitly activates Unity's iPad keyboard bridge.

## Command-line device build

Unity export:

```bash
/Applications/Unity/Hub/Editor/2022.3.62f3/Unity.app/Contents/MacOS/Unity \
  -batchmode -quit \
  -projectPath "$PWD" \
  -buildTarget iOS \
  -executeMethod DaggerPad.Editor.DaggerPadIosBuild.BuildDevice \
  -daggerpadBuildPath "$PWD/Builds/iOS/Device" \
  -logFile "$PWD/Builds/iOS/unity-device.log"
```

Signed build, using values from Xcode's Devices and Simulators window and your Apple developer account:

```bash
xcodebuild \
  -project Builds/iOS/Device/Unity-iPhone.xcodeproj \
  -scheme Unity-iPhone \
  -configuration Debug \
  -sdk iphoneos \
  -destination 'id=YOUR_XCODE_DEVICE_ID' \
  -derivedDataPath Builds/iOS/DeviceDerivedData \
  -allowProvisioningUpdates \
  DEVELOPMENT_TEAM=YOUR_TEAM_ID \
  CODE_SIGN_STYLE=Automatic \
  build
```

Install the resulting app without uninstalling the existing copy:

```bash
xcrun devicectl device install app \
  --device YOUR_COREDEVICE_ID \
  Builds/iOS/DeviceDerivedData/Build/Products/Debug-iphoneos/DaggerPad.app
```

## Version 10 touch layout

The built-in `simplified-layout` is the default iPad layout. It uses two simultaneous screen-half surfaces rather than a permanent pair of sticks.

| Surface or control | Behavior |
| --- | --- |
| Left half | Touch and drag to move. A floating ring appears at the initial touch point. Its version 6 artwork is 40 percent smaller than version 5 while retaining the same logical movement radius and sensitivity. |
| Right half | Touch and drag to look. The surface is invisible so the game remains readable. |
| Right-side double tap | Uses, opens, activates, or takes the object under the crosshair. A single tap does not activate anything. |
| Use | Explicit alternative to the right-side double tap. |
| Mount / Dismount | Mounts an owned horse or cart while outdoors, or immediately returns to foot when already riding. It does not open the transport selection window. Daggerfall stores the transport off-screen when dismounted; a message explains that Mount recalls it. |
| Attack | If the weapon is sheathed, the first tap readies it and explains that the next tap attacks. With a ready weapon, the button attacks. Version 9 enlarges its target without moving its center. |
| Jump | Jumps using Daggerfall's normal `Jump` action. The button sits immediately left of Attack. |
| Draw / Sheathe | Toggles the equipped weapon's ready state. |
| Pointer / Look / Enter | Switches between Pointer mode and captured Look mode. During gameplay the label names the next action; in dialogs it reads `ENTER`. |
| More / Close | Opens or closes the secondary-action tray below Daggerfall's native status bars. |
| Inventory | Opens the backpack/inventory window. |
| Pause / Back | Pauses during gameplay and closes or backs out of Daggerfall windows. |
| Edit / Done | Opens or closes the on-screen control editor. Any open More tray closes first. |

Hold a visible control for about half a second to show its name in the HUD, away from the finger covering the button. Automap reports `LOCAL MAP`, which distinguishes it from the travel map, and a first-run hint explains that controls can be held for their names.

In Daggerfall's classic menus, drag one finger vertically over a list to scroll it. This uses the same component path as a mouse wheel and works in conversation topics and responses, inventory-style lists, spell lists, journals, and other windows that already support wheel scrolling.

### More tray

More contains automap, rest, quick save, quick load, status, travel, logbook, notebook, switch hand, magic item, and run/walk. It is a compact three-column tray below the health and status region and starts closed. Run reads `RUN OFF` or `RUN ON`; its icon also highlights while the toggle is enabled.

### Editing and presets

Tap the bottom `EDIT` control to open **On-Screen Control Options**. The editor can move, resize, enable, disable, and remap controls. Tap `DONE` again, tap empty space after deselecting a control, or press Escape to leave.

The bundled presets are:

- `simplified-layout`: standard version 10 iPad controls.
- `gesture-layout`: gesture combat without a redundant Attack button.
- `accessibility-layout`: enlarged controls and full opacity.

Built-in presets migrate forward by version. User-created layouts are preserved. If an older custom layout still shows the phone-style wall of controls, select `simplified-layout` in the editor rather than deleting the custom file.

Use **Reset All Button Positions** to restore the selected preset's placement and **Reset All Button Mappings** to restore its actions. These commands affect the selected layout, so export a custom layout first if it needs to be preserved exactly.

## Keyboard and trackpad

| Input | Default behavior |
| --- | --- |
| `W`, `A`, `S`, `D` | Move at the iPad-tuned keyboard scale. Touch, keyboard, and controller movement are arbitrated so sources do not add together. |
| Trackpad or mouse motion | Relative look during captured Look mode. |
| Enter | Toggle Pointer mode and Look mode. |
| Primary, secondary, middle click | Feed Daggerfall's normal mouse actions and menus. |
| `Shift` | Run while held. |
| `Space` | Jump. |
| `C` | Crouch. |
| `M` | Automap. |
| `I` | Status. |
| `Z` | Ready or sheathe weapon. |
| Escape | Pause, close, or back. |

Daggerfall's bindings remain configurable. Trackpad pointer lock is requested only during active gameplay, not while Daggerfall menus are open.

## Verification and current limits

Before handing off a build, run:

```bash
bash scripts/verify-source.sh "/path/to/DAGGER"
bash scripts/verify-xcode-export.sh Builds/iOS/Device
```

The version 10 source compiled in Unity, passed the Xcode export checks, produced a strictly verified signed arm64 physical-device build, installed in place, and launched. Device read-back confirmed that `SAVE0`, `SAVE1`, and `SAVE2` retained their prior timestamps. The built-in preset migration and visual behavior initialize after entering gameplay and remain part of the hands-on checks below.

Physical touch feel cannot be closed by source or build verification alone. The remaining acceptance pass is:

1. Move and look simultaneously for at least 30 seconds.
2. Repeat with `WASD` plus right-thumb look.
3. Dismount and remount the showcase horse, confirming the stored-horse message and `MOUNT` / `DISMOUNT` label changes.
4. Swipe vertically through both conversation columns and at least one inventory-style list.
5. Toggle Run in More and confirm both the text and highlight change.
6. Confirm Pointer / Look alternates with the next action, More changes to Close, Pause changes to Back in windows, and Edit changes to Done.
7. Double-tap a door, lever, or lootable object and confirm it activates exactly once.
8. Open More, save the game, and confirm neither interface covers the other.
9. Enter and exit control editing with More open.
10. Disconnect the physical keyboard, tap a Daggerfall text-entry prompt, and confirm the iPad software keyboard opens and accepts text.
11. Compare walk, run, touch, and keyboard travel over the same timed route.
12. Complete the longer frame-pacing, thermal, battery, memory, and suspension-recovery passes in `docs/TESTING.md`.

The complete physical-input history and screenshot audits are in `docs/PHYSICAL_IPAD_INPUT_REVIEW_2026-07-19.md`.

## Controls overview from the README

This overview sat in the README until December 2026.

DaggerPad's standard version 10 iPad layout keeps the game view readable while
placing essential actions within thumb reach:

- **Left half:** touch and drag to move from a floating origin.
- **Right half:** touch and drag to look; double-tap to use, open, or take the
  object under the crosshair.
- **Actions:** Use, Mount / Dismount, Attack, Jump, and Draw / Sheathe sit near
  the right thumb.
- **Commands:** Pointer / Look, More / Close, Inventory, Pause / Back, and
  Edit / Done remain in the bottom strip and describe their current action.
- **More:** opens automap, rest, quick save/load, status, travel, journals,
  hand switch, magic items, and a visible Run on/off toggle.
- **Classic lists:** swipe vertically with one finger to scroll conversations,
  inventory-style lists, spell lists, and journals that support mouse-wheel
  input.
- **Customize:** use Edit to move, resize, enable, disable, or remap controls.
  Built-in layouts migrate forward while custom layouts are preserved.

| Surface or control | Gameplay behavior |
|---|---|
| Left half | Move in any direction; touch, keyboard, and controller movement are arbitrated rather than added together. |
| Right half | Look without a permanent on-screen stick. |
| Right-side double tap | Use, activate, open, or take the object under the crosshair. |
| Use | Explicit alternative to the right-side double tap. |
| Mount / Dismount | Mount an owned horse or cart outdoors, or return to foot. |
| Attack | Ready a sheathed weapon on the first tap, then attack. |
| Jump | Trigger Daggerfall's standard Jump action. |
| Pointer / Look / Enter | Switch pointer modes during gameplay; the label shows the next action and changes to Enter in dialogs. |
| More / Close | Open or close the compact secondary-action tray. |
| Pause / Back | Pause gameplay or close the current Daggerfall window. |
| Edit / Done | Open or close the layout editor after closing any open utility tray. |

Hold a visible control briefly to show its name in the HUD, away from the
finger covering the button. Automap is identified as `LOCAL MAP` to distinguish
it from the travel map. The bundled `simplified-layout`, `gesture-layout`,
and `accessibility-layout` presets cover the standard, gesture-combat, and
larger-control starting points.

The current layout, reset behavior, keyboard and trackpad mappings, and
physical retest list are documented in
[`docs/IPAD_SETUP_AND_CONTROLS.md`](IPAD_SETUP_AND_CONTROLS.md).

<details>
<summary><strong>Show keyboard, trackpad, and mouse shortcuts</strong></summary>

| Input | Default behavior |
|---|---|
| `W`, `A`, `S`, `D` | Move at the iPad-tuned keyboard scale |
| Trackpad or mouse motion | Look during captured Look mode |
| Enter | Toggle Pointer mode and Look mode |
| Primary, secondary, middle click | Feed Daggerfall's normal mouse actions and menus |
| `Shift` | Run while held |
| `Space` | Jump |
| `C` | Crouch |
| `M` | Open the automap |
| `I` | Show status |
| `Z` | Ready or sheathe the weapon |
| Escape | Pause, close, or go back |

Daggerfall's normal bindings remain configurable. Pointer lock is requested
only during active gameplay, not while classic menus are open.
</details>
