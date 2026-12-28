# Changelog

## 0.51.1 beta (28 Dec 2026)

**0.51.1 in short.** A small update: gearing presets work again, and Touge now works out gearing from your car's own power curve.

◐ marks results from the model that are not yet confirmed by measured runs, and changes that were built and tested but not yet tried in the game.

**Highlights**
- **Gearing presets work again ◐:** choosing one of your saved gearings on Gears & diff now takes it into use.
- **Better final drive suggestions ◐:** they now count the torque curve, boost, engine parts, weight and tire size.
- **Fit gears in Tune ◐:** one press lets the model set every gear and the final drive for your car and route.

**New**
- **Fit gears in Tune ◐:** the button on Gears & diff runs the model's full gearing search once. The result stays as your own Manual gears, and one Undo takes it back.
- **Back to the model value for the differential ◐:** every differential slider in Tune has an **M◐** button, like the Suspension rows.

**Changed**
- **Final drive in With this change ◐:** on Manual gearing, the suggestion after a tire, engine or boost change comes from the calculated route time. Before, it was a plain ratio of tire size and rev limit.
- **Saved gears is now called Gearing preset.**
- **Calmer differential card ◐:** the model's notes on the differential moved behind a small mark. Point at it to read them.

**Fixed**
- **Gearing preset went back to Auto ◐:** picking a preset from the list changed nothing. This was also broken in 0.50 and 0.51.0.
- **Undo after a gearing change ◐:** choosing Auto or a preset now takes one Undo, not two.
- **Stretched power chart ◐:** the chart on Engine no longer grows too tall when you make the window wider.
- **Folder names in the user guide:** the guide now shows the folders of the 0.51 `Data` layout.

## 0.51.0 beta (28 Dec 2026)

**0.51 in short.** Tune sliders that follow your hand again, a cleaner `Data` folder, stricter route-record checks, instant monitor readouts when you release a Tune slider, clearer Tune pages that use a wide window, and a one-click example car on a fresh start.

◐ marks results from the model or the game's physics run outside the game that are not yet confirmed by measured runs, and changes that were built and tested but not yet tried in the game.

**Highlights**
- **Tune sliders follow the first drag ◐:** a press on a Suspension or Gears & diff slider is no longer lost while the previous change is still being calculated.
- **Cleaner `Data` folder ◐:** `Data` is now organised into `My Data`, `Backups`, `Cache` and `Logs` with a `Data\README.txt` guide inside. Existing folders move over once at start-up with lock checks, and route pictures and banners move out of browser storage onto disk.
- **Fairer route records ◐:** only full, measured runs (at least 90 % of the route length and under 250 km/h average) count as records across the timer, Glance, Last run and Runs & records.
- **Faster Tune feedback ◐:** releasing a slider in Tune updates weight, power, front balance, top speed, acceleration and lateral G in the right bar right away, before the full calculation finishes.
- **Clearer Tune pages ◐:** each page has one large title, its chart or picture stands out, and one big number shows what the page is about. Engine now starts with the power curve.
- **Made for wide screens ◐:** in a wide window, Engine, Body & aero and Gears & diff show the controls on the left and a tall chart on the right.
- **Try an example car on first start ◐:** when you open Touge with no saved setups yet, you can open a ready-made C3 AE86 example on North Touge v2 in one click without saving anything to disk.

