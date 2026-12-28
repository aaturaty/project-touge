# Project Touge 峠

<p><img src="media/v0.50/github/readme-hero.jpg" alt="Project Touge"></p>

**One gutter away from being the fastest.**

Project Touge is a companion app for CarX Street on Windows. It helps you build a car for a class, tune its setup from what you feel on the road, and time your runs with splits and telemetry.

> Project Touge is an unofficial fan-made tool. It is not a CarX Technologies product and is not affiliated with or endorsed by them. It never reads, changes or injects anything into the game: time and telemetry are read from the screen, the same way you see them.

<p>
<a href="docs/guide/README.md"><img src="media/v0.50/github/readme-screenshot-strip.png" alt="Build, Tune and Drive in Project Touge 0.50"></a>
</p>

## Download

Get the latest zip from **[Releases](https://github.com/aaturaty/project-touge/releases/latest)**.

1. Unzip it anywhere you like, for example Documents or a game drive.
2. Double-click **Project Touge.exe**. Touge opens in its own window.
3. Close the window to quit.

Touge is one program file: no installation, no App folder and no Python. Your tunes, runs and routes are saved next to it.
Requires Windows 10 or 11 with Microsoft Edge WebView2 (built into Windows 11 and every up-to-date Windows 10). 
If SmartScreen warns about an unknown publisher, choose **More info → Run anyway**.

### Updates

When a new version is out, Touge shows a notice with an **Update now** button. It downloads the release from GitHub, checks its checksum and signature, replaces itself and restarts in a few seconds. Your tunes, runs and routes are not touched.

You can also copy the new `Project Touge.exe` over the old one.

## Highlights

- **Three pages (◐):** Build, Tune and Drive, each with a page list on the left and the numbers of the open page on the right.
- **Example car (◐):** no setup yet? Open a model-built C3 AE86 on North Touge v2 from the start page and look around. Nothing is saved until you save it.
- **Build wizard (◐):** one six-step wizard for a new car: Car & class, Body & aero, Tires, Engine, Gears & diff and Ready. Start from the stock car, the tune you have open, or an import of the build you already have. **Model does the rest** fills only the parts you have not chosen, and your open tune waits while you build.
- **Car character model (130 cars, ◐):** move a setting in Tune › Suspension & brakes and the right bar and the pictures show what it does to the car: balance, entry rotation, load on each tire and how much travel is left to the bump stop. On **Auto** the model sets the chassis for your parts; one value of your own makes it **Manual**, and your values stay.
- **Set now:** Tune › Overview lists Touge's value, the game's value and the change, and takes you through the open values one at a time, in the game's own names and units.
- **Last run and Feels wrong? (◐):** Drive shows for every corner what you gained or lost against the median, a record, another run or a ghost, and in which phase. Tell Touge what the car does wrong and it gives you a change to try. The runs before and after it say whether it helped.
- **Glance (◐):** one small window on top of the game. It shows the clock and one gap while you drive, changes setup values without leaving the game, and after the run follows one change through three steps: set, drive, result. **F8** hides and shows it.
- **Reader (◐):** press **F9** on Glance's Tuner tab and Touge reads the game's tuning menu into your tune, on your own computer. It writes only the values that check out.
- **Game physics (Experimental, ◐):** shows which way a change moves the car's balance, using the game's car physics. It needs no files from the game and gives no lap times.

Release history is in the [changelog](CHANGELOG.md).

## Where your files live

Project Touge is one folder. Everything it saves stays inside it: what you share in `Shared`, everything else in `Data`:

```text
Project Touge\
├─ Project Touge.exe     the whole program
├─ README.txt
├─ Shared\               files you saved for sharing, and diagnostics files
│  └─ Inbox\             drop files you receive here
└─ Data\                 everything Touge keeps for itself
   ├─ README.txt         short guide to the folders
   ├─ settings.json      window, timer and reader settings
   ├─ layout.json        data layout version (3)
   ├─ My Data\           everything you created (back this folder up)
   │  ├─ Tunes\          your setups, presets, notes, calibrations and car notebooks
   │  ├─ Routes\         the seven included routes, your own routes, and Images\
   │  ├─ Runs\           timed runs, timing, reference data, and Ghosts\
   │  └─ Media\          your share and header banner images
   ├─ Backups\           automatic copies
   │  ├─ Previous\       previous save of setups, runs, settings, timing and notebooks
   │  ├─ Daily\          dated daily copies (14 newest per file)
   │  ├─ Recovery\       copies made before a restore, and files Touge could not read
   │  └─ Deleted\        copies of deleted runs, ghosts and calibrations (24 hours)
   ├─ Cache\             files Touge can calculate again (safe to delete)
   ├─ Logs\              attach these when you report a problem
   │  └─ Reader\         screen reader files; run logs and images only with Reader diagnostics on
   └─ Legacy\            files from older versions that Touge no longer reads
```

- **Nothing outside the folder.** Touge writes only here. The one exception is Windows' WebView2, which keeps a browser profile for each Touge folder in `%LOCALAPPDATA%\fi.projecttouge.app\profiilit`. Your tunes and runs are in `Data\My Data`, not there.
- **Updating keeps everything.** The first start of 0.51 moves the files in `Data` into the folders above (◐). Your tunes, runs, routes and settings stay. **Going back to 0.50 or older** needs a copy of `Data` made before the update: older versions cannot read the new folders.
- **Earlier versions are only read.** On first start Touge looks for an earlier Project Touge next to it and on your Desktop, Downloads and Documents and copies your data from it. The old folder stays as it was.
- **The game is not touched.** Touge never writes to the game or its folder.
- **Move, back up, remove.** Copy the folder to move it. To back up what you made, copy `Data\My Data`. Delete it to uninstall, and `%LOCALAPPDATA%\fi.projecttouge.app` if you want the browser profile gone too.

## User guide

All three guides are online at **[aaturaty.github.io/project-touge](https://aaturaty.github.io/project-touge/)**: the user guide, the sharing walkthrough and the Tuning Bible.

Step by step, page by page with screenshots: **[Project Touge user guide](docs/guide/README.md)**. The same guide as a branded offline page: `docs/guide/index.html`.

**Sharing tunes, routes and runs**: chapter 8 of the guide, and a one-page [visual walkthrough](https://aaturaty.github.io/project-touge/sharing/).

## What it does

Values come from the game's own data and are checked in game. Anything not yet verified is marked as an estimate.

### Build

[![Build](media/readme/build.webp)](docs/guide/README.md#3-build-get-your-car-in)

Six steps take you to a finished car. Pick the car, the route and the class, and start from the stock car, from the tune you have open, or from **the build you already have**: Part Setup screenshots, or the **CarX Street Tuning Template** as xlsx or CSV. Choose each part yourself, or let **Model does the rest ◐** fill in what you have not chosen. Parts use the game's own names, order and units, so you can type the values straight into the game. The engine, gearbox and tire lists are fitted to your car and class (◐), and the class strip shows whether the car fits. The model's times compare builds; they do not predict your lap time.

<p>
<a href="docs/guide/img/en/03-build-car.webp"><img src="media/readme/thumbs/03-build-car.webp" width="32%" alt="Step 1: car, class and route"></a>
<a href="docs/guide/img/en/06-build-ready.webp"><img src="media/readme/thumbs/06-build-ready.webp" width="32%" alt="Step 6: the finished car"></a>
<a href="docs/guide/img/en/04-import.webp"><img src="media/readme/thumbs/04-import.webp" width="32%" alt="Import a tune"></a>
</p>

### Tune

[![Tune](media/readme/tune.webp)](docs/guide/README.md#5-tune-change-a-value-and-set-it-in-the-game)

- **A page for each part of the car:** Body & aero, Tires, Engine, Gears & diff, and Suspension & brakes with front and rear side by side. The right bar shows the numbers of the page and what changed.
- **Auto or Manual (◐):** on Auto the model sets the gears and the chassis for the parts you have. Change one value and it is yours until you go back to Auto. **With this change ◐** lists what follows directly from it.
- **Overview and Set now:** see what is still different in the game and set it one value at a time.
- **Presets:** keep chassis, diff and gear sets and apply only the parts you want.

<p>
<a href="docs/guide/img/en/10-suspension.webp"><img src="media/readme/thumbs/10-suspension.webp" width="32%" alt="Suspension & brakes"></a>
<a href="docs/guide/img/en/11-gears.webp"><img src="media/readme/thumbs/11-gears.webp" width="32%" alt="Gears & diff"></a>
<a href="docs/guide/img/en/15-overview.webp"><img src="media/readme/thumbs/15-overview.webp" width="32%" alt="Overview: Set now"></a>
</p>

### Drive

[![Drive](media/readme/drive.webp)](docs/guide/README.md#6-drive-time-your-runs-and-see-where-the-time-goes)

A timer with automatic splits, and your runs and records per route. Speed, gear and minimap are read from the screen; controller buttons work while the game is focused.

- Run the game borderless or full screen. A window works if the whole HUD is visible.
- Tested resolutions: 3440×1440 (recommended), 2560×1440, 2560×1080, 1920×1440 and 1920×1080.
- Open **Drive**, pick the setup, the route and what to race against, and press **F9** at the start. Touge finds the speedometer, gear display and minimap by itself on the first run.
- **On a second monitor**, Timer follows the car: clock, gap to the run you race against, splits, and your place on the map. With one monitor, **Glance** puts the clock and the gap on top of the game.
- When something is missing for timing, the right bar shows what to fix, with a button for it.
- Only a full, measured run counts as a record: at least 90 % of the route and under 250 km/h on average (◐).
- **Runs & records** has your runs, the leaderboard and a practice list of the corners where you lose most. **Notebook** keeps what every tested change did to the car.

<p>
<a href="media/readme/timer-live.webp"><img src="media/readme/thumbs/timer-live.webp" width="32%" alt="Timer during a run"></a>
<a href="docs/guide/img/en/24-runs.webp"><img src="media/readme/thumbs/24-runs.webp" width="32%" alt="Runs & records"></a>
<a href="docs/guide/img/en/86-glance-timer.webp"><img src="media/readme/thumbs/86-glance-timer.webp" width="32%" alt="Glance on a run"></a>
</p>

### Telemetry

[![Telemetry](media/readme/telemetry.webp)](docs/guide/README.md#62-last-run)

Every run is saved with its telemetry. **Last run** shows on the map where you gained and lost time, corner by corner, with charts of speed, gap, pedals, steering, gear and rpm. **All corners › Phases** splits the gap of each corner into Straight, Braking and Exit, against the median, a record, one of your runs or a ghost (◐). **Feels wrong? ◐** turns what the car does into one setup change to try, and your next runs tell whether it helped.

<p>
<a href="docs/guide/img/en/22-last-run.webp"><img src="media/readme/thumbs/22-last-run.webp" width="32%" alt="Last run: where the time went"></a>
<a href="docs/sharing/img/22c-phases.webp"><img src="media/readme/thumbs/22c-phases.webp" width="32%" alt="All corners: the phases of every corner"></a>
<a href="docs/guide/img/en/23-feels-wrong.webp"><img src="media/readme/thumbs/23-feels-wrong.webp" width="32%" alt="Feels wrong?"></a>
</p>

### Routes

[![Routes](media/readme/routes.webp)](docs/guide/README.md#66-routes--ghosts)

Seven routes included, each on the map of the road network with its splits, and an editor for your own routes.

```text
North Touge - Run
└─  The popular touge route most players run.
Full Touge - Run
└─  Extended version from lighthouse to lake.
Lighthouse - Run
└─  Latter half of North Touge, from the full speed section to the lighthouse.
Fujiwara - Run
└─  First half of North Touge, from the iconic Fujiwara shop to the top of the mountain.
Touge Loop
└─  Circuit-like mountain route with a fast-paced final section and tight hairpins with big elevation changes.
Tofu Delivery Run
└─  The uphill delivery: from the lighthouse by the sea to the village on the mountain.
Sunset Speedway
└─  Outside the touge realm, but a must for CarX racing.
```

<p>
<a href="docs/guide/img/en/27-routes.webp"><img src="media/readme/thumbs/27-routes.webp" width="32%" alt="Routes & ghosts"></a>
<a href="docs/guide/img/en/28-route-editor.webp"><img src="media/readme/thumbs/28-route-editor.webp" width="32%" alt="The route editor"></a>
<a href="docs/sharing/img/610-ghost-race.webp"><img src="media/readme/thumbs/610-ghost-race.webp" width="32%" alt="A ghost on the route"></a>
</p>

### Sharing

[![Sharing](media/readme/sharing.webp)](https://aaturaty.github.io/project-touge/sharing/)

Share tunes, presets, routes and runs as files (tunes also as a short share code; presets also from Setups › Presets). Drop a friend's file in `Shared\Inbox`, preview it and add it with one click. A shared run becomes a ghost you can race on the timer and compare your run against on Last run. See the [sharing walkthrough](https://aaturaty.github.io/project-touge/sharing/).

<p>
<a href="docs/sharing/img/602-share-dialog.webp"><img src="media/readme/thumbs/602-share-dialog.webp" width="32%" alt="Share a setup"></a>
<a href="docs/sharing/img/606-inbox-list.webp"><img src="media/readme/thumbs/606-inbox-list.webp" width="32%" alt="Files waiting in the Inbox"></a>
<a href="docs/sharing/img/611-compare-ghost.webp"><img src="media/readme/thumbs/611-compare-ghost.webp" width="32%" alt="Your run against a ghost"></a>
</p>

## Tuning Bible

[![Project Touge choriso's Tuning Bible](docs/tuning-guide/banner.png)](docs/tuning-guide/README.md)

**[choriso's Tuning Bible](docs/tuning-guide/README.md)** is the long read behind Tune: how CarX Street calculates the car and what each setting really does, from tires and springs to anti-roll bars, dampers, camber and toe, the differential and body dimensions, plus engine, gearing and a glossary. Every claim is marked: ● confirmed in game or in the game code, ◐ simulation, ○ real-car theory.

Read it here, as a [PDF](docs/tuning-guide/Project-Touge-Tuning-Guide.pdf), or inside Touge on the Help page.

## Feedback

Found a bug or a value that is off in game? Use **Settings › About › Report a problem**: it saves a diagnostics file to `Shared` and opens an [issue](https://github.com/aaturaty/project-touge/issues) with your version filled in. Say what you did and attach the file.

## Licence

© aaturaty. All rights reserved. You may download and use Project Touge for free; please do not redistribute it or its code as your own.
CarX Street and its game images and data are © CarX Technologies and belong to their respective owners. Third-party fonts and libraries are listed in `Licenses.txt` inside the download.

