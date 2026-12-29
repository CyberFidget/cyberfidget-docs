<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Media capture

Drives the studio in a headless browser and writes the documentation's screenshots and short looping clips into `docs/assets/media/`. Every capture is a named **scene** in `capture.mjs`, so when the studio changes you re-run one scene instead of redoing media by hand. Most scenes run signed out and submit nothing to a device or an account. Three scenes write data (`class-space` joins a class, `class-host-pages` creates a class and publishes lessons, `class-keep-work` creates a class, publishes a class game and copies a student's work into a test account). They run only against the local hosting demo and refuse anything else, and `all` skips them.

## What it writes

| Scene | Files |
|-------|-------|
| `new-sprite` | `new-sprite.webm` + `.png` (clip and poster); `new-sprite-add-art-menu.png`, `new-sprite-dialog.png`, `new-sprite-drawn.png` |
| `free-starters-copy` | `free-starters-copy.webm` + `.png`; `free-starters-tab.png`, `free-starters-copy-as-cpp.png`, `free-starters-pasted.png` |
| `add-art-from-file` | `add-art-menu.png`, `add-art-all-files.png`, `add-art-upload-your-own.png`, `add-art-2d-no-art.png`, `add-art-sprite-file-menu.png` |
| `emulator-catcher` | `emulator-catcher.webm` + `.png`: the finished Make a game listing, played with the emulator's slider |
| `emulator-sprites` | `emulator-sprites.webm` + `.png`: the "Moving an actor" example from the Sprites page |
| `rebuild-and-run` | `rebuild-and-run.webm` + `.png`; `rebuild-and-run-done.png` |
| `first-app-starter-code` | `first-app-starter-code.png`: a blank-template app on the CODE tab before its first build, the emulator saying NOT BUILT YET |
| `emulator-build-states` | `emulator-building.png` (screen says BUILDING...), `emulator-share-error.png` (the Share this error? box), `emulator-build-failed.png` (BUILD FAILED and the compiler message); the failure is real (one semicolon removed) |
| `3d-new-model` | `3d-new-model.webm` + `.png`: 3D tab, **Add art > Build a 3D model**, name, **Create**; `3d-add-art-menu.png`, `3d-new-model-dialog.png`, `3d-new-model-blank.png`, `3d-starter-models.png` |
| `3d-add-points-lines` | `3d-add-points-lines.webm` + `.png`: **Add point** with Mirror on, then **Connect**, then a turn of the view; `3d-add-points-lines-done.png` |
| `3d-move-rotate-view` | `3d-move-rotate-view.webm` + `.png`: the SHIP starter turned, zoomed, a point dragged (its twin follows), a line selected, Mirror off, Undo; `3d-move-rotate-view-mirror-off.png` |
| `3d-try-in-app` | `3d-try-in-app.webm` + `.png` (the click path) and `3d-try-in-app-emulator.webm` + `.png` (the viewer app spinning, zoomed with the slider); `3d-use-in-code.png`, `3d-try-in-app-running.png` |
| `2d-drawing-tools` | `2d-drawing-tools.webm` + `.png`: Draw, Line, Rectangle, Oval, Fill and Erase on a new sprite; `2d-tool-bar.png`, `2d-drawing-tools-done.png` |
| `2d-layers` | `2d-layers.webm` + `.png`: **New layer**, drawing on it, hiding and showing a layer, picking a layer, the layer's menu; `2d-layers-menu.png` |
| `2d-animation-frames` | `2d-animation-frames.webm` + `.png`: **+ Frame** and **Move** to make a ball roll, then the preview and **Speed**; `2d-animation-frames-preview.png` |
| `generate-tab` | `generate-start.png` (a new project's Generate tab), `generate-settings.png` (**Generator settings**), `generate-how-it-works.png` (the How it works view of the Spaceship demo). Nothing is generated or sent. |
| `archives` | From the public website (`--site`, signed out): `archives-browse.png` (tabs, filters and a row of cards), `archives-item.png` (an item's side panel), `archives-try-it.png` (Try it here running), `archives-report.png` (the Report a problem form, not sent), `archives-queued.png` (a card after Send to my Fidget, which signed out only queues it in the capture browser), `archives-terminal.png` (command mode with `help`). The crops keep only Cyber Fidget's own items in view. |
| `set-up` | From the public website (`--site`), in two passes. Signed out, starting on 1.3.2: `set-up-connect.png` (My Fidget's one-time setup), `set-up-update-offer.png` (**There's a newer version for your Fidget**), `set-up-updating.png` (the update running, cut above the game that plays meanwhile, when there is one), `set-up-name.png` (the name form alone), `set-up-usage.png` (**Help improve Cyber Fidget?**, from its heading down) and `set-up-sign-in.png` (the sign-in and **Skip** buttons). Signed in, starting up to date: `set-up-wifi.png` (**Which WiFi should My Fidget use?** with a made-up network picked and a made-up password typed), `set-up-wifi-saved.png` (joined, **Next**) and `set-up-link.png` (**Add My Fidget to your account?**, nothing typed or sent). A stand-in Fidget goes into the capture browser through the website's test seam (`window.__CF_RAIL_TEST__`, as its browser tests use): it answers like the v1.3.2 release until the faked install, then like the latest release (cable WiFi setup, the usage question, a scan of three made-up networks, a save that always joins). "Signed in" is faked in the capture browser the way the website's tests do it: a made-up token; the GitHub user check and every website `/api/` request that carries the token are answered in the browser, so the token reaches no server. The real firmware files may be downloaded; nothing is written to a device or an account. The browser's own device box can't be captured this way: `set-up-browser-chooser.png` is a hand capture from Chrome on Windows. |
| `update-page` | From the public website (`--site`): `update-page.png` (the update page as a returning owner whose Fidget isn't plugged in), `update-version.png` (the Install card with an earlier version picked), `update-advanced.png` (Advanced opened; nothing pressed). The scene stores a Fidget record and a stand-in USB port in the capture browser only, the way the website's browser tests do. |

| `firmware-sprite-save` | `firmware-sprite-save.webm` + `.png`: **Add art > Draw a new sprite** named `coin`, a filled circle, then **Sprite file > Save to file** (the download is checked and thrown away); `firmware-sprite-save-menu.png` |
| `cfmesh-axes` | `cfmesh-axes.png`: a small app draws the +x and +y axes as an unturned model with perspective off; the emulator's screen is enlarged and labelled with the axis directions in a plain page, then saved as one picture |

Clips are WebM (VP8), cropped to the relevant region and kept short. Each clip has a poster PNG with the same base name.

The `3d-` scenes need the studio's 3D tab, which only appears for visitors who have it turned on. The tool turns it on inside its own browser: it answers the studio's feature lookup (`/api/user-features.php`) with "3D on" for a signed-out visitor, the same way the website's own browser tests do. Nothing on the server changes and no account is used.

The two emulator clips take their code from the docs themselves: `emulator-catcher` uses the final listing on `getting-started/make-a-game.md` (the block after `check-examples: final`), and `emulator-sprites` assembles the "Moving an actor" fragments from `concepts/sprites.md` into the blank template. If those pages change, re-run the scene and the clip follows.

## Prerequisites

### Class page scenes

These scenes use `--base`, including the join form and host pages. The six
tour scenes open `<base>/class/demo/` in separate browser contexts. They use
the example class's real controls and wait for its views to update. They do
not start builds or send class actions outside the example.

| Scene | Files under `docs/assets/media/` |
| --- | --- |
| `class-tour-overview` | `class-tour-overview.png`, `class-get-in-touch.png` |
| `class-host-controls` | `class-host-controls.png`, `class-host-paused.png`, `class-host-review.png`, `class-bestiary.png` |
| `class-student-steps` | `class-student-steps.png` |
| `class-shared-app` | `class-show-and-tell.png`, `class-shared-app.png` |
| `class-guide` | `class-guide.png` |
| `class-tour-phone` | `class-tour-phone.png` (390 px viewport; checks the tour page for horizontal overflow) |
| `class-join` | `class-join.png` (real join form; nothing submitted) |
| `class-host-pages` | `class-host-setup.png`, `class-create-button.png`, `class-lesson-packs.png`, `class-host-live-controls.png`, `class-host-live-session.png` (an unstarted class with Start class), `class-host-stats.png` and `class-cohosts.png` (from Class setup), `class-lesson-copy.png`, `class-lesson-editor-page.png`, `class-lesson-versions.png`; `class-host-invite-signin.png` (signed out), `class-host-invite.png` (signed in; empty invite field, nothing submitted - this scene can't produce it, because the demo key it requires replaces the real sign-in the invite form needs; capture it by hand while signed in). Local hosting demo only: the scene creates one example class, copies its lessons, saves a draft, publishes and uses the version. |
| `class-space` | `class-key-prompt.png`, `class-space-task.png`, `class-settings-building.png`, `class-space-steps.png` (joins the demo's first class as a student; set `CF_CAPTURE_CLASS_CODE` to its join code) |
| `class-keep-work` | Keeping class work after a class: `class-keep-card.png` (a take-home card, marked as an example), `class-keep-join.png` (the class page form filled in), `class-keep-key-prompt.png` (the class space's **SAVE YOUR CLASS KEY** box), `class-keep-class-bar.png` (the top of the class space with **Class game**), `class-keep-game-not-ready.png` (the class game page before an edition is published), `class-keep-game.png` (the class game page with the install button), `class-keep-game-key.png` (the class game page after the class's end time, asking for the class key), `class-keep-claim-sign-in.png`, `class-keep-claim-key.png` and `class-keep-claim-done.png` (the Keep class work page signed out, with a code typed, and after copying), `class-keep-studio-back.png` (**< Studio** at the top left of an open project), `class-keep-studio-projects.png` (**MY STUFF** with the copied projects), `class-keep-rebuild.png` (the emulator running a copied project, with **REBUILD**), `class-keep-save-to-file.png` (the creature on the 2D tab with the **Sprite file** menu open) and `class-keep-creature-added.png` (the saved file added to another project). Local hosting demo only: the scene creates one example class with one made-up student, builds and publishes edition 1 from the host view, copies the student's work into a numbered test account of the local server, and moves the class's dates into the past. |

Run a tour scene with `node capture.mjs class-guide --base http://127.0.0.1:8000`.
The example class's apps play with the released app kit. A local website
server that can't download it shows "This app couldn't start". Set
`CF_CAPTURE_KIT_DIR` to a folder holding that release's kit files (the
`manifest.json` and the files it lists) and the capture browser answers the
kit download from it; nothing on the server changes. Look at the
shared-app picture before committing it: it must show the app running, not
that message. The scenes also keep the site header in the page flow and hide
the sign-in notice a local server shows, and they finish animations before
each shot so the shared screen's fade-in doesn't dim it.

`class-host-pages`, `class-space` and `class-keep-work` write data, so they are excluded from `all` and run only when named, against the local hosting demo (`tools/class-demo/start.mjs` in the website repo). Each refuses to start unless three things hold: the `--base` address is this machine, `CF_CAPTURE_HOST_KEY=class-demo` is set, and the server at that address accepts the demo's setup key (a real site refuses it, which also catches a tunnel to a real server). `class-host-pages` creates an example class, copies its lessons, saves a draft, publishes and selects the version. `class-space` joins the demo's first class as a student. `class-keep-work` makes its own class through the demo's setup key, joins it as one made-up student with two projects (one holds a made-up creature drawing), publishes edition 1 with the host view's own button (a real build in the capture browser, so the demo server needs a connection for the app kit and the compiler), signs in as a numbered test account the way the website's browser tests do (the demo server accepts those on this machine only; the account check is answered in the capture browser), copies the work on the Keep class work page, saves the creature with **Save to file** into the system's temporary folder, adds it to a second project and removes the file. Last, it moves the class's dates into the past to capture the class game page asking for a class key. No picture shows the class's real key: wherever a key is on screen, the scene puts the made-up code `0000-0000` there for the picture (the website's keys never contain the digit 0) and types the real key back before submitting, and on the card it also replaces the square code with a box, covers the saved-until date and adds an EXAMPLE CARD mark. The test account's number is the run's start time in milliseconds, so a later run gets a different account, and the scene stops if that account already holds other projects. The scene does not clean up: each run leaves, in the demo server's data folder only, one class named Saturday workshop (ended, with one student, two class projects, one approved creature and edition 1 of the class game) and three projects saved to that run's test account (the two copies and Mossy Walk). Start the demo with a fresh data folder to clear them (`start.mjs` does that on every start). No scene reads a saved sign-in file. The example tour hides these controls, so these scenes capture their real pages. their real pages. Inspect the lesson-pack screenshot to confirm that the capture platform
includes the open native menu. Inspect every output before adding it to this
public repository.

### Capture dependencies

- Node.js 18 or later.
- Playwright, with its Chromium browser installed. Either:
  - run `npm install` and `npx playwright install chromium` in this folder; or
  - point at a folder that already has it: set `PLAYWRIGHT_DIR` to a directory whose `node_modules` contains `playwright` (for example another project checkout).
- A running copy of the studio site (the `--base` URL). Any PHP-served checkout of the website works, for example `php -S localhost:8481 -t .` from the website folder.
  For `generate-examples`, start PHP's server with more than one worker (`PHP_CLI_SERVER_WORKERS=4 php -S ...`): with the default single worker, a generation never finishes, because the page waits on a second request the busy server can't answer. A generation run also uses that server's free allowance for the day.
- Optional: ffmpeg with the libvpx encoder, for cropping and trimming clips. The tool uses the small ffmpeg that Playwright installs next to its browsers (`ms-playwright/ffmpeg-*`), or the one named by the `FFMPEG` environment variable. Without ffmpeg, clips are kept as recorded (whole page, untrimmed) and no poster is written.

## Run

From this folder:

```sh
node capture.mjs --list                      # list the scenes
node capture.mjs new-sprite                  # one scene
node capture.mjs emulator-catcher rebuild-and-run
node capture.mjs all --base http://localhost:8481
node capture.mjs all --out /some/other/folder
```

| Option | Meaning |
|--------|---------|
| `--base URL` | The studio site (default `http://localhost:8000`). The tool opens `<base>/create/`. |
| `--site URL` | The public website, for scenes that capture its pages as a signed-out visitor (default `https://cyberfidget.com`). |
| `--out DIR` | Output folder (default `docs/assets/media`). |
| `--headed` | Show the browser while it works. |

Running a scene overwrites its files. Review the new media (open the PNGs, play the clips) before committing.

## Device screens (`device_screens.py`)

Captures a real Cyber Fidget's screen over USB serial and writes each one as a PNG (the 128 x 64 screen, drawn 4x). It drives the device with its serial commands: `launch <app>` and `btn <index> tap` move around, `screencap` reads the screen. `launch`, `btn` and `awake` are test commands, so the device needs a `local_test` firmware build (`-DCF_TEST_CLI=1`); `screencap` works on any build.

```sh
python device_screens.py --port COM30 --out ../../docs/assets/media "cmd:launch Voice Notes" wait:2.5 shot:voice-notes-recorder
```

Steps run in order: `shot:<name>`, `enter:<name>` (capture, check, then press Enter; see the guards below), `btn:<index>` (0 up, 1 down, 2 left, 3 right, 4 back; Enter only through `enter:`), `wait:<seconds>`, `cmd:<serial command>`, and `record:on` / `record:off` (see [Recording motion](#recording-motion)). Opening the port resets the device, so every run starts from a fresh boot; start each run with a `cmd:launch ...` rather than counting button presses from the menu. Needs pyserial (PlatformIO's Python has it). Record which firmware each capture came from: the tool prints it first.

Before using any capture: the device's screens can show its name, link codes, WiFi names or the portal password. Check every picture for anything personal, and never publish a home or neighbor network name.

### When an update is waiting

A Fidget that knows of a newer firmware shows an update popup over the menu shortly after it starts. Its first choice, **Install now**, is highlighted, so a blind Enter press installs the update. To keep the unit on its firmware:

- Leave the popup without choosing: launch any app before opening the menu (`cmd:launch Clock`, then `cmd:launch menu`). The popup only opens over the menu, and launching an app first closes it with no choice saved.
- `cmd:status clear` clears the "Update ... ready" line that otherwise scrolls across the menu's top bar for this session.
### Guards

The tool drives a real device, so a missed press or a changed menu must not open the wrong item (Settings has **Reset to factory** next to **Speaker EQ**). It checks before it acts and puts back what it changed:

| Guard | What it does |
|-------|--------------|
| Enter needs a matching screen | `enter:<name>` captures the screen and presses Enter only if it matches the reference frame `<expect>/<name>.png` (`--expect`, default `--out`), ignoring the status row at the top. The check comes first: a passing screen is then written as `<name>.png`, and a refused one goes to `rejected/<name>.png` in the output folder, so it never replaces a reference. With no reference frame the run stops too, unless `--allow-unchecked-enter` is given, for building a new walk one screen at a time. A `shot:` and an `enter:` with the same name in one folder are refused. |
| Never on the update popup | While the update popup is on screen only up and down are pressed: Enter, back and the middle buttons are refused. The firmware opens the popup only over the menu and a few system screens (Boot Animation, Link, Check for updates, Updates, Saved WiFi), and other apps draw lists that look the same (a lit title bar over a lit first choice), such as the Music Player's **Audio Output** list. So the check is skipped only in the apps the popup never opens over (`NO_PROMPT_APPS`, from firmware 1.6.1's app list); an empty or unknown app name gets the check. |
| Never in an erasing app | No button at all is pressed while the running app (the device's `app` answer) is **Reset to factory**, and `cmd:launch Reset to factory` is refused. |
| No way round | `btn:5` and every `cmd:btn ...` are refused: buttons go through `btn:<index>` or `enter:<name>`, which run the checks above. `cmd:screenstream ...` is refused too: `record:on` and `record:off` track the stream and always stop it. |
| Speaker EQ put back | Left and right change the saved preset on the Speaker EQ screen. The first time they are pressed there, the tool remembers the screen; at the end of the run, also after an error or Ctrl+C, it opens Speaker EQ again and steps until the screen matches. |
| Awake setting put back | The awake setting is read at the start (`awake`), inside the same protection as the steps. If it was off, the device is kept awake during the run and the setting is set back at the end, also after an error or Ctrl+C. Any other setting is left alone. |

The checks have offline tests with a stand-in device: `python -m unittest test_device_screens` from this folder. Commit new frames only after looking at them.

### Recording motion

`record:on` asks the device to stream its screen (`screenstream on 20`) while the next steps run; `record:off` stops it and writes every change of screen as `<out>/<ms>.png`, where `<ms>` is the time the screen arrived, in milliseconds from the first frame. Menu slides, the highlight's easing and other animations are kept at their real speed. While recording, `enter:` checks the screen as usual but writes no frame of its own, and `shot:` is refused. The stream stops at the end of the run, also after an error or Ctrl+C.

How fast it is (firmware 1.6.1, measured on a bench unit):

| Way of reading the screen | Screens per second |
|---------------------------|--------------------|
| `screencap` asked back to back | about 40 on the menu, about 25 in a busy app (Matrix Screensaver) |
| `screenstream on 20` (what `record:on` uses) | 19 to 20 on the menu, also while buttons are pressed; 10 to 11 in the Music Player while it plays |

20 a second is the firmware's limit for the stream. Asking back to back is faster on paper but gives no more different screens: the menu's 250 ms highlight move shows 3 to 5 different screens either way, and the Matrix Screensaver about 17 a second. Each screen is about 1.4 KB of text, about 15 ms on the serial line, and the stream's limit is set in the firmware, so a faster capture would need a change on the firmware side (for example a compressed frame, or a frame sent only when the screen changes).

### Clips of device screens

A clip of a click path on the device is made in two steps. `device_screens.py` captures the frames into `frames/<name>/`, named so they sort in order, and a `capture.mjs` scene plays the frames back in a plain page and records it (`deviceClip()` in `capture.mjs`). Frames from a recording (`record:on`) are shown at their recorded times (`timed: true`); frames from `shot:` steps show for a set time each. The frames are committed, so the clip can be remade without the device.

| Scene | Frames | Files |
|-------|--------|-------|
| `device-speaker-eq` | `frames/speaker-eq-motion/` (the recording), `frames/speaker-eq/` (one frame per step: the reference frames for the Enter checks, and the still) | `device-speaker-eq-path.webm` + `.png`: the menu, down to **Settings**, open, down to **Speaker EQ**, open, one press right (**Loud**), one press left (**Balanced**), at the device's own pace; `device-speaker-eq.png`: the Speaker EQ screen on **Balanced** |
| `device-music-player` | `frames/music-spectrum-motion/`, `frames/music-path-motion/` (recordings), `frames/music-player/` (the reference frames `01-output`, `11-main-browse`, `20-library` and the stills) | `device-music-spectrum-loop.webm` + `.png`: Now Playing with the spectrum visualizer (the hook at the top of the Music Player page); `device-music-play-path.webm` + `.png`: **Audio Output**, **Onboard Speaker**, **Browse Songs**, the first song playing; stills `device-music-output.png`, `-menu`, `-library`, `-paused`, `-volume`, `-output-menu`, `-leds`, `-leds-sync`, `-bt-scanning` |
| `device-voice-notes` | `frames/voice-notes-rec-motion/` | `device-voice-notes-rec.webm` + `.png`: the recorder ready, Enter, REC for about 7 seconds, Enter, saved (the hook at the top of the Voice Notes page) |

The `speaker-eq` step frames came from firmware 1.6.1, with this command (from this folder; the last two presses leave the preset where it started):

```sh
python device_screens.py --port COM30 --out frames/speaker-eq wait:4 "cmd:launch Clock" wait:1.5 "cmd:status clear" "cmd:launch menu" wait:2 shot:00 btn:1 shot:01 btn:1 shot:02 btn:1 shot:03 btn:1 shot:04 btn:1 shot:05 btn:1 enter:06 shot:07 btn:1 shot:08 btn:1 shot:09 btn:1 shot:10 btn:1 shot:11 btn:1 shot:12 btn:1 enter:13 wait:0.4 shot:14 btn:3 wait:0.8 shot:15 btn:2 wait:0.8 shot:16
```

The recording, also from firmware 1.6.1, checks each Enter against those step frames:

```sh
python device_screens.py --port COM30 --out frames/speaker-eq-motion --expect frames/speaker-eq wait:4 "cmd:launch Clock" wait:1.5 "cmd:status clear" "cmd:launch menu" wait:2 record:on wait:0.8 btn:1 btn:1 btn:1 btn:1 btn:1 btn:1 enter:06 wait:0.6 btn:1 btn:1 btn:1 btn:1 btn:1 btn:1 enter:13 wait:1.2 btn:3 wait:1.2 btn:2 wait:1.5 record:off
node capture.mjs device-speaker-eq
```

Empty `frames/speaker-eq-motion/` before recording again: the run adds files, it doesn't remove old ones.

### Music Player screens

`device-music-now-playing.png`, `device-music-amplitude.png` and `device-music-spectrum.png` (on the Music Player and LED Effects pages) came from firmware 1.6.1 playing an MP3 through the speaker. The song is a short tune made up of synthesized tones, written for this purpose; it is on the bench unit's memory card. The walk opens **Onboard Speaker**, **Browse Songs** and the first song, each Enter checked against reference frames of those three screens (a folder of your own, `refs/` below: capture them first with `shot:` steps and look at them):

```sh
python device_screens.py --port COM30 --out shots --expect refs wait:4 "cmd:launch Clock" wait:1 "cmd:status clear" "cmd:launch Music Player" wait:2.5 enter:01 wait:1.5 btn:1 enter:11 wait:4 enter:20 wait:12 shot:now-playing "cmd:launch menu"
```

For a visualizer, replace `wait:12 shot:now-playing` with `wait:6 btn:1 wait:1.5 record:on wait:5 record:off` (spectrum) or `wait:6 btn:1 wait:1.5 btn:1 wait:1.5 record:on wait:5 record:off` (amplitude), and pick a frame from the recording. Down steps the visualizer Off, Spectrum, Amplitude, Off, and the player saves the mode when it closes: leave it on Off, as it started.

The `device-music-player` and `device-voice-notes` frames came from firmware 1.7.1 (`local_test`) on the same bench unit and song. Leaving the Music Player after anything has played on the speaker restarts the device on 1.7.1, so these runs end with the device restarting; that is expected and harmless on a bench unit. The settings are saved before it happens. The recordings, from this folder (empty a motion folder before recording again; `enter:` steps before `record:on` also write their reference copy into the output folder, so delete those from the motion folder afterwards):

```sh
# Spectrum (the Down press turns it on, the closing Up turns it back off)
python device_screens.py --port COM30 --out frames/music-spectrum-motion --expect frames/music-player wait:4 "cmd:launch Clock" wait:1 "cmd:status clear" "cmd:launch Music Player" wait:2.5 enter:01-output wait:1.5 btn:1 enter:11-main-browse wait:4 enter:20-library wait:5 btn:1 wait:1.5 record:on wait:9 record:off btn:0 wait:0.5 "cmd:launch menu"
# Open to playing
python device_screens.py --port COM30 --out frames/music-path-motion --expect frames/music-player wait:4 "cmd:launch Clock" wait:1 "cmd:status clear" "cmd:launch Music Player" wait:2.5 record:on wait:1.2 enter:01-output wait:1.4 btn:1 wait:0.8 enter:11-main-browse wait:2.5 enter:20-library wait:4 record:off
# Voice Notes: records one note, then deletes it from the list (Right, Enter), so the card is left as it was
python device_screens.py --port COM30 --out <scratch folder> --allow-unchecked-enter wait:4 "cmd:launch Clock" wait:1 "cmd:status clear" "cmd:launch Voice Notes" wait:2.5 record:on wait:1.5 enter:v-rec wait:7 enter:v-stop wait:2 record:off btn:1 wait:1.2 shot:v-list btn:3 wait:0.8 shot:v-del enter:v-confirm wait:1.2 shot:v-after btn:4 wait:1 btn:4
node capture.mjs device-music-player device-voice-notes
```

For Voice Notes, copy only the numbered frames into `frames/voice-notes-rec-motion/`, and check `v-del.png` names the note the run just made before trusting the cleanup. Record with someone talking (or shouting) near the unit, so the level meter moves. The stills in `frames/music-player/` are single frames from walks like these (`shot:` steps); `volume.png` is the first Now Playing frame of the path recording, where the volume shows as a song starts. The Bluetooth `bt-scanning.png` was taken 0.3 s into a scan, before any nearby device was listed: never publish a frame that shows other people's device names. `bt-results`, `bt-connecting`, `bt-menu` and `bt-playing` came from walks with the team's own headphones in pairing mode, the only device listed. Opening the serial port restarts the unit, so a Bluetooth walk (scan, connect, then the menus) must run as one `device_screens.py` call, and connecting can take up to 15 s: wait at least 18 s after picking the device before pressing anything else.

## Add a scene

1. Add a function to the `scenes` table in `capture.mjs`: `scenes['my-scene'] = async (r) => { ... }`.
2. Do the setup first (new project, open a tab, make a sprite), then note `const start = rec.now()`. Only what happens after `start` ends up in the clip. Setup helpers take a last argument `show`; pass `false` to click instantly.
3. For stills, call `r.shot(page, 'file-name', clip)`. `clip` is optional: `{ x, y, width, height }` in page pixels (the page is 1280 x 800).
4. For a clip, `const rec = r.recorder('file-name'); const page = await rec.open();` (add `{ models: true }` for the 3D tab), do the steps, and finish with `await rec.finish({ from: start, to: rec.now(), region })`.
5. Use only labels that exist in the studio. Check them against `inc/studio-body.php`, `assets/js/builder.js`, `assets/js/studio.js` and the components of the website before writing selectors.
6. Add the scene and its files to the table above.

## Driving the emulator

Every scene follows the same pattern, and `capture.mjs` has a small helper for each part. Reuse them rather than writing new page code.

### Open the studio and start a project

| Helper | What it does |
|--------|--------------|
| `openStudio(page, base)` | Opens `<base>/create/` and waits for the landing page. |
| `newBlankApp(page, base, 'Hello')` | **Create an app > Code from Blank Template**, with that App Name: a project whose code is the blank template. |
| `newEmptyProject(page, base)` | **Create an app** only: a project with no app code (what **Try it in an app** needs to write its viewer app). |
| `openTab(page, 'pixel')` | Clicks a tab in the rail: `builder` (Generate), `ide` (Code), `pixel` (2D), `model` (3D), `settings`. |
| `newSprite(page, 'Ball')`, `newModel(page, 'Arrow')` | **Add art > Draw a new sprite** or **Build a 3D model**, type the name, **Create**. |
| `addStarterModel(page, 'ship')` | **All files > Free starters**, then a starter model (`ship`, `cube`, `pyramid`). |
| `dismissToast(page)` | Closes the "Added ..." note under the file strip, so it is not in the clip. |

### Put full code in the editor and build

- `setCode(page, code)` replaces the code in the visible editor. Take the code from the docs, so the clip follows the page: `finalListing('getting-started/make-a-game.md')` (the listing after `check-examples: final`), or `assembleFragments(await readEditorCode(page), docsBlock('concepts/sprites.md', 'some line'))` to put an "Insert ..." example into the blank template the way a reader does.
- `rebuildAndRun(page)` clicks **REBUILD** (the same button for every build) and waits until the emulator says it is running your app. `waitForApp(page)` only waits, for builds started some other way (**Try it in an app** starts one by itself).
- A build takes from a few seconds to about a minute. Don't keep the wait in a clip: cut one clip before it and one after (see "Cut, crop and time a clip").

### Play the emulator with the mouse

- Blur the editor first (`page.evaluate(() => document.activeElement.blur())`), so key presses and clicks reach the emulator.
- **Slider:** `sliderGrab(page, 50)` presses the mouse on the slider at that value (0 = bottom, 100 = top) and keeps it held; `sliderTo(page, value, steps)` moves it while held; `page.mouse.up()` lets go.
- **Buttons:** `pressButton(page, 'MiddleRight', 300)` moves the mouse onto that emulator button and holds it for 300 ms. Names: `TopLeft`, `TopRight`, `MiddleLeft`, `MiddleRight`, `BottomLeft`, `BottomRight`. Keys work too (Q, E, A, D, Z, C).
- **Read the screen:** `const lit = await readScreen(page)` returns `lit(x, y)` for the 128 x 64 device pixels. Use it to react to the game, as `emulator-catcher` does: it finds the falling dot and the paddle every 30 ms and moves the slider to catch (or miss) the dot.

### Show the mouse

Headless video does not draw the mouse. Recorded pages get a yellow dot that follows it and shrinks on a click; `r.shot()` hides it in stills. Use `tap(page, locator)`, `clickAt(page, x, y)`, `drag(page, [p1, p2, ...])` and `glide(page, x, y)`: they move the dot smoothly, so a viewer sees where each click lands. Pass `{ cursor: false }` to `rec.open()` for clips of the device alone.

For the 2D canvas, `tool2d(page, 'Line')` finds a tool, and `pixelAt(page, x, y)` and `drawPixels(page, [[x, y], ...])` work in sprite pixels. For the 3D stage, `modelPoint`, `modelLineMiddle`, `stageSpotFor`, `orbitTo` and `zoomTo` work in model units and view angles, using the editor state the studio exposes for its own tests (`window.__cfModelEditor.debugState()`).

### Match the docs background

The studio paints the area behind the emulator device in its own dark purple, which shows as a dark frame around the device when the picture sits on the docs page. Every browser the tool opens therefore runs `matchDocsBackground`, which paints the emulator column in the docs page colour (`DOCS_BG` in `capture.mjs`, `rgb(30, 33, 41)`), so the LED glow around the device fades into the page. It only changes that browser; nothing on the server changes.

- `DOCS_BG` is the docs theme's page colour (Material "slate", `--md-default-bg-color`, `hsl(225, 15%, 14%)`). It was read from the built docs site, not guessed: build the site (`mkdocs build -d <dir>`), open a page in Playwright and read `getComputedStyle(document.body).backgroundColor`. **If the docs theme colour changes, update `DOCS_BG` and re-capture every emulator clip and still** (`emulator-catcher`, `emulator-sprites`, `rebuild-and-run`, `3d-try-in-app`).
- `hideEmulatorChrome(page)` hides (keeping the space) the "EMULATOR" label above the device and the RESTART and sound row below it. Call it after the app is running and before the clip starts, for clips of the device alone.
- `deviceRegion(page)` measures the device picture and returns a crop rectangle with a 24 px margin for the glow (the glow layer is blurred and fades out within that margin). Call it once the app is running, and use the same rectangle for the whole clip: `rec.finish({ from, to, region: await deviceRegion(page) })`.

### Cut, crop and time a clip

- `rec.finish({ from, to, region, width, posterAt })` keeps `from` to `to` seconds of the recording, crops it to `region` and scales it to `width` pixels wide. The ready-made regions are `WORKSPACE`, `STUDIO_PANEL` (rail and 2D or 3D workspace), `WHOLE_STUDIO` and `EMU_COLUMN`. For the device alone, measure the crop with `await deviceRegion(page)` instead of a fixed rectangle (see "Match the docs background").
- Pass an array to cut several clips from one recording; each extra one has its own `name`. `3d-try-in-app` does this to leave out the build: one clip up to the click, one of the running app.
- The poster PNG is the frame at `posterAt` seconds. Pick a frame that shows the result (often `end - start - 0.3`), or the starting state when the clip is about a click path.
- Aim for 4 to 15 seconds. Pause (`sleep`) 300 to 900 ms after each step so a viewer can follow. End close to where the clip started, so the loop doesn't jump.
- Keep each clip under about 1.5 MB: crop to the part that matters, scale wide regions down (`width: 700` to `900`), and keep it short. The encoder runs at 20 frames a second and 900 kbit/s.

## Use a clip in a page

MkDocs has `md_in_html` and `attr_list` enabled, so a page can embed a clip like this (the path is relative to the page):

```html
<video src="../assets/media/new-sprite.webm" poster="../assets/media/new-sprite.png" autoplay loop muted playsinline width="480"></video>
```

Raw HTML is not rewritten by MkDocs, so a clip's path is relative to the page's address: a page in `docs/studio/` is served at `/studio/<page>/`, so its clips are `../../assets/media/...`. Markdown images (`![...](...)`) are relative to the source file instead (`../assets/media/...`).

Write alt-style text next to the clip describing what it shows. For a single state, use the PNG instead.

## Limits

- The clips are only as stable as the studio's labels and layout. A failing scene prints the error and the line of `capture.mjs` it came from; fix the selector or the label and re-run it.
- Playwright's small ffmpeg can crop, scale and trim, but not join pieces of video, which is why a long wait is left out by cutting two clips.
- The emulator clips drive the emulator's slider and buttons through the page, not a real device.
- Clips are recorded in real time, so durations vary by a fraction of a second between runs.