**New**
- **One-click example car ◐:** on a brand-new start (zero saved setups), **Try an example** opens a model-built C3 AE86 on North Touge v2 straight in Tune so you can explore the charts and monitors first. Nothing is saved until you press Save.
- **Reader diagnostics toggle ◐:** under **Settings › Data & backups**, **Reader diagnostics** is now off by default so Touge does not fill `Data\Logs\Reader\` with session captures unless you turn it on.

**Changed**
- **`Data` folder layout ◐:** your own files now live in `Data\My Data\` (`Tunes`, `Routes`, `Runs`, `Media`), automatic copies in `Data\Backups\` (`Previous`, `Daily`, `Recovery`, `Deleted`), rebuildable run analysis in `Data\Cache\`, and logs in `Data\Logs\`. Old backups and logs prune automatically without touching your runs or setups.
- **Banners and route pictures on disk ◐:** custom share banners, header banners and route start/finish pictures move out of browser storage into `Data\My Data\Media\` and `Data\My Data\Routes\Images\` automatically on start-up, freeing browser storage space while still reading older shared route files with embedded images.
- **Stricter route records ◐:** runs without a measured distance or shorter than 90 % of the route length stay in your run list marked *Not counted* instead of claiming a record in the timer, finish card, Glance or analysis report.
- **Instant slider-release monitors ◐:** releasing a slider in Tune refreshes the right bar immediately without touching any value you read from the game (`✓`), then settles to the full calculation once it completes.
- **Easier sliders ◐:** every slider shows a change the same way in yellow, engine sliders have a row each with full names, and numbers and handles move smoothly to a new value.
- **One look for lists ◐:** the drop-down lists in Drive and the Setups filters now match the rest of Touge and work from the keyboard.
- **Clearer empty states ◐:** Runs & records and Notebook explain what to do next when a car or route has no runs yet.
- **Tuning Bible preload note:** updated the preload description to match the current guide.

**Fixed**
- **Sliders that did not move ◐:** pressing a slider on Suspension or Gears & diff during a calculation did nothing until you let go and pressed again. The drag now starts at once and the value is calculated next.
- **Braking Force and front differential ◐:** Braking Force can be dragged straight away, and so can the front differential of all-wheel-drive cars. Before, only − and + worked.
- **Differential slider scale ◐:** the Accel and Decel handles no longer jump when you start or end a drag.
- **Timer poll overhead ◐:** the route record before a run is cached instead of recalculated on every timer poll, reducing background work while driving.
- **Background analysis during runs ◐:** rebuilding missing analysis caches is deferred while a run is being timed so it does not compete with the game.
- **Corner gaps (`Last run`) ◐:** comparing against a run or ghost handles missing or mismatched corners, route switches and aborted runs cleanly, and reports why a comparison is unavailable.
- **Stretched gear chart ◐:** the chart on Gears & diff no longer looks too tall when you first open the page.
- **Gearing monitor top speed ◐:** removed a stale top-speed readout that could linger in the right bar.
- **Backup picker direction names ◐:** reverse-direction routes now keep their direction label in **Restore a copy**.
- **Run trash and locked files ◐:** deleting a run while analysis is running no longer marks it rejected if you restore it later, and a temporarily locked purge index no longer re-shows permanently deleted runs.
- **English error messages ◐:** replaced a remaining Finnish error string in the English view.
- **Ready-to-run build checks ◐:** clearer feedback when a route or file is still loading.

## 0.50.0 beta (27 Dec 2026)

**0.50 in short.** Touge has a new layout. The three pages are now Build, Tune and Drive, with a page list on the left and the numbers of the open page on the right. Build is one wizard for a new car, Drive takes you from the clock to the next change to try, and the small Glance window is redrawn to match.

◐ marks results from the model or the game's physics run outside the game that are not yet confirmed by measured runs, and changes that were built and tested but not yet tried in the game.

**Highlights**
- New layout ◐: Build, Tune and Drive, each with a page list on the left and its numbers on the right.
- Build is one six-step wizard for a new car, and your open tune waits while you build ◐.
- Drive shows where the last run lost time and suggests one change to try ◐.
- Glance is redrawn: the clock and one gap while you drive, one change at a time after the run ◐.
- The timer now compares your run with the route record, whichever car drove it ◐.

**New**
- **Build wizard ◐:** Car & class, Body & aero, Tires, Engine, Gears & diff and Ready. Start from the stock car, the tune in use, or an import (Part Setup screenshots, xlsx, CSV or JSON). **Model does the rest** fills only the parts you have not chosen. An unfinished build waits, also over a restart.
- **Power when built ◐:** the first step shows for every class about how much power the finished car can have there, at the weight it will have.
- **Lists fitted to your car ◐:** engines, gearboxes and tire sizes are listed with this car's own numbers, fitted to the class.
- **With this change ◐:** when you change a setting by hand in Tune, the bar on the right lists what follows directly from it: spring length at the bump stop, dampers with the spring, final drive with the tire. You take a line with **Use it**. It never balances the whole car again.
- **Set now:** Tune › Overview is one list with Touge's value, the game's value and the change. **Set now** takes you through the open values one at a time.
- **Feels wrong? ◐:** opens from Drive › Last run. Pick the phase and what the car does, and try one change with **Try it**. The runs before and after it give the verdict.
- **Lateral G ◐:** the bar shows the model's lateral G at 100 and 200 km/h.
- **Corner gaps ◐:** Drive › Last run shows for every corner the gap, its three phases (Straight, Braking, Exit) and the reason, against what you pick in **Compared with**: the median, a record, one of your runs or a ghost. Nothing is asked while a run is being timed. Old runs show their old corner numbers until your next finished run on that route.

**Changed**
- **Drive replaces Time ◐:** Timer, Last run, Runs & records, Notebook and Routes & ghosts. On Last run the map, the gap strip and the charts follow the corner you pick. The route editor is a page of its own.
- **Suspension & brakes ◐:** one table with front and rear side by side and the model's value at the end of the row, and six picture tabs under it. On **Auto** the model sets the chassis again when you change a part. One value of your own or a chassis preset makes it **Manual**, and your values stay.
- **Gears & diff ◐:** a slider for each gear, and **Auto** or **Manual**. **Details** adds the step, the shift point and the optimum.
- **Glance ◐:** Timer, Tuner and Engineer are redrawn. Engineer takes one change through three steps: set, drive, result.
- **Timer comparison ◐:** the route record is the default for everybody once after the update. Car record, median and a ghost are still choices under **Race against**.
- **Settings, About and Help ◐:** pages in the same frame instead of windows. **Restore a copy** lists the saved copies of setups, runs, settings and timer data.
- **Guide and Tuning Bible ◐:** *Using Touge step by step* on Help describes the new layout, with new pictures. The Tuning Bible uses the new page names and pictures.
- **Engines in class ◐:** the Engine step counts from the stock engine up, so it no longer calls most engines a possible fit in most classes.
- **Faster model search:** the search for an engine and gearbox gives the same results and took less than half the time in our tests outside the game.
- **The five 1.17 cars ◐:** their Model base setup and advice were measured a second time. The BMW M1 and the Koenigsegg Agera no longer sit below the bump-stop margin.
- **Routes and calibrations ◐:** your own routes and route calibrations are kept in Touge's files only, not also in the browser's storage, so a full browser storage no longer stops them from being saved.

**Removed**
- The header photo strip, the Next step bar, the driving view and the pop-out timer. Glance does the last two.
- **Enter my build** as its own path: use **Import tune** in Build, or type weight, power, front weight and CoG in the bar in Tune.
- The Simple and Advanced levels, the Recalculate bar and its L key. Values are calculated as you change them.
- **No place in the new Tune yet:** the preset mix, *Reset the suspension to the session start*, the character's base setup button and the change timeline. Which of them come back is open.

**Fixed**
- **Deleted runs stay deleted ◐:** a timer run you deleted could come back later. It no longer does.
- **An old run keeps its car ◐:** a timer run brought in from the files no longer takes the car that happens to be open.
- **Corner losses ◐:** time could be counted to the wrong corner when you drove a corner much slower than in the reference. Your old runs are analysed again once per route.
- **Import of a comma-separated tune file ◐:** a row like `Spring Length,100,86` was read as one decimal number, so the front value was wrong and the rear was lost. Front and rear are now read apart.
- **Import tune keeps your build ◐:** **Import tune** on the start page no longer throws away a build you had not finished.
- **Front wing text:** the wing card showed a different drag change than the calculation used. The calculation was right.
- **Engine names, comparisons and error texts:** no more raw codes in the engine list and the setup comparison, and calculation errors are told in plain words.
- **Notebook ◐:** **Restore** works again for runs that were saved with a build.
- **Lighter at rest ◐:** the page no longer reads the controller a second time when the program already does.

## 0.45.0 beta (21 Dec 2026)

**0.45 in short.** The five cars CarX Street 1.17 added are in Touge. The Builder now offers only the drivetrains, rim sizes and body kits the game really sells for each car. The physics Touge runs outside the game was measured again from scratch, so the Model base setup and the Symptom advice changed for every car.

◐ marks results from the model or the game's physics run outside the game that are not yet confirmed by measured runs, and changes that were built and tested but not yet tried in the game.

**Highlights**
- Five new cars from CarX Street 1.17: Bentley Continental GT, BMW M1, Chevrolet Corvette C5, Koenigsegg Agera and Pagani Huayra ◐.
- The Builder's drivetrain list follows the game: front-wheel drive is offered only on the 17 cars that can have it.
- The Model base setup and the Symptom advice come from a new measurement of all cars ◐.
- An old setup that uses a part the game no longer sells is kept as it is and marked with a warning.

**New**
- **Five 1.17 cars ◐:** Bentley Continental GT, BMW M1, Chevrolet Corvette C5, Koenigsegg Agera and Pagani Huayra, with their engines, gearboxes, body kits, slider ranges and pictures from the game's files. Each has its own Model base setup and its own measured effect of every setting. None of them has been driven against Touge's numbers in the game yet.
- **Warning for parts the game no longer sells:** when a saved setup uses a drivetrain or a tyre size that the game no longer offers for that car, Touge keeps your value, marks it with ⚠ and says what to pick instead. It never changes a saved setup by itself.
- **Share as image ◐:** **Setup ▾** and **Share and import** can save a setup as a picture to post or send.
- **Browser storage readout ◐:** Settings › Data shows how much of the browser storage Touge uses, with a warning above 80 %. If the storage fills up, Touge shows a notice that stays until it is solved.
- **Reader summary in Glance ◐:** after F9 the Tuner tab says how many rows were read and how many were skipped.

**Changed**
- **Drivetrain choices:** the Builder used to offer FWD, RWD and AWD on every car. It now offers what the game offers: FWD on 17 cars, and RWD and AWD on the rest.
- **Rim and tyre sizes:** the size menus list only the sizes the game sells.
- **Body kits and fenders:** the ShinobiWorks kits of the RX-7 FD, Silvia S15 and Volvo are in, and three fender rows that were missing are back (Camaro '70 R&T, Mustang RTX Stock and Street X).
- **Front wing drag ◐:** CarX Street 1.17 lowered the drag of the upper front wing tiers. The Builder's table now has the game's values.
- **Model base setup ◐:** Touge measured every car again on its newest copy of the game's physics (gamepad steering as in the game, tyre grip per axle, three repeats per limit). The Model base for springs, anti-roll bars, camber, toe and differential changed on every car.
- **Symptom advice ◐:** the advice uses the same new measurement, so the setting it suggests first can differ from 0.44.
- **Setting effects on lap time ◐:** the per-car table that says how much each setting step changes the lap time was measured again for all cars.

**Fixed**
- **Final drive limits ◐:** the final drive slider keeps to the range of the gearbox tier you picked, as the game does.
- **Lighter while you drive ◐:** Touge answers the game timer's state from memory and writes its files at the lowest priority.

**Known issues**
- **BMW M1, Koenigsegg Agera and Pagani Huayra ◐:** their spring length sliders are short (front up to 108 mm, Agera rear up to 86 mm). With them the Model base sits up to 7 mm below the bump-stop margin Touge aims for, and Touge shows its bump-stop warning. Raise the spring stiffness on that axle if the car bottoms out in the game.
- The new measurement was checked against Touge's own tests, not against timed runs in the game.

## 0.44.0 beta (19 Dec 2026)

**0.44 in short.** Touge now follows CarX Street 1.17: the gearbox, clutch and front wing sliders the game removed are gone from the calculation too, and the model shifts by hand in a fixed 0.04 s. Sliders no longer jump when you grab them, Glance helps you start, and your run times are saved more safely. Touge is now English only. 0.41 was never released, so its changes are in here too.

◐ marks results from the model or the game's physics run outside the game that are not yet confirmed by measured runs, and changes that were built and tested but not yet tried in the game.

**Highlights**
- CarX Street 1.17: Transmission loss, Shift time and Air resistance are fixed values now, in the game and in Touge ◐.
- Sliders don't jump when you grab them, and Shift gives ten times finer control ◐.
- The Reader reads the game's tuning menu in a few seconds and plays a short sound when it is done ◐.
- Your run times are saved more safely: a locked or unreadable file no longer wipes the history.
- English only: the Finnish language switch and the Finnish guides are gone.

**New**
- **Fine slider control ◐:** the sliders in Tune › Adjust, on Overview and in Parts and Build move from where they are instead of jumping to the pointer. Hold **Shift** for ten times finer steps, or move the pointer up or down away from the track to slow it down gradually. Values snap to the game's own steps, and a click without dragging changes nothing. In Parts and Build, Shift + mouse wheel moves the slider you last touched one step, and the plain wheel scrolls the page.
- **Reader sound ◐:** after F9 Glance plays a short rising tone when the Reader wrote rows and a lower one when it found nothing to write or could not read the menu.
- **Start the timer from Glance ◐:** when the game timer is off, Glance's Timer tab says so and has a **start timer** link. On the first run it reminds you to press F9 to arm the timer before you drive.
- **Symptom to Suspension ◐:** the recommended parameter name on a Symptom card is a link. It opens Tune › Adjust › Suspension (Gearing for the diff and gearing values), unfolds the group, highlights the row and puts the focus on its slider. It never changes a value by itself.
- **Notebook trial banner ◐:** while a Symptom suggestion is applied and waits for a timed run, Time › Notebook shows a banner with the changed setting and two buttons, **Open Symptom** and **Dismiss**. It clears itself after a timed run on that route.

**Changed**
- **CarX Street 1.17 ◐:** the game removed the Transmission loss slider (gearbox), the Shift time slider (clutch) and the Air resistance slider (front wing) on the upper part tiers and fixed their values. Touge uses the game's new values, and the Air resistance row is gone from Touge too.
- **Manual shift time ◐:** the calculation shifts by hand in a fixed 0.04 s, inside the range that player runs support. The clutch part's own delay only applies to the game's automatic gearbox, so the clutch no longer changes the shift time; it still sets the clutch's torque.
- **Model times ◐:** with the 1.17 values a fixed build on North Touge is about 1–2 s (0.3–0.5 %) faster in the model than before, and the builder can pick a different build in some classes.
- **English only:** Touge no longer offers Finnish. The EN / FI switch, the Finnish in-app guides and the "Suomeksi" links are gone. If your saved language was Finnish, Touge opens in English. This includes the Glance windows.
- **Reader:** reading now happens in the small Glance window with four readers side by side, so a read took about 4–5 seconds in a trial of a test build. It no longer stops early.
- **Glance Tuner ◐:** the sections follow the game menu's order and headings (Springs with Length before Stiffness, Anti-roll bars, Camber and toe, Dampers, Brakes) and it opens on Springs. The undo link stays visible after the first of the Reader's two passes when rows changed.
- **Drive pickers ◐:** the car and setup pickers on Time › Drive lock while the game timer is armed or running, and unlock if the link to the game is lost.
- **Marks and words:** yellow now means a value changed in Touge that is not in the game yet. "Not saved" is a text mark without colour. A setup is the saved thing, a build is the parts, and **Tune** is only the file type. "Set in game" is something you do; **Apply** only changes the value in Touge.
- **Slider edges** are clearer: the track and the handle edge have at least 3:1 contrast against the panel, also at the ends.
- **Model times are marked ◐** in setup compare and in the Tune strip.
- **Plain English:** the calibration notes and the build note about hand shifting no longer use shorthand such as "the FD" or "spread", and the share image names the car as the game does.
- **Glance:** the Tuner tab keeps fast clicks and tells you when a key press is refused. Only Touge's own answer that the game timer is not running shows "timer is off"; a failed check keeps the last state and the Tuner stays locked while a run is on.
- **Busy Touge:** when too many requests wait at once, Touge answers "busy" instead of looking like a stopped game timer.
- **Lighter in the background:** the builder, Optimoija and the physics fit work at the lowest priority while a run is on, and the analysis after a finish reads far less when you have many runs.
- **Run history:** after a finish the page sends only the new run, and Touge adds it to the file.

**Fixed**
- **Run times could be lost.** Windows can lock a file for a moment (a backup program, antivirus or the file explorer). Touge now tries again, says "File is busy or temporarily locked" when it cannot, and never writes over a file it could not read or treats it as empty. A copy that is shorter than the one on disk is refused unless you restore on purpose, and a broken file is kept. This also covers setups, the run trash, notes, settings and shared parts.
- **A finish could be saved over an older copy:** a finish now waits for a whole run copy that is on its way, and the new run is never added on top of an older or history copy.
- **The Tuner could write mid-run:** a congested Touge no longer looks like a stopped game timer, so Glance's Tuner cannot write while a run is on.
- **+ / − stuck:** the arrows no longer stick on a row whose own value equals the calculator's.
- **R33 V-Spec** is all-wheel drive from the factory, as the game's own transmission says, so the calculator now treats it as AWD ◐.

**Removed**
- The EN / FI switch, the Finnish in-app guides and the guides' Finnish link.
- The Air resistance setting, because CarX Street 1.17 removed it from the game.

**Known limits**
- The five cars CarX Street 1.17 added are not in Touge yet.
- The 0.04 s shift time is chosen from the range player runs support; the exact value in the game is not confirmed ◐.
- Game physics (the built-in physics bench) still shifts in 0.16 s, so its calibration and dyno results are from the earlier shift time until the next bench version ◐.
- The changes marked ◐ were built and tested on a computer but not yet tried in the game.
- Builder gains come from the model and the game's physics outside the game. Two game tests of an engine swap were level with the original engine instead of showing the gain the physics promised ◐.
- The chassis character model behind **Base setup** and **Symptom** was fitted on the earlier version of the physics bench. It will be refitted later ◐.
- The guide pictures still show the old look in a few places.

## 0.40.0 beta (16 Dec 2026)

**0.40 in short.** Every view has a new look, and there is now one small window on top of the game for timing runs and changing your setup. The builder picks engines that still pull at the shift point, the Model chassis only gives values your car's sliders can hold, and Touge tells you when an engine swap costs you engine braking. 0.38 and 0.39 were never released, so their changes are in here too.

◐ marks results from the model or the game's physics run outside the game that are not yet confirmed by measured runs.

**Highlights**
- New look across Build, Tune, Time, Settings and Help.
- Glance: one small window over the game with Timer, Tuner and Engineer tabs.
- Reader: press F9 on Glance's Tuner tab to read the game's tuning menu into your tune ◐.
- Engine wizard can keep your chosen engine and pick its parts for you, keeping power up to the shift point ◐.
- Model chassis stays inside your car's own sliders, and switching car or class asks before dropping unsaved work.

**New**
- **Glance, one window:** 440 × 190, on top of the game, shown with the game timer; **F8** hides and shows it. Timer has the clock, the live gap, the last split, your record and the ghost; Engineer has your latest run against the record and the next step.
- **Glance Tuner:** change suspension, brakes, camber, toe, tire pressure, diff and gears by clicking − / + without leaving the game. **F11** takes the last change back, **save** saves the setup. Nothing is written while a run is on.
- **Reader ◐:** F9 on the Tuner tab takes one picture of the game's tuning menu, reads it on your own computer and writes only the rows it is sure of. One F11 takes the whole read back. The picture is not saved.
- **Choose the engine, let the model pick its parts ◐:** in the wizard's Engine step a chosen engine keeps its place and Touge picks the block, turbo and other parts. Switch to your own parts when you want to lock them.
- **Engine braking notice ◐:** when an engine swap changes the engine braking at the driven wheels by about 20 % or more, Parts and the build sheet say so.
- **Physics dyno ◐:** with Game physics switched on in Settings, Suspension and Symptom show how each change moves the car's balance in short standard tests (direction only, never lap time). Settings › Game physics also shows your calibration status and lets you refit or reset it.
- **Symptoms:** three new ones to pick: the rear lets go suddenly on exit, the car is too sudden, and the car feels sloppy. Each symptom shows whether its advice is confirmed (●) or an estimate (◐).
- **Delete a run from the leaderboard.** Finishes that no car could drive no longer count as records.
- **Game display:** Settings › Timing lets you choose which display the game is on ◐ (not tried with two displays).
- **Notebook:** a line counts how many setup changes you made before the first faster verdict, per route.

**Changed**
- **Power at the shift point ◐:** the builder keeps at least 92 % of the peak power at your shift point, so it no longer favours engines that fade at high revs. On by default; the switch is in the Engine step.
- **Top speed means one thing:** "Top speed, route" is the route model's own top speed in Parts and Gearing, and the limiter notes use your own measured runs when there are some.
- **Gearing note:** the note and the limiter cell now always say the same thing.
- **Gearing ◐:** the chart also shows each gear's own best shift point as a reference. The route time still shifts at 0.90 × the cut. The Gear spacing slider is gone: drag the chart instead.
- **Tire pressure:** the Model chassis default (all drivetrains), guide and driving tips now use 3.0 bar, the fastest in the game. The old 2.0 bar advice and −0.1 bar rear wheelspin tip were removed.
- **Suggestions within the noise:** gearing and engine suggestions that gain 0.3 s or less are marked as within noise and no longer highlighted.
- **Game physics shows direction only:** its seconds are hidden, because they do not repeat well enough to compare small changes.
- **Game physics bench (version 2) ◐:** the built-in physics engine now clears the new-car 2 s front-brake timer at start, and uses the game's mass calculator for stock cars. When you haven't typed a reading, it uses the centre-of-mass height and front weight of the whole car, engine swap and parts included. Earlier native calibration files are marked out of date and can be refitted from Settings › Game physics.
- **Game physics driver ◐:** shifts by hand and takes a wider line through hairpins.
- **Saving:** Save in Touge also marks the setup's values as in game. Glance's **save** does not.
- **Suspension:** the folder Chassis is called Suspension, with Simple and Advanced levels and one line per value.
- **Unsaved work:** switching car, rebuilding for another class and importing a tune for another car ask first whether to save or discard what you have open.
- **Share image:** redrawn, without the trust stamp and the cassette label.
- **Routes:** the game's own 621 routes and their type groups are gone from the lists. Two groups are left: the Project Touge routes and your own. Tofu Delivery Run is new and makes it seven; you get it when you update, too. Every Project Touge route now has a short description, and North Touge v2 is simply North Touge.
- **Deleted runs and setups** are kept for 24 hours instead of 30 days. 0.40 removes older ones from the trash for good.
- **Time › Drive:** Finish and Abort have their own row and the same look as the other buttons. Kilometres and sector times in the split list show one decimal.
- **Time › Analyse:** the target comes first, then where the run lost time, and the setup suggestion last. Small captions under the figures moved behind an info icon.
- **Build › Engine:** the Fuel stretch switch is gone. It did not change the chart, but turning it off changed the model's times. The stretch is part of racing fuel and is always counted ◐.
- **Tune › Chassis › Monitors:** names are no longer cut off, nine readouts show by default, and Choose monitors lets you pick from twelve.
- **Tune › Character & Balance** is as tall as the settings beside it, so the meters have more room.
- **Tune › Chassis charts:** the camber and toe, damper, body roll and spring length pictures are clearly bigger.
- **Drive map:** north is up, as on the game's map; until now the map was a mirror image. Drag it to turn it or to see the elevation, or use **Elevation** and **North**.
- **Analyse map:** north is up here too.
- **Drive car card:** now under the map and as wide as it, with a picture, model time, best run, class fit and main parts.
- **Tune › Gearing:** the front differential card of AWD cars looks like the rear one, without the picture.
- **Importing setups:** values outside the car's slider range move to the limit, and Touge says how many.
- **Settings › Game physics:** Refit says in English why it found no runs to fit.
- **Setup menu:** Recent shows the setup, car and date, without the route. The button in the top bar no longer shows the revision number (R12); it is in the Setups window.
- **All setups:** the list shows power and weight instead of the route and the number of runs, which are now in the panel on the right.
- **Setup trash:** **Empty** deletes everything in it for good, after asking once more.
- **New setups** get a suggested name from the car and class, without the route.
- **Leaderboard:** with one car chosen, each row shows the setup name and the date.
- **North Touge:** a false 44 m dip in the route's height data is gone, so its model times are 0.01–0.02 s longer ◐.
- **Gears and final drive** from the model always land on the game's 0.01 steps.
- **Model chassis:** the springs no longer end a hair under the bump-stop limit on a few light or low cars (Aston Martin Vantage in C1, Altezza, Charger, Maloo, Cresta).
- **Guides on the web** are in English only. Touge itself still has the user guide and the Tuning Bible in English and Finnish (Help, F1).
- **Changing the language** in Settings now updates the whole Analyse view at once.
- **Weight:** the car's weight can be seen and edited wherever you choose parts that change it.
- **Classes:** the calculator rounds power to weight as the game does, so it agrees with the builder at class limits.

**Fixed**
- Sharing: **View** and **Skip** were on top of each other in the list of waiting files, so View could skip the file.
- The Model chassis no longer gives values that the game's sliders cannot hold. This touched 12 cars, the MX-5 and Civic EK9 among them.
- No false bump-stop warning after Build now.
- Symptom advice no longer points the wrong way on setups that are far from the base setup.
- The weight-reduction slider is no longer counted twice when you have typed the game's weight.
- The centre of mass height read from Part Setup is used as it is; the engine was added twice ◐.
- Without that reading, a swapped engine now counts with its own weight and height ◐.
- A finished build no longer goes over its class when you calculate it again.
- A run in the trash is no longer the reference for automatic splits.
- The builder no longer gives the Tesla gearboxes the game does not sell for it.
- If the calculation, a data file or the texts cannot be loaded, Touge now says so.
- Buttons you press while Touge is still starting now work.
- Menus open under their button at Large and Largest text sizes, the small Glance shows one lost and one gained place after a finish, and Compare sizes hides its progress box when done.
- The game-physics test no longer hangs on very slow builds; it stops with a message.
- The leaderboard and the result card after a run show in full; their right edge was cut off.
- The split list shows the sector time during a run, and the gap stands under its own heading.
- "Ready to time?" marks only the rows that need fixing in red.
- Sharing a tune, preset, route or run as a file now opens the folder it was saved in, with the file selected. It opened Documents instead when the path had a space in it.
- A second Touge folder no longer shows the first one's data; starting it while the first is running tells you so.
- An update whose signature does not name its version is refused.
- Crash reports made in the same second no longer overwrite each other.

**Removed**
- The old 420 × 900 Glance and the separate timer window; Glance replaces both. The notebook verdict and the latest run's change are now only in Touge itself.
- **Ctrl+F8:** move Glance by its title bar.
- The shift time field: the game has no such value. The clutch slider list is gone too; the calculation always uses the slider's fastest position.
- The built-in **CalcX** chassis preset and the **Old Meta** gearing profile: Model is now the only built-in one. Setups saved with them still open, and your own presets stay.

**Known limits**
- The route model shifts at 0.90 × the cut for every car. Whether each gear's own best point is faster in the game is not tested yet ◐.
- Builder gains come from the model and the game's physics outside the game. Two game tests of an engine swap (AE86, including on its own chassis) were level with the original engine instead of showing the gain the physics promised ◐.
- The chassis character model behind **Base setup** and **Symptom** was fitted on the earlier version of the physics bench. It will be refitted later ◐.

## 0.37.0 beta (2026-12-08)

**0.37 in short.** 0.34–0.36 were not released, so their changes ship here too. Since 0.33: Racing fuel is now always on and the rev limiter works as in the game: it cuts 5 % above your tuned limiter, and the limiter speeds Touge shows are the speeds the car holds there. Top gears, final drives and route-time estimates move with it. Model builds also follow the game's drivetrain-swap weights and stay inside their class, and a handful of Build and Analyse bugs are fixed.

◐ marks results from the model or the game's physics run outside the game that are not yet confirmed by measured runs.

**Highlights**
- Racing fuel is always on; the Racing fuel choice is gone.
- The limiter cuts at 1.05 × your tuned limiter, and shown limiter speeds are what the car holds on the limiter ◐.
- Generated gearing and route-time estimates change: estimates are slightly slower, about 0.3–1.7 s on North Touge v2 ◐.
- Drivetrain swaps add or remove the weight the game does.
- Each car's limiter speed uses its own limiter step from the game data ◐.
- Top speed on a flat straight stops at the limiter for cars that reach it.
- Open in Tune and Name & save no longer ignore a click while a calculation runs.

**Saved gear profiles:** your own gear profiles store the limiter they were saved with, and its scale changed in 0.30 and again in 0.37. After the first calculation in 0.37, Touge moves each profile you saved to the new scale from its save time, so it should load as you saved it ◐. The save time stands in for the version you saved with, so a profile saved without racing fuel before 0.30, or on an older version after 0.30 came out, can still load about 5 % off: if gears look wrong, check them and save the profile again. A copy of the list from before the move is kept. Two kinds of profile carry no usable save time: profiles you imported from a shared file (unless the share predates 0.30), and profiles saved in the first hour after the change on 7 Dec. These are left as they are and show a ⚠ note under the profile picker: check the gears and save the profile again. Shared gear profiles from 0.37 carry their scale with them.

**New**
- **Held limiter speed ◐:** limiter speeds in Tune › Gearing (Top speed, Limiter on route) and the gear end speeds in Physics check are the speed at the rpm the car holds on the limiter, a little under the cut. Each has an ⓘ: the value is checked in the game on one rear-drive car and reads about 1 % high when the top gear has little pull left at the cut.
- **Engine compare:** each curve ends at its racing-fuel cut, and the legend shows the cut.
- **Diff feel (experimental):** with Game physics switched on in Settings, Tune › Adjust › Gearing has a Diff feel card that shows how power lock, coast lock and preload steps change the car's balance in standard tests. It shows direction only, not lap time.

**Changed**
- **Limiter speed per car ◐:** the speed a car holds on the rev limiter now uses that car's own limiter step from the game data (300, 400 or 500 rpm on most cars) instead of 300 rpm for every car. On cars with a 400 or 500 rpm step, shown top-gear limiter speeds come out slightly lower and some generated top gears and final drives change; the model's estimate there is good to about ±1.1 % (±0.6 % on most 300 rpm cars). The Skyline R31 (100 rpm step) comes out slightly higher; it and the two cars with 390 and 430 rpm steps are not checked yet. The two cars whose game data gives a step of 0 (MX-5 NA cabrio, Tesla Model S Plaid) keep 300 rpm until it is checked in the game.
- **Top speed, flat straight:** for a car that reaches the rev limiter in top gear, Tune and Build now show the speed it holds on the limiter instead of the model's uncapped run, which read about 2 % fast.
- **Package comparison:** the "bump-stop margin crosses" line now uses 0 mm, the same limit as the slider's red zone and the Tune note, instead of 10 mm.
- **Calculation bar:** a setup whose parts differ from the parts it was loaded with now says "Not calculated for these parts:" instead of "Changed since loading:".
- **Racing fuel always on:** the model always assumes racing fuel. Enter my build and the wizard no longer ask, the game sheet's Fuel row reads Racing, Engine compare's Racing fuel chip is a fixed indicator, and the Racing fuel scenario is gone.
- **Rev limiter on racing fuel ◐:** the limiter cuts 5 % above the tuned limiter, as in the game. This reverses the 0.30 change that kept the base limiter on racing fuel; that reading of the game was wrong.
- **Gearing and route times ◐:** speed per rpm follows each gear's own rolling radius, top-gear and limiter speeds use the held limiter rpm, and the model no longer gives the car a little extra power at the wheels. Generated top gears and final drives shift, and route-time estimates are about 0.3–1.7 s slower on North Touge v2.
- **Gear search ◐:** the model's gear search also fine-tunes the middle gears, and every ratio it picks is on the game's 0.01 steps.
- **Class limits:** the optimiser keeps every build it returns inside the class window. With locked parts your current build stays a candidate, so nothing it returns is slower than what you have.
- **Drivetrain swap weight:** swaps use the game's weights: AWD → RWD −10 kg, RWD → AWD +10 kg, FWD → RWD +10 kg, FWD → AWD +20 kg (was +10 or +20 kg for any swap).
- **Wizard defaults:** Use defaults in the wizard's body step now sets full weight reduction including the slider.
- **Base suspension setup:** the model's base setup keeps bump-stop travel on both axles, as in 0.33.
- **Bump-stop margin note:** the "may bottom out over bumps" note in Tune's symptom view now shows only when a bump-stop margin is below 0 mm, the slider's red zone. Before, it asked for 10 mm more than the slider shows and appeared on almost every Model build.

**Fixed**
- Optimise no longer changes your weight-reduction slider and fuel tank when the body is not left to the model.
- Enter my build: a gear the gearbox does not have (6th on a 5-speed car) no longer overwrites the final drive when the build is saved.
- Build sheet: Open in Tune and Name & save were ignored when a calculation had started after the sheet was drawn. The click now waits for the calculation and then saves.
- Analyse: a run without recorded data says "No recorded data for this run" instead of retrying for two minutes with errors, and a run that is still being saved waits instead of failing.
- Tune › Chassis: the Situation rear view draws the car with its glass again instead of a plain outline.
- Notebook › Restore from run sets the model-level fields again instead of reporting them missing.
- Saving a setup whose file changed on disk says "Saved in this browser, Touge did not overwrite the file" again, instead of claiming Touge is not running.
- After loading a setup, the first calculation refreshes its baseline again, so fewer setups open as changed.
- Engine: the route-time Search button is disabled while a run is in progress.
- A run saved while Analyse is still working on an earlier one is now analysed too, instead of being skipped until the next save.
- Game-physics calibration no longer retries a busy request for ever; it waits up to 30 minutes and then stops.
- Parts › Engine: a saved Part Setup value outside its slider's range no longer shows as your own change right after loading.
- Updated the JSON library Touge uses (serde_json 1.0.157) for two security advisories published on 6 Dec 2026.

**Known limits**
- The route model shifts up at 0.90 × the cut. Measured in the game's physics on a straight, that is close to the fastest manual shift on non-turbo engines; turbo engines are fastest a little earlier, and shifting on the limiter is slower ◐.
- The game-physics (Optimoija) calibration of the 41 cars whose limiter step is not 300 rpm was made with 300 rpm and is out of date for those cars ◐.

## 0.33.0 beta (2026-12-06)

**0.33 in short.** A finishing pass over 0.32: the build sheet shows what each part is worth in time, the Notebook fills itself from runs you already analysed, names that were cut off or easy to mix up are fixed, and Touge keeps only the newest unfinished run per route.

◐ marks results from the model or the game's physics run outside the game that are not yet confirmed by measured runs.

**Highlights**
- The build sheet shows how much time each part the model picked is worth.
- The Notebook builds itself from runs you already analysed.
- Only the newest unfinished run per route keeps its data, so the Runs folder stays small.
- Body Stage reads Stock / STG1–STG4 everywhere, also in the change list.
- Saved setups no longer open as changed just because the file format moved on.

**Unfinished runs:** from 0.33, an unfinished run keeps its data (raw data and analysis) only while it is the route's newest run. Its time and splits always stay. The first start of 0.33 applies this to all your routes at once, and the removed data does not go to `Deleted\`, so it cannot be restored. If you want to keep old unfinished runs, copy the `Data\Runs` folder before you update. Finished runs are never touched.

**Your folder is the same as in 0.25.0:**

```
Project Touge\
  Project Touge.exe
  README.txt
  Shared\            tunes, runs, ghosts and routes you export; Inbox\ for files from friends
  Data\              everything Touge keeps for itself (settings, tunes, routes, runs, logs)
    Tunes\Notebook\  one notebook file per car
    Runs\<route>\Deleted\  runs you deleted, kept for 30 days so you can restore them
