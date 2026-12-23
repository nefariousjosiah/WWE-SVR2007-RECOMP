# WWE SmackDown vs. Raw 2007 — native PC, Linux & Steam Deck

The Xbox 360 version of **WWE SmackDown vs. Raw 2007**, recompiled to run natively on Windows, Linux
and the Steam Deck: no emulator, **60 fps**, up to **8K**.

**The goal is simple: bring the game back so people can play it again, natively on PC at 60 fps.**
It's the same game you remember, with no roster changes or reworked gameplay: only what it needs to
run well on today's hardware. Mods are up to you ([Mods](#mods)).

> **You need your own copy of the game.** It runs from a disc image (`.iso`) of your own SvR 2007
> disc. None of the disc's files are in this project or its downloads, and it does not condone
> piracy: please buy the game.
>
> **Version 3.2, still updated.** Run into a problem?
> [Open an issue](https://github.com/nefariousjosiah/WWE-SVR2007-RECOMP/issues) with `game.log` from
> the game's folder, your graphics card and a screenshot.

## Showcase

<p align="center">
  <img src="docs/showcase/kurt-entrance.gif" width="32%" alt="Kurt Angle's entrance pyro">
  <img src="docs/showcase/fu.gif" width="32%" alt="John Cena lifts the Big Show for the FU">
  <img src="docs/showcase/ladder-finisher.gif" width="32%" alt="Edge's finisher at the top of the ladder in Money in the Bank sends Cena to the floor">
  <img src="docs/showcase/ladder-rey.gif" width="32%" alt="Edge throws Rey Mysterio off the top of the ladder">
  <img src="docs/showcase/tombstone.gif" width="32%" alt="The Undertaker's Tombstone on Triple H in a steel cage">
  <img src="docs/showcase/pedigree.gif" width="32%" alt="Triple H's Pedigree on the Big Show">
  <img src="docs/showcase/tyre.gif" width="32%" alt="Kurt Angle and Triple H fight over the tyres in a parking lot brawl">
  <img src="docs/showcase/edge-entrance.gif" width="32%" alt="Edge walks out of his entrance pyro">
  <img src="docs/showcase/ko.gif" width="32%" alt="Kurt Angle wins the parking lot brawl by KO">
</p>

## Features

- **Native, not emulated:** the game's own code is recompiled for PC and drawn by a native renderer,
  Direct3D 12 on Windows and Vulkan on Linux and the Steam Deck.
- **60 fps, entrances and matches included:** the game normally drops to 30 for them; here it stays
  in its own 60 fps mode, so everything plays at the right speed. Cutscene subtitles stay in sync.
- **480p up to 8K:** Auto picks 1440p on 1080p and 1440p screens, 4K on 4K screens and 720p on the
  Steam Deck and built-in laptop graphics; 480p helps weak graphics cards. The console's background
  blur (depth of field) is off for a sharp image; it's a setting.
- **Widescreen:** 16:10, 21:9 and 32:9 screen shapes fill the whole screen, menus
  included, with nothing stretched.
- **Made for the Steam Deck:** 60 fps in entrances and matches; the arena screens' videos are decoded
  on their own thread so the busiest entrances stay smooth.
- **Faster loading:** loading screens move quicker (the console paced its loading to the screen).
- **Name your superstar with a controller:** an on-screen keyboard (the game only offered the Xbox's
  own), and the Create-a-Superstar photo works.
- **Mods** ([Mods](#mods)): extract them into the `mods` folder and switch them on or off in the
  game. A mod with its own save never touches yours.
- **Saves just work:** no more "storage device has been removed".
- **Play in English or Italiano:** the disc has the game's text in Italian too, but the game only
  ever showed English.
- **Unlock everything if you like:** every superstar, arena, attire, move and other Shop item, as if
  bought in the Shop.
- **Updates from inside the game,** only when you choose to; your saves are kept and backed up.
- **Controllers:** Xbox, PlayStation, Switch Pro and the Steam Deck's own.
- **Keyboard and mouse:** pick your own keys in the game, two for each button (mouse buttons too),
  and play with the mouse as the right stick if you like: **F1** > **Controls**.
- **Button prompts that match what you play with:** PlayStation buttons (the port's own PS3-style
  drawings) for a DualShock or DualSense, your own keys for the keyboard and mouse, Xbox buttons
  otherwise: in the menus, loading tips and match prompts (finishers, reversals and the rest).
  They switch as soon as you pick up the other one, or you can choose them in **Controls**.
- **Skip the intros if you like:** they play as on the console by default; **Intros** > **Skip to
  title screen** starts the game at Press START.

<p align="center">
  <img src="docs/settings-menu.png" width="420" alt="The in-game settings menu (F1, or Back + Start on a controller)">
</p>

## Recent updates

<p align="center">
  <img src="docs/mods/wrestlemania-22-cm-punk.jpg" width="49%" alt="With a mod: Shane McMahon vs. CM Punk at WrestleMania 22">
  <img src="docs/mods/cm-punk-match.jpg" width="49%" alt="With a mod: CM Punk in a match with Shane McMahon">
</p>

<p align="center">
  <img src="docs/screenshots/ultrawide-21x9.jpg" width="80%" alt="SvR 2007 filling a 21:9 ultrawide screen">
</p>

- **v3.2:** **Mods:** a `mods` folder, and a Mods page (**F5**) to switch each one on or off
  ([Mods](#mods)).
- **v3.1:** Much lower CPU use, in the menus, entrances and matches. The settings menu's help text is
  easier to read.
- **v3.0.1:** The settings menu's help text is easier to read.
- **v3.0:** PlayStation and keyboard button prompts in the menus, loading tips and matches; a new
  **Controls** page where you set your own keys; the intros can be skipped.
- **v2.2.2:** Entrances stay in sync with their music, and no more freezes at high resolutions.
- **v2.2 – v2.2.1:** 16:10, 21:9 and 32:9 screen shapes that fill the whole game: matches, menus,
  the title and loading screens.
- **v2.1:** **Unlock everything** in one setting.
- **v2.0 – v2.0.1:** Any resolution from 480p up to 8K, a **Background blur** setting, and Shift,
  Ctrl and Alt work as keyboard buttons.
- **v1.0.1:** No more ghosting in the videos.

Every release and what changed:
[Releases](https://github.com/nefariousjosiah/WWE-SVR2007-RECOMP/releases).

## Windows: install and play

1. Download **`SVR2007-NATIVE.zip`** from
   [Releases](https://github.com/nefariousjosiah/WWE-SVR2007-RECOMP/releases) (under *Assets*, not
   *Source code*).
2. Extract it to a folder of its own, for example `C:\Games\SVR2007-NATIVE` (not inside
   `Program Files`).
3. Copy your `.iso` into that folder, next to `svr2007.exe`.
4. Run **`svr2007.exe`**. If Windows warns, click *More info* > *Run anyway* (the program isn't
   code-signed).

**In game:** **F1** (or **Back + Start** on a controller, **Share + Options** on PlayStation) opens
the settings menu, **F2** shows or hides the FPS counter and **F5** opens the Mods page. Your saves
are in the `userdata` folder: back it up to keep your career and created superstars.

You need Windows 10 or 11 (64-bit), a graphics card with Direct3D 12 or Vulkan (AMD, NVIDIA or
Intel, with a recent driver) and the USA / Europe release of the game (title ID `545107E0`, media
ID `31981C72`, about 7.8 GB).

<details>
<summary><b>Settings, controllers and keyboard</b></summary>

- **The settings menu:** **Mods**, resolution (Auto, 480p, 720p, 1080p, 1440p, 4K, 8K), graphics API (Auto,
  Direct3D 12, Vulkan), fullscreen or window, 60 or 30 fps, **Screen shape**, **Background blur**,
  FPS counter, sound, **Language**, **Unlock everything**, **Intros**, **Controls** (button
  prompts, keyboard, controllers, keys and mouse), CPU priority and updates. Saved in
  `svr2007.toml`.
- **Language:** the game's text and menus in English or Italiano (the commentary is English only;
  the SvR 2007 disc has no other translations). Pick one and press A twice to restart straight into
  it.
- **Naming a superstar:** the on-screen keyboard works with a controller (A types, B deletes, X adds
  a space, Y switches case, Start finishes, Back cancels) or with your PC's keyboard.
- **Unlock everything:** every superstar, arena, attire, move and other Shop item is available, as if
  bought in the Shop. Best treated as permanent: switching it off brings back your own progress,
  but rewards you earn while it's on are not saved.
- **Screen shape:** 16:10 (Steam Deck, many laptops), 21:9 and 32:9 (ultrawide).
  The whole game fills the screen: matches, entrances and cutscenes show more of the arena, nothing
  stretched; menu backgrounds reach the edges while text and panels keep their shape.
- **Controls:** **Button prompts** (Auto shows the buttons of what you played with last; or always
  Xbox, PlayStation or Keyboard), **Keyboard controls** (On or Off), **Controllers** (Separate
  players or All on player 1) and **Keyboard & mouse setup**.
- **Intros:** **On (original)** by default; **Skip to title screen** skips the legal screen's wait
  and the logo and opening movies, and starts at Press START. Applies the next time you start the
  game.
- **Controllers:** plug yours in before starting; each controller is its own player. Playing alone
  and the game says player 2 is disconnected, or your controller stops responding? A controller that
  reconnects, or shows up twice through Steam Input / DS4Windows / DSX, can become player 2: set
  **Controls** > **Controllers** to **All on player 1**.
- **Disc image somewhere else?** If there's no `.iso` in the folder, the game asks for one the first
  time and remembers it.
- **Keyboard and mouse:** **Keyboard controls** are on from the start (**F1** > **Controls**). Set
  your keys in **Controls** > **Keyboard & mouse setup**, with the mouse, the keyboard or a
  controller: two keys for each controller button, mouse buttons too, and the mouse as the right
  stick with its sensitivity. Picking a key another button uses swaps the two, F1 and the other
  hotkeys can't be bound, and **Reset to defaults** puts everything back. The game's button prompts
  show your keys. The default layout:

| Controller | Keyboard | | Controller | Keyboard |
|---|---|---|---|---|
| A | Space / ; | | Left stick | W A S D |
| B | Backspace / ' | | Right stick | Arrow keys |
| X | L | | D-pad | Shift + arrow keys |
| Y | P | | LB / RB | 1 / 3 |
| Start | Enter / X | | LT / RT | Q / E (or I / O) |
| Back | Tab / Z | | Stick presses | F / K |

Shift, Ctrl and Alt work as buttons too (for example Shift to run). A key bound on its own like
that is no longer a modifier, so if you bind Shift, give the D-pad other keys.

</details>

## Linux and Steam Deck (Proton): install and play

The Windows release runs through Proton, Steam's compatibility layer: 720p at 60 fps on the Deck.

1. In **Desktop Mode**, download `SVR2007-NATIVE.zip`, extract it to a folder of its own (for example
   `/home/deck/Games/SVR2007-NATIVE`) and copy your `.iso` next to `svr2007.exe`.
2. In Steam: *Games* > *Add a Non-Steam Game to My Library...* > *Browse...*, set the file type to
   *All files* and pick `svr2007.exe`.
3. Right-click it > *Properties...* > *Compatibility*, tick *Force the use of a specific Steam Play
   compatibility tool* and choose **Proton Experimental**.
4. Back in **Game Mode**, start it from *Library* > *Non-Steam*.

<details>
<summary><b>More for the Steam Deck and Linux</b></summary>

- **Copying from your PC:** a USB stick must be **exFAT or NTFS** (the disc image is bigger than
  FAT32's 4 GB limit). A microSD card works too.
- **Other Linux PCs:** the same steps in Steam's desktop client, with up-to-date Vulkan drivers.
- **The first start** takes a little longer while Proton sets itself up.
- **Settings:** press **View + Menu** together. To use a back button instead: the game's
  *Controller settings* > *Edit Layout* > *Back Grip Buttons* > **L4** > *Keyboard* > **F1**.
- **Black bars:** the game is 16:9 and the Deck's screen 16:10; *Screen shape* > *16:10* in the
  settings menu fills it without stretching, *Stretch to fill* by stretching.
- **Quit** with the Steam button > *Exit game*. You can rename the shortcut (*WWE SmackDown vs. Raw
  2007*) and set its artwork in its properties.

</details>

## Updating

Open the settings menu, go to **Update** and press **A** to see what's new, **A** again to install,
then **Restart now**. Your `userdata` (saves, profiles, created superstars), settings, mods and disc
image are kept, and your saves (the mods' own too) are also copied to `save_backups` first; if anything goes wrong, the version
you had is put back. **Check for updates: Off** keeps the game offline (the check only asks GitHub
for the latest release).

## Mods

Mods swap some of the game's files for their own: superstars, attires, entrance videos, menus.
Extract them into the `mods` folder next to `svr2007.exe` and they're in the game, and you switch
each one on or off from inside the game. Your disc image is never changed. No mods come with this
download: you get them from the people who make them.

<p align="center">
  <img src="docs/mods/wrestlemania-22-cm-punk.jpg" width="49%" alt="Shane McMahon vs. CM Punk at WrestleMania 22">
  <img src="docs/mods/wrestlemania-22-coachman.jpg" width="49%" alt="Shane McMahon vs. Jonathan Coachman at WrestleMania 22">
  <img src="docs/mods/cm-punk-match.jpg" width="49%" alt="CM Punk in a match with Shane McMahon">
</p>

*Pictures: SVR 2007 Ultimate Edition V2.0 by Kodeine, running in the port.*

### Adding a mod

1. Open the **`mods`** folder next to `svr2007.exe` (in the game: **F5** > **Open mods folder**).
2. **Extract the mod into a folder of its own in `mods`** with [7-Zip](https://www.7-zip.org) or
   Windows. It doesn't matter how deep the game's folders (`pac`, `movies`, `music`) are inside it.
3. **Start the game.** The corner shows how many mods are on.
4. If the mod comes with a save, choose **Yes** when the game asks about a storage device: that loads
   the mod's save. New superstars are often kept in it, so without it they don't show up.

On the Steam Deck, extract the mod in Desktop Mode, then go back to Game Mode.

### Playing with or without a mod

- **F5**, or **Mods** at the top of the settings menu (**F1**, **Back + Start**, **Share + Options**
  on PlayStation), lists every mod with **On** or **Off**. Switch one, then **Restart now**.
- **To play the original game,** switch the mod **Off** and restart: everything is as you left it.
- **A mod with a save gets saves of its own,** in `userdata-mods\<mod name>`. Your saves in `userdata`
  are not opened, changed or replaced while the mod is on.
- **Updates leave all of it alone,** and back up your saves and the mods' saves first.

<details>
<summary><b>Which mods work</b></summary>

- **Mods made of game files for the Xbox 360 version** are the ones this is for: their files replace
  the game's files with the same path (`pac\ch\ch12.pac`) or name, and new files are added. The game's
  `.arc` tables are rebuilt to match, so a mod's own aren't needed.
- **Changes to the game's program** (`default.xex`) can't apply, because the program is recompiled
  into `svr2007.exe`. The Mods page says when a mod has one; the rest of the mod still works.
- **Mods for the PlayStation 2 or PSP version** don't work: their files are different.
- **Several mods at once:** they load in alphabetical order; when two replace the same file, the later
  one wins. Only one mod's save is used at a time.
- **Arenas made for a different SmackDown game** are left out, since they would crash the game.

</details>

| What you see | What to do |
|---|---|
| **Can't use**: "it's still packed" | The `.rar`, `.7z` or `.zip` is in `mods` as downloaded: extract it there, then delete the archive. |
| The mod isn't on the Mods page | It needs a folder of its own inside `mods`; loose files aren't used. |
| New superstars are missing | Choose **Yes** at the storage device question, so the mod's save loads. |
| Something in a mod doesn't work | [Open an issue](https://github.com/nefariousjosiah/WWE-SVR2007-RECOMP/issues) with the mod's name and `game.log`. |

## Troubleshooting

| What happens | What to do |
|---|---|
| A window asks for a disc image | There's no `.iso` next to `svr2007.exe`: pick your disc image (it's remembered), or copy it into the game's folder. |
| The game closes right after starting | Check that your disc image is the USA / Europe release of SvR 2007 and complete. |
| Black screen, or the game closes | Update your graphics driver. Still happening: **F1** > *Graphics API* > the other one (or add `svr_graphics_api = "vulkan"` to `svr2007.toml`) and start again. |
| It runs slowly | Get the latest version. **F1** > *CPU priority* > **High** helps on a busy or weak PC; on a weak graphics card, **F1** > *Resolution* > **720p** or **480p** (from the next start). |
| The on-screen buttons are the wrong ones | **F1** > *Controls* > *Button prompts*: Auto follows what you played with last; pick **Xbox**, **PlayStation** or **Keyboard** to keep one (Steam Input can make a PlayStation controller look like an Xbox one). |
| Playing alone, the game says player 2 is disconnected | **F1** > *Controls* > *Controllers* > **All on player 1**. |
| The keyboard does nothing | **F1** > *Controls* > *Keyboard controls* > **On**. |

Still stuck? [Open an issue](https://github.com/nefariousjosiah/WWE-SVR2007-RECOMP/issues) with
`game.log` from the game's folder, your processor and graphics card.

<details>
<summary><b>How it works</b></summary>

- **Recompilation.** [ReXGlue](https://github.com/rexglue/rexglue-sdk) translates the game's Xbox 360
  executable into C++ compiled for x86-64. The Xbox 360 system calls it makes are provided by the
  ReXGlue runtime, which also reads the game's data straight from your disc image.
- **Rendering.** Instead of emulating the Xbox 360 GPU, the renderer (adapted from
  [re:Blue](https://github.com/zolaware/reblue)) watches the game's own Direct3D library and draws the
  same scenes through [plume](https://github.com/zolaware/plume) on Direct3D 12 or Vulkan (two builds,
  `svr2007.exe` and `svr2007_vulkan.exe`; under Proton the first starts the second). The game's
  shaders are converted ahead of time with [XenosRecomp](https://github.com/zolaware/reblue-XenosRecomp),
  and the graphics pipelines are compiled in the background while each scene loads.
- **60 fps.** The game has its own 60 fps mode, which it normally drops to 30 for entrances and
  matches; a hook keeps it at 60, so the game logic and the animations stay in step, and the
  subtitle timing is adjusted to match.
- **Loading.** The console paced its loading thread to the screen: a sleep before every step and
  the graphics device shared only between frames. Outside matches, the port lets loading run without
  those waits.
- **Button prompts.** The game draws its buttons from textures. When PlayStation or keyboard
  buttons are wanted, the renderer swaps the Xbox buttons on them for the port's own drawings
  (PS3-style buttons, or key caps drawn from your bindings) as they load, and again when you
  switch.
- **Languages.** The disc has the game's text in English and Italian, but the game always picked
  English; the port keeps Italian when you choose it.

</details>

<details>
<summary><b>Building from source</b></summary>

For developers; players use the releases. Windows, with about 30 GB free.

```
git clone https://github.com/nefariousjosiah/WWE-SVR2007-RECOMP.git
cd WWE-SVR2007-RECOMP
powershell -ExecutionPolicy Bypass -File tools\windows\setup.ps1 -Iso "D:\path\to\your disc image.iso"
```

`setup.ps1` installs the tools it needs (Git, CMake, Ninja, LLVM clang, Python, 7-Zip, Visual Studio
2022 Build Tools), fetches the third-party sources at the pinned commits and applies this project's
patches (`patches/`), builds the ReXGlue SDK, extracts your disc image to `assets/`, recompiles
`default.xex` and builds the game.

The native renderer also needs your game's shaders, which can't be in this repository. The first
time, `setup.ps1` builds a shader-dump version and tells you how to collect them: play the menus
and a match or two with shader dumping on, run `tools\native\build_shader_cache.ps1`, then run
`setup.ps1` again.

Afterwards: `tools\windows\build.ps1` rebuilds, `tools\windows\run.ps1` runs it, and
`tools\windows\package_release.ps1` makes the release zip (the game, no game files; the version
number comes from `CMakeLists.txt`).

Repository layout: `src/` the game-specific code (`native/` renderer glue, `reblue/` the renderer),
`config/` recompiler configuration, `patches/` changes to the third-party sources, `tools/` build
scripts, `docs/` the images on this page.

</details>

## Credits

- [ReXGlue SDK](https://github.com/rexglue/rexglue-sdk) by Tom Clay, derived from
  [Xenia](https://xenia.jp): the recompiler and runtime.
- [re:Blue](https://github.com/zolaware/reblue) (Blue Dragon), the renderer this one is adapted
  from, with [plume](https://github.com/zolaware/plume) and
  [XenosRecomp](https://github.com/zolaware/reblue-XenosRecomp).
- [Dear ImGui](https://github.com/ocornut/imgui) with the Press Start 2P and Roboto fonts for the
  settings menu; [SDL](https://libsdl.org) for controllers and sound; [zstd](https://github.com/facebook/zstd).
- HollywoodAkeem's SVR07-Recomp, whose save handling showed how the game expects its storage device
  to behave (the approach, not the code).
- Inside the runtime: [FFmpeg](https://ffmpeg.org) (audio),
  [libmspack](https://github.com/kyz/libmspack) and the other libraries the ReXGlue SDK uses.

Licences of all of these: [THIRD_PARTY.md](THIRD_PARTY.md).

## Licence and legal

This project's own code, including the native renderer for SmackDown vs. Raw, was written by
nefariousjosiah and is licensed under the GNU General Public License v3.0 ([LICENSE](LICENSE)). The
releases are covered by the same licence, and this repository is their source. It builds on
re:Blue's renderer core (BSD 3-Clause) and the other projects in [THIRD_PARTY.md](THIRD_PARTY.md),
which keep their own licences; the releases include FFmpeg and libmspack under the LGPL (their
source: see THIRD_PARTY.md). None of the files from the game disc are in this repository or the
releases: the game's data (models, textures, sound, video) comes from your own disc image. The
releases do contain the game's program in recompiled form (`svr2007.exe` and `svr2007_vulkan.exe`,
with the game's shaders converted for PC).

WWE, SmackDown vs. Raw and all related names, characters, content and the gameplay shown in the
showcase clips belong to their respective owners (WWE, THQ, Yuke's); the clips are used only to show
the port running. This is an unofficial fan project, not affiliated with or endorsed by them or by
Microsoft.
