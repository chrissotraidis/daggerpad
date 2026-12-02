# DaggerPad

<p align="center">
  <img src="Assets/Brand/DaggerPadAppIcon.png" width="128" height="128" alt="DaggerPad app icon">
</p>

<p align="center">
  <img alt="iPadOS 15+" src="https://img.shields.io/badge/iPadOS-15%2B-0A84FF?logo=apple">
  <img alt="Metal renderer" src="https://img.shields.io/badge/renderer-Metal-5E5CE6">
  <img alt="Daggerfall Unity engine" src="https://img.shields.io/badge/engine-Daggerfall%20Unity-FF9F0A">
  <img alt="Preview" src="https://img.shields.io/badge/status-preview-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="DaggerPad setup in PadMint" src="https://img.shields.io/badge/PadMint-guided%20setup-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the DaggerPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**The Elder Scrolls II: Daggerfall on iPad, through Daggerfall Unity, with Metal rendering and touch-first controls.**
DaggerPad brings a landscape touch interface for movement, looking, combat,
conversations, inventory and the original game's dense UI, plus keyboard,
trackpad, mouse and controller support and Files-based setup. Supply your own
classic Daggerfall files.

DaggerPad brings [Daggerfall Unity](https://github.com/Interkarma/daggerfall-unity)
to iPadOS as a native app. The mobile baseline comes from
[Vwing's Daggerfall Unity Android fork](https://github.com/Vwing/daggerfall-unity-android),
with iPadOS integration, native pointer input, Files import, lifecycle handling
and DaggerPad's touch layouts maintained in this repository. It contains no
Daggerfall files, Bethesda game data or prepared playable archive. See
[screenshots from a physical iPad](docs/SCREENSHOTS.md).

> [!NOTE]
> **AI disclosure:** DaggerPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns DaggerPad's workflow, not the authorship of its upstream projects.

<a id="get-started"></a>
## Get DaggerPad

The app contains no game data, so no build step is needed. You need an iPad on
iPadOS 15 or later and your own legally obtained Daggerfall folder containing
`ARENA2` and `FALL.EXE`.

1. Download `DaggerPad-0.1.0-preview.2-unsigned.ipa` from the
   [latest preview](https://github.com/chrissotraidis/daggerpad/releases/tag/v0.1.0-preview.2).
2. Install it with AltStore Classic, SideStore or Sideloadly, signed with your
   own Apple ID. The IPA is unsigned and won't install until it is re-signed.
3. Make a ZIP named `daggerfall.zip` that contains your Daggerfall folder with
   both `ARENA2` and `FALL.EXE` (a ZIP of `ARENA2` alone is rejected). On a
   Mac with this repository, `bash scripts/prepare-game-data.sh "/path/to/your/DAGGER"`
   checks the folder and writes `Builds/TestData/daggerfall.zip`.
4. Put the ZIP in Files (iCloud Drive, AirDrop or another local transfer). Open
   DaggerPad, tap **Import**, select `daggerfall.zip`, let DaggerPad extract and
   check the files, then complete setup and tap **Play**.

DaggerPad never downloads game data. Imported files, settings, mods and saves
stay visible at **Files → On My iPad → DaggerPad → DaggerfallUnity**.

**Updating:** install over the existing app with the same Apple ID, and your
imported files and saves stay. Uninstalling deletes the app's data.

Controls, layouts and keyboard shortcuts are covered in
[iPad setup and controls](docs/IPAD_SETUP_AND_CONTROLS.md).

## Current status

DaggerPad 0.1.0 preview 2 is the current release. The game now sizes its
picture and touch input from its own window in Split View, Stage Manager and on
an external display such as a TV. While a controller is connected, the touch
controls step aside, leaving **PAUSE** and **MORE**, which reads **SHOW** to
bring them back. These changes haven't been tried on an external display or with
a physical controller yet.

The version 10 build has been signed, installed over an existing copy and
played on a 12.9-inch M2 iPad Pro, with all three save slots kept. Character
creation, Privateer's Hold, pause, inventory, automap, named saves, loading and
autosave recovery have been exercised. Preview 1's unsigned IPA was re-signed,
installed in place and launched on the same iPad with its saves matching
byte for byte.

Still open: software-keyboard text entry without an attached keyboard,
physical controller mappings, sustained performance, thermals, battery use,
memory, interruption recovery and a desktop-to-iPad save round trip. There is
no App Store or TestFlight build.

See [project status](docs/STATUS.md) and [testing](docs/TESTING.md).

## Frequently asked questions

<details>
<summary><strong>Does this repository include Daggerfall?</strong></summary>

No. You must provide your own legally obtained classic Daggerfall folder. Do
not open issues requesting game data or download links.

</details>

<details>
<summary><strong>Is this an emulator?</strong></summary>

No. DaggerPad is a native Daggerfall Unity integration. It is not a DOS
emulator or a general Elder Scrolls launcher, and it plays only Daggerfall.

</details>

<details>
<summary><strong>How do the touch controls work?</strong></summary>

Touch and drag on the left half to move and on the right half to look.
Double-tap the right half to use, open or take the object under the crosshair.
Use, Mount, Attack, Jump and Draw sit near the right thumb, and **More** opens
the automap, rest, quick save and load, travel, journals and a Run toggle.
Swipe vertically to scroll conversations, inventory and journals. See the
[control guide](docs/IPAD_SETUP_AND_CONTROLS.md#version-10-touch-layout).

</details>

<details>
<summary><strong>Can I customize the touch controls?</strong></summary>

Yes. Open Edit to move, resize, hide, enable or remap controls. DaggerPad ships
standard, gesture-combat and accessibility presets and keeps your own layouts
when built-in presets are updated.

</details>

<details>
<summary><strong>Does it support a keyboard, trackpad, mouse, or controller?</strong></summary>

Keyboard movement and shortcuts are included. Mouse and trackpad input use a
native `GCMouse` bridge with gameplay-only pointer lock. Daggerfall Unity's
controller path is also present, but physical controller mappings and accessory
feel still need model-specific testing. See the
[keyboard and trackpad mappings](docs/IPAD_SETUP_AND_CONTROLS.md#keyboard-and-trackpad).

</details>

<details>
<summary><strong>Do Daggerfall Unity mods work?</strong></summary>

Asset-only mods can work when rebuilt for the iOS Unity target. Runtime C# mods
and precompiled managed mod assemblies are incompatible with the IL2CPP build.

</details>

<details>
<summary><strong>Is this an App Store or TestFlight release?</strong></summary>

No. App Store, TestFlight and public sideload distribution require separate
signing, packaging, testing and rights review. None has been announced.

</details>

## Report a problem

Use [GitHub Issues](https://github.com/chrissotraidis/daggerpad/issues) for
gameplay or platform problems. Include the DaggerPad version or commit, iPad
model, iPadOS version and exact reproduction steps.

Never attach or request game data, prepared archives, saves containing
copyrighted material, or signing material.

## Build and contribute

Development uses a Mac with Xcode, Unity Hub with Unity `2022.3.62f3` and iOS
Build Support, and an Apple ID for development signing. From a clone, prepare
your game data and check the source:

```sh
bash scripts/prepare-game-data.sh "/path/to/your/DAGGER"
bash scripts/verify-source.sh "/path/to/your/DAGGER"
```

Then open the folder in Unity Hub and choose **DaggerPad → Build → iPadOS
Device**. Prepared ZIPs, game files and saves stay in ignored folders.

[Build and installation](BUILDING.md) · [iPad setup and controls](docs/IPAD_SETUP_AND_CONTROLS.md) ·
[Product requirements](docs/DAGGERPAD_PRD.md) · [Release notes](docs/releases/)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for DaggerPad and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup and installing, share how it runs on your device, and
hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/daggerpad/issues)
with your device, its OS version and the steps that led to it.

## License

Daggerfall Unity and the Vwing mobile fork are MIT-licensed. This repository
carries the Daggerfall Workshop MIT license in [LICENSE](LICENSE), while bundled
third-party components retain their own notices under
[Assets/Licenses/](Assets/Licenses/) and in
[third-party notices](THIRD_PARTY_NOTICES.md). The license does not grant rights
to Bethesda's classic game files, names, or trademarks. Those game files are not
bundled with DaggerPad.

This project builds on Daggerfall Unity, Vwing's mobile work, Unity, Native
File Picker, and their contributors. All projects, copyrights, and trademarks
belong to their respective owners.

<a id="legal-and-acknowledgements"></a>
## Legal

DaggerPad is an unofficial community project and is not affiliated with or
endorsed by Bethesda Softworks, ZeniMax Media, Unity Technologies, Daggerfall
Workshop, or the Vwing project. It does not provide the game, game downloads,
or prepared playable data.