```

**New in 0.33**
- **Time effect in the build sheet ◐:** each row the model chose shows how much faster the build is with it than with the stock part, calculated in the background after the result. A dash says why when there is no number (for example the stock part leaves the class). The effects do not add up to the total.
- **Notebook fills itself:** a route you analysed before the Notebook existed, or before its format changed, now gets its rows from the existing analysis. "Building the notebook" shows while it works. Other routes fill when you open them ◐.
- **Notebook names engine settings:** Part Setup rows read like the Parts table ("ECU · Rev Limiter") instead of "other value".
- **First-run Notebook:** an empty Notebook explains itself and has one **Go to Drive** button.

**Changed**
- **Unfinished runs:** only the route's newest unfinished run keeps its data (see above). The 14-day grace period is gone.
- **Body Stage names:** Build, the wizard, Parts › Aero and body, the change list and Setup compare all read Stock / STG1–STG4 ("STG4 → STG2" instead of "– → 2"). A setup without a stored stage shows the stage the calculation uses.
- **Two CoG heights, two names:** Parts shows "CoG (physics)" in inches; Tune › Other shows "Center of Mass Height (Part Setup)" in % of body height. Each tooltip says the other is a different quantity.
- **Chassis panels:** "How to read this" and the damper explanations are an ⓘ next to the heading. The chart and Character & balance panels have one ⠿ menu for Collapse, Hide and moving them.
- **Overview:** Mark as in game and Adjust share one row, the first game screen has **< Other** back to Adjust › Other, and engine names no longer break in the middle.
- **Enter my build:** engine part names wrap instead of being cut, and a Part Setup row that the installed tier fixes says so in one line instead of showing an empty field.
- **Time tooltips:** the VFD chip and the status lights explain themselves, and the Notebook hides filters when there is nothing to filter.
- **About › Help and feedback** and README: the Discord display name is choriso.

**Fixed**
- Saved setups opened as "Changed since calculation" only because they were saved in an older format (tire size notation, mass). A setup whose engine Part Setup value is rounded on load can still show as changed.
- No more 503 errors in the console when the page loads: the timer reads now wait for the game timer to start.
- The Tune › Parts preset default name follows the UI language.

## 0.32.0 beta (2026-12-04)

**0.32 in short.** Tune gets the same frame as Parts: Chassis, Gearing and Other are tabs with a status line each, the controls sit next to what they change, every slider shows only its value and how far it moved from your saved setup, and one calculation bar tells you what the numbers were calculated with. Settings and Help are smaller dialogs that fit without scrolling.

◐ marks results from the model or the game's physics run outside the game that are not yet confirmed by measured runs.

**Highlights**
- Chassis shows front and rear side by side, with springs, bars, arms, dampers, brakes and tires in one table.
- Gearing fits on one screen: chart, ratio table, final drive and gear spacing together.
- Compare up to three engines with the chart staying in view while you move the sliders.
- Sliders show only the value and the change from your saved setup, never stock numbers.
- One calculation bar in Parts, Chassis, Gearing and Other: what the numbers use, whether they are up to date, and **Recalculate** (key **L**).
- Recent setups open from a submenu, and saved setups show the game's car and engine names.

**Your folder is the same as in 0.25.0:**

```
Project Touge\
  Project Touge.exe
  README.txt
  Shared\            tunes, runs, ghosts and routes you export; Inbox\ for files from friends
  Data\              everything Touge keeps for itself (settings, tunes, routes, runs, logs)
    Tunes\Notebook\  one notebook file per car
    Runs\<route>\Deleted\  runs you deleted, kept for 30 days so you can restore them
