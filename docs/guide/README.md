# Project Touge user guide

**One gutter away from being the fastest on the touge.**

[Branded version (HTML)](index.html)

This guide walks through Project Touge page by page: how to get your car in, how to tune it from what you feel on the road, and how to time and analyse your runs. Every screenshot is taken from Touge itself; your numbers will differ.

Contents

1. [Before you start](#1-before-you-start)
2. [The screen at a glance](#2-the-screen-at-a-glance)
3. [Build: get your car in](#3-build-get-your-car-in)
4. [Save and manage setups](#4-save-and-manage-setups)
5. [Tune: fix what you feel](#5-tune-fix-what-you-feel)
6. [Time: drive, time and analyse](#6-time-drive-time-and-analyse)
7. [Settings and help](#7-settings-and-help)
8. [Share tunes, routes and runs](#8-share-tunes-routes-and-runs)
9. [Your data](#9-your-data)
10. [When something is off](#10-when-something-is-off)

The everyday loop is short: _Build_ the car once, _Tune_ one thing, _Time_ a few runs, look at _Analyse_, and go back to Tune with what the runs tell you.

---

## 1. Before you start

Project Touge is one program file, _Project Touge.exe_. The timer, auto splits, run analysis and screen reader are all built in, so there is nothing else to install.

1. Unzip the download into a folder of its own, anywhere except `Program Files` (for example on the Desktop or next to your games).
2. Double-click _Project Touge.exe_. Touge opens in its own window; close the window to quit.
3. On the first start Touge creates the `Data` folder next to the exe and adds the seven included routes to `Data\Routes`.

Windows 10 or 11 with Microsoft Edge WebView2 is enough. If SmartScreen warns about an unknown publisher, choose _More info → Run anyway_.

**Updating**: press _Update now_ in the update notice, or copy the new _Project Touge.exe_ over the old one. _What's new_ opens once after the update with the release notes; it is also in Settings › About.

**Moving to a new folder**: unzip the new version somewhere else and start it. Touge looks for your earlier Project Touge, or lets you pick its folder, and copies your data over. The old folder is left untouched, so you can delete it once everything is in place.

For timing, run CarX Street borderless or full screen so the whole HUD is visible. Touge reads the speedometer, gear and minimap from the screen, the same way you see them. It never reads, changes or injects anything into the game.

---

## 2. The screen at a glance

![Project Touge with a setup open on the Build tab](img/en/01-overview.webp)

- **Tabs 01 Build, 02 Tune, 03 Time** follow the order you work in. Keys _1_, _2_ and _3_ switch between them.
- **Setup** at the top right shows the open setup. A green dot means it is saved. A yellow dot shows how many changes are not saved. Click it for Save, Save as, the change list (_Show N changes_), Revert, a new build, Import a tune, Share and import, your four most recent setups, and All setups. The _disk_ icon on the right saves straight away and turns yellow when something is not saved. A new build starts from the same menu or on 01 Build.
- **?** opens help with the shortcuts and the tuning guides. The _gear_ opens Settings, and the red _power_ button shuts Touge down. The version tag shows at the top right in the full-size header; the language is in _Settings › General_.
- The model's estimate for the open build on the chosen route (_model reference time_) is in _My monitors_ and on the Tune timeline.
- On a first start Touge is empty: _Choose a car_ comes first, and the numbers appear once a car is chosen. A _Getting started_ strip shows the three steps until you hide it.
- Once you have saved a setup, the large title at the top gives its height to the page and the tabs move to the top edge. Setting _Settings › General › Header_ to _Full_ brings the title back.
- A slim _Next_ bar under the tabs says what to do next in the loop Build, Tune, Drive and Analyse: choose a car, save your setup, look at your latest run, move changes into the game or drive. _Hide_ puts it away for a while; the _×_ offers _Turn the bar off_, and _Settings › General › Next step bar_ (On / Off) brings it back. Each page also has its own _Next_ line near the top.
- The _Setup_ button shows the number of unsaved changes next to the name. Click the count for the list of what changed, saved value → now, with the game's names; each line has its own revert, and _Save_, _Save as new_ and _Revert all_ are at the bottom of the same list.
- While Touge recalculates, the model reference time dims and a thin line runs under it, so an old time is never read as the new one. With a saved setup open, the time shows the difference to that setup. The calculation uses all processor cores.
- The _timeline_ at the bottom of Build and Tune keeps every calculation of this session. Click a point to go back to it.
- Terms with an _i_ button explain themselves: click it for a short description.

Two marks appear everywhere and are worth learning first:

| Mark | Meaning |
|---|---|
| ◐ | An estimate that has not been checked in the game yet. Treat it as a direction, not a promise. |
| Yellow value | Changed and not yet in your game. It turns normal once you have set it in the game and ticked it in _Overview_. |

Values without a mark come from the game's own data. Names, order and units follow the game's Part Setup menu, so you can type them straight in.

---

## 3. Build: get your car in

Build opens on the Garage. It asks what you want to build:

![New build: enter a car you already have, or build one with the model](img/en/05a-start-paths.webp)

- **Build with the model**: pick the car, class and route, and let the model build the car with you in six short steps.
- **Enter my build**: the car is already in your garage. Paste Part Setup screenshots, bring in a table file, or type the parts and values in by hand.
- **Open a saved setup**: your latest setups, newest first. _All setups →_ opens the Setups window.

**← Change start path** at the top of Build takes you back to this choice at any time. If you already have the tune in a file, such as a tuning template from a friend, use _Import a tune_ (3.3).

### 3.1 Car, class and route

When you come back, Build opens on a _Continue_ card: your current setup with its model time, your best finished run on the route and one suggested next step. _Edit parts_ opens the parts and _Open in Tune_ goes to Tune. _Rebuild for another class_ starts a new build from the same car, and the original setup stays as it is. The saved setups are below the card.

![Build opens on the Continue card](img/en/40-mod-car.webp)

Click the car to search the full car list, and pick the class and route the same way. The power-to-weight bar above shows how close you are to the class limit.

![Car search](img/en/02-car-picker.webp)

![Route list](img/en/03-route-picker.webp)

The route list has two groups: the seven Project Touge routes and your own routes. Pick the route you actually drive: the model times, gearing checks and the Time tab all follow it.

### 3.2 Enter my build

![Enter my build](img/en/04-enter-from-game.webp)

1. In CarX Street, open the car's _Part Setup_ and take a screenshot of each screen: engine, gearbox, body and aero, suspension, tires and Component features.
2. Paste them with _Ctrl+V_, drop them on the box, or use _Choose files_. Images are read on your computer and not stored. Rows read from the images replace the base values. The base is the stock car; _Use as base_ at the top starts from your latest setup for this car instead.
3. Or enter the build by hand. Each part of the car is a card, from _Tires_ to _Suspension readings_. The card shows whether its values were read from a screenshot, typed by you or are still missing. Parts are picked with one click on the tier row: S Stock, St Street, Sp Sport, R Racing, E Elite, U Ultimate and P Prototype. Type gear ratios exactly as the game shows them. Parts you leave alone keep the default values.
4. Open _In-game readings_, below the parts, and check _Weight_, _Weight Distribution in Front_ and _Center of Mass Height_ against the game. They come after the parts because the engine and gearbox change the weight. These three readings decide how the car is modelled, so it pays to copy them exactly.
5. A reading Touge is unsure of has a dashed border and the mark ◐. Check it against the game.
6. Press _To build sheet_ at the bottom. The build sheet shows the whole build. Give it a name and press _Save setup_, or _Open in Tune_ to save it and go on to Tune. If the save says _Saved in this browser only_, the Touge program was not running: the setup is safe in this window, and _Export all setups_ moves it to a file.

From now on Tune works on *your* build, not on a model car.

**Body Stage**: pick the game's body upgrade stage, Stock or STG1 to STG4. It changes the weight and the air resistance.

### 3.3 Import a tune from a file

![Import a tune](img/en/50-import.webp)

1. Choose _Import a tune_ (or _Import a tune…_ in the Setup menu) and pick the file. Touge reads the _CarX Street Tuning Template_ as xlsx or as a CSV export, other tune tables (CSV, TSV, text, Markdown, JSON), and screenshots of a tune table. You can also paste a table or an image with _Ctrl+V_.
2. If the template's _MODEL_ names one Touge car, Touge switches to that car by itself. Otherwise pick the car first.
3. Rows that say _Stock_, _N/A_ or _Default_, and ranges like _50 - 60_, are skipped, so those rows keep the car's own value.
4. Check the rows like after a screenshot read and save the tune as a new setup. Your current setup is not changed.

### 3.4 Build with the model

Use this when you want a starting point for a new car or class. The build is a six-step wizard: _Target_, _Tires_, _Aero and body_, _Engine_, _Drivetrain_ and _Result_.

![Build with the model: step 1, car, class and route](img/en/05-build-model.webp)

**Step 1 · Target.** Pick the car, class and route, the same way as in 3.1. Then choose how to go on:

- **Build now ◐** builds the whole car at once: the model picks the body and aero, engine and parts, gearbox and diff, and tires within the class, and goes straight to the result. It takes from about half a minute to a couple of minutes.
- **Keep & next** goes through steps 2–5, so you decide each part of the car yourself.

**Steps 2–5.** Each step shows what that part of the car is now, with the key numbers on top (mass, drag and downforce; power, torque and power-to-weight; gearbox, layout and diff; tire set). At every step you choose one of two ways:

- **Let model decide**: the model picks this part of the car for you. For tires and body that means the default choice.
- **Keep & next**: keep what is on the step now. On Drivetrain the button says _Keep & calculate_ and starts the calculation.

![Step 4 · Engine: pick an engine and let the model pick its parts ◐, or pick them yourself](img/en/05b-wizard-engine.webp)

The step row shows your choice under each step (_Custom_, _Defaults_ or _Model_), and you can click any step to go back to it. _← Back_ returns one step. Suspension is always Prototype on a clean model baseline: you fine-tune it and pick its feel on 02 Tune.

**Result.**

![Result: the build sheet with class fit, model time difference and the parts you chose](img/en/05c-wizard-result.webp)

- The result is the _build sheet_. _Class fit_ shows whether the build fits the class window.
- **Model time difference ◐** on the route against the reference you pick: _Stock_ (the stock car on this class and route), or _Saved_ and _Before_ when those times exist. It is a relative difference between builds, not a lap-time prediction, and the screen says so: real times live on the Time tab.
- The parts table shows each part with its _Choice_, _Source_ (You, Model or Defaults), _Why_ and _Time effect ◐_. The time effect compares the build with the same build where only that row is stock. The effects do not add up to the total.
- **← Back** returns to the steps. Give the build a _Name_ and press _Save setup_ to save it and stay here, or _Open in Tune_ to save it and continue on 02 Tune.
- If another engine takes away much of the engine braking compared with your saved build of the car, the build sheet and the engine change row in _Parts_ say how much, as a model value ◐ from the game’s friction formula: the car slows less off the throttle, so brake earlier or shift down.

### 3.5 The modules one by one

The module cards with the full detail of each part of the build are on _02 Tune › Adjust › Parts_. The four cards come in the order the model calculates in: _Tires_, _Aero and body_, _Engine_ and _Drivetrain_. Click a card to open it under the cards; _Close_ or a second click folds it away. _Model suggestion ◐_ in an open card asks the model for that part. Tires has _Compare sizes_ instead. When a module may change, the model fills it in; when it is locked, what you set there stays. Suspension has no module here: it is set in _Tune › Adjust › Suspension_.

**01 Tires**

![Tires module](img/en/45-mod-tyres.webp)

Width, profile and rim for each axle, and a spacer. The top view draws the tires in scale with track and wheelbase as dimension lines, and tells you how much room is left inside the fender. _Tire set_ picks the compound; the grip of each set is shown next to it. _Compare sizes_ in the panel header drives the route with every game size on the current build, same size front and rear, and lists the times; gaps under 0.3 s are model noise.

**02 Aero and body**

![Aero and body module](img/en/43-mod-aero.webp)

_Weight reduction_ and _Fuel tank_ are picked by tier, with the mass change next to them, and the body stage and body kit sit beside them. Front and rear wing tiers and the downforce sliders follow in the same order as the game's Part Setup. _Aero by speed_ shows the extra load on each axle and the drag as speed rises, and the cards below give top speed on a straight, downforce at 200 km/h and the axle weights. _Axle loads_ shows how the weight sits on the axles at rest, under braking and under acceleration.

**03 Engine**

![Engine module](img/en/41-mod-engine.webp)

- Pick the _engine_. The list can show _Own + buyable_ engines or _All_, and only the naturally aspirated ones. _Racing fuel_ is always on: the game cuts at 1.05 × the tuned limiter on it, and every time and number uses it. Its own switch under the chart only redraws the chart without it.
- The power curve sits above the sliders. _Both_, _Torque_ and _Power_ choose what is drawn. _Compare_ shows the curve against a _Snapshot_ you took or your _Previous_ engine. The _Snapshot ▾_ menu takes a snapshot of the current engine, puts it back or clears it.
- **Parts for the class** lists every engine slot with its tier. Switch on _Choose yourself_ to pick the parts by hand; a slot that cannot go up without leaving the class says so. _Part setup_ shows the sliders of the part you picked, next to _Component features_: peak power and torque, weight, torque at Low, Medium and High, rev limiter, peak rpm and boost.
- **Route-time search** fine-tunes the sliders on the current parts, or the parts as well, and keeps the fastest combination.
- **Compare engines** opens the engine curve page (3.6), and _Save engine build_ keeps this engine to compare later.

**04 Drivetrain**

![Drivetrain module](img/en/42-mod-drivetrain.webp)

Gearbox and drive layout. The calculation shifts by hand with a fixed shift time of 0.04 s ◐; CarX Street 1.17 removed the clutch's Shift time slider. _Gear ratios_ shows each gear and the final drive. _Shift at_ is the rpm the model shifts up at, and _Drop to_ the rpm the next gear starts at. Point at a ratio to see how far it is from stock. The _gearing profile_ picks a ready set of ratios or your own. The _shift chart_ draws rpm against speed through the gears with the shift point and the limiter, and _Effect on route_ shows the route time, the top speed on the route, 0–100 and 100–200 km/h. _More_ opens the limiter, the time to top speed and the top speed on a flat straight. The _Differential_ row shows the locks and preload; _Tune →_ takes you to the diff in Tune (5.4).

### 3.6 Compare engines: torque and power

![Engine curve page](img/en/46-engine-compare.webp)

**Compare engines** in the Engine module opens a page like the game's Component Features graph, with up to three engines on top of each other.

1. Each engine has its own column: A, B and C. Pick more from _+ Add engine_: the current build, a saved engine build, a curve read from the game, or any engine with _Stock_, _Prototype_ or _Own parts_.
2. _Edit as a copy_ turns the current build into a column you can change without touching the build. _Save engine builds_ keeps the engines under a name.
3. The table under the chart has three tabs: _Part setup_ with the game's sliders, _Parts_ with the tier of every part, and _Game values_ with the model's numbers.
4. On _Game values_ you can type in what the game shows. That number then replaces the model in every view.
5. _Both_, _Torque_ and _Power_ choose the curves. _Racing fuel_ is always on, and each curve ends at its race-fuel cut, 1.05 × the tuned limiter.

After you change the build, the previous curve stays as a grey dashed line, and the change in power, torque and limiter is written under the chart.

---

## 4. Save and manage setups

Press _Ctrl+S_ (or _Save_ in the top bar). The first save asks for a name and suggests car, class and route. The Save button confirms with _✓ Saved_ for a moment, and the time in the header switches to "saved".

![Save as](img/en/07-save-dialog.webp)

**Ctrl+O** opens the _Setups_ window. It has three tabs: _Setups_, _Presets_ and _Trash_.

![The Setups window, Setups tab](img/en/08-all-setups.webp)

- The title shows the open setup. _Save_ and _Save as…_ are in the Setup menu of the top bar.
- Narrow the list by car, route or class, search by name, car or route, and sort by any column. The list shows each car's power, weight, model time and best run; _Best run_ counts only finished runs on the setup's route. The panel on the right shows the route and the number of runs.
- Click a setup to see it on the right: model time, best run, power and mass, class fit, engine, gearbox, tires and how it differs from the open setup, with _Open_, _Duplicate_, _Rename_ (F2) and _Compare_ under them. Double-click or _Enter_ opens it. The tick boxes, _Space_, and Ctrl- or Shift-click select several; a bar under the list then compares, exports or deletes them. _Delete_ (Del) moves it to _Trash_ first.
- _Import…_ and _Export…_ are menus: import a file or pasted text, export the selected setups or all of them. The _Trash_ tab brings deleted setups back for 24 hours; _Empty_ deletes them for good.
- With up to 12 setups, a _cassette shelf_ sits above the table: one spine per setup with its car and _REV_ number. Click a spine to select the setup and double-click to open it, like a row. Every save over a setup raises its REV (R01, R02…), so you can tell which version you have open.
- **Import a tune…** in the Setup menu reads a tuning template or a tune table into a new setup (see [3.3](#33-import-a-tune-from-a-file)).

Setups are saved in the Project Touge folder as files, with dated backup copies. If Touge starts with an empty page (a new computer or a moved folder) but finds your saved setups, it opens the newest one.

### 4.1 Presets

The _Presets_ tab keeps every preset in one place:

![The Presets tab: own presets, own gearing profiles and the built-in ones](img/en/80-presets.webp)

- **Own presets** are your own. Each row has _Apply_, _Rename_, _Duplicate_, _Share…_ and _Delete_; _Undo_ brings a deleted preset back until you close the window. _Covers_ shows what each one holds:
   - **Chassis**: springs, bars, dampers, spring length, steering, pressures, camber and brake balance.
   - **Diff**: locks and preload.
   - **Gears**: gear ratios and final drive.
- **Own gearing profiles** are gear sets you saved on Tune › Gearing › _Save as own profile_, with the car and final drive.
- **Built-in** lists the presets, diff characters and gearing profiles that come with Touge: the _Model_ chassis preset and gearing, and the diff characters _Forgiving_, _Touge_, _Precise_ and _Track_. They are the same for everyone and cannot be changed, but _Duplicate as own_ makes a copy you can rename and share. A setup saved with an older preset opens on Model and keeps its own values.
- **Presets keep their version.** A setup stays on the preset version it was made with. When a preset gets a newer version, _Update preset to newest version_ shows what would change before you apply it. _Preset mix_ changes only the chassis.

**Save current as preset** stores parts of the open setup. Name it and tick what it covers:

![Save current as preset: pick chassis, diff or gears](img/en/81-save-preset.webp)

Applying a preset changes **only the parts it covers**: a chassis-and-diff preset leaves your gears alone. When you include the gears they are also saved as an own gearing profile.

---

## 5. Tune: fix what you feel

The Tune tab has three views: _Symptom_, _Adjust_ and _Overview_, in the order you usually need them. Adjust shows every setting by folder, and its own _View_ menu (_Simple_, _Advanced_) that decides how much detail you see there; Simple is a good start. Symptom and Overview always show everything. Once the car has your own build or a saved setup, Tune opens in Overview. Without a car, Tune shows a _Choose car_ button.

The _Preset_ picker sits at the top: _Model_ is Touge's own result; changing the preset replaces the chassis and diff values. Your own presets are at the end of the list. The bottom of each Adjust and Overview page has _Back_ and _Next_ buttons that run _Parts → Suspension → Gearing → Other → Overview_, and _Done · save_ is on Overview. While Tune works on a model car, a line at the top says so, and _Enter build_ takes you to the Build tab to enter your own. Sliders show the game's slider limits as marks, so you can see how much room is left.

### 5.1 Symptom

![Symptom](img/en/10-symptom.webp)

Symptom answers one question at a time: what does the car do, what do I change first, and did it help.

1. **First card.** If a change is being tested, its result _Did the change help?_ is always the first thing on the page. Without an open test, and once you have timed runs, _Start here_ names the symptom that cost you the most in your last run, with _Show fix_.
2. **Pick where it happens.** One row of tabs: _Braking_, _Turn-in_, _Mid corner_, _Exit_ and _Whole car_. Whole car covers overall understeer or oversteer, bumps, kerbs and the straight. A _!_ on Whole car means the bump-stop margin is below 0 mm; the tab then says so above its symptoms.
3. **Pick the symptom** that matches what you feel, for example *Turn-in – understeer*, *Exit – sudden snap*, or the feel rows *Too sudden* and *Sloppy*. Symptoms show their evidence mark (_●_ or ◐).
4. **One answer.** The card on the right (under the symptoms in a narrow window) shows one change to try first, with its old → new value, what it does to the symptom and its side effects, and one _Apply and test_. It comes from the _race engineer ◐_ (this car's bench model); when the race engineer has no move for the car, the card uses the general symptom rule instead and says so. A symptom marked _diff_ answers with the diff rule first, and the race engineer's chassis moves for it are under _Why › Chassis moves_. _N other options_ folds the rest. The small corner diagram shows the symptom.
5. **Apply and test** puts the one value in and opens the _Testing_ card at the top: set the value in the game, time your runs, and Touge tells you there whether it helped. The card's ticks show how many runs you have before and after the change; a full verdict needs at least 2 on each side and 5 in all. One change at a time is always on; _Skip test_ keeps the change, closes the card and lets you move on without timing, and _Undo_ takes the change back.
6. **Why** explains the suggestion. It stays closed until you open it, and you cannot apply anything from there. Only the tabs that have something to say are shown:
   - **Tuning Bible**: what choriso would try first and next, with links to the guide.
   - **Suspension**: what the change does through the corner.
   - **Dampers**: damper changes to try, by what you feel ◐.
   - **General rules**: the rule-based list.
   - **Why these**: why these changes were picked.
   - **Chassis moves**: for a symptom marked _diff_, the race engineer's chassis changes.
   - **Physics dyno ◐**: shown when Game physics is on.
   - **Your run**: what your own run shows.

![The answer card: one change to try first, two other options, and the Why panel](img/en/17-what-changes.webp)

**Your run: the race engineer (◐).** Once you have timed runs with the current car, the full list of what repeated is under _Why › Your run_ (and folded under the symptoms before you pick one):

- Symptoms are _sorted by the seconds they cost_, and the most expensive one is marked _Start here_. Each row shows the time lost and in how many corners it happened (for example *0.45 s · 8/26 corners*).
- Understeer is judged _against your own runs in this car_, not against a fixed limit.
- Corners lost to a _driving error_ (contact, a late brake, a tighter line, at least 0.10 s lost) are listed separately and do not count as a car symptom. A symptom in only one corner points you to your line in Analyse instead.
- Suggestions weigh the _corner phase and speed_: mechanical grip and the diff in slow corners, bars and springs in fast ones, no dampers at the apex, no brake bias on exit.
- **Did the change help?** After you apply a suggested change and drive, Touge compares your timed runs before and after it on the same values. It looks at the corners the change touches, not at lap time alone. Each corner class says *clearly faster*, *clearly slower* or *within noise*, with the noise limit for that class. The _Next_ bar shows an open test until you have driven it.
- **The verdict.** A full verdict needs **2 runs on each side and 5 in all**, for example 2 before and 3 after. With fewer runs the card shows only the direction ◐. The card says one of these:
   - **Helped**: a full verdict that the change worked.
   - **Looks better**: the same with too few runs, so only a direction.
   - **Trade-off**: faster in one corner class, slower in another.
   - **Faster, symptom stayed**: clearly faster in a corner class, but the symptom did not drop.
   - **Did not help**.
- **After the verdict** you can press:
   - **Keep the change**.
   - **Keep and take another step**, when the change helped but the symptom still repeats.
   - **Undo**.
   - **Undo and try option #2**.
- **Package.** If you changed several values at once in the game, the card judges them as one _package_ and lists which of its values most likely made the measured difference, and why ◐. The measured difference belongs to the whole package; how it is split between the values comes from the model. Values that pull the same corners the same way share one row marked *cannot be separated*.
- **Car notebook.** Every judged change is written to this car's notebook: what changed, the effect per corner class, and how sure it is. ● is a full verdict and ◐ a direction only. The files are in _Data\Tunes\Notebook_. Suggestions favour directions that worked for you and put tried directions that did not help last; only ● rows steer them. The _Feel (optional)_ field under the verdict keeps one short note of how the car felt; press Enter or leave the field to save it. At the bottom of Symptom, _Notebook (N) ›_ opens the whole notebook in _Time › Notebook_, and a “tried before” line has _Open in Notebook_.
- **Tried changes** lists what you decided for this car (kept, another step, undone), also after a restart, and changes that did not help are listed last for that symptom. _Reset tried changes for this car_ clears the list.
- A run that sits on the limiter in top gear, or at low revs at the corner bottoms, suggests a _gearing_ change and links to Adjust › Gearing.

If you have changed values since the run, a note says so: the findings describe the run's values until you time the new ones. The timeline, the page buttons and More settings are not shown on Symptom; they are on Adjust. The timeline has one point per change, with the runs you drove as ticks between them. Click a point to go back to it; the later changes stay dashed until you make a new change. In Adjust and Overview a symptom you picked follows as one row: the suggested change, _Apply_ and _Open Symptom_.

At the bottom, _Car feels good?_ links to _Overview_ for all the values, or to Adjust if you already know what to change.

The effects are estimates (◐). One change and one timed run at a time tells you more than five changes at once.

### 5.2 Adjust

Adjust shows every setting with a slider. It has four tabs: _Parts_, _Suspension_, _Gearing_ and _Other_. The top bar holds the mode (_Symptom_, _Adjust_, _Overview_), the car and class switch and, once the build is calculated, the preset picker; the _View_ choice sits on the tab row, so the first sliders show without scrolling.

**Sliders work the same everywhere.** While you drag, the value and the panel around it (ride frequency, LLTD, the balance chart, damper charts, the sawtooth) follow the drag; nothing is saved or added to undo until you let go. A changed slider shows a yellow dot and its difference to the saved value; click the difference, or double-click the slider, to go back. From the keyboard: Tab to a slider, the arrow keys move one step, _Shift_ + arrow ten, _Home_ and _End_ go to the limits and _Enter_ lets you type a value. The mouse wheel changes a slider only after you have clicked it, so scrolling the page never moves a value.

**Physics check** is a tab under _Parts_, next to Tires, Aero and body, Engine and Drivetrain. It reviews the build's chassis, diff and dampers. The note count on the Suspension tab comes from the same check.

![The Physics check tab under Parts](img/en/14-check.webp)

- **Parts**: the engine; search the engine sliders, or let the engine parts change too, within the class.
- **Suspension**: roll split, total stiffness and the diff settings, with the direction each one pushes the car, and the damping ratios front and rear and what they mean for turn-in and settling. _If you feel this_ gives a ready fix with _Apply_ and _Show setting_.
- **Gearing**: end speed in each gear at the limiter and whether the top gear is long enough for the route. Enter your own top speed on the route if you know it. _Calculate suggestions_ tries full gear sets that use every gear.

**Suspension**

![Adjust: Suspension, with the Character tab on the right](img/en/11-adjust-chassis.webp)

- **Settings** on the left is one table with Front, Rear and Model columns, in the game's exact order. Spring-length sliders show the bump-stop zone, and every slider steps and stops like the game's own slider. The groups are:
   - **Springs**: _Spring length_ first, then stiffness.
   - **Anti-roll bars**.
   - **Suspension arms**: camber, toe, caster, Ackermann and steering angle.
   - **Dampers**.
   - **Brakes and tires**.
- **Character & balance** on the right has three tabs:
   - **Character ◐** shows how your setup changes the car across six traits measured in the game's physics for this car: mid-corner balance, entry rotation, exit wheelspin, body roll, inner-wheel load and travel to the bump stop. The first three are grouped as _Corner phases_, the last three as _Chassis_. The bars follow your drag live: the centre line is where you started this Tune session, the bar is the change now and the thin tick is the model's own setup.
   - _LIVE / HOLD_ in the header picks what the sliders and Character compare against. _LIVE_ compares with the start of this Tune session; _HOLD_ locks the current values, so you can try several sliders against them. _Reset_ still goes back to the start of the session, and saving, a preset or another car releases the hold. Under each slider track, faint detent ticks mark the steps.
   - **Balance** has the suspension values: damping ratios, ride frequency and roll gradient. Below them are the _LLTD_ bar and the front/rear _balance_ meters for springs, slow bump and fast bump. Drag the LLTD bar or a meter line to move the front/rear split while keeping the total stiffness.
   - **Monitors** shows nine readouts, from roll stiffness and damping ratios to the route time, top speed and 0–100 km/h. _Choose monitors_ adds and removes them.

![The Balance tab](img/en/84-balance-numbers.webp)

**Character base setup ◐** (under the character chart) solves a base chassis and diff for this car from its own physics model: a bump-stop floor and springs and dampers scaled to the build's weight, so a heavy and a light build of the same car keep the same character. It keeps the settings you made yourself, and on a saved setup it leaves the values locked unless you press _Suggest for saved values too_. The proposal lists what changes in the car and every game value old → new; _Apply changes_ takes it and _Undo_ brings your values back.

![Character base setup: proposed changes against the current setup](img/en/85-base-setup.webp)

- The Settings header holds the view description, calculation basis and a _More_ menu. In it, _Reset_ restores the opening values, _Save as preset_ keeps this chassis as a preset you can pick again later (all your presets are in the Setups window's _Presets_ tab, [4.1](#41-presets)), and _Read from image_ fills the values from a screenshot.

**What the model used.** The gears and the chassis values are calculated for the tires, engine, mass and front weight on the Adjust tabs. When you change tires, the engine or its parts after that, a line appears above the settings: _Parts changed since the calculation_, with the old and the new values. The proposed gears or chassis values are then stale. _Recalculate_ (or the _L_ key in Tune › Adjust, also when the line is not shown) runs the calculation again with the current parts. In Gearing it replaces your own gear changes; in Suspension it replaces your own suspension changes, and _Undo_ brings them back.

![Parts changed since the calculation, with Recalculate](img/en/82-recalculate.webp)

**Gearing**

![Adjust: Gearing](img/en/12-adjust-gearing.webp)

- The _sawtooth_ shows each gear's rpm against speed, shifting at the model's shift point (0.90 × the cut-off ◐). The green band is the power band; a green dot is a shift that lands inside it, a grey dot one that falls below.
- The range covers all gears at first. Tap two gears in the table under the charts to work on fewer gears; _All gears_ under the table takes you back.
- Drag the _circle at the top of a gear_ left or right to make that gear shorter or longer. The arrow keys move it 0.01 at a time.
- Drag the _◂ 1–3 ▸ pill_ to move the whole range at once.
- Drag one of the _end bars_ at the bottom to change the spacing: that end moves and the other stays, and the gears in between keep the same proportions.
- _Both_, _Rpm_ and _Tractive force_ choose the charts. Tractive force shows the pull of each gear against speed with the grip limit; _Accelerate_ plays a full-throttle run through the gears. A small light beside it flashes at each model shift point (◐); it stays off when Windows reduces motion.
- The big numbers under the chart are the game's gear ratios, with the shift rpm, optional _Optimum ◐_ reference and the end speed under each. On the right, _Power band & drops_ sits first, followed by the diff cards, model refinement and the _Note ◐_ card last (when it has something to say).
- **Final drive** has its own wide slider under the chart. The cells at the top give the route time, the top speed on this route (the model's lap, corners included), 0–100 and 100–200 km/h; _More_ adds the limiter check, the flat-straight top speed, a flat-out run on the fastest stretch, the time to top speed and _Your measured top speed_. _Power band & drops_ on the right shows how many shifts land in the power band, and each shift's step (gear / next gear, with the reference shape) with the rpm it drops to.
- **Limiter on route** warns when the top gear runs out before the reference top speed: the one you typed, else your latest runs with this car on the route, else the model's route top speed. On routes with game measurements ● the target band comes from them. On other routes ◐ Touge takes the top speed of your own runs with this car and multiplies it by 1.04–1.06. The line under the cell names the source: *game data*, *your runs* or *model*. Without runs on an unmeasured route there is no band.
- The _diff_ sits below: lock on acceleration, lock on deceleration and preload. Set them with the sliders.
- **Preload feel window ◐**: under the diff, Touge shows the preload range that suits this car's driven-axle load (0 to P_max), and the preload slider shades the part above it. Above the window the car understeers more in tight corners. Preload is a feel setting: Touge makes no lap-time claim for it, and a value you set yourself is kept. If the lift-off lock (preload + lock on deceleration × engine braking) is low for the car, _Rear may get nervous on lift ◐_ appears: raise lock on deceleration first, then preload inside the window. The warning covers rear-drive cars (native simulation, not game-tested).
- Changes update the route time automatically (press _Save_ in the top bar to keep them); _Reset_ restores the original ratios.

**Other**

![Adjust: Other](img/en/13-adjust-other.webp)

Other holds the weight, weight in front and center of mass height you read in the game, the braking force, and the spacers with their fender room. Tire sizes are in Parts › Tires, with a link from here. The car diagram shows track, wheelbase and how much room the tire has inside the fender, so you can stay within the usual players' rule of no tires poking out.

Press _Overview →_ at the bottom when you are happy; _Done · save_ is on Overview.

### 5.3 Overview

![Overview](img/en/15-to-game.webp)

Overview is the list you follow with the game open next to Touge.

1. The four pages follow the game's menus: _Car & engine_, _Transmission_, _Suspension_, _Wheels & aero_. Each page card shows how many rows are still to set, and a _SET_ stamp when the whole page is in game.
2. **To set** lists only the rows that differ from your game, so the list shrinks as you go; _All_ shows every value. The legend at the top marks stock values, values to set and values in game. Point at a value to see where it comes from.
3. **Now in game** on the right shows the next row to set. Set it in the game and press _Mark as in game_, or _Space_, which ticks the row and moves on (_↑ ↓_ move between rows). _Mark all on this page_ ticks the page, _Mark all as in game_ ticks every page and _Undo_ takes the last mark back. _Adjust_ next to a row takes you to its slider.
4. **Next: Transmission** moves to the next page.
5. **Saving the setup marks every setting as in game**, so you do not tick them one by one after you have set the values (the weight readings you still check yourself). A value you change afterwards comes back to the list.
6. **Check in game** rows (weight, front weight) are readings: type the game's number into Touge so the model matches your car.

A row you have marked shows a small _SET_ stamp next to its value.

**Share build as image** makes a picture of the build for posting; you can add your own banner and drag and zoom it into place. Under the settings it shows the route's 2.5D silhouette with your best own run on this setup, the date it was set, the length, elevation and corners; a run that was not timed by the game timer carries ◐. A game-timed record adds a _PERSONAL BEST_ sticker. _Read from image_ reads a Part Setup screenshot back in. The clipboard button copies the list as text.

### 5.4 Views and dragging

**View level.** The _View_ menu at the right end of Adjust's tab row sets how much of Adjust you see (it is also in Settings > General). Symptom, Overview and Analyse always show everything.

| Level | Shows |
|---|---|
| **Simple** | the settings and the key meters |
| **Advanced** | every chart and detail; in Suspension a chart column _B_ joins between the settings and Character & balance |

![Advanced view: Suspension](img/en/16-view-advanced.webp)

In _Advanced_, the chart in column B follows the group you open: springs, spring length, anti-roll bars, dampers, or camber and toe. With springs, anti-roll bars and dampers it starts with the _situation_ view: pick _Brake_, _Trail_, _Turn-in_, _Apex_ or _Exit_ and drag across the front share chart (or use the arrow keys on it) to move through time; the car, the wheel loads and the damper point follow. Anti-roll bars add the body from behind in a 2 g corner (roll drawn ×4) and the front/rear roll stiffness split. Camber and toe show the wheels from the front and from above side by side, with light rays that cross ahead on toe-in; _Preview 1.5 g corner roll_ ◐ draws the camber relative to the road in a corner.

**Moving panels.** Panels with a _⠿ handle_ in their header can be moved. Drag the handle to another column, or down to the bottom row to make the panel full width. Clicking the handle (or Enter) opens the panel menu: _Collapse_, _Hide_ (a hidden panel comes back from the _Panels_ row), the same moves and _Reset to the default order_. The order is remembered per view.

![Panel menu](img/en/18-panel-menu.webp)

**What you can drag**

| Where | Drag | Does |
|---|---|---|
| Any setting slider | the knob, or the mouse wheel after a click | sets the value; _Shift_ + wheel moves 10 steps |
| Weight, front weight, final drive | the row's slider | the same as − and + |
| Suspension · Character & balance › Balance · _LLTD_ | the bar | moves the anti-roll bar split front to rear with the total kept |
| Suspension · _Balance chart_ | a line | moves the front/rear split of springs or dampers with the axle sum kept |
| Camber & toe chart (Advanced) | a wheel or its knob | front view tilts it for camber, top view turns it for toe; _Shift_ = fine, arrow keys 0.1° |
| Situation · front share chart (Advanced) | anywhere on the chart | moves through the situation in time |
| Gearing · sawtooth | gear circle, range pill, end bars | see Gearing above |
| Panels | the ⠿ handle | moves the panel |

![Dragging camber and toe](img/en/19-camber-drag.webp)

Values go to the game list when you let go, and the model time updates without redrawing the page, so nothing jumps and keyboard focus stays where it was. To type an exact value instead, click the number next to a slider.

**Density.** Settings › General › Density › _Compact_ fits more sliders on the screen (a slider row is 32 px instead of 40 px).

**Animations.** Short movements show that something changed or arrived: a bar appears, a changed value flashes, a chart line moves to its new shape. The running clock never animates. Settings › General › Animations › _Reduced_, or the Windows setting, turns the movement off.

---

## 6. Time: drive, time and analyse

### 6.1 Drive

Drive fits on one screen in three columns: the clock with its splits and keys on the left, the route map with the car card under it in the middle, and the _Leaderboard_ and _Runs_ tabs on the right. The map has north up; drag it to turn it or to see the elevation, or use _Elevation_ and _North_. The _session row_ above holds the route and, on the right, your record, median, theoretical best ◐ and number of runs. The theoretical best appears once this car’s runs have been analysed. With _Race against_ you pick what to race: your record with this car, the route record, your median or the model. The setup is chosen on the car card. _Open Glance_ and _Settings_ (the timer settings) are under the clock, in the same row as _Start_ / _Time by hand_.

**First run.** Until your first run reaches the finish, Drive opens with one _First run_ card above the clock:

1. **Choose your car.** _Choose car_ takes you to 01 Build.
2. **Start the game timer.** Press _Start game timer_.
3. **Drive.** Open CarX, stop at the start and press _F9_. Press _F11_ on the finish line.

Each step gets a ✓ by itself when it is done, and step 3 follows the timer: waiting for the game, ready, run in progress. After your first finished run the card goes away for good.

**Ready to time?** Before you start, Drive checks what timing needs: the game timer, the screen reader, the window mode, the controller, free disk space, whether Touge can save to its Data folder and whether a data file could not be read. Only the rows that need work are listed, each with a button that fixes it or takes you there; the rest fold into one line such as _4 checks passed_. If the game is not found the clock says so, and _Time by hand_ starts the in-app stopwatch instead. The same rows are in Settings › Timing.

![Ready to time?](img/en/76-readiness.webp)

1. Pick the route in the session row. The map and splits follow it.
2. Open CarX Street in a borderless window with the default HUD and drive to the start. Touge reads the speedometer and minimap from the screen, so they must be visible.
3. Stop at the start and press _F9_ (or your controller button). The timer starts when the car moves; auto splits mark the sections.
4. **F10** splits by hand, _F11_ finishes. _Space_ runs the in-app stopwatch when the game timer is not running.

**During a run** the big number is your gap to the run you race against, compared at the same place on the route. Between splits it follows the car. The position comes from the autosplits, or from the game's odometer when there is no reference run yet. The _Split_ button names the next split point, and on the last one it becomes _Finish_. Every split in the list has the route's name for it, with its distance, time and gap. On the map a filled dot is you and a dashed ring is the run you race against at the same moment. A shared ghost's gap shows under the clock.

**On a second monitor.** Drive is made to sit on a second screen next to the game: the clock, the gap to the run you race against, the next split and your dot on the map, with the ghost's dashed ring beside it, all follow the car live. With one monitor, the Glance window (F8) shows the time and gap on top of the game instead.

![Drive during a run: live gap, auto splits and the map](img/en/20-drive.webp)

**Abort** stops the clock at once. For 10 seconds you can press _Undo_ and the run carries on as if nothing happened; _Discard now_ drops it. After that an aborted run with at least one split is kept as an aborted run: it shows in the history but never becomes a record. The controller's abort button works the same way.

**At the finish** a result card replaces the readiness column: the time, the gap to your record and median, and each split's gain or loss as a bar. _Analyse this run_ opens it in Analyse, _What did the car do?_ opens the symptoms on Tune, _Drive again_ arms the timer, and _Discard run_ removes a test or a bad run from the history, its data and its analysis (the next run reuses its number).

![Result card](img/en/78-result-card.webp)

The car card sits under the map, showing the car and setup the next run is saved to, with the model time ◐, your best run with the setup, power and mass, class fit and main parts. Pick another saved setup there before you start, so a run is never timed with the wrong car. The card is locked while the clock runs. On the _Runs_ tab, the _…_ at the end of a row opens its menu: _Analyse_ opens the run, and _Delete_ moves a run to the trash for 24 hours. A finish that would mean an average over 250 km/h (the finish key pressed too early) is left off the leaderboard. _Analyse all runs_ above the list opens them all in Analyse. Once you have a finished run, the line at the bottom of the page offers _Analyse run N_ as the next step.

**Delete a run.** _Delete_ in a run’s _…_ menu removes the run, and _Undo_ brings it back for 9 seconds. After that it waits in the trash for 24 hours: _Trash · N_ in the list header shows the deleted runs with their time, route, setup and how many hours are left, and _Restore_ puts the run back with its data and analysis. The run's number is never given to a new run. Deleting also takes the run out of the leaderboard, Analyse and the notebook. In the browser version (without the Touge program) there is only the 9-second Undo.

**Glance.** Glance is Touge's only window outside the tool: a 440 × 190 window over the game or on a second screen. It comes up with the game timer while Touge is open; _F8_ hides and shows it, and _Open Glance_ on Time › Drive (or _G_ on the Time tab, or Settings › Timing) opens or closes it. The pin keeps it on top (on at first); drag it by the top bar. While it is pinned, a click on it hands the focus back to the game. Exclusive fullscreen still covers it. Closing Touge closes Glance too.

It has three tabs. _Timer_ shows the state, your record, the clock, the live gap to your reference run, the gap at the last split and the route with its splits; under the route is the ghost you are racing with its gap, and after the finish the kilometres where you lost and gained the most time. The links in the corner start, split and finish like F9, F10 and F11. _Engineer_ shows the sector gaps of your last run against your record run, the open test's progress and the next step. _Tuner_ changes one value of the open setup per click: suspension, camber, toe, brakes, tire pressure, gears and differential. Touge must be open with a calculated build; the change is the same as with − / + in Tune, so Tune shows it, and _undo_ in the corner takes it back. Set the same value in the game yourself. Nothing can be changed while a run is on or armed, only the mouse changes values (no keys). _save_ in the corner saves the setup without leaving the game: it overwrites the open one, or makes a new one with a default name. It does not mark the values as set in the game. While the _Tuner_ tab shows and no run is on, F9, F10 and F11 do not reach the timer: F9 reads the game menu and F11 takes the last change back. To start a run with F9, switch to _Timer_ first. During a run the keys always drive the timer.

![Glance during a run: clock, gap to your record and the splits](img/en/86-glance-timer.webp)

![Glance Tuner: one value of the open setup per click](img/en/87-glance-tuner.webp)

![Glance Engineer: the last run against your record, split by split](img/en/88-glance-engineer.webp)

**Reader (the other way round: from the game to Touge).** Open the tuning menu in the game, show the _Tuner_ tab and press F9 (or click _read_). While the Tuner tab shows and no run is on, the controller does not start the timer. Touge takes one picture of the screen, reads the menu in it and puts the values into the current tune; the picture is not stored or sent anywhere. Reading takes a while. A value is written only when it checks out (the game's value minus its yellow change is the car's stock value), so look at what the footer and Tune show and compare any row that stayed as it was. One read is one change: F11 or _undo_ takes all of it back. _1/2_ means rows are still missing: scroll the game menu down and press F9 again. A Touge window over the menu is blanked out of the picture, so keep Glance off the rows. A screen that comes out black means the game needs to run in a borderless window. Gears read this way go into Touge's gearbox and are locked: the optimiser does not choose them until you press _Model suggestion_ under Tune › Parts › Drivetrain (or undo the read). A change the race engineer asked you to type into the game counts as typed once it has been read. What a read changed is listed in Time › Notebook under _Read from the game_.

The game timer starts by itself while Touge is open, and Glance comes up with it. If its _Status_ light is a red ring, Touge cannot see the game's HUD (green: it does); _F8_ or the window's _✕_ hides it.

**choriso's reference run.** The fastest North Touge run (6:07.36, RX-7 FD) comes with Touge as a ghost, so you can race and compare against it from your first run. Like every shared run it is marked unverified (see [8.5](#85-routes-and-ghosts)).

The chip next to the Drive, Analyse and Routes tabs says what the game timer is doing, for example _Waiting for the game_. If the timer has stopped, a _Start game timer_ button appears next to it.

**Timer settings** holds the timing options:

![Timing settings](img/en/21-timing-settings.webp)

- **Auto splits** on or off, and _Mute timer_ when you just want to cruise. Under them, the status lines show the server, the game timer, the screen reader and the free disk space.
- **Controller**: press any button on the pad, then _Learn start / split / undo button_. They work while the game has focus.
- In Touge's own _Settings › Timing_ you also find these. They take effect the next time the game timer starts.
   - **Game display**: which monitor CarX runs on.
   - **Minimap reading rate**: 15 Hz by default. 30 Hz gives finer turning and slide data but uses more CPU.
   - **Save minimap images**: more precise lines in run analysis. Off by default. Takes about 10 MB per run; the images stay in `Data\Logs\Reader` for one day, at most 200 MB, and the oldest go first.
- **Import** brings in an older timer file or LiveSplit splits, or restores runs from the backup. _Enter a time by hand_ is there for runs timed elsewhere.

### 6.2 Leaderboard

![Leaderboard](img/en/22-leaderboard.webp)

The leaderboard is a tab on Drive (car and setup, best time, gap to record and number of runs; _Analyse_ and _Delete_ on each row) and in the corner table on Analyse (see 6.3): record, median, the average of your last five and your progress, _Top 10_ with car and setup, _Progress in run order_, and _Cars and setups_ side by side. _Show all times_ lists every finished run instead of the top 10. It is the route's all-time board: _All cars_ is the default and the car column says who drove each time; the button with the open car's name narrows it to that car, and the choice is remembered. _Delete_ on a row moves that run to the trash (restore it from _Trash_ under Runs within 24 hours). A finish that would mean an average over 250 km/h is not ranked.

### 6.3 Analyse

After a finished run, open _Analyse_. It compares the run against your own record and median, corner by corner. Whether runs are waiting for analysis, and the _Refresh_ button, sit at the right end of the tabs.

![Analyse: the map, corner strip, where this run lost time and the Next card with one setup change](img/en/23-analyse.webp)

- The _session row_ at the top is the same as on Drive: route, car, the _Run_ you look at, _Compared with_, the gap and the time available. Change the route here without going back to Drive.
- The _map_ colours each corner green where you were faster than the comparison and red where you were slower. The route is turned to fill the box. Under it, the _corner strip_ shows the same as bars, and the _time gap_ and _speed_ charts follow on the same distance axis.
- Hover a corner anywhere (strip, map, list or chart) and the same corner lights up in all of them.
- The right column starts with _Target_, goes on with _Where this run lost time_, corner by corner, and ends with the verdict and _Next_. _Next_ names one thing to do. Usually it is a corner to practise, with _Practice this corner_. When a car symptom repeats across your runs, it is _Try a setup change_ with the same change the symptom advisor gives, and _Fix in Tune_ opens that symptom.
- Above _Most lost to the median_, a small _corner stamp_ draws the run's worst corner from the route: its turn angle, the braking, turn-in and exit phases, and the apex. The phase that lost most to the median is red ◐.
- When the big map scrolls out of view, a mini map stays at the top of the column under the tab bar. Its dot follows the chart you hover, with the dashed ring for the comparison run, and beside it the corner, distance, both speeds and the gap. _Follow_ zooms in around the dot and _Full_ shows the whole route; Touge remembers your choice. _↑ Map_, or a click on the mini map, scrolls back to the big map and selects the corner under the dot.
- When the run is the same as the one you compare with (your only run, for example), Analyse shows the run's own numbers and suggests comparing with the median or another run instead of a column of ±0.00.

![Speed on route](img/en/26-speed-on-route.webp)

**Zoom into a corner.** Click a corner on the map, or its bar in the corner strip. The map zooms to that corner and colours it by your speed, with markers where braking starts, the apex and where the throttle opens. _Corner close-up_ opens on the right: entry, apex and exit speed against the median, the likely reason, and throttle, brake and steering over the corner against your record. Click another corner to move there; _Whole route_ or _Esc_ zooms back out. Hovering a bar in the strip highlights the same corner on the map.

![Corner close-up, as shown in the Practice list](img/en/25-analyse-zoom.webp)

**Run comparison** lays two runs over each other. Choose your run in _Run_ and the other one in _Compared with_, both in the session row at the top. The other run can be your record, the median, any other run, or a shared ghost such as choriso's reference run. The charts under the corner strip show the time gap and the speed: below zero means your run is ahead. Drag sideways on a chart to zoom and double-click for the whole route. The map follows the zoom, and the arrow keys move the cursor.

![Run comparison](img/en/29-run-comparison.webp)

**More channels: gear, rpm and inputs** opens right under the charts. One _Inputs_ row shows throttle and brake for both runs, and steering only where it is at the limit or countersteering. Below it, _Run details_ (folded at first) holds three tabs:

- **Practice**: the corners where your median run loses most to your best. Mark one _Practised_ when you have worked on it.
- **This run**: the per-corner table for the chosen run.
- **What changed**: when the two runs were driven on different setups, the game values that differ, next to the time difference.

![Latest run](img/en/77-latest-run.webp)

In the right column, the _latest run_ card sums up the run in words, and _Next_ names one thing to do. Usually it is the corner to practise first, and _Practice this corner_ opens it. When the same pattern repeats across your runs it is a setup change, with _Fix in Tune_.

**Corners, runs and model** is one table under the charts, folded at first. _Open the table_ under the losses goes straight to it. Its tabs are:

- **All corners**: time and median speeds through every corner.
- **Splits**.
- **Model and game**: where the route model gets its corner radii, and how the model time compares with your runs.
- **Leaderboard**.

![Practice list](img/en/24-practice.webp)

### 6.4 Routes and your own routes

![Routes](img/en/27-routes.webp)

Routes is one screen in three columns, and the map in the middle stays in place. The maps face north like the game's map, here and in the route editor:

- **Left: the route list.** Two groups with runs and record: _Project Touge routes_, the seven that come with Touge, and _Your routes_, the ones you have made or imported. Search finds a route by name. _Show reverse routes_ adds the reverse directions.
- **Middle: the route.** Name, a short description of the Project Touge routes, length, splits, corners, record and runs, with _Drive this route_ and _Analyse_. _Edit_, _Share_ and _Delete_ are separate buttons. The _Map_ shows where the route lies on the whole map with numbered split points and pins for the start and the finish; _Show the whole map_ and _Zoom to the route_ switch between the two.
- **Right: the details.** _Splits_ lists each split with its name, distance, your record time there and the section time. The distances are the same as on Drive and Analyse. A section longer than 5 km gets a note, and _Suggest_ shows evenly spaced extra split points on the map and in the list. Under it are _Ghosts on this route_ and _Where to start_: start and finish images as thumbnails (_Show larger_ on click) and your description.

![Route map, start and finish](img/en/53-route-map.webp)

Write a _Description_ (where the start is, tricky corners, where the gutters work) and add a _Start_ and _Finish_ image so you find the spot again. A good image is a full-screen 16:9 screenshot with no menus open: for the start, the car on the start line facing the driving direction; for the finish, about 50 m before the line, facing the driving direction.

**Make your own route**

![Route editor](img/en/28-route-editor.webp)

1. Press _New route_ (or _Edit_ on one of your own routes). The map shows every road the game's races use, with fuel stations, homes, clubs and dealers as landmarks. Drag to pan, use the wheel or _+ / −_ to zoom.
2. **Click the start** on a road. Then click the splits in order, and the finish last. The route follows the roads along the shortest path between the points.
3. Clicking on the route inserts a split in between; clicking elsewhere extends the route. Drag a point to move it.
4. If the route takes a shortcut you do not drive, add a _Via point_: it steers the route but is not timed. Each point can be switched between _Split_ and _Via point_.
5. A route needs a start, 3–6 splits and a finish. Give the route and each point a name; the panel shows length, corners, hairpins and climb.
6. Tick _Also driveable in reverse_ if you want the opposite direction in the route list too.
7. **Save route**, or _Save and drive_ to start timing it right away.

**Your first run on a new route.** Drive the first run from start to finish and press _F10_ yourself at each split. Auto splits learn the split points from that run and work by themselves from the next run on. Your own route's split points always come from the editor, so after you move a split, Drive, Analyse and Routes all show the new distances.

Your own routes are saved in the `Routes` folder.

### 6.5 Notebook

**Notebook** is the fourth tab in Time, next to Routes. It lists every setup change this car's notebook has judged, newest first: what you changed, the verdict per corner class (● full verdict, ◐ estimate or direction), the median lap difference and your _Feel_ note, which you can write or edit right there, along with how many changes were tried before the first faster verdict on the route. Open it also from _Open in Notebook_ next to _Refresh_ in Analyse or from the notebook link on Symptom.

- **Filters**: route (the current route, or all routes), the setting that changed, _Full_ or _Estimate_ verdicts, and rows with feel notes. Touge remembers them; _Clear filters_ shows everything again.
- **A → B → A**: when you changed a value and later changed it back on the same route, the two rows are shown as a pair. They are two separate verdicts side by side, not one combined test.
- **Restore** puts a setup back. Side A is the setup before the change and side B the one after it. It **never overwrites a saved setup**: if the setup you used then still has the same values, Touge opens it; otherwise it makes a new setup named *setup name · run N*, and _Undo_ moves the new setup to the trash and opens your previous one again. Runs do not store tire size, so a restore keeps your current tires and says so.

---

## 7. Settings and help

![Settings](img/en/30-settings.webp)

- **General**: text size, view level for Adjust, animations and _Header_, and:
   - **Density**: Comfortable or Compact.
   - **Units**: km/h and kg, or mph and lb. Only the numbers on screen change. Touge still calculates in metric, and charts and help texts stay metric.
   - **Background map**: Normal, Dim or Off.
   - **Start page**: the last page you used, Build, Tune or Time.
   - **Next step bar**: On or Off.
   - **Reset layout**: puts panel order, hidden and folded panels, and the Tune mode and folder back to default. Your settings are kept.
- **Data and backups**: where your data is, a button to open the folder, _Export all setups_ and, if you came from Touge 0.12 or older, _Old run files_: the size of `Data\Legacy\Runs`, which nothing reads any more, and _Remove…_ to delete it after you confirm. Your times, runs and analysis are kept elsewhere.
- **Timing**: the same readiness rows as the Drive view, then the screen reader options.
- **Game physics** (Experimental, off by default): lets Touge test settings with the game's car physics. It runs on Touge's own implementation of that physics, so the game does not need to be installed in a findable folder, and shows the native calibration status per route and car with _Refit_ / _Reset_ controls. Its results are not yet confirmed by measured runs (◐).
- **Start and shut down**: shut down Touge and the game timer together.
- **About**: version, update options (_Notify me about new versions_, and _Offer preview versions too_ for versions released for testing a little before everyone else), _Report a problem_, _What's new in this version_, feedback links and licences.

![Data and backups](img/en/83-settings-data.webp)

![About](img/en/74-about.webp)

**Report a problem** saves a diagnostics file to the `Shared` folder (version, settings, readiness check and the newest logs; no tunes, runs or your user name) and opens a GitHub issue with the details filled in. Attach the file there.

![Help](img/en/31-help.webp)

_?_ or _F1_ opens help: the three steps, the tuning guides (anti-roll bars, springs, dampers, tires, camber and toe, differential, body dimensions, the whole chassis) and the keyboard shortcuts.

| Key | Does |
|---|---|
| 1 · 2 · 3 | Build, Tune, Time |
| L | Recalculate (Tune) |
| Ctrl+S | Save setup |
| Ctrl+Shift+S | Save as |
| Ctrl+O | Setups window (Setups and Presets) |
| F9 · F10 · F11 | Game timer: start, split, finish |
| F9 · F11 (Glance Tuner) | Read game tuning menu · undo last change |
| F8 | Glance window: show or hide |
| G | Glance window: open or close (Time) |
| F1 | Help |

---

## 8. Share tunes, routes and runs

Touge can save what you made as small files that a friend opens in their own Touge: a _tune_, your own _presets_, an own _route_, and a _run_ that the other driver can race as a _ghost_. You send the file any way you like, for example in a Discord message. Nothing is uploaded anywhere by Touge.

| File | What it holds | Where you make it |
|---|---|---|
| `….tune.json` | the build and the final game values of a setup | Setup menu → _Share and import…_ |
| `….chassis.json`, `….gears.json` | an own chassis preset or an own gearing profile (older `….preset.json` files with both still import) | Setup menu → _Share and import…_, or _Share…_ on the row in Setups → _Presets_ |
| `….route.json` | an own route with its splits, start and finish images and description | **Share and import…**, or _Share_ in Time → Routes |
| `….run.json` | one finished run on an own route, to race as a ghost | Time → Analyse → _Share run_ |

Every file you save goes to the _`Shared`_ folder next to Project Touge.exe. Files you receive go to _`Shared\Inbox`_.

### 8.1 Share a tune or a preset

1. Open the setup you want to share. Click _Setup_ at the top right and choose _Share and import…_.

![The Setup menu: Share and import…](img/en/601-share-menu.webp)

1. The window opens on the _Share_ tab. Under _What to share_, pick _This tune_, a _Chassis preset_, a _Gearing profile_ or an _Own route_. Rows you have nothing for yet are greyed out and say where to make one. When you have several presets or routes, pick the one you want from the list in the same row.
2. The name field below holds the name the other driver sees. Changing it changes only the shared copy, not your own setup or preset.
3. If you like, type _Your name (optional)_. It is shown to the person who opens the file. Leave it empty to share without a name.
4. **Save as file** saves the file. Touge says where it saved it, for example `Shared\Touge AE86.tune.json`, and opens the folder with the file selected.
5. **Or share as text** is the other way: the field holds a line of text that starts with `TOUGE2:`, and its length is shown next to the heading. _Copy code_ copies it and confirms with "Copied" in place; paste it straight into a chat message. A tune is about 1 100–1 500 characters, so it fits in one Discord message. Routes are shared as a file only, because they hold images.

Codes from older versions (`TOUGE1:`) still import, but 0.13.0 and older cannot read a `TOUGE2:` code: ask the receiver to update, or share the file instead.

![Share and import, Share tab: what to share, the name on the file, your name, and the share text](img/en/602-share-dialog.webp)

The tune file holds the build and the final values you type into the game, including changes you have not saved yet. The parameters of a ready-made preset are not included, so the other driver sees exactly your numbers. The diff has no file of its own: it travels inside the tune.

### 8.2 Share a route

Pick _Own route_ on the Share tab and click _Save as file_, or open _Time → Routes_, choose the route and click _Share_. The file holds the route line, the splits, the start and finish images and the description. All seven routes that come with Touge are own routes too, so you can share them as they are.

### 8.3 Share a run as a ghost

1. Open _Time → Analyse_ on the route.
2. Choose the run you want to share in _Run_ at the top, for example your record.
3. Click _Share run_ under the charts. Touge saves it as `Shared\<route> <time>.run.json`, and the button says _Saved_ for a moment.

![Analyse: Share run is at the bottom, under Run details](img/en/603-share-run.webp)

Only runs that reached the finish on an own route can be shared. The other driver needs the same route: if it is one of the seven included routes they already have it, otherwise send the route file with the run.

### 8.4 Open a file you received

There are three ways in, and they all end in the same preview:

- **Drop it in `Shared\Inbox`.** Touge looks in the folder every few seconds and shows _New shared file in Shared\Inbox_ with a _Review_ button. _Open Shared folder_ on the Import tab takes you to the folder.
- **Drag it onto the Touge window.**
- **Share and import… → Import**: drop the file on the box, use _Choose file…_, or paste a shared text with _Ctrl+V_ (_Paste text_ opens a field for it).

![A file appeared in Shared\Inbox](img/en/605-inbox-toast.webp)

**Review** opens the _Import_ tab, where _Waiting in your Shared folder_ lists the files in the Inbox. Click _View_ on a file, or _Skip_ to set it aside.

![Files waiting in Shared\Inbox](img/en/606-inbox-list.webp)

The preview shows what the file is, who shared it and with which Touge version. Touge has checked the file, but the values are the sharer's own.

- **Add** adds it. For a tune, _Add and open_ also opens it. For a route or a run, _Add and show_ takes you to it.
- **Ignore** moves the file out of the way without adding it. _Cancel_ leaves it in the Inbox for later.
- Added and ignored files move to `Shared\Inbox\Imported` and `Shared\Inbox\Ignored`, so the Inbox only lists new files.

![Preview of a shared tune](img/en/612-tune-preview.webp)

**A tune** is added to your setups. _Add and open_ opens it; if your current build is not saved, Touge asks first whether to save it. Then Touge compares its own numbers with the values in the file: _The imported tune matches the sharer's game values_, or a list of the values this Touge calculates differently (for example after a model update). Check those on the Tune tab. A tune for a car that your Touge does not have yet cannot be added.

![Save the open build first, or discard it](img/en/615-unsaved.webp)

**A preset** is added to your own chassis presets and gearing profiles, with the sharer's name in its source.

![Preview of a shared preset](img/en/614-preset-preview.webp)

### 8.5 Routes and ghosts

Import the _route before the run_. A route you already have is recognised from its line, even under another name, and is not added twice.

![Preview of a shared route](img/en/607-route-preview.webp)

**Add and show** opens the route in _Time → Routes_.

![The route in Time → Routes: the route list, the map with numbered splits, and its splits, ghosts and start and finish images](img/en/608-route-added.webp)

A run then shows which route it belongs to. If it says *not in your routes*, import the route file first.

![Preview of a shared run](img/en/609-run-preview.webp)

The run is saved as a ghost in `Data\Runs\Ghosts` and listed under _Ghosts_ on the route in Time → Routes:

- **Race** makes it your opponent. From the next run on, Glance shows how far ahead or behind the ghost you are. Click again to stop racing it. _Delete_ removes the ghost.
- On _Analyse_, pick the ghost in _Compared with_: the charts show where you gain and lose against it.

![Racing a ghost](img/en/610-ghost-race.webp)

![Your run against the ghost in Analyse](img/en/611-compare-ghost.webp)

A shared time cannot be verified, so ghosts are marked **unverified** and never count as your record.

---

## 9. Your data

Project Touge is one folder. Everything it saves stays inside it: what you share in `Shared`, everything else in `Data`:

```text
Project Touge\
├─ Project Touge.exe     the whole program
├─ README.txt
├─ Shared\               files you saved for sharing, and diagnostics files
│  └─ Inbox\             drop files you receive here
└─ Data\                 everything Touge keeps for itself
   ├─ settings.json      window, timer and reader settings
   ├─ Tunes\             your setups, presets, notes and calibrations
   │  ├─ History\        automatic backup, one copy per day for 14 days
   │  └─ Notebook\       one car notebook per car
   ├─ Routes\            the seven included routes and your own
   ├─ Runs\              timed runs and their analysis, one folder per route
   │  ├─ Ghosts\         ghosts you have added
   │  └─ <route>\Deleted\  runs you deleted, kept 24 hours so you can restore them
   ├─ Logs\              attach these when you report a problem
   │  └─ Reader\         screen reader logs; minimap images only if turned on
   ├─ Cache\             temporary files (normally empty)
   └─ Legacy\            files from older versions that Touge no longer reads
                         (Settings › Data and backups › Old run files removes Legacy\Runs)
```

- **Nothing outside the folder.** Touge writes only here. The one exception is Windows' WebView2, which keeps each install folder's own browser profile in `%LOCALAPPDATA%\fi.projecttouge.app\profiilit\<hash>` (no tunes or runs; starting a second install while one is already running stops with a message).
- **Updating keeps everything.** Your tunes, runs, routes and settings stay in `Data`, and nothing is deleted.
- **Earlier versions are only read.** On first start Touge looks for an earlier Project Touge next to it and on your Desktop, Downloads and Documents and copies your data from it. The old folder stays as it was.
- **The game is not touched.** Touge never writes to the game or its folder. Game physics needs no file from the game.

**Restore a backup.** Touge keeps the previous save of your setups, run times and app data, and one copy per day in `History`. _Settings › Data and backups › Restore from a backup_ lists them per file with the date, size and how many setups or runs each holds. _Restore_ first keeps the current file as a copy (`… .before-restore-<time>.json`), so nothing is lost and you can go back, then loads the copy and reloads the page. Files Touge could not read are kept as `.broken` copies and listed there too; the readiness check says so and links to this list.

**◐ Not saved to file yet.** While a change is only waiting to be written to the Data folder, the save icon next to the setup picker shows a small dot. If a save fails, this mark appears left of the setup picker: the change is kept, Touge tries again, and pressing the mark opens Settings › Data and backups.

**Update**: press _Update now_, or replace `Project Touge.exe` and keep `Data` and `Shared` (see [Moving to a new folder](#1-before-you-start)). _Move or back up_: copy the whole folder. _Uninstall_: delete the folder, and the cache folder above if you want it gone too.

---

## 10. When something is off

- **Game timer not responding**: start Project Touge again; the timer is part of the program and starts with it. It uses no network ports of its own, so other telemetry programs cannot block it.
- **Windows blocks the program**: if SmartScreen stops it, choose _More info → Run anyway_. Keep the exe outside `Program Files`, where Touge cannot write its data folders.
- **No speed or minimap**: run the game borderless or full screen with the HUD visible. Touge finds the HUD on the first run; tested resolutions are 3440×1440, 2560×1440, 2560×1080, 1920×1440 and 1920×1080.
- **Timing does not start**: open Time → Drive and look at _Ready to time?_. Each row that is not green says what is missing and has a button for it.
- **A value does not match the game**: check for ◐ first. Type the game's own reading into the _Check in game_ rows, and report the difference with _Report a problem_.
- **Gears or chassis look wrong after a part change**: look for a _Parts changed since the calculation_ line on Tune › Gearing or Suspension and press _Recalculate_.
- **Lost a setup**: look in _Setups → Trash_, or restore from the dated copies in `Data\Tunes\History`.

Found a bug or a value that is off in game? Use _Settings › About › Report a problem_: it saves a diagnostics file to `Shared` and opens a GitHub [issue](https://github.com/aaturaty/project-touge/issues) with your version filled in. Say what you did and attach the file.

*Project Touge is an unofficial fan-made tool. It is not a CarX Technologies product and is not affiliated with or endorsed by them.*
