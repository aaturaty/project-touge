# Project Touge user guide

**One gutter away from being the fastest on the touge.**

[Branded version (HTML)](index.html)

This guide walks through Project Touge page by page: how to get your car in, how to tune it from what you feel on the road, and how to time and analyse your runs. The pictures are taken from Touge itself with made-up runs; your numbers will differ.

Contents

1. [Before you start](#1-before-you-start)
2. [The screen at a glance](#2-the-screen-at-a-glance)
3. [Build: get your car in](#3-build-get-your-car-in)
4. [Save and manage setups](#4-save-and-manage-setups)
5. [Tune: change a value and set it in the game](#5-tune-change-a-value-and-set-it-in-the-game)
6. [Drive: time your runs and see where the time goes](#6-drive-time-your-runs-and-see-where-the-time-goes)
7. [Settings and help](#7-settings-and-help)
8. [Share tunes, routes and runs](#8-share-tunes-routes-and-runs)
9. [Your data](#9-your-data)
10. [When something is off](#10-when-something-is-off)

The everyday loop is short: _Build_ the car once, set its values in the game from _Tune_, _Drive_ a few runs, look at _Last run_, change one thing and drive again.

---

## 1. Before you start

Project Touge is one program file, _Project Touge.exe_. The timer, auto splits, run analysis and screen reader are all built in, so there is nothing else to install.

1. Unzip the download into a folder of its own, anywhere except `Program Files` (for example on the Desktop or next to your games).
2. Double-click _Project Touge.exe_. Touge opens in its own window; close the window to quit.
3. On the first start Touge creates the `Data` folder next to the exe and adds the seven included routes to `Data\My Data\Routes`.

Windows 10 or 11 with Microsoft Edge WebView2 is enough. If SmartScreen warns about an unknown publisher, choose _More info → Run anyway_.

**Updating**: press _Update now_ in the update notice, or copy the new _Project Touge.exe_ over the old one. _What's new_ opens once after the update with the release notes; it is also in Settings › About.

**Moving to a new folder**: unzip the new version somewhere else and start it. Touge looks for your earlier Project Touge, or lets you pick its folder, and copies your data over. The old folder is left untouched, so you can delete it once everything is in place.

For timing, run CarX Street borderless or full screen so the whole HUD is visible. Touge reads the speedometer, gear and minimap from the screen, the same way you see them. It never reads, changes or injects anything into the game.

## 2. The screen at a glance

![A tune open on Tune: the page list on the left, the page in the middle, the numbers on the right](img/en/10-suspension.webp)

Every page has the same three parts: the **page list on the left**, the **page in the middle** and the **right bar** with the numbers and the main buttons.

- **01 Build, 02 Tune and 03 Drive** at the top follow the order you work in. Keys _1_, _2_ and _3_ switch between them, except while you are on Build.
- **The page list** on the left takes you to the pages of the section you are in. In Build it is the six steps, in Tune the parts of the car and _Overview_, in Drive the timer, your runs, the notebook and the routes. Each row shows its main value. In Tune a yellow dot means the page still has values to set in the game.
- **The right bar** holds the numbers of the page you are on (_Monitors_) and the main button, such as _Next_, _Set values_ or _Start game timer_. In a narrow window the bar moves under the page.
- **Setup** at the top right shows the open setup and whether it is saved. Click it for Save, Save as, the list of changes, a new build, Share and import, Share as image, your latest setups and All setups. A dot on it means a change is still waiting to be written to the disk.
- **?** opens Help, the _gear_ opens Settings and the _power_ button shuts Touge down after asking.
- On a first start Touge is empty: _Build a car_ starts a new build and _Import tune_ brings in a tune you already have. _Try AE86 · C3 · North Touge v2 ◐_ opens an example car the model builds for you, straight in Tune. Nothing is saved until you save it.
- Point at the name of a number, or click it, for a short description.

Some marks appear everywhere and are worth learning first:

| Mark | Meaning |
|---|---|
| ◐ | An estimate that has not been checked in the game yet. Treat it as a direction, not a promise. |
| Yellow value | Changed and not yet in your game. It turns normal once you have set it in the game and marked it in _Overview_. |
| ⚠ | Outside the class or over a limit. |

Values without a mark come from the game's own data. Names and units follow the game's Part Setup menu, so you can type the values straight in.

## 3. Build: get your car in

Build makes a new car in six steps: _Car & class_, _Body & aero_, _Tires_, _Engine_, _Gears & diff_ and _Ready_. The step list on the left shows what each part is now, and you can click any step to go to it. _Back_ and _Next_ in the right bar move one step.

The tune you have open is safe while you build: it waits, and the timer and Glance keep using it. An unfinished build also waits, even over a restart. The first step then shows _Unfinished build_ with _Continue_ and _Discard_.

### 3.1 Step 1: car, class and route

![Step 1: where to start from, the car, the route and the class](img/en/03-build-car.webp)

1. Under _Start from_, pick one:
   - **Stock car**: every part stock.
   - **Tune in use**: starts from the tune you have open. Use this to build the same car for another class; the original setup stays as it is.
   - **Import tune**: screenshots or a file, see [3.2](#32-import-a-tune-you-already-have).
2. Pick the _Car_. You can search the full car list.
3. Pick the _Route_ you actually drive. The model's estimates, the gears and Drive all follow it. The list has the seven Project Touge routes and your own.
4. Pick the _Class_. Each row shows the class limits in power to weight and, for a chosen car, the power the finished build would need ◐.

From here you can go two ways:

- **Next** goes through the steps, so you decide each part yourself. _Model picks ◐_ on a step lets the model choose that part.
- **Model does the rest ◐** fills in every part you have not chosen yourself and never writes over your choices. It is on every step. A progress box shows how far it is, and you can stop it.

### 3.2 Import a tune you already have

Choose _Import tune_ under _Start from_ on step 1, or _Import a tune…_ in the Setup menu, which opens the same step. If you have a build under way, the menu row only takes you to step 1: picking _Import tune_ there starts the build over.

![Import tune: paste screenshots or drop files](img/en/04-import.webp)

1. **Screenshots:** in CarX Street, open the car's _Part Setup_ and take a screenshot of each screen: engine, gearbox, body and aero, suspension, tires and Component features. Paste them with _Ctrl+V_, drop them on the box, or use _Choose files_. The pictures are read on your computer and not stored.
2. **A file:** Touge reads the _CarX Street Tuning Template_ as xlsx or as a CSV export, and other tune tables (CSV and JSON). Pick the car first.
3. Each part then says what happened: _✓ read_, _⚠ check_ with the number of doubtful values, or _✕ cannot be read_. Compare a doubtful value with the game, correct it if needed and accept it. A new picture of the same screen can fill in what is missing.
4. Rows that say _Stock_, _N/A_ or _Default_, and ranges like _50 - 60_, are skipped, so those rows keep the car's own value.
5. Go through the steps to check the parts, then finish on _Ready_. Your open setup is not changed.

After an import, compare _Weight_, _Power_, _Front_ and _CoG_ in the right bar of Tune with the game and type the game's number in where it differs ([5.1](#51-how-a-tune-page-works)). These readings decide how the car is modelled, so it pays to copy them exactly.

### 3.3 Steps 2–5: the parts

Steps 2–5 are the same pages as in Tune, so chapter 5 describes them: [Body & aero](#52-body--aero), [Tires](#53-tires), [Engine](#54-engine) and [Gears & diff](#55-gears--diff). In Build they also have _Model picks ◐_.

![Step 4: the engine, its parts and the power curve, with the class strip on the right](img/en/05-build-engine.webp)

- The right bar shows the car as it stands: weight, power, front weight, centre of gravity and the numbers of the step.
- The **class strip** shows the power to weight against the class: _under_, _fits_ or _over_.
- Suspension and brakes have no step. The model sets them for the parts you chose, and you fine-tune them in Tune.

### 3.4 Step 6: ready

![Ready: the finished car and who chose each part](img/en/06-build-ready.webp)

- _Ready_ shows the power, weight and power to weight, and one row for each part. The row says who chose it: _Stock_, _Model_, _You_, _As before_ or _From pictures_. _Change_ takes you back to that step.
- If the car is over the class, the page says so. Fit it to the class before the first run.
- Give the build a _Name_ and press _Open in Tune_. That saves it as a new setup and opens it. If the tune that was open has unsaved changes, Touge asks about them first.

## 4. Save and manage setups

Press _Ctrl+S_, or click _Setup_ at the top right and choose _Save setup_. The first save asks for a name and suggests one. The Setup button confirms with _Saved_ for a moment, and after that says whether the open setup is saved.

![Save as](img/en/07-save-dialog.webp)

**Ctrl+O** opens the _Setups_ window. It has three tabs: _Setups_, _Presets_ and _Trash_.

![The Setups window, Setups tab](img/en/08-all-setups.webp)

- The title shows the open setup. _Save setup_ and _Save as…_ are in the Setup menu at the top right.
- Narrow the list by car, route or class, search by name, car or route, and sort by any column. The list shows each car's power, weight, model time and best run; _Best run_ counts only finished runs on the setup's route. The panel on the right shows the route and the number of runs.
- Click a setup to see it on the right: model time, best run, power and mass, class fit, engine, gearbox, tires and how it differs from the open setup, with _Open_, _Duplicate_, _Rename_ (F2) and _Compare_ under them. Double-click or _Enter_ opens it. The tick boxes, _Space_, and Ctrl- or Shift-click select several; a bar under the list then compares, exports or deletes them. _Delete_ (Del) moves it to _Trash_ first.
- _Import…_ and _Export…_ are menus: import a file or pasted text, export the selected setups or all of them. The _Trash_ tab brings deleted setups back for 24 hours; _Empty_ deletes them for good.
- With up to 12 setups, a _cassette shelf_ sits above the table: one spine per setup with its car and _REV_ number. Click a spine to select the setup and double-click to open it, like a row. Every save over a setup raises its REV (R01, R02…), so you can tell which version you have open.
- To bring in a tuning template, a tune table or screenshots, use _Import a tune…_ in the Setup menu or _Import tune_ in Build (see [3.2](#32-import-a-tune-you-already-have)).

Setups are saved in the Project Touge folder as files, with dated backup copies. If Touge starts with an empty page (a new computer or a moved folder) but finds your saved setups, it opens the newest one.

### 4.1 Presets

The _Presets_ tab keeps every preset in one place:

![The Presets tab: own presets, own gearing profiles and the built-in ones](img/en/80-presets.webp)

- **Own presets** are your own. Each row has _Apply_, _Rename_, _Duplicate_, _Share…_ and _Delete_; _Undo_ brings a deleted preset back until you close the window. _Covers_ shows what each one holds:
   - **Chassis**: springs, bars, dampers, spring length, steering, pressures, camber and brake balance.
   - **Diff**: locks and preload.
   - **Gears**: gear ratios and final drive.
- **Own gearing profiles** are gear sets you saved on Tune › Gears & diff › _Save gears_, with the car and final drive.
- **Built-in** lists the presets, diff characters and gearing profiles that come with Touge: the _Model_ chassis preset and gearing, and the diff characters _Forgiving_, _Touge_, _Precise_ and _Track_. They are the same for everyone and cannot be changed, but _Duplicate as own_ makes a copy you can rename and share. A setup saved with an older preset opens on Model and keeps its own values.
- **Presets keep their version.** A setup stays on the preset version it was made with. When a preset gets a newer version, a _Preset version_ row on Tune › Suspension & brakes shows what would change before you update.
- **A chassis preset makes Suspension & brakes _Manual_**, so its values stay when you change other parts ([5.1](#51-how-a-tune-page-works)).

**Save current as preset** stores parts of the open setup. Name it and tick what it covers:

![Save current as preset: pick chassis, diff or gears](img/en/81-save-preset.webp)

Applying a preset changes **only the parts it covers**: a chassis-and-diff preset leaves your gears alone. When you include the gears they are also saved as an own gearing profile.

## 5. Tune: change a value and set it in the game

Tune has one page for each part of the car: _Body & aero_, _Tires_, _Engine_, _Gears & diff_ and _Suspension & brakes_. The last page, _Overview_, lists what you still have to set in the game. If you do not know what to change, start from what the car does wrong: [Feels wrong?](#63-feels-wrong) on Drive › Last run suggests a change.

### 5.1 How a Tune page works

**Sliders work the same everywhere.** While you drag, the numbers and pictures follow; the change is made when you let go. A changed value is yellow and shows its difference; click the difference, or double-click the slider, to go back. Click the number to type an exact value. From the keyboard: Tab to a slider, the arrow keys move one step, _Shift_ + arrow ten, and _Home_ and _End_ go to the limits. The mouse wheel changes a slider only after you have clicked it, so scrolling the page never moves a value. The sliders step and stop like the game's own.

**The right bar** has:

- _Undo_, which takes back the last change, and _Set values_ with the number of values that are not in your game yet. It opens _Overview_.
- _Monitors_: the car's numbers and the numbers of the page. A number that has changed since you started this session is yellow, with the difference next to it.
- **The game's own readings.** Click _Weight_, _Power_, _Front_ or _CoG_ and type what the game shows. ✓ means the number is from the game. Clear the field to go back to the model's value.
- The **class strip** on Body & aero, Engine and Overview.
- **With this change ◐**, when one change affects other values.

**Auto and Manual.** Gears & diff and Suspension & brakes can each be on _Auto ◐_ or _Manual_:

- **Auto**: the model sets the section again when you change another part, such as the tires or the engine. _With this change ◐_ tells what moved with it.
- **Manual**: your values stay. _With this change ◐_ only lists what would follow from the change, and _Use it_ takes a row. Its final drive comes from the calculated route time with your gears: torque curve, boost, parts, weight and tire size all count.

In Gears & diff the switch is for the gears, not for the diff. In Suspension & brakes, Auto holds while the section has no values of your own. One value you set yourself, or a chassis preset, makes it Manual, and those values stay when you change another part. Press _Auto ◐_ to let the model set the section again; _Undo_ brings your values back.

### 5.2 Body & aero

![Body & aero](img/en/12-body.webp)

- **Weight and tank**: _Weight reduction_, _Body Stage_ and _Fuel tank_. The stage changes the weight and the air resistance.
- **Body**: the body kit and the front and rear wing.
- **Front and rear downforce** sliders, when the wings have them.
- _Aero by speed ◐_ shows the load on each axle and the drag as the speed rises. _Axle loads_ shows how the weight sits on the axles at rest, under braking and under acceleration.

### 5.3 Tires

![Tires: front and rear side by side, with the top view](img/en/13-tires.webp)

- _Tire set_ picks the compound, from Stock to Racing+. µ is its grip.
- Each axle has its own width, profile, rim, pressure and spacer. The top view draws the tires to scale, and _Fender ◐_ tells whether the tire clears the fender.
- _Best sizes ◐_ lists the sizes with the most grip for this car, the same size on both axles. _Fit this size_ takes one.

### 5.4 Engine

![Engine: the power curve, parts, sliders and the engine list](img/en/14-engine.webp)

- Pick the _Engine_ and the tier of each part: S Stock, St Street, Sp Sport, R Racing, E Elite, U Ultimate and P Prototype. A part that would take the car over the class says so.
- **Part setup · engine** has the game's sliders: rev limiter, turbo pressure, peak rpm and torque at low, medium and high.
- **The curve** shows _Both_, _Torque_ or _Power_. Racing fuel is always on: the game cuts at 1.05 × the tuned limiter on it, and every number uses it.
- _Fit to class ◐_ picks parts that fill the class. _Fit to route ◐_ looks for the fastest combination for the route; under _Allowed to change_ you choose whether it may move only the sliders or the parts too.
- **Engines for this car ◐** lists the engines fitted to the class at this weight, with 0–100, 100–200 km/h and top speed. Show _Own + buyable_ or all. An engine that is too strong for the class says so. _Fit this engine_ takes it.
- If a new engine slows the car much less off the throttle than the one in your saved setup, the page says so ◐: brake earlier or shift down.

**Compare engines** opens a page like the game's Component Features graph, with up to three engines on top of each other:

![Compare engines](img/en/46-engine-compare.webp)

1. Each engine has its own column: A, B and C. _+ Add engine_ takes the current build, a saved engine, a curve read from the game or any engine of the game.
2. _Edit as a copy_ gives you a column you can change without touching the build. _Save engine builds_ keeps the engines under a name.
3. The table has the tabs _Part setup_, _Parts_ and _Game values_. On Game values you can type in what the game shows; that number then replaces the model.

### 5.5 Gears & diff

![Gears & diff: rpm against speed in each gear](img/en/11-gears.webp)

- **Parts**: gearbox, drivetrain, clutch and the front and rear diff. The clutch's delay only counts with the automatic gearbox.
- **The chart** shows _Rpm_, _Tractive force_ or _Both_ against speed, with the power band and the limiter. _Accelerate_ plays a full-throttle run through the gears with a shift light ◐.
- **Gears**: a slider for the _Final drive_ and one for each gear, with the speed at the end of the gear.
- **Details** adds the step to the next gear, the shift rpm, the _Optimum_ ◐ and handles on the chart. Drag a handle to make a gear shorter or longer, or choose the first and the last gear and move the range together.
- If you know your real top speed on the route, type it in _Your top speed on this route_.
- **Gearing preset**: the disk icon next to the list (_Save gears_) keeps this set under a name, and the list brings it back.
- _Fit gears ◐_ lets the model set every gear and the final drive once for this car on this route. The result stays as your own Manual gears, and one _Undo_ takes it back.
- **Gearboxes for this car ◐** lists the gearboxes with their estimated acceleration and top speed.
- **The diff** has lock on acceleration, lock on deceleration and preload when the part is adjustable. Preload changes the feel, not the lap time: stay inside the _feel window_ ◐ (point at the small mark next to the slider), because above it the car understeers more in tight corners. If the page warns that the rear may get nervous when you lift off, raise the lock on deceleration first, then the preload. _M◐_ at the end of a row brings back the model's value.

### 5.6 Suspension & brakes

![Suspension & brakes: the settings, the picture of a corner and the character of the car](img/en/10-suspension.webp)

One table holds every setting, front and rear on the same row: _Springs_, _Anti-roll bars_, _Suspension arms_, _Dampers_ and _Brakes_. The _Model_ column takes a row back to the model's value.

Next to the table, or under it in a narrower window, is a picture with six tabs. Touching a setting opens its picture:

- **Corner**: pick _Brake_, _Trail_, _Turn-in_, _Apex_ or _Exit_ to see the load on each tire ◐, which end slides first and what the dampers do. Drag the chart or press _Play_ to move through time.
- **Balance**: how the roll stiffness and damping are split between front and rear. Drag a line to move the split; the total stays.
- **Springs**, **Anti-roll bars** and **Dampers**: what the settings do, now and as saved.
- **Camber & toe**: drag a wheel to change them. _Shift_ makes the drag finer.

![Camber & toe](img/en/19-camber.webp)

The right bar has the ride frequency, the front share of the roll stiffness, the damping and the _Character_ of the car ◐: entry rotation, balance and how much travel is left to the bump stop.

At the bottom are two folded parts. _Model settings_ scales the values the model gives. _Tests EXP ◐_ tries single steps of the suspension or the diff in the game's physics and tells which way the car would change, never in seconds. It needs Settings › _Game physics_.

### 5.7 Overview: set the values in the game

![Overview: Touge's value, the game's value and Set now](img/en/15-overview.webp)

Overview is the list you follow with the game open next to Touge.

1. The four pages follow the game's menus: _Car & engine_, _Transmission_, _Suspension_ and _Wheels & aero_. Each shows how many rows are still to set, and a _SET_ stamp when the whole page is in the game.
2. **To set** lists only the values that are not in your game yet, so the list gets shorter as you go; _All_ shows every value. The columns are _Touge_, _In game_ and _Change_.
3. **Set now** in the right bar shows one value at a time. Set it in the game and press _Mark as in game_, or _Space_, to go to the next one. _Mark page as in game_ marks a whole page of the game (in _All_, _Mark section as in game_ marks one group), and _All set_ marks everything that is left. _Undo_ takes the last mark back.
4. _−_ and _+_ change a value in the list, _Shift_ ten steps at a time. _Adjust_ takes you to its page.
5. **Saving marks every setting as in game**, so you can also set the values first and press _Ctrl+S_. A value you change after that comes back to the list. The save at the end of Build does not mark anything, because a new build is not in your game yet.
6. _Compare with the game_ in the right bar holds the readings: weight, power, front weight and CoG.

Under the list:

- _Read from game_ reads the tuning menu that is open in the game ◐, and _Read from image_ reads a Part Setup screenshot.
- _Share as image_ makes a picture of the build for posting. You can add your own banner and drag and zoom it into place. It shows the route with your best run on this setup; a run that was not timed by the game timer carries ◐.
- _Copy list_ copies the values as text.

When everything is set, press _Drive_.

## 6. Drive: time your runs and see where the time goes

Drive has five pages: _Timer_, _Last run_, _Runs & records_, _Notebook_ and _Routes & ghosts_. Under the list, the _Status_ lights show whether Touge has what it needs for timing: the game, the clock, the speed on the screen, the controller and the system.

### 6.1 Timer

![Timer: the clock and splits, the route map and the run you race against](img/en/20-timer.webp)

**Your first run.** Until your first run reaches the finish, the right bar shows three steps, and each is ticked off by itself:

1. **Choose your car.**
2. **Start the game timer.** It normally starts with Touge.
3. **Stop at the start and press _F9_.** The timer starts when the car moves.

**Before the start.** After that the bar checks what timing needs: the class, whether the values are set in the game, and the _Checks_. When something is wrong, the bar shows what to fix, with a button for it. The usual ones are _Speedometer on screen_ and _Window mode and HUD_.

**A timed run:**

1. Choose the setup and the route in the right bar, and what to race against: the _Route record_, the _Median run_, the _Car record_ or a _Ghost_. The route record is the default. The run is saved to the setup shown there, so check it before you start.
2. Run CarX Street in a borderless window with the default HUD and drive to the start. Touge reads the speedometer and minimap from the screen, so they must be visible.
3. Stop at the start and press _F9_ (or your controller button). The state changes to _armed_, and the clock starts when you move.
4. Auto splits mark the sections and the finish. By hand, _F10_ splits and _F11_ finishes. _Space_ runs a backup stopwatch when the game timer is not running.

**During a run** you see the clock, the gap to the run you race against, the splits, and your place on the map. Drag the map to turn it; _North_ and _Elevation_ choose the view. Timer works well on a second monitor. With one monitor, [Glance](#67-glance) shows the time and gap on top of the game.

**Abort** stops the clock. You can press _Undo_ for a few seconds and the run carries on, or _Discard now_ to drop it. An aborted run with at least one split is kept in your runs, but never becomes a record.

**At the finish** the bar shows the time and the gaps _To route record_ and _To median_. _See last run_ opens the analysis, _Drive again_ gets the timer ready, and _Discard run_ moves a test or a bad run to the trash. Only a full, measured run can be a record: at least 90 % of the route length, with an average under 250 km/h.

**Timing settings.** _Settings_ on Timer, or Settings › _Timing_, opens them:

![Timing settings](img/en/21-timing-settings.webp)

- **Timer**: _Auto splits_ on or off, _Mute timer_ when you just want to cruise, and Glance.
- **Controller**: press _Learn_ and then a button on the pad for start and abort, split, and undo split. They work while the game has focus.
- **Reading the game** takes effect the next time the reader starts:
   - **Game display**: which monitor CarX runs on.
   - **Minimap reading rate**: 15 Hz, or 30 Hz for finer data with more CPU use.
   - **Save minimap images**: about 10 MB a run, kept for a day in `Data\Logs\Reader`. Works only when _Reader diagnostics_ is on in Settings › Data & backups.
- **Runs from elsewhere**: import an older timer file or LiveSplit splits, restore runs from the backup, or enter a time by hand.

### 6.2 Last run

![Last run: where the time went](img/en/22-last-run.webp)

Last run opens your latest run, or the one you picked in Runs & records, and shows where the time went.

- In the right bar, _Run_ is the run you look at and _Compared with_ what it is compared with: the median at first, or the car record, the route record, another run or a shared ghost.
- **The map** and the strip under it show each corner green where you gained time and red where you lost it. The list next to them names the corners that lost and gained the most, with the likely reason.
- **Click a corner** anywhere, and the map, the strip, the charts and the right bar all move to it. _Whole route_ goes back.
- **The charts** show one channel at a time: _Speed_, _Gap_, _Pedals_, _Steering_, _Gear_, _Rpm_ or _All_. Pedals and steering need a run driven with a controller. Drag sideways on a chart to zoom.
- **Splits** and **All corners** are the tables. All corners shows the _Time_, _Speed_ or _Phases_ of every corner. Phases splits the gap of each corner into _Straight_ (from the start of the corner section to braking), _Braking_ (from braking to the slowest point) and _Exit_ (from the slowest point to the end of the section).
- **Corner gaps** are counted against the run you chose in _Compared with_, also a record or a shared ghost. While a run is being timed Touge waits and compares the corners after it. Against a ghost the gaps are an estimate ◐, because its time is not verified and its corners are placed by its speed. When two runs cannot be compared, the page says why and still shows the times and splits.
- **Next run ◐** names one thing to try: a corner to drive another way, or a change to the car.
- **Feel** keeps a short note of how the car felt.

Your very first run has nothing to compare with; the comparison comes with the second one. A run timed by hand has only its splits.

### 6.3 Feels wrong?

![Feels wrong?: what the car does, the change to try and why](img/en/23-feels-wrong.webp)

When the car does something you do not like, open _Feels wrong?_ from Last run. It needs a saved setup. It answers one question at a time: what does the car do, what to change first, and did it help.

1. **Pick where it happens:** _Braking_, _Turn-in_, _Mid_, _Exit_ or _Whole car_.
2. **Pick what the car does**, for example *Steady state – understeer*. When your runs show the same thing, the row says so.
3. **Changes to try ◐** lists one or more changes with the old and new value and which way the car moves. The right bar shows the effect, the side effect and where the setting is in the game's menu.
4. **Try it** puts that one value into your tune. _Open in Tune_ only takes you to the setting and changes nothing.
5. Set the value in the game and drive timed runs. A full verdict needs at least two runs before the change, and five in all. Touge counts them for you.

**Why** explains the suggestion: _Tuning Bible_ is what choriso would try first and next, _Rules_ the general rules, _Physics ◐_ what the game's physics says (when Game physics is on), and _Your runs_ what your own runs show. Corners lost to a driving error do not count as a fault of the car.

**The change you are testing** stays at the top of the page until you decide. _Skip test_ keeps the change without timing it, and _Undo_ takes it back.

**Did the change help?** Touge compares your runs before and after the change corner class by corner class, not by lap time alone:

- **Helped**: a full verdict that the change worked.
- **Looks better**: the same with too few runs, so only a direction ◐.
- **Trade-off**: better in one place, worse in another.
- **Faster, symptom stayed**: faster in a corner class, but the car still does it.
- **Did not help**.

Then keep the change, take another step the same way, undo it, or undo it and try the next option. If you changed several values at once in the game, Touge judges them together as one **package**; how the result is split between the values is an estimate ◐. One change at a time tells you more than five at once.

### 6.4 Runs & records

![Runs & records](img/en/24-runs.webp)

- **Runs** lists your runs on the route with the gap to the record and the setup. _Model ◐_ is the model's time for that build: use it to compare builds, it does not predict your time. The _…_ menu on a row has _Open in Last run_, _Share_ and _Delete_. Runs marked _Not counted: too fast for the whole route_, _Not counted for record: no measured distance_ or _Not counted for record: shorter than the route_ stay listed with their times and splits, but cannot set a record.
- **Leaderboard** shows the best run of each car and setup.
- **Practice** lists the corners where your median run loses the most to your best, so you know what to work on.
- **The right bar** chooses the route and the car, or _All cars_, and shows your record, median, the average of your last five runs, the theoretical best ◐ (the best time of every corner joined) and your progress.
- **Deleting a run** moves it to the _Trash_ for 24 hours. _Restore_ there puts it back with its data and analysis. The number of a deleted run is never given to a new one.
- **Model and game** under the list shows where the route model gets its corner radii.

### 6.5 Notebook

Every setup change that Touge has compared on your runs is written to the car's notebook. The page shows the car and route you have chosen.

- **Changes** lists them by day: what you changed and the result in hairpins, medium and fast corners and on straights. ● is a full verdict and ◐ an estimate from too few runs. Click a row for the values and your _Feel_ note, which you can write or edit right there.
- **Settings** shows how one setting has moved over time.
- Narrow the list by setting and by verdict.
- **A → B → A**: when you changed a value and later changed it back, the two results are shown side by side. They are two separate results, not one test.
- **Restore** brings back the setup from before or after a change. It **never overwrites a saved setup**: Touge opens the setup if it still has the same values, and otherwise makes a new one named *setup name · run N*. Runs do not store the tire size, so your current tires stay.

### 6.6 Routes & ghosts

![Routes & ghosts: the route list, the map and the splits](img/en/27-routes.webp)

- **The list** has the seven Project Touge routes and _Your routes_, with runs and record. _Reverse routes_ adds the other directions.
- **The map** shows the route with its split points, start and finish, facing north like the game's map. _Whole map_ shows where it lies.
- **Tabs under the map:** _Splits_ with the distance and your record at each, _Ghosts_ (see [8.5](#85-routes-and-ghosts)), and _Start and notes_: pictures of the start and the finish, and your own notes. A good picture is a full-screen screenshot with no menus open: the car on the start line, and about 50 m before the finish, both facing the driving direction.
- _Edit_, _Share_ and _Delete_ are above the map. Deleting a route keeps its runs.
- **The right bar** has the length, climb, corners and hairpins, _Race against_, _Runs_ and _Drive this route_.

**choriso's reference run.** The fastest North Touge run (6:07.36, RX-7 FD) comes with Touge as a ghost, so you can race it from your first run. Like every shared run it is marked unverified.

**Make your own route**

![The route editor](img/en/28-route-editor.webp)

1. Press _New route_ (or _Edit_ on one of your own). The map shows the roads the game's races use. Drag to move it, and use the wheel or _+_ and _−_ to zoom.
2. **Click the start** on a road. Then click the splits in order, and the finish last. The route follows the roads along the shortest way between the points.
3. Click on the route to add a split in between. Drag a point to move it.
4. If the route takes a shortcut you do not drive, add a _Via point_: it steers the route but is not timed.
5. A route needs a name, a start, 3–6 splits and a finish. The right bar says what is still missing.
6. Turn on _Also in reverse_ if you want the opposite direction in the list too.
7. _Save route_, or _Save and drive_ to start timing it right away.

**Your first run on a new route.** Drive it from start to finish and press _F10_ yourself at each split. Auto splits learn the split points from that run and work by themselves from the next one on. Your own routes are saved in `Data\My Data\Routes`.

### 6.7 Glance

Glance is a small window over the game or on a second screen, 440 × 190 pixels. It comes up with the game timer; _F8_ hides and shows it, and _Open Glance_ on Timer (or _G_ in Drive) opens and closes it. Drag it by the top bar. The pin keeps it on top. Exclusive fullscreen covers it, so run the game borderless. Closing Touge closes Glance too.

It has three tabs:

**Timer** shows the state, the clock, one gap and the route with its splits. The gap is to the route record, or to the ghost when you race one. After the finish it names the split where you lost the most.

![Glance Timer during a run](img/en/86-glance-timer.webp)

**Tuner** changes the open setup without leaving the game, one step per click: _Springs_, _ARB_, _Arms_, _Dampers_, _Brakes_, _Gears_ and _Diff_. Set the same value in the game yourself.

![Glance Tuner](img/en/87-glance-tuner.webp)

- _Undo_ takes the last change back, and the disk icon saves the setup. Saving here does not mark the values as set in the game.
- Nothing can be changed while a run is armed or on.
- **_F9_ or _Read_** reads the game's own tuning menu into your tune ◐. Open the menu in the game first and keep Glance off the rows. Touge takes one picture of the screen, and does not store or send it. Only values that check out are written, so compare the rows that stayed as they were. _1/2_ means rows are still missing: scroll the game's menu down and press F9 again. _F11_ or Undo takes the whole read back.
- While the Tuner tab shows and no run is on, F9, F10, F11 and the controller do not reach the timer. Switch to _Timer_ before you start a run. During a run the keys always drive the timer.

**Engineer** follows the change you are testing in three steps: _SET_ the value in the game, _DRIVE_ the runs that are still needed, and see the _RESULT_ by corner class.

![Glance Engineer](img/en/88-glance-engineer.webp)

If the light in the title bar is red, Touge cannot see the game's speedometer; green means it does. On the Tuner tab the light is for the reading of the menu.

## 7. Settings and help

The _gear_ opens Settings and _?_ or _F1_ opens Help. They are pages in the same window: _Close_ takes you back to where you were.

![Settings › General](img/en/30-settings.webp)

- **General**:
   - **Text size**: Normal, Large or Largest.
   - **Density**: Comfortable, or Compact to fit more sliders on the screen.
   - **Animations**: as in Windows, or Reduced.
   - **Units**: km/h and kg, or mph and lb. Only the numbers shown change; charts and help texts stay metric.
   - **Background map**: Normal, Dim or Off.
   - **Start page**: Auto, Build, Tune or Drive.
- **Data & backups**: _All setups_, _Export all setups_, the _Data folder_ and _Restore a copy_ (see [chapter 9](#9-your-data)). _Reader diagnostics_ saves the logs of the screen reader in `Data\Logs\Reader`. It is off at first; turn it on when a problem report needs them. If you came from Touge 0.12 or older, _Old run files_ can be removed here; Touge no longer uses them.
- **Game physics** (experimental ◐, off at first): lets Touge test setup changes with the game's physics. The results show the difference to your current setup, not lap times. Set the drive assist and stabilization as in your game.
- **Timing**: opens the Timing settings on Drive ([6.1](#61-timer)).
- **About**: the version, _Check_ for a new one, _Tell me about new versions_, _Preview versions too_ for versions released a little earlier for testing, _What's new_, _Report a problem_ and the licenses.

![Data & backups](img/en/83-settings-data.webp)

**Report a problem** saves a diagnostics file to the `Shared` folder (version, settings, checks and the newest logs; no setups, runs or your user name) and opens a GitHub issue with the details filled in. Attach the file there.

![Help](img/en/31-help.webp)

**Help** has the three steps of Touge, the marks, the keys, this guide and choriso's tuning bible: anti-roll bars, springs, dampers, tires, camber and toe, differential, body dimensions and the whole chassis.

| Key | Does |
|---|---|
| 1 · 2 · 3 | Build, Tune, Drive (not while in Build) |
| Ctrl+S | Save setup |
| Ctrl+Shift+S | Save as |
| Ctrl+O | All setups |
| F9 · F10 · F11 | Game timer: start or reset, split, finish |
| F9 · F11 (Glance Tuner) | Read the game's tuning menu · undo the last change |
| F8 | Glance: show or hide |
| G | Glance: open or close (in Drive) |
| Space | Backup stopwatch, in Timer |
| F1 | Help |

## 8. Share tunes, routes and runs

Touge can save what you made as small files that a friend opens in their own Touge: a _tune_, your own _presets_, an own _route_, and a _run_ that the other driver can race as a _ghost_. You send the file any way you like, for example in a Discord message. Nothing is uploaded anywhere by Touge.

| File | What it holds | Where you make it |
|---|---|---|
| `….tune.json` | the build and the final game values of a setup | Setup menu → _Share and import…_ |
| `….chassis.json`, `….gears.json` | an own chassis preset or an own gearing profile (older `….preset.json` files with both still import) | Setup menu → _Share and import…_, or _Share…_ on the row in Setups → _Presets_ |
| `….route.json` | an own route with its splits, start and finish images and description | **Share and import…**, or _Share_ in Drive › Routes & ghosts |
| `….run.json` | one finished run on an own route, to race as a ghost | Drive › Runs & records → _…_ on the run → _Share_ |

Every file you save goes to the _`Shared`_ folder next to Project Touge.exe. Files you receive go to _`Shared\Inbox`_.

### 8.1 Share a tune or a preset

1. Open the setup you want to share. Click _Setup_ at the top right and choose _Share and import…_.

![The Setup menu: Share and import…](img/en/601-share-menu.webp)

2. The window opens on the _Share_ tab. Under _What to share_, pick _This setup_, a _Chassis preset_, a _Gearing profile_ or an _Own route_. Rows you have nothing for yet are greyed out and say where to make one. When you have several presets or routes, pick the one you want from the list in the same row.
3. The name field below holds the name the other driver sees. Changing it changes only the shared copy, not your own setup or preset.
4. If you like, type _Your name (optional)_. It is shown to the person who opens the file. Leave it empty to share without a name.
5. **Save as file** saves the file. Touge says where it saved it, for example `Shared\Touge AE86.tune.json`, and opens the folder with the file selected.
6. **Or share as text** is the other way: the field holds a line of text that starts with `TOUGE2:`, and its length is shown next to the heading. _Copy code_ copies it and confirms with "Copied" in place; paste it straight into a chat message. A tune is about 1 100–1 500 characters, so it fits in one Discord message. Routes are shared as a file only, because they hold images.

Codes from older versions (`TOUGE1:`) still import, but 0.13.0 and older cannot read a `TOUGE2:` code: ask the receiver to update, or share the file instead.

![Share and import, Share tab: what to share, the name on the file, your name, and the share text](img/en/602-share-dialog.webp)

The tune file holds the build and the final values you type into the game, including changes you have not saved yet. The parameters of a ready-made preset are not included, so the other driver sees exactly your numbers. The diff has no file of its own: it travels inside the tune.

### 8.2 Share a route

Pick _Own route_ on the Share tab and click _Save as file_, or open _Drive › Routes & ghosts_, choose the route and click _Share_. The file holds the route line, the splits, the start and finish images and the description. All seven routes that come with Touge are own routes too, so you can share them as they are.

### 8.3 Share a run as a ghost

1. Open _Drive › Runs & records_ and choose the route in the right bar.
2. Find the run you want to share, for example your record, and open the _…_ menu at the end of its row.
3. Choose _Share_. Touge saves the run as `Shared\<route> <time>.run.json` and says so.

Only runs that reached the finish on an own route can be shared. The other driver needs the same route: if it is one of the seven included routes they already have it, otherwise send the route file with the run.

### 8.4 Open a file you received

There are three ways in, and they all end in the same preview:

- **Drop it in `Shared\Inbox`.** Touge looks in the folder every few seconds and shows _New shared file in Shared\Inbox_ with a _Review_ button. _Open Shared folder_ on the Import tab takes you to the folder.
- **Drag it onto the Touge window.**
- **Share and import… → Import**: drop the file on the box, use _Choose file…_, or paste a shared text with _Ctrl+V_ (_Paste text_ opens a field for it).

**Review** opens the _Import_ tab, where _Waiting in your Shared folder_ lists the files in the Inbox. Click _View_ on a file, or _Skip_ to set it aside.

The preview shows what the file is, who shared it and with which Touge version. Touge has checked the file, but the values are the sharer's own.

- **Add** adds it. For a tune, _Add and open_ also opens it. For a route or a run, _Add and show_ takes you to it.
- **Ignore** moves the file out of the way without adding it. _Cancel_ leaves it in the Inbox for later.
- Added and ignored files move to `Shared\Inbox\Imported` and `Shared\Inbox\Ignored`, so the Inbox only lists new files.

**A tune** is added to your setups. _Add and open_ opens it; if your current build is not saved, Touge asks first whether to save it. Then Touge compares its own numbers with the values in the file: _The imported tune matches the sharer's game values_, or a list of the values this Touge calculates differently (for example after a model update). Check those in Tune. A tune for a car that your Touge does not have yet cannot be added.

**A preset** is added to your own chassis presets and gearing profiles, with the sharer's name in its source.

### 8.5 Routes and ghosts

Import the _route before the run_. A route you already have is recognised from its line, even under another name, and is not added twice.

**Add and show** opens the route in _Drive › Routes & ghosts_.

A run then shows which route it belongs to. If it says *not in your routes*, import the route file first.

The run is saved as a ghost in `Data\My Data\Runs\Ghosts` and listed on the _Ghosts_ tab of the route in Drive › Routes & ghosts:

- **Race** makes it your opponent. From the next run on, Timer and Glance show how far ahead or behind the ghost you are. You can also choose it in _Race against_ on Timer. _Delete_ removes the ghost.
- On _Last run_, pick the ghost in _Compared with_ to see where you gain and lose against it.

A shared time cannot be verified, so ghosts are marked **unverified** and never count as your record.

## 9. Your data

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
                         (Settings › Data & backups › Old run files removes Legacy\Runs)
```

- **Nothing outside the folder.** Touge writes only here. The one exception is Windows' WebView2, which keeps each install folder's own browser profile in `%LOCALAPPDATA%\fi.projecttouge.app\profiilit\<hash>` (no tunes or runs; starting a second install while one is already running stops with a message).
- **Updating keeps everything.** The first start of 0.51 moves the files in `Data` into the folders above ◐. Your tunes, runs, routes, images and settings stay. **Going back to 0.50 or older** needs a copy of `Data` made before the update: older versions cannot read the new folders.
- **Earlier versions are only read.** On first start Touge looks for an earlier Project Touge next to it and on your Desktop, Downloads and Documents and copies your data from it. The old folder stays as it was.
- **The game is not touched.** Touge never writes to the game or its folder. Game physics needs no file from the game.

**Restore a backup.** Touge keeps the previous save in `Backups\Previous` and dated daily copies (14 newest per file) in `Backups\Daily`. _Settings › Data & backups › Restore a copy_ lists them, newest first, under _Setups_, _Runs_, _Settings_ and _Timer_. _Restore_ first keeps the current file in `Backups\Recovery` (`… .before-restore-<time>.json`), so nothing is lost and you can go back. A file Touge could not read is kept as a `.broken` copy in `Backups\Recovery` and shown on the same page.

**Not saved to file yet.** While a change is waiting to be written to the Data folder, the Setup button shows a small dot. If a save fails, the words _Not saved to file yet_ appear left of the button: the change is kept, Touge tries again, and pressing them opens Settings › Data & backups.

**Update**: press _Update now_, or replace `Project Touge.exe` and keep `Data` and `Shared` (see [Moving to a new folder](#1-before-you-start)). _Move or back up_: copy the whole folder. _Uninstall_: delete the folder, and the cache folder above if you want it gone too.

## 10. When something is off

- **Game timer not responding**: start Project Touge again; the timer is part of the program and starts with it. It uses no network ports of its own, so other telemetry programs cannot block it.
- **Windows blocks the program**: if SmartScreen stops it, choose _More info → Run anyway_. Keep the exe outside `Program Files`, where Touge cannot write its data folders.
- **No speed or minimap**: run the game borderless or full screen with the HUD visible. Touge finds the HUD on the first run; tested resolutions are 3440×1440, 2560×1440, 2560×1080, 1920×1440 and 1920×1080.
- **Timing does not start**: open Drive › Timer and look at the right bar. It shows what is missing and has a button for it.
- **A value does not match the game**: check for ◐ first. Click _Weight_, _Power_, _Front_ or _CoG_ in the right bar of Tune and type the game's own reading, and report the difference with _Report a problem_.
- **Gears or chassis look wrong after a part change**: look whether Tune › Gears & diff or Suspension & brakes is on _Manual_. On Manual your values stay when a part changes; press _Auto ◐_ to let the model set them for the parts you have now.
- **Lost a setup**: look in _Setups → Trash_, or restore from the dated copies in `Data\Backups\Daily`.

Found a bug or a value that is off in game? Use _Settings › About › Report a problem_: it saves a diagnostics file to `Shared` and opens a GitHub [issue](https://github.com/aaturaty/project-touge/issues) with your version filled in. Say what you did and attach the file.

*Project Touge is an unofficial fan-made tool. It is not a CarX Technologies product and is not affiliated with or endorsed by them.*