```

**New in 0.32**
- **Adjust tabs:** Parts, Chassis, Gearing and Other are folder tabs with a short status line each (tire and engine, notes, final drive, weight and front share). One bar under the tabs shows unsaved changes with **Revert** and **Save setup**.
- **Chassis table:** every setting in one table with Front and Rear columns and a model value button per row. Spring length now sits under springs, and the front suspension arms (caster, Ackermann, steering angle) moved here from Other.
- **Three Chassis views:** Simple (table and the balance panel), Advanced (compact table, chart focus with Situation and Springs, and the panel) and Settings only. In Advanced, a row name picks the chart.
- **Character first:** the right panel opens on Character, with short one-line scale ends. Balance has the suspension values and the drag bars, Monitors the route-level numbers.
- **Gearing on one screen:** an effect row (route time ◐, limiter on route, top speeds, 0–100 ◐, time to top speed), a 300 px sawtooth with the ratio table under it, and final drive and gear spacing side by side.
- **Other as game readings:** weight, weight in front and center of mass height as meters against the model, brakes, and a spacers and fender room table. Tire sizes live in Parts › Tires.
- **Engine compare:** up to three engines in columns with the chart kept in view, one Racing fuel switch for all, and three tabs: Part setup, Parts and Game values. Each engine shows its class fit in this car (◐).
- **Settings and Help:** both are 880 px dialogs. Settings has General, Data and backups, Timing, Game physics and About; Help has Getting started, marks, guides and the keyboard on one page.
- **Calculation bar:** "Calculated with" and the inputs, **✓ Up to date** or a yellow "Changed since calculation:" with what changed, and **Recalculate** (L on Tune). It sits right above what the calculation changes.
- **Diff in Parts:** Drivetrain › Differential has Accel, Decel and Preload sliders with − and +, and they change your setup like the Gearing diff rows.
- **Setup menu:** smaller, with **Recent** as a submenu that opens your last four setups beside it.

**Changed**
- **One slider:** Tires › Spacer, Aero and body, Engine › Part setup and Drivetrain › Differential use the same slider as Chassis: − and + buttons, ticks at the game's steps, the value on the right and the change under it.
- **Calmer text:** sentences and help lines use the body font, numbers stay mono, and groups are split by a thin line with a title instead of a coloured left edge.
- **Engine parts:** the Parts title and **Choose yourself** sit on their own row above the matrix, ≑ follows the part name, and the matrix is only as wide as it needs to be.
- **Room and offset:** Other shows "room 4.8 cm ◐" under each tire size (⚠ only when a tire sticks out), and Parts › Tires shows the wheel offset sum under the Spacer slider.
- **Only changes are shown:** no stock or step text beside sliders. A changed value turns yellow with the change from your saved setup under it. Stock values remain in tooltips.
- **Shorter labels:** the calculation basis reads like "Tire size · Engine S02 → RDA T · 930 → 886 kg", engines are named by their game code with T for turbo, and diff sliders read Accel, Decel and Preload.
- **Saved setups** show the game's car code and engine, for example "E86 · GE4".
- **Gearing note** sits last and folded; the field reads **Your measured top speed here**.
- **Build sheet:** the name field and Save are one group next to **Open in Tune**.
- **Your routes** no longer lists the old North Touge AP004 event route. Its runs are kept.
- **Settings › Shut down Touge** moved to the power button in the header.

## 0.31.0 beta (2026-12-04)

**0.31 in short.** Build starts in your Garage and shows the class window from the moment you pick a car. The model build and the build you type in from the game end in the same build sheet. Parts gets a frame with one tab per part, and engines show which classes they can be built into.

◐ marks results from the model or the game's physics run outside the game that are not yet confirmed by measured runs.

**Your folder is the same as in 0.25.0:**

```
Project Touge\
  Project Touge.exe
  README.txt
  Shared\            tunes, runs, ghosts and routes you export; Inbox\ for files from friends
  Data\              everything Touge keeps for itself (settings, tunes, routes, runs, logs)
    Tunes\Notebook\  one notebook file per car
    Runs\<route>\Deleted\  runs you deleted, kept for 30 days so you can restore them
```

**New**
- **Garage:** Build opens with your current setup on a Continue card: its class window, model time, your best run, the next step and **Rebuild for another class**. Without an open setup you get three doors: build with the model, enter your build, or open a saved setup.
- **Class window from the start:** as soon as a car is chosen, a class strip shows the class's hp/t window, where your build sits in it and the power the class allows at your weight.
- **Engine class search (`◐`):** the Engine step lists your own and buyable engines as cards. Each card shows the engine's range from its weakest to its strongest build and whether that range meets your class, so an engine you can build down into a class is not marked out of class. The ranges are the model's estimate until checked in the game.
- **One build sheet:** the model build and **Enter my build** both end in the same sheet: class fit, the model time difference to stock, your saved setup or the build before, and each part with where it came from (you, the model or defaults).
- **Rebuild for another class:** lists every class with your build's place in it and starts the wizard with the same car and the new class. The new build is saved as a new setup; the original is never changed, and leaving the wizard before saving brings it back.
- **Parts frame:** Tune › Parts has a tab for Tires, Aero and body, Engine, Drivetrain and Physics check. The engine tab has a dyno with a cursor and a compare lane, the aero tab a front and rear downforce chart, and the drivetrain tab a shift chart with the power profile.

**Changed**
- **One mass and one hp/t everywhere:** the wizard, the Garage, Parts and the build sheet now show the same mass and power-to-weight, and the hp/t is your shown power over your shown mass. Before, the wizard left part of the car's mass out and the class check did not count your in-game weight reading, so the wizard could say "in class" while the sheet said "outside".
- **Weight reduction slider** shows the step and the kilograms it removes, the same number in the wizard and in Parts.
- **Enter my build** uses the wizard's frame: a drop zone for screenshots, one card per part with Read, Typed, From your build or Missing, and the in-game readings in their own card.
- **Top-gear band (`◐`):** the band the model aims the top gear at now follows each car's own top speed on the route instead of one 255–260 km/h cap. On measured C3 routes the measured top speed stays the floor.
- **Speed per engine rpm (`◐`):** the model's speed per rpm now grows with speed gear by gear, as measured in the game, so shown limiter speeds in the top gears are no longer about 2 % low above 250 km/h.
- **The wizard and the build sheet** use the full window width.

## 0.30.0 beta (2026-12-03)

**0.30 in short.** Build and Parts follow the order the model calculates in. Tune is calmer, Drive and Build open with what you need next, the whole interface shares one look, race fuel no longer raises the rev limiter, and Touge starts faster.

◐ marks results from the model or the game's physics run outside the game that are not yet confirmed by measured runs.

**Your folder is the same as in 0.25.0:**

```
Project Touge\
  Project Touge.exe
  README.txt
  Shared\            tunes, runs, ghosts and routes you export; Inbox\ for files from friends
  Data\              everything Touge keeps for itself (settings, tunes, routes, runs, logs)
    Tunes\Notebook\  one notebook file per car
    Runs\<route>\Deleted\  runs you deleted, kept for 30 days so you can restore them
```

**New**
- **Continue card:** when you come back, Build opens with your current setup, its model time, your best finished run on the route and the one next step.
- **Parts in calculation order:** Tires, Aero and body, Engine and Gearbox come in the order the model uses them, in Parts and in the build wizard.
- **Engine module:** the power curve sits above every slider your parts allow, and you can compare it with a snapshot, stock or your previous engine.
- **Tire drawing:** the tire top view shows track and wheelbase as dimension lines and tells you whether the tire still fits under the fender.
- **Bottoming-out symptom and Feel quick picks:** Symptom tells bottoming out from bounce, and Feel offers ready answers for the most common complaints.
- **Build snapshot per run:** every timed run remembers the tires, weight, drivetrain and power it was driven with, so the Notebook keeps runs with different builds apart.
- **Pooled repeats in the Notebook (`◐`):** when you try the same single change more than once, the Notebook shows the combined effect with its uncertainty.
- **Route filter:** Routes shows sprint routes by default. One click adds circuit, drift, gymkhana and drag routes.
- **One look across the app:** every readout and card now shares the same surface, text style and spacing, each view has one main thing to look at, the keyboard focus ring is visible everywhere, and the background map is sharp only at the edges so it never fights the content.
- **Gearing:** Final drive and Gear spacing sit in one box. The diff has one title row, and AWD cars get a separate Front diff and Rear diff. Profile save and delete are icon buttons beside the profile list.
- **Fender chip:** grey normally, a warning near the limit, red only when the tire sticks out past the fender.

**Changed**
- **Faster start:** a new page version no longer freezes Touge for seconds while your own routes are prepared, and a first start shows the stock car's time within a few seconds, before the optimiser finishes.
- **Race fuel and the rev limiter (`◐`):** race fuel keeps the base rev limiter, as in the game, so model top speeds on long straights drop to about 255 km/h on the reference cars and route times move by −0.3 to +0.1 s.
- **Transmission loss follows your drivetrain:** the model uses the drivetrain you selected and your gearbox part, so an AWD car swapped to RWD no longer carries the extra AWD loss.
- **Game physics optimiser (`◐`):** it now uses the most thorough test driver by default. A second driver checks the result only on routes that driver knows well.
- **Tune is calmer:** My view is gone, Adjust shows every folder, values that match the game carry no GAME mark, and the S / M / L effect chips appear only in Advanced.
- **One tire notation:** tire sizes read the same everywhere: the game's base size plus your profile setting.
- **Build wizard:** one set of buttons on every step. **Keep** on the Engine step keeps the parts you see, and the result marks each row as model, default or your own choice.
- **Drive first run:** the split list has column heads, the first-run card sits above the map, and the clock and splits stay in view at 1080p.
- **Setups and settings:** a double-click opens a setup, Stabilization is saved as soon as you change it, and the power button only turns red when you point at it.
- **The Next bar can be turned off for good:** after the **×**, choose **Turn the bar off**, or use **Settings › General › Next step bar** (On / Off).
- **Readable text:** chart labels and small interface text are larger, and animations feel the same everywhere.
- **Opening a saved setup** refreshes its model time after a model update, so the Setups list and the notice you see on opening agree.

**Fixed**
- **Saved setups** are always read from your current tunes file. Before, an older daily backup copy could win if its file date was newer, for example after you copied your Data folder, and you could lose recent setups.
- **Old setups** open without unsaved changes you did not make, and your own weight no longer counts as a change by itself.
- **The top bar** no longer jumps when the unsaved-changes counter appears, so clicks land where you aim.
- **Overview** redraws as soon as a calculation finishes.
- **Toasts and the Next card** no longer cover each other, and only one chart tooltip is open at a time.
- **Analyse** says why a run has no analysis yet and lets you open Drive from there; corner names no longer overlap.
- **Symptom cards:** **Apply** now confirms the card ("Applied: …") instead of offering a new step on every press, so values no longer creep up or down when you click twice.
- **Chassis Advanced** no longer shows an empty chart for Spring length and Camber and toe, and the top speed field works.

## 0.25.0 beta (2026-12-02)

**0.25 in short.** Faster, route-aware engine building (`◐`), two-driver verification in the game-physics optimiser (`◐`), a cleaner 1080p workspace across Build, Tune, Gearing and Drive, and 90s JDM cockpit touches (custom header banners, VFD readiness telltale, and an RPM shift-bar in Gearing).

◐ marks results from the model or the game's physics run outside the game that are not yet confirmed by measured runs.

**Your folder is the same as in 0.24.0:**

```
Project Touge\
  Project Touge.exe
  README.txt
  Shared\            tunes, runs, ghosts and routes you export; Inbox\ for files from friends
  Data\              everything Touge keeps for itself (settings, tunes, routes, runs, logs)
    Tunes\Notebook\  one notebook file per car
    Runs\<route>\Deleted\  runs you deleted, kept for 30 days so you can restore them
```

**New**
- **Route-aware engine screening & 6-slider refinement (`◐`):** building with a free engine now screens every fitting engine directly on the selected route (trying both stock-greedy and lightweight high-tier part seeds), refines all six engine tune sliders (including peak torque fall) against route time with strict class bounds, and finalises distinct engines instead of spending budget twice on the same engine with two gearboxes.
- **Base setup is more consistent across cars (`◐`).** Exit behaviour (power oversteer vs. push) now matches the game's physics for 125 cars far more often than before.
- **Two-driver check in Game physics (Optimiser, `◐`):** when a winning row passes confirmation, Touge checks it with a second test driver where available (12 North Touge v2 cars). Agreed rows read **confirmed (2 drivers)**; rows where the two drivers disagree downgrade to **driver-dependent — test in game** instead of stamping them confirmed. Single-driver cars carry an `ⓘ` note in the tooltip.
- **Chassis Advanced auto-focus & 3-tab instrument column:** in Tune › Adjust › Chassis (Advanced), one chassis section opens at a time while the others show a one-line summary, charts switch via tabs, and the right column now holds three tabs (**Character ◐**, **Balance & numbers**, **Monitors**) so the full workspace fits 1920×1080 without scrolling.
- **Source stamps & effect chips in Chassis:** every Chassis slider row shows `GAME`, `OWN` (yellow for your own changes only) or `MODEL ◐`, plus a compact `S` / `M` / `L` effect chip with a hover explanation and legend.
- **Gearing 24-segment RPM Shift-bar & monitors card (`◐`):** shows the power band and post-shift gear drops inside the segments, integrates **Accelerate** and the shift light into the bar header, gives Final drive and Gear spacing full width with rubber range buttons, and organises the right column into a tabbed **Effect / Power band & drops** monitors card.
- **VFD Telltale readiness strip:** the Time tab's readiness chip now displays six bare VFD segments (`GAME`, `CARX`, `CLOCK`, `SPEED`, `PAD`, `SYS`) without a wrapper box and with `⚠` fault counts; clicking or hovering opens the full checklist popover.
- **Custom header banners & tab-switch tape noise:** Settings › General lets you upload your own images to join the random header photo rotation (stored locally in the browser), and switching tabs triggers a brief VHS tracking jump (disabled when Windows reduces motion).
- **Analyse quick actions:** the Next card buttons now read **Fix in Tune** and **Practice this corner**, and every row of the Analyse Leaderboard has a one-click **Compare** button to load it as Run B.
- **Old decel-lock offset notice:** when an older saved tune stores lock on deceleration as an offset that lands well below today's model base, Gearing flags it and offers **Use model value** (explicit own values are left untouched).

**Changed**
- **Drive & Gearing fit 1080p cleanly:** Drive uses two lanes (clock + Latest runs / Leaderboard on the left, wide route map on the right); Gearing gives the sawtooth the full column width and puts Final drive and Gear spacing side by side on wide windows.
- **Tune sliders match game steps:** springs and anti-roll bars step by 1 kN/m, dampers by 100, camber and toe by 0.1; two-row layout with a fader-cap thumb that grabs without jumping, SI units (`kN/m`) never uppercased, and a sliding underline on sub-tabs.
- **Build wizard steps 3–5 unified:** Engine, Drivetrain and Tires share the same component-row layout, underline pickers, fixed work-area height, and live result rail.
- **Next step moved to a floating card:** appears at the bottom right and can be dismissed; model route time is no longer shown in the top bar while tuning.
- **Upshift kick calibration (`◐`):** the route model's upshift kick factor moved from `1.26` to `1.23` (median of the native straight-line test, no traction control), shifting model route times by roughly +0.02…+0.09 s.
- **Open → clutch diff swap in Optimiser (`◐`):** now reports direction only (**faster, size uncertain**), without a seconds estimate.
- **Race engineer: fewer false "all clear" verdicts (`◐`).** A car that understeers on every lap no longer teaches the engineer that understeer is normal for it. Verdicts also err slightly on the cautious side now.
- **Symptom minimap rotation hint:** when minimap rotation is unreliable in a run, the Symptom card now includes the borderless-window + default-HUD check hint.

**Fixed**
- **Engine optimiser weight-reduction bug:** detuned engines that need a negative rev-limiter at maximum weight reduction (such as Yaris GR and RX-8) no longer drop −80 kg of weight reduction during fitting.
- **Setup export missing rows:** a missing spring length, spring stiffness, anti-roll bar or tyre pressure row in a game-physics setup export now falls back to the car's factory value in the native unit instead of the raw game unit.
- **Panel layout persistence:** Tune panel order and collapsed states now restore cleanly across reloads.
- **Tune › Parts at 1150 px:** parts grid buttons stay readable at `--fs-xs` (12 px) and differential pills wrap cleanly without clipping.
- **Chassis visibility in Advanced mode:** switching from Tune › Adjust › Chassis to Symptom, Overview, or another Adjust folder while in Advanced mode no longer leaves the Chassis panel visible underneath.
- **Analyse zoomed map cursor & route name:** zooming into a corner on Time › Analyse now keeps the cursor and ghost markers scaled to screen size on both the main map and minimap, and hides the top-right route name label while the zoom bar is open.
- **Run analysis polling:** requesting setup symptoms while a new run's analysis is still finishing no longer logs 404 errors in the console.

## 0.24.0 beta (2026-11-29)

**0.24 in short.** A layout pass over Tune, Build and Analyse: pick parts without leaving Tune, see front and rear chassis settings side by side, and spot your costliest corners at a glance. ◐ marks results from the model or the game's physics run outside the game that are not yet confirmed by measured runs.

**Your folder is the same as in 0.23.1.**

**New**
- **Tune › Parts quick grid:** under the model's suggestion, one compact grid holds the engine part tiers, gearbox, drivetrain and diff, body and aero, and tyres. Click a tier to change the part; each section shows the model's suggestion next to your choice.
- **Front | Rear pairs in Adjust › Chassis:** in the Simple view on a wide window, each front slider sits next to its rear pair (springs, ride height, anti-roll bars, dampers, geometry), so the whole chassis fits on one page. The Advanced view keeps one slider per row, so its charts stay beside the slider they explain.
- **My view sliders in two columns** on a window 1360 px or wider, front and rear side by side. Edit mode stays one column.
- **Analyse loss bars:** the worst corners list draws a bar for how much time each corner costs against your median, scaled to the worst one.

**Changed**
- **All / My view** sits at the right end of the Adjust row, next to the Simple / Advanced view selector, and looks like it.
- **Build › Path B** shows its parts and the result side by side as one workbench, with the change summary under them.
- **My Monitor tiles** in Adjust › Chassis use the same background as the rest of the column.
- **Symptom** phases and chips take less room.
- **HUD:** the clock updates its digits in place instead of redrawing them on every poll.

## 0.23.1 beta (2026-11-29)

**0.23.1 in short.** A fix release after a full review of 0.23.0: the tyre picker updates right away, the leaderboard shows one row per car and setup, the calculator uses your build's own rev limiter and engine braking, and the app is hardened against bad input and other programs on your PC. ◐ marks results from the model or the game's physics run outside the game that are not yet confirmed by measured runs.

**Your folder is the same as in 0.23.0.**

**Fixed**
- **Tyre profile picker:** changing a tyre profile in 01 Build › Build with the model, Path A and Tune › Other now updates the step and its results at once, instead of only after the next change.
- **Leaderboard, one row per setup:** Drive › Leaderboard and Analyse › Leaderboard rank the fastest finished run of each car and setup, so twelve runs with the same setup no longer fill twelve rows. Run statistics (median, best 5, progress chart, Runs in Cars and setups) still count every finished run.
- **Calculator rev limiter:** the setup calculator now uses your build's own rev limiter (engine and parts, plus racing fuel) instead of the stock engine's, so its gearing and shift points match the build.
- **Lift-off warning:** uses the car's own engine braking instead of a common default, and checks the preload and lock on deceleration you set yourself on the Tune page (◐).
- **Notebook memory:** "you already tried this" now matches spring and other percentage steps by the right size of step.
- **Diff feedback in a test:** when a test changed the diff together with other settings, the lift-off effect is no longer credited to the other settings.
- **Toe** in the base setup stays inside the car's toe slider range.
- **Glance and HUD** close together with the main window, and Glance reopens reliably right after closing.
- Accessibility and wording fixes (focus rings, screen reader labels, "Apply in game").

**Changed**
- **Hardening:** the app's pages run under a strict content security policy, request bodies are size-limited, the run trash and backups only touch Touge's own folders, update files are checked for size and contents and a failed restart after an update puts the previous version back, and missing or broken numbers in car or route data are refused instead of producing a time.
- **Shift cost** in Analyse › Shift points uses the same drivetrain loss as the lap-time model (◐).

## 0.23.0 beta (2026-11-29)

**0.23 in short.** Touge gets a focused 90s JDM touge refresh — a calm contoured backdrop, 2.5D route silhouettes showing elevation alongside the road, a Chassis MFD instrument frame with mechanical detent sliders, an upgraded HUD overlay with a 300 px COMPACT mode, redesigned live Chassis charts, a sticky corner minimap in Analyse, and paddock micro-details across Tune and Share.

◐ marks results from the model or the game's physics run outside the game that are not yet confirmed by measured runs.

**Your folder is the same as in 0.22, with one addition:**

```text
Project Touge\
  Project Touge.exe
  README.txt
  Shared\            tunes, runs, ghosts and routes you export; Inbox\ for files from friends
  Data\              everything Touge keeps for itself (settings, tunes, routes, runs, logs)
    Tunes\Notebook\  one notebook file per car
    Runs\<route>\Deleted\  runs you deleted, kept for 30 days so you can restore them
```

**New**
- **Restore from a backup:** Settings › Data and backups › Restore from a backup lists the copies Touge keeps of your setups, run times and app data (the previous save and one copy per day), each with its date, size and how many setups or runs it holds. **Restore** first keeps the current file as a copy, so nothing is lost, then loads the backup.
- **Run trash:** **Delete** on a row of Latest runs works for every run, also analysed ones. **Undo** brings it back for 9 seconds, and after that **Trash · N** keeps it for 30 days with **Restore**, which puts back its time, telemetry and analysis. A deleted run leaves the leaderboard, Analyse and the car notebook, and its number is never given to a new run.
- **◐ Not saved to file yet:** a quiet mark next to the Setup button shows while a change is waiting to be written to the Data folder, or when the last save failed. Click it to open Settings › Data and backups.
- **First run card on Drive:** until your first run reaches the finish, Time › Drive opens with one card: **1 Choose your car**, **2 Start the game timer**, **3 Drive**. Each step ticks itself off when it is done (car chosen, timer running, run in progress), its button uses the same action as elsewhere in Touge, and the card goes away after your first finished run. It replaces the first-run list in the readiness column.
- **Limiter warning on every route:** in Adjust › Gearing, **Limiter on route** now also checks routes without game measurements. There the target band comes from your own runs with this car on the route (their top speed × 1.04–1.06, ◐), and a line under the cell names the source: game data ●, your runs ◐ or model ◐. Runs you drive during the session reach the band within a minute.
- **Preload feel window:** under the diff in Gearing and in My view's diff card, Touge shows the preload range that suits the car's driven-axle load ("Preload feel window 0–132 Nm ◐"), and the preload slider shades the part above it. Preload is a feel setting: no lap-time claim, and a value you set yourself is kept.
- **Lift-off warning:** on rear-drive cars, when preload plus lock on deceleration is low for the car, the diff shows "Rear may get nervous on lift ◐" with the lift-off lock against its target. Raise lock on deceleration first, then preload inside the window (game physics run outside the game, not game-tested).
- **Glance:** a small second window for beside the game or on a second screen. **Open Glance** in the Drive session row, **G** on the Time tab or Settings › Timing. It shows the clock and gap, your splits, the open test's progress (Before 2 · After 3), the next step and the latest verdict; without an open test, your latest run and what changed from the run before. It opens where you left it, does not take the focus from the game, and **Keep on top** (off by default, remembered) holds it over a borderless or windowed game. When Touge has not read your newest run yet, Glance says so instead of showing an old step.
- **Time › Notebook:** the car notebook has its own tab in Time. Every judged setup change is listed newest first with what changed, the verdict per corner class (● full, ◐ estimate or direction), the lap difference and your Feel note, which you can write or edit right there. Filter by route, setting, verdict and feel notes; a change you made and later undid on the same route shows as an A → B → A pair. **Open in Notebook** in Analyse and on Symptom's notebook line takes you there.
- **Restore from the notebook:** **Restore** on either side of a change puts that setup back without ever overwriting a saved setup. If the setup you used then still has the same values, Touge opens it; otherwise it saves a new setup named "setup name · run N", with **Undo**. Runs do not store tyre size, so a restore keeps your current tyres and says so.
- **2.5D route silhouettes (Build, Drive & Share Card):** routes with 3D geometry now render as an oriented 2.5D silhouette showing both the road shape and relative elevation from sage to cream, with loop routes automatically drawn top-down (`0°`). Drive places your live car (sodium), ghost (teal), and split labels directly on the silhouette.
- **Redesigned Chassis charts & MFD frame (02 Tune › Chassis):**
  - **Character card** displays all six handling measures in two clean groups (`◐`).
  - **Body Roll** and **Alignment Jig** update live as you drag springs, ARBs, spring length, camber, or toe, framed inside a unified MFD bezel with `LIVE` / `HOLD` readout and mechanical detent graduations on Tune sliders.
- **Sticky corner minimap (03 Time › Analyse):** scrolling through corner-by-corner time loss keeps a compact route minimap pinned in view (`Follow` / `Full` and `↑ Map`) with the active corner highlighted.
- **Upgraded HUD overlay & 300 px COMPACT mode:** adds status lights, a short startup self-test, a zero-centred delta bar, a route progress ribbon, and a `COMPACT` toggle (in the HUD and Settings › Timing) that remembers both compact state and window position.
- **Share Card route badge & trust stamp:** exported setup cards now include the route's 2.5D silhouette, elevation span, `車走道` footer strip, cassette tag, record sticker, and an honest timing stamp (`TIMED IN GAME` only for game-timer runs; `◐ MANUAL TIME` or `◐ MODEL SPEC` otherwise).
- **Paddock micro-details:**
  - **Overview `SET` stamp & progress bridge:** check off rows as you type them into CarX Street.
  - **Corner CAD stamp (`◐`):** compact corner arc with turn angle from route geometry and three-phase braking / turn-in / exit timing in Analyse.
  - **Cassette-spine setup shelf & `REV` badge:** quick visual switching between saved setups (with spine stripes remaining visible in the table on narrow windows).
  - **Shift-light cue (`◐`):** brief cream shift flash at model shift points during Gearing acceleration playback.

**Changed**
- **Readiness check** also says when Touge cannot save to its Data folder (for example inside Program Files or on a full drive) and when a data file could not be read and was kept as a `.broken` copy, with a link to the restore list.
- **Newer files are protected for setups and run times too:** `tunes.json` and `run-times.json` now carry a format version, and a file written by a newer Project Touge is never overwritten by an older one. Run times also get a daily backup copy in `Data\Tunes\History`.
- **No leftover game physics processes:** if Touge crashes or is ended from Task Manager while the game physics bench or Optimizer is running, Windows now ends its helper processes too, so nothing keeps the CPU busy or blocks the next update.
- **Safer updates:** the release version is now part of the signed update file, and Update now checks it against the release before installing.
- **Tune has three modes:** Symptom · Adjust · Overview. **My view** is now a view inside Adjust: switch between **All** and **My view** at the right end of the folder row, and Touge remembers it. Old links and the start page Tune › My view open Adjust with My view.
- **Touge night backdrop & tactile buttons:** static six-curve sage contour backdrop masked cleanly behind content; primary actions use an 8° cut matching `峠`, and saving a setup triggers a single 180 ms headlight brightness flash (disabled when Windows reduces motion).
- **HUD colour rules:** the timer overlay now matches the main app — `ARMED` and `NEW RECORD` in sodium orange, warnings prefixed with `⚠` in cream, move/unlock mode in sage, and no yellow (reserved strictly for unsaved setup changes).
- **Consistent secondary series colour:** rear axle curves in Chassis and ghost traces in Drive/Analyse share the same teal (`#61bdb2`) across the app.

**Fixed**
- **Reset in Chassis HOLD:** Reset now stays available while Chassis MFD is in `HOLD`.

## 0.22.0 beta (2026-11-28)

**0.22 in short.** The race engineer now calibrates its noise limits from your own runs, so a clear verdict can become a full ● verdict, and it only counts runs whose car Touge confirmed from the gear ratios. The test card shows how far you are from a verdict and draws it as a chart, Apply walks you to the right game page, and the leaderboard shows every car. ◐ marks results from the model or the game's physics run outside the game that are not yet confirmed by measured runs.

**Your folder is the same as in 0.21:**

```text
Project Touge\
  Project Touge.exe
  README.txt
  Shared\            tunes, runs, ghosts and routes you export; Inbox\ for files from friends
  Data\              everything Touge keeps for itself (settings, tunes, routes, runs, logs)
    Tunes\Notebook\  one notebook file per car (rebuilt once after updating)
```

**New**
- **Race engineer: noise limits from your own runs:** Did the change help? now calibrates its corner-class noise limits for each car and route from your own timed runs, together with the spread of the runs in the comparison itself. The test card shows **Route calibration 3/8 repeat runs from other setups (2 setups needed)** ◐ until the car has enough history on the route from setups other than the two being compared (at least 2 setups with 2 or more runs each, 8 runs beyond the first of each setup, and one setup with 4 runs), then ●. From then on, a clear verdict is a full ● verdict and can steer the next suggestion through the car notebook. Only runs whose car Touge confirmed from the gear ratios count, and a comparison with a run that could not be confirmed (no engine rpm recorded) stays ◐. Until then verdicts stay ◐ estimates, and their limits are never tighter than in 0.21. Why › Your run says where the limits came from. The first analysis after updating reads each analysed run once more to store its corner windows.
- **Leaderboard for every car:** the route leaderboard on Drive and Analyse now shows all your times on the route with every car by default, fastest first, with the car in its own column. A switch between **All cars** and the open car appears when the route has runs with more than one car, and Touge remembers your choice.
- **Progress to a verdict:** the test card and the Next bar show how far an open test is from a time verdict ("To a verdict: before 2/2, after 1/3 runs"), and say when removing driver errors left a corner class short of runs.
- **Typing aid after Apply:** applying a single symptom or race engineer change highlights that row in Overview and names its game page and section ("Game page 3/4 · SUSPENSION · REAR SUSPENSION ARMS"). The Next bar first says what to type into the game, then "Drive 3 runs to test it". The highlight clears itself once a run shows the new value.
- **Time verdict as a chart:** the test card shows the corner-class verdict as a compact bar chart: the bar is the difference, the shaded band is that class's noise, and a clear difference is filled. Every row also says the result in words.
- **Feel shortcuts:** the car notebook's Feel field has quick picks (calmer, more nervous, understeers, oversteers, no difference).
- **Optimizer winner confirmed (game physics):** the fastest significant candidate is run again on fresh repeats next to the base setup, and the row says whether it held up ("confirmed" or "no difference after confirmation"). This adds about 12 % to an Optimizer run.

**Changed**
- **My view:** the Character card fills the column on wide windows instead of shrinking, and splits into meters and the phase chart side by side when there is room.
- **Spring length** sits directly under **Springs** in Adjust › Chassis and in My view's slider picker, and a slider you pin lands next to its neighbours instead of at the end.
- **Hidden suggestions stay visible:** a symptom change the car notebook would hide (tried twice with no effect) now shows folded as "Hidden: tried 2×, no effect · show anyway" instead of disappearing.
- **Readiness lines** come from the text catalog, so they appear in Finnish when Touge is in Finnish.

## 0.21.0 beta (2026-11-28)

**0.21 in short.** The race engineer now judges a change corner class by corner class, explains multi-value changes and keeps a notebook for each car. The Symptom page asks one question and gives one answer, the Time tab is reworked, and a full code, calculation and UX review before this release fixed what it found. ◐ marks results from the model or the game's physics run outside the game that are not yet confirmed by measured runs.

**Your folder is the same as in 0.20.1:**

```text
Project Touge\
  Project Touge.exe
  README.txt
  Shared\            tunes, runs, ghosts and routes you export; Inbox\ for files from friends
  Data\              everything Touge keeps for itself (settings, tunes, routes, runs, logs)
    Tunes\Notebook\  new: one notebook file per car
    Runs\<route>\History\  new: daily copies of your run history
```

**New**
- **Race engineer: time per corner class (◐):** "Did the change help?" no longer waits for a whole lap to be 0.5 s faster. It compares your runs before and after a change in hairpins, medium corners, fast corners and straights separately, against how much the same setup varies between runs. A class that is clearly faster with the symptom unchanged reads **Faster, symptom stayed**, and a class that is clearly slower turns a helped change into a **Trade-off**. Corners lost to a driver error are left out, but never so many that the verdict rests on one run, and a consistency line tells you when the dropped runs all come from one side. With fewer than 2 + 3 runs you get the direction only.
- **Noise limits measured honestly (◐):** a check of how much the same setup varies between runs showed the first limits were far too tight, so they were raised and now scale with the number of corners of each class on the route. Until the limits are confirmed with your own runs (planned for 0.22), every verdict is marked ◐, "Faster" reads as an estimate, and verdicts do not steer suggestions.
- **Race engineer: packages (◐):** when you change more than one value at once, a Package block shows the measured class differences for the whole package, how the package changed the car's behaviour, and which values most likely did the work. Values the model cannot tell apart are named as such instead of being split by guesswork.
- **Car notebook:** every setup switch on a car is remembered with its corner-class verdict, and you can add a short **Feel** note ("rear calmer on lift"). A suggestion for a knob you already tried shows what happened last time,; clear ● results will steer the next suggestion once verdicts are confirmed with your own runs (planned for 0.22). Notes are kept when the notebook is rebuilt. The notebook lives in `Data\Tunes\Notebook\`.
- **Time tab:** Practice charts, a Leaderboard with all your times, Run details and a car card, with Drive split into tabs.
- **Gearing Effect card:** shows the route time against the previous calculation and warns when the top gear would sit on the route's limiter (on routes without a game measurement the warning is marked ◐).
- **Calculation can be cancelled:** cancelling a long calculation now stops it in Touge itself, not only on the page, and a calculation waiting behind another says **Waiting for the previous calculation…** instead of looking stuck.

**Changed**
- **Symptom page:** one question, one answer. An open test or the most expensive symptom (**Start here**) comes first, with one suggested change and one **Apply**; every reason sits behind one closed **Why** panel. In Adjust and My view the chosen symptom stays as one compact row (symptom · change · Apply · Open Symptom) instead of the whole answer.
- **Diff symptoms** suggest the diff change first.
- **Preload (ADR 0034, ◐):** the old cap of 3 % of engine torque is gone. The base setup keeps preload within a limit that scales with the weight on the driven axle, and symptom suggestions move preload in steps of that size, only in the direction the symptom allows (steady-throttle understeer lowers it, a nervous rear while pumping the throttle raises it, bumps never raise it, and a rear stepping out on lift raises coast lock first). Touge makes no lap-time claim for preload, and a preload you set yourself is never changed or clipped.
- **Game physics Optimizer:** a difference under 0.3 s (or two standard errors, whichever is larger) is shown as **no difference**, after a study of how often two test drivers agreed. Candidates that stop early read **no improvement** instead of "slower".
- **Layout and readability:** clearer Drive, Analyse and Routes pages, text no smaller than 12 px, Finnish decimals and dates used consistently, game names for every setting, and a Drive page that puts the first steps before the map on narrower windows.
- **User guide** updated for the new race engineer, packages and the car notebook.

**Fixed**
- **Route model gear choice (◐):** in a corner the model now always uses the best gear for the corner speed, instead of a gear left over from before braking. A tiny change in slope or corner radius could make the model time jump by up to 70 ms; slope jumps are now below 4 ms. Route times move by up to about ±0.7 s on long routes (Sunset Speedway up to +1.0 s) and agree slightly better with the game's physics (RMS 0.91 → 0.90 %).
- **Route model on slopes (◐):** the slope force no longer uses the rotating-mass-inflated mass, so uphill sections are a little slower (Lighthouse Run about +0.4 s).
- **Your run history is safer:** run history, run files and analyses are written with a flush to disk, a previous copy and daily copies are kept, a damaged file is kept aside and read from the copy, and a new run never reuses an old run's number. Settings and app data that fail to read are also kept aside instead of being overwritten.
- **Newer files are protected:** if a file was written by a newer Touge, this version refuses to overwrite it and tells you to update.
- Deleting your last run or a setup now sticks, also when you close Touge right after.
- A long calculation no longer gets cancelled because it waited in line behind another one.
- First start no longer shows a TOYOTA AE86 as your car on Drive.
- Analyse counts only runs that have telemetry when it says how many runs it will analyse.
- The car notebook's Feel field shows a clear error and keeps your text if saving fails.
- Package and notebook rows no longer show internal names, and the same setting has one name everywhere.
- Two internal requests could show a crash window; every request is now caught and logged.

## 0.20.1 beta (2026-11-27)

**0.16 → 0.20.1 in short.** 0.18 and 0.20.0 were never published on their own, so 0.20.1 carries them all:

| Area | What changed |
|---|---|
| **Build** | 01 Build starts with two paths: enter the build you already have (screenshots, a table or by hand), or let the **Build Wizard** build the car step by step. The result shows an estimated time gain between builds, not a lap-time prediction. |
| **Setup model** | A car character model for 125 cars (◐) shows how your setup changes balance, rotation, wheelspin, roll, inner-wheel load and bump-stop travel. **Base setup** solves chassis and diff from each car's own physics, and keeps the settings you made yourself. |
| **Tune** | The symptom advisor gives up to three concrete changes for your exact car (◐), and the race engineer tells after your next run whether the change helped. Chassis and Gearing have a new layout, and **My view** is a cockpit with widgets and an Auto-Focus Lens. |
| **Presets** | The built-in chassis presets are **Model** and **CalcX by StepUnique**; the old touge weapon and choriso presets are gone, and setups saved with them open on Model with their own values kept. A setup keeps its preset version until you update it. |
| **Engine and physics** | Stat power is shown without race fuel, and race fuel no longer raises engine inertia. Game physics (Experimental) runs on Touge's own Rust implementation of the game's car physics and no longer needs the game's files. |

**Your folder is the same as in 0.16**, and Touge writes nothing outside it except the WebView2 browser cache ([details](README.md#where-your-files-live)):

```text
Project Touge\
├─ Project Touge.exe
├─ README.txt
├─ Shared\        what you share; Inbox\ for files from friends
└─ Data\          settings, tunes, routes, runs, logs
```

**New**
- **Build Wizard progress bar:** while the model builds your car, the wizard shows a progress bar with the current stage (stock run, then your build) and the time left, learned from your previous build (about 7 seconds by default); when a build takes longer it counts the seconds instead of saying almost done.
- **Build Wizard:** 01 Build starts with two paths. **Enter pre-existing build** takes your car from Part Setup screenshots, a table or by hand. **Build with the model** walks through target (car, class, route), body and aero, engine, drivetrain and tyres; at each step you let the model decide, keep the defaults or choose yourself, or press **Build now** for the whole car at once. The result shows the estimated time gain against stock, your saved build or the previous result. It is a difference between builds, not a lap-time prediction, and the screen says so.
- **Car character model (all 125 playable cars, ◐):** Tune → Chassis shows how your setup changes the car across measured character traits: mid-corner balance, entry rotation, exit wheelspin, body roll, inner-wheel load and bump-stop travel, with live bars that follow your drag and an entry/mid/exit corner-phase chart.
- **Base setup from the car's own physics (◐):** the default chassis and diff are solved for each car from its physics model with a bump-stop floor and a preload cap of 3 % of drive torque, instead of general rules. It keeps the settings you made yourself, leaves the values of a saved setup locked unless you allow changes, and scales springs and dampers to the build's weight, so a heavy and a light build of the same car keep the same handling character.
- **Symptom advisor for your car (◐):** pick a handling symptom and corner phase, and Tune shows up to three concrete changes for your exact car and setup, one per group (springs and bars, geometry, diff, tyres/brakes/aero, dampers), each one game step, with its side effects. **Apply** follows a one-change-at-a-time rule and can be undone.
- **Race engineer: "Did it help?" (◐):** after you apply a suggested change, Touge compares up to five timed runs before and after it, and Tune → Symptom → **From your run** says **Helped**, **Trade-off** or **Did not help**, with **Keep the change**, **Keep and take another step**, **Undo**, or **Undo and try option #2**. A symptom that repeats shows in how many corners it happened; a one-corner symptom points you to your line in Analyse instead.
- **Race engineer: what costs you the most (◐):** symptoms are sorted by the seconds they cost, and the most expensive one is marked **Start here**. Understeer is judged against your own runs in that car, and corners lost to a driver error (a touch, a late brake, a tighter line) are listed separately instead of counting as a car symptom. Suggestions weigh the corner phase and speed: mechanical grip and diff in slow corners, bars and springs in fast ones, no dampers at the apex, no brake bias on exit.
- **Race engineer: tried changes and hints (◐):** a **Tried changes** list remembers the changes you rejected, also after a restart, and can be cleared with one button. Tune shows a bottoming chip when bump-stop margin is under 10 mm, and a run that sits on the limiter in top gear or at low revs in corners suggests a gearing change.
- **My view cockpit:** add widgets (character, balance and numbers, a low sawtooth chart, a diff card with draggable arcs) and a monitor strip (time, LLTD, roll, ride frequency, top speed, acceleration). The **Auto-Focus Lens** follows the last slider you touched. Final drive and diff sliders can be added to My view.
- **Presets keep their version:** a setup stays on the preset version it was made with. **Update preset to newest version** shows what would change before you apply it. **Preset mix** now changes only the chassis.

**Changed**
- **Tune layout:** Chassis opens with springs and anti-roll bars, General folds into a one-line summary, and the right column has tabs **Character ◐** and **Balance & numbers** with your monitors on top. Gearing has a **Gear / Range** slider that drags the sawtooth chart, a wide Final drive and a compact shift time. The bottom navigation runs Symptom → Parts → Chassis → Gearing → Other → Overview, and **Done · save** is on Overview.
- **Built-in presets:** the chassis presets are **Model** and **CalcX by StepUnique** (plus your own presets). The old touge weapon and choriso presets and their gearing profiles are removed; a setup saved with them opens on Model and keeps its own values. The diff characters (Forgiving, Touge, Precise, Track) and Old Meta gearing stay.
- **Sliders follow the game:** slider steps and limits come from the game's own tick tables, the stock diff comes from the game data for all 125 playable cars, spring-length sliders show the bump-stop zone, and diff preload shows the 3 % torque ceiling.
- **Engine figures:** stat power and torque are shown without race fuel, with the race fuel effect shown separately. Race fuel no longer raises engine inertia, and peak power is in metric PS throughout.
- **Tyres:** the tyre pressure effect is capped at 3.0 bar, and the wizard applies the tyre rule (width at least 285, 3.0 bar) to the saved build.
- **No LLTD route setting:** the LLTD target and its route-time scenario are gone. The table behind it disagreed with later physics tests, so the route time no longer depends on it.
- **Game physics without the game's files:** Game physics (Experimental, off by default) now runs on Touge's own Rust implementation of the game's car physics. It gives the same results as the game's physics library on every car in the game data (the 125 playable cars and one hidden placeholder), and runs as fast. You no longer need the game installed in a findable folder, and the readiness check and Settings no longer ask for it.
- **Analyse → Tune:** the Next card in Analyse shows one setup change for a recurring car symptom, the same one the symptom advisor gives, and **Open in Tune** opens that symptom.
- **choriso's Tuning Bible** tells you to start a new car from **Base setup** instead of a removed preset.
- **Maps face north** like the game's map, in Routes and in the route editor.
- **Faster and smoother:** fixed the gear downshift lock-out and shift-cut interpolation in the route model, sped up hot loops, and moved the Build, Engine and Route charts to one accessible chart module (keyboard navigation, focus styles, reduced motion); the run comparison in Analyse keeps its own synchronised chart.
- **Live timing:** current-run distance is scaled like saved runs, so live split gaps compare at the same place on the route.
- **Local server hardening:** requests that change data need a per-session token and must come from Touge's own page.

**Fixed**
- Generated gearing ends the top gear at a route-specific limiter speed (255–260 km/h on North Touge, Full Touge Run, Lighthouse Run and Touge Loop, 236–240 km/h on Fujiwara Run ◐, none on Sunset Speedway), so you no longer sit on the limiter at the end of fast straights. The Game physics Optimizer skips final-drive candidates that move the top gear out of that band.
- Game physics (Experimental): race-fuel builds now top out in each gear at the same speed as in the game (the limiter came from the race-fuel multiplier instead of the base limiter), and the tyre profile setting counts in the tyre size (ADR 0029). Cached Game physics reference speeds are recalculated after updating.
- Game physics Optimizer (ADR 0031): candidates are now compared at a fixed relative pace, so the test driver no longer favours your current setup (the bias dropped from about 0.25 s to 0.05 s on test cars ◐). Suggestions cover gearing, aero and the diff, and a run takes about 70 s less.
- Game physics Optimizer: every diff type (open, viscous, welded, clutch) now runs with the installed part's own values, including the factory diff, and diff candidates stay inside that part's limits (ADR 0032). A difference under 0.2 s is shown as **no difference**: tests showed about ±0.2 s of bias between swapped candidates ◐.
- North Touge edge data is fixed on the bridge section and at a few too-narrow points, so off-track checks there follow the real road.
- Autosplit no longer slides on long full-speed sections (for example North Touge's Full speed downhill): the live gap could jump by 8–10 s around a split and the split itself could land seconds off. The alignment now also follows the distance you have driven (◐ checked on 101 recorded North Touge runs).
- Opening an older saved setup no longer shows unsaved changes before you touch anything.
- Drive → latest runs and the Tune timeline show only runs made with the selected car.
- The run report says the apex gear as a whole number ("at apex 3rd"), also in English.
- The race clock's minute digit no longer flickers, and panels no longer flash when they redraw.
- The Situation chart no longer repeats the same value on its axis, and the anti-roll bar legend keeps each percentage on one line.
- Drive labels its two gaps: the big number is the gap now (against the record or your chosen run), and the clock line names the split it compares at.
- The Drive map hides the "appear here when the game is found" note once your position shows.
- My view offers **Restore default monitors** when the monitor strip is empty.
- Game physics simulated double-wishbone axles as a solid axle, so camber had no effect on those cars in Game physics runs. They now run as double wishbone, and the car character model behind Base setup and the symptom advisor is refitted on the fixed physics, so camber now counts in its results (◐). On the S15 the new Base setup is about 0.2 s slower on the test routes than before (◐).
- The symptom advisor no longer refuses every spring change on a car whose stock setup already sits below the bump-stop margin (for example the RX-7), and never suggests a diff lock under 0.22 or a step cut off at a slider limit.
- Copy list no longer prints "undefined", and the change list names presets by name and version.
- Tune spring lengths, and changes made in Tune, survive a tyre, engine or parts change on the Build tab.
- Part Setup sliders no longer miss their data when the page loads before the calculation is ready.
- Slider knobs no longer jump sideways on hover, and quick double-taps on + / − no longer drop steps.
- The Recalculate basis and the selected route no longer count as unsaved changes.
- Number keys no longer switch tabs on the Build page, and the Build tab returns to an unfinished build.
- Start new build no longer carries the previous car's tuning into the new build.
- Corner radius sign in segment analysis, and the standard error of Game physics runs that stop early.
- Build Wizard: the engine step shows the engine's own weight (it read 0 kg on a stock engine), and power uses the car's own engine brake value.
- Build page: the Differential card's lock values no longer overlap their labels (short labels, the full name shows on hover).
- Build Wizard: engine power, torque and weight changes are measured against the stock engine (they could show a huge time loss or 0 kg), weights follow imperial units, **Build now** starts the later steps fresh, and saving a model build checks that the file was written.
- Saving a setup backup that clashes with another one says so, instead of saying Touge is not running.
- The engine card's peak power and Component Features show the game menu values (without race fuel), also while you drag a part slider; the race fuel value is shown beside them.
- Model preset: the chassis now stays inside the game's slider limits and uses the car's drivetrain, the same limits Base setup uses.
- Race engineer: the median of an even number of runs is the mean of the middle two, the gearing hint ignores neutral and very low speeds, and **Did it help?** no longer calls a change helpful or unclear on too little evidence.
- Run analysis no longer stops when a run has no time or no speed data; the report is written anyway.
- The screen reader reports a repeating capture error (HDR or 10-bit desktop, lost display) to the readiness check instead of waiting silently, and survives a lower screen resolution.
- Links inside Touge open only web pages in your browser, and closing Touge stops a running Game physics job.
- Keyboard focus rings are clearly visible, warnings carry a ⚠ sign instead of colour only, and screen readers hear confirmations and chart values.

## 0.16.0 beta (2026-11-22)

**0.15 → 0.16 in short.** Four releases (0.15.1, 0.15.2, 0.15.3 and 0.16.0) changed most of what you see and a good part of what happens underneath:

| Area | What changed |
|---|---|
| **Interface** | Tune sliders follow your drag in real time and work from the keyboard; the page is updated in place instead of redrawn. **My view** keeps your own sliders and monitors in one place. Wide screens are used up to about 2400 px, and **Compact** density fits more sliders. The top bar keeps your setup's name with a count of unsaved changes and a list of what changed, each line with its own revert. One icon set, one set of button and panel rules. |
| **Setups and presets** | The Setups window has a **Presets** tab: your own presets and gearing profiles with what each covers, apply, rename, duplicate, share and delete with undo. **Save current as preset** lets you choose chassis, diff and gears, and a partial preset changes only those parts. |
| **Calculation** | The optimiser runs on all processor cores (a full optimisation about four times faster, 22.5 s → 5.8 s on 4 cores, same result). A new result shows about five times faster, because only the page you look at is redrawn. Gearing and Chassis show which tyres, engine, mass and front weight the model used, turn yellow when the parts have changed since, and **Recalculate** brings them up to date. |
| **Timing** | Drive fits on one screen with the clock, the map with named split points, your latest runs and the readiness check. A session row shows route, opponent, car, record, median and runs. During a run the gap follows the car and the map shows you and your opponent. Abort can be undone for 10 seconds, a result card stays after the finish, and **Discard run** removes a test run with its data. |
| **Analyse and Routes** | Analyse has one corner table with tabs (Practice, This run, All corners, Splits, Model and game, Leaderboard), a right column with the verdict and the losses, and charts and map that follow each other. Routes is one screen in three columns with search, filters and game routes grouped by type. |
| **Speed and housekeeping** | Run analysis is about three times faster, the page starts faster, settings are saved per key instead of rewriting one large file, and the game timer no longer uses network ports. **Settings · Data** can remove the 0.12 run folder that nothing reads any more. |

**Your folder is the same as in 0.13**, and Touge writes nothing outside it except the WebView2 browser cache ([details](README.md#where-your-files-live)):

```text
Project Touge\
├─ Project Touge.exe
├─ README.txt
├─ Shared\        what you share; Inbox\ for files from friends
└─ Data\          settings, tunes, routes, runs, logs
```

**New**
- Setups window: a **Presets** tab lists your own presets and gearing profiles with what each one covers, and lets you apply, rename, duplicate, share and delete them (with undo). Built-in presets, diff characters and gearing profiles are listed too and can be duplicated as your own.
- **Save current as preset** lets you choose which parts it covers (chassis, diff, gears). Applying a partial preset changes only those parts.
- Settings · Data: **Old run files** shows the size of the Touge 0.12 run folder (`Data\Legacy\Runs`) and removes it after you confirm.

**Changed**
- Tune: Gearing and Chassis show which tyres, engine, mass and front weight the model used. They turn yellow when the parts have changed since, and **Recalculate** runs the calculation again with the current parts.
- Calculations run on all processor cores: a full optimisation takes about a quarter of the time (22.5 s → 5.8 s on 4 cores), with the same result.
- Run analysis is about three times faster (94 runs: 40 s instead of 117 s), and the analysis folder is a third smaller.
- The page starts faster, settings are saved per key, and the game timer runs inside Touge without its own network ports (8766 and 30777 are no longer used).
- Map matching fits itself to each run, so split points land closer to where you passed them. The screen reader asks Windows for the colour format it expects.

**Fixed**
- Gears and chassis no longer keep stale values without telling after a tyre, engine or parts change.
- Done in input mode no longer says "Saving failed" after switching to a car with no own build (since 0.12.1).
- Picking a car right after start, two quick Game physics runs, the leaderboard progress chart, routes saved only in the browser, route editor Delete, Esc zoom reset, runs that failed to load and Analyse on a run with no corners.

## 0.15.3 beta (2026-11-21)

- **Drive on one screen:** the clock and its splits, the route map with named split points and your latest runs, and the readiness check sit side by side, so Start is in view without scrolling.
- **Session row** on Drive and Analyse: route, what you race against (your record with this car, the route record, your median or the model), car and setup, record, median and number of runs.
- **During a run** the big gap follows the car between splits and the map shows you and your opponent. **Abort** can be undone for 10 seconds; an aborted run never becomes a record.
- **Result card** after the finish: time, gap to record and median, each split's gain or loss, and Analyse this run, Drive again and **Discard run**.
- **Routes** in three columns: a searchable, filtered route list with game routes grouped by type; the route with Drive, Analyse, Edit, Share and Delete; and its splits, ghosts and start and finish images. Long sections get a note, and **Suggest** shows extra split points.
- **Analyse:** one corner table with tabs (Practice, This run, All corners, Splits, Model and game, Leaderboard; the leaderboard moved here from Drive), a right column with the verdict, Next, the losses and Target, comparison charts on one distance axis under the corner strip, and hover and zoom that link the charts and the map. Median is a new comparison option.
- Header: the slogan is gone and the version tag sits where the FI/EN switch was (language is in Settings · General).
- Fixed: own routes' split distances after editing, finish times faster than 250 km/h on average no longer become records, and aborted runs get the car of the runs around them.

## 0.15.2 beta (2026-11-20)

- Top bar: **New build** takes the place of the model reference time, and Save is a disk icon that turns yellow when something is not saved.
- Tune · Adjust: the tabs and Advice for this build are back on their own rows. On a wide window Time's map and speed chart grow with it.
- Fixed: "No changes yet" after the first save, a leftover "1 unsaved change" after saving during a calculation, cut-off values in the change list, and sliders that froze when a calculation stopped answering (it is now restarted after 90 seconds).

## 0.15.1 beta (2026-11-20)

- **Real-time sliders:** while you drag a chassis, diff, Other or engine slider, its value and the panel around it follow the drag; nothing is saved or added to undo until you let go. The final drive slider redraws the sawtooth and tractive force as you drag.
- **No redraws:** letting go updates the panels in place, and a new result appears about five times faster because only the page you look at is redrawn.
- **Every slider the same:** Tab, arrows, Shift + arrow, Home, End and Enter; a yellow dot and the difference to the saved value, click it to go back; the mouse wheel only after a click.
- **Change list:** the top bar keeps your setup's name with the number of unsaved changes; click it for saved → now with the game's names, each line with its own revert.
- **My view:** your own sliders and monitors in one place, the same for every car.
- **Wide screens and Compact density:** the page grows to about 2400 px, Chassis sliders flow in two columns from 1700 px, and Compact fits more sliders.
- Tune · Chassis: the three balance meters are one chart on a shared Front–Rear axis. One chart style, one icon set, and short motion that tells what changed (left out with Animations: Reduced).

## 0.15.0 beta (2026-11-20)

- **Ready to time?** Drive checks the game timer, screen reader, window mode, controller, disk space and the game file before you start, with a button for each row that needs work.
- **Next step:** a slim bar under the tabs says what to do next in the loop Build, Tune, Drive and Analyse.
- **Where this run lost time:** Analyse names the two corners where your latest run lost most and why, with one click to the matching symptoms on Tune.
- **What changed between A and B:** the run comparison lists the game values that differ between the two runs' setups.
- **choriso's reference run** (6:07.36, RX-7 FD) comes with Touge as a ghost on North Touge v2.
- **What's new** opens once after an update. **Report a problem** saves a diagnostics file and opens a GitHub issue.
- **Shorter share codes** (`TOUGE2:`, about 1 100 characters for a tune). 0.13.0 and older cannot read them.
- Narrow window support (about 480 px beside the game), shared start and finish markers on every map, and a skip link and larger targets for the keyboard.

## 0.13.0 beta (2026-11-19)

- **A tidy folder:** the Project Touge folder now holds only the program, the README, `Shared` (what you export or get from friends) and `Data` (everything Touge keeps for itself). Files have English names, the loose settings files are one `settings.json`, and each route keeps its runs and analysis in one folder. The first start moves your old files into `Data`, lists every move in `Data\Logs\migration.txt` and deletes nothing. An older version cannot read the new folder.
- **Lighter while you drive:** the main window no longer redraws its timer on every display frame when the game is the active window, and the screen reader runs just above normal priority instead of the highest one.
- **Less clutter over time:** a dated copy of your tunes only when they changed (one per day, 14 days), very short unfinished runs are not stored and other unfinished runs are removed after 14 days. Finished runs are always kept.
- **Preview versions:** About > **Offer preview versions too**. New versions are released as a preview first.
- The Tuning Guide files left the folder: the guide is inside the program and on the guide pages.
- Tune · Chassis: Preset mix is a row of blocks in 10 % steps; preset pickers look the same everywhere.
- Fixed: brake balance fallback in Game physics, "has to close" dialogs from a caught analysis error, a deleted calibration coming back, exe file version.

## 0.12.2 beta (2026-11-19)

- **Easier to read:** text is in IBM Plex Sans and numbers, units and value columns in Plex Mono. Grey filled buttons, selects and panels are gone, and secondary actions are plain links.
- **Things where you look for them:** chassis stiffness sits under Preset mix, Play and Compact on the situation timeline, Import and Share and import under Save as, the stopwatch and manual entry under Import, timing Settings inside the timer section, and Refresh and Open report under Target. Splits come before Ghosts, and the Overview's share, read and copy actions sit above the page navigation.
- **Setup card:** shows class, engine, gearbox, weight, route, best run and whether the setup is modified, with Open as the main action.
- **Clearer wording:** Enter pre-existing build, Changed / Show all, Average of last 5, and the controller actions listed as key chips. Changes to try now shows in every mode, so the Try changes link is gone.
- **Steadier turning data from the timer:** the minimap rotation is now measured on the inner part of the map. A tilted minimap was read about 15 % low before (measured on circle runs in the game). Run analysis corrects older runs too, so turning rates and lateral g in run analysis are about 15 % higher than before on a tilted minimap (◐).
- Polish: update notice, Getting started strip, Overview tabs and buttons, timing settings layout, leaderboard header and Enter build fields.
- The user guide uses the new names.

## 0.12.1 beta (2026-11-19)

- **Your own car in the pictures:** Build shows each car's real side outline, drawn from the game's own car model, in the side view with axle loads, the suspension picture, the Aero by speed picture and the Tune situation view. Tall cars such as vans are scaled to fit.
- **Suspension situation view and damper response:** now model tire compliance and the unsprung mass at each corner, and use the damper values as the game's own numbers (no fitted factor). Damper changes now move the front load share by 0.6 to 0.9 times as much as in game physics tests (◐).
- **Game physics test is steadier:** sections where the test driver does not repeat itself are now left out of the comparison, measured for each car and setup on every run. The noise floor drops by about half (AE86 0.3–0.4 s → 0.1 s, FD 0.33 → 0.20 s, ◐).
- **Tuning Bible pictures:** the Springs, Anti-roll bars and Dampers chapters now show Touge's own pictures (situation view, damper curve, roll and spring compression) with a before/after change and a caption.
- **Your run on the Tune page:** after you time the first run with a setup, the Symptom view shows what the telemetry saw in each corner phase (braking, turn-in, mid corner, exit): understeer at full lock, oversteer (slide or countersteer), wheel lockups and wheelspin. Symptoms that repeat in at least two corners get a card with what the bars and dampers do in that phase and the first changes the symptom rule would make (◐: suspension travel and wheel loads are not measured). With an earlier run on different values, it also shows how much more or less the car turned in the same corners.
- **Runs record more about your steering and car:** the timer now also stores the stick's average, smallest and largest position between screen readings (the controller is read about 125 times a second, the screen 26–30 times) and the stick's up/down axis. Run analysis checks the run's measured gearing against the setup Touge had selected: when they do not match, the run is marked "gearing does not match the selected setup, car uncertain" instead of being filed under the wrong car or setup.
- **More driving tips after a run:** tips now compare your line and slide with the reference run: how wide the arc was (use more road), how much the car slid at the apex, lateral g at the apex (grip left unused or a tighter arc at the same grip), rear lockups under braking, throttle on and off mid-corner and downshifts in the corner (◐).
- **Run comparison:** the map is full width and can be coloured by gap to B, speed, gear or your speed against the model (◐). The throttle, brake and steering charts are now one Inputs row: throttle and brake as bands for both runs, steering only where the stick is at the limit or countersteering. On the whole route only corners where the runs differ by 10 m or more stand out; zoomed into a corner, the difference is written out. The whole comparison fits on a 1080 px screen.
- **Route statistics:** without its own map, in the order Splits, All corners, then Model and game (closed by default).
- **Share and import:** one window with Share and Import tabs. Pick what to share, rename the shared copy without touching your saved setup, and copy the share text straight from the field. Import takes a dropped file or pasted text.
- **Share image:** your own banner picture can be moved and zoomed in the share image, and the photo band is taller. The Routes list now shows the background through it.
- **Calmer pages:** the Tune page header takes less room (view level is a small menu, preset notes in the preset tooltip), longer explanations use IBM Plex Sans while values and tables stay mono, part tier rows show colour only on the chosen tier, the Overview timeline sits below the content, and a game timer that stops answering is shown once in the top bar instead of in several places.
- **Guides:** the user guide and the Tuning Bible have new screenshots and text for the current interface.
- Fixed: the situation view no longer says "neutral than mid-corner" when the front share equals the mid-corner value.
- Fixed: a symptom card could move the anti-roll bars the wrong way when your own setup was already outside the bar ratio range (for example the AE86). The rule now steps your own game value instead, within the game's slider limits.
- Fixed: small layout issues found in a visual review (setup menu cut off, route editor fuel stations in the "changed" colour, mixed button and badge styles).

## 0.12 beta (2026-11-18)

- **Shift time from game data:** gear changes now take as long as in the game: gearbox shift delay × clutch part × clutch slider. New **Clutch** and **Clutch slider** choices under Build > Drivetrain. The default is the Prototype clutch with the slider fully left. Lap estimates move a little because of this (the old fixed shift time was about twice too long), and the gearing search now prefers the T50S.
- **Gear shifting like real driving:** the lap model now holds each gear until about 90 % of the rev limiter instead of shifting up early. Lap time estimates change slightly, usually by −1 to +1 s on North Touge v2, and engine and gearing comparisons follow in-game acceleration more closely.
- **Engine selection by acceleration and weight:** when the engine or its parts are free, Touge now fits parts and Part Setup sliders to the class for the best mid-range acceleration plus the lowest total weight, instead of the highest average power, and ranks engines the same way. In game physics checks on North Touge v2 (◐) this kept far more of the genuinely fast engines in the shortlist (Supra: 6 of the top 8, before 2), and the new builds were about 0.4 s faster on average. The fit keeps the rev limiter where it is, and the optimiser finishes the top three engine candidates on route time (parts, sliders and gearing). Suggested engines, parts and lap estimates change.
- **Shift points in every run:** Analyze > Run by corner shows each run's full-throttle upshifts per gear (median and range) next to the model's best shift point for the loaded setup, with an estimate of the time each shift costs. The best shift point is only shown when the run was driven with the loaded car.
- **Two top speeds:** the gearing view shows the estimated top speed on your route (the fastest full-throttle stretch, downhills included) and the top speed on an endless flat straight, with which one limits it (drag or the rev limiter in top gear). New: time to top speed.
- **North Touge v2 comes calibrated:** lap estimates on North Touge v2 use a ready calibration from real runs until you calibrate it with your own runs. Shown as "Pre-calibrated".
- **Presets per area:** Chassis: Model, CalcX by StepUnique and choriso's. Diff: Model, Forgiving, Touge, Precise and Track. Gearing: Model and Old Meta (formerly Step's go-to). Presets you have saved still work.
- **Aero follows the wing:** the downforce slider's maximum now follows the wing part you have chosen, as in the game. The rear wing is preselected at the cheapest level that matches the front.
- **Two diffs on all-wheel-drive cars:** Tune > Gears shows the front and rear diff side by side on AWD cars, and Overview lists the FRONT DIFFERENTIAL rows. The front diff starts from the game's AWD values (0.30 / 0.00 / 0), is saved with your setup and is read when you import a screenshot or a tuning template. Diff presets change only the rear diff. On AWD cars the diff symptom fixes under Handling now also adjust the front diff, and the Tuning Bible symptom cards and diff chapter cover the front diff (directions inferred from the diff physics, ◐).
- **Game physics (Experimental):** front-wheel-drive and all-wheel-drive cars now use your front diff settings (before, the game's default front diff was used, so front diff changes had no effect). On AWD cars the check also tries the front diff's throttle lock. The check also tries the final drive 4 % up and down. Each check now also runs three copies of your current setup, compares against their average and shows that spread as the uncertainty, so a single lucky or unlucky run of your setup no longer shifts every result (the check takes a little longer). Differences calibrated to your own runs use the same reference.
- **Timer reading settings:** Settings > Timing has two new choices for the screen reader: **Minimap reading rate** (15 or 30 Hz; 30 Hz gives finer turning and slide data but uses more CPU) and **Save minimap images** (for more precise driving-line analysis; about 10 MB per run, kept for one day and at most 200 MB in Logs\naytonlukija). Below them Touge shows the rate the reader actually reaches and how much CPU it uses. Defaults are unchanged (15 Hz, no images), and changes take effect the next time the game timer starts.
- Clearer Tune page: Check is now **Advice** and To game is now **Overview** everywhere. The Tuning Bible link sits next to Handling and presets, and the symptom view puts the suggested changes right under the symptoms.
- Faster optimiser: with a free engine and gearbox, fitting the engines and comparing engine and gearbox combinations is several times faster, and it uses more of your processor cores. The results are the same. While Touge calculates, the progress bar now moves instead of standing still.
- **Suspension situation view (◐):** Tune has a new view under springs, anti-roll bars and dampers covering braking, braking into a corner, turn-in, mid-corner and power on. It shows the whole car (pitch, roll, wheel loads), the front share of load transfer over time and the damper operating point. It updates live while you drag a slider and has a compact table mode, and the symptom preview shows the suggested change in the symptom's corner phase. The model was checked against the game physics engine, but its values are estimates.
- Build charts are now lighter and update live: the aero chart follows the downforce slider while you drag it.
- One calculation engine: all of Touge's calculations, including the optimiser, engine fitting, route building and shift points, now run on the same Rust code. The program uses it directly and the page falls back to the same code as WebAssembly, so the page and the program always give the same numbers. The old JavaScript copy of the model is gone.

### choriso's Tuning Bible: two new chapters (in Touge and on the [guide pages](https://aaturaty.github.io/project-touge/), English and Finnish)
- **Engine:** how parts and Part Setup sliders shape the torque curve, why class is decided by peak power, what each Prototype slider does and a min-max order for engines at the class limit, and a Supra engine test on why engines in the same class give different lap times (◐). Includes the hidden part factor of all 137 engines, which decides how far each engine's curve moves per slider step.
- **Gearing and gearbox:** how ratios, final drive and tyre size combine, the shift delay and mass of every gearbox type, a setup order and a symptom table.
- Confirmed in the game (North Touge v2, C3): **search the final drive again after an engine swap.** AE86 with the PV2 engine FD 4.52 → 4.35 was 2.1 s faster, Supra FD 3.98 → 4.14 set a route record, and S15 with the ND engine FD 4.59 → 4.40 went from 6:11.25 to 6:08.76. On the RX-7 FD a stiffer rear anti-roll bar (58 → 66) set a route record.
- Still estimates (◐): engine rankings at the class limit come from the simulation model, and the game physics disagree with it, so treat the engine table as a shortlist to test. The 7- and 8-speed gearboxes were no faster than the T50S on North Touge v2.

### Fixes
- The first page load no longer hangs on a stylesheet now and then.
- A ghost from a shared route now finds the route it belongs to (before it said the route was not in your routes). Runs shared from 0.11 still carry the old route mark, so share them again from 0.12.
- Saved data is written to disk before files are replaced, so a crash or power cut cannot leave a half-written file.

## 0.11 beta (2026-11-16)

0.10.3 was not released; its changes are included here.

- **Share tunes, routes and runs:** export one as a file and send it to a friend. Files dropped onto Touge or into `Shared\Inbox` show up with a preview, and a shared run can be raced as a ghost.
- **Faster calculations:** the builder and tuning calculations run inside the program instead of the page.
- **Game physics (Experimental):** Touge can test a setup with CarX Street's own physics from your game installation. Off by default: turn it on in Settings > Game physics. Results are differences between setups, not lap times. The game's files stay in your game folder; Touge never copies or shares them. Slow (several minutes per check) and still being calibrated.
- **Calibrate to your driving:** game physics can be calibrated against your own timed runs.
- **Smarter tuning:** the model now knows front-wheel drive, all-wheel drive and mid- and rear-engine cars (camber, diff, aero, tyres and tyre pressures).
- Gearbox list includes every gearbox in the game (130), grouped by gear count, with search by name or gear count. Game readings also recognise gearboxes from other cars.
- Engine power can be typed in under Game readings if the shown value differs from your car.
- Quick guide in Tune it yourself, and the spacer shows the resulting Wheel Offset.
- About has a **Check for updates** button that shows the result right in the window. Shut down button in the top bar.
- **Signed updates:** every update is signed, and Touge checks the signature before installing it. Only the program, README, licenses and tuning guide are replaced (never your data folders), and if the new version fails to start, the previous one is put back.

Fixes

- All six included routes have their start and finish images, also for players whose routes were copied from an earlier version.
- Gearing graph updates while it calculates; its comparison lines are fainter.
- Best splits and theoretical time only use runs split the same way.
- The timer follows a route change, also right after finishing a run, and the timer window no longer goes dark.
- Closing Touge's main window closes the whole program, timer window included.
- Power is shown without race fuel; race fuel is shown as info.
- Status texts no longer appear in Finnish in the English view.
- About lists the program's current (Rust) licenses.

Updating: on 0.10.1 or later, press **Update now** in the update notice (or About > Check for updates).

## 0.10.2 beta (2026-11-15)

- The user guide is built in: open it from Help (F1), in English and Finnish, updated for 0.10.

## 0.10.1 beta (2026-11-15)

- One-click updates: when a new version is out, the notice has an **Update now** button. Touge downloads the release from GitHub, checks it against GitHub's checksum, replaces itself and restarts. Tunes, runs and routes are not touched.
- If a timed run is going on, Touge asks before updating.
- Coming from 0.10 or 0.9: update this one time by hand. From 0.10.1 on, the button does it.

## 0.10 beta (2026-11-15)

- One program file: no App folder and no Python, 24 MB download. Timer, automatic splits, run analysis and screen reader are built in.
- The six included routes are written to Routes on the first start.
- Updating from 0.9: copy the new exe over the old one, or unzip into a new folder and Touge finds your earlier Project Touge and copies your data.
- Routes: start and finish pinned more precisely, with their own names.

## 0.9.2 beta (2026-11-15)

- Screen reader: works with HDR screen capture, where the speedometer has a white background and turquoise outlined digits.
- Routes: an overview map of all routes, with start and finish pins and the start and finish names on each route.
- Route editor: short help on which start and finish images to take.
## 0.9.1 beta (2026-11-15)

- Import a tune: a new **Import a tune** start on the Build tab and in the setup menu. Reads the CarX Street Tuning Template (xlsx or a CSV export), other tune tables, pasted text and screenshots of tables or the game's Part Setup screens.
- The template's MODEL picks the car, and its part rows set the part tiers: engine and engine parts, gearbox, body stage (STG1–4), weight reduction, fuel tank, aero, springs, anti-roll bars, arms, dampers, brakes, spacers and body kit. Text values such as Stock, N/A or ranges are skipped, so those rows keep the car's own value.
- Body stage (STG1–4) is now part of the model: each stage has its own body mass and drag from the game data.
- Start-up fix: if Windows has blocked the downloaded files, Touge clears the block on its own files. If its window still cannot open, Touge opens in your web browser with a short note instead of an error.
- README: how to unblock the zip if Touge does not start.

## 0.9 beta (2026-11-15)

First public release. Download the zip from Releases, unpack it anywhere and run Project Touge.exe.

- Build: enter your car the way the game shows it. Gear ratios are kept exactly as typed, tyres are picked as width, rim and profile side by side, and front and rear values sit next to each other.
- Tune: symptom, advice and check are one path. Presets are picked at the top of the page, sliders show their limits, and terms have short explanations.
- Trail braking understeer advice corrected: brake balance to the rear, less decel lock, softer front bar or stiffer rear bar.
- On a route that is not calibrated yet, the model time is shown as a difference to your starting point instead of a total time.
- Saving tells you when the file was not written, and changing the car no longer overwrites a saved setup.
- First start is empty: choose your car first, the numbers appear after that. The language choice is kept between starts.
- Time: the timer window shows when no game is detected and can be hidden with F8 or the X button.
- Split rows now compare against the reference run at the same point on the route, so they match the live gap.
- The screen reader rejects a wrong gauge match and searches again if it stops getting readings.
- User guide and choriso's Tuning Bible updated for the new layout.
- Smaller download (about 80 MB).

Known limits: the timer reads the speedometer and minimap from the screen, so both must be visible while driving. Tested on a 3440x1440 display; report other resolutions that do not work in Issues.

## 0.9 beta test build (2026-11-12)

First test version.

- Runs as its own Windows app (Project Touge.exe), no installation or Python needed.
- Build, Tune and Time tabs; English by default, Finnish selectable.
- Timing, splits and telemetry read from the screen; controller buttons for start, split and pause.
- Setups, runs and routes saved as files inside the Project Touge folder.
- Settings: language, text size, view level (Simple / Advanced / Setup only), reduced animations, movable panels.
