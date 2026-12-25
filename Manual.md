# Decenza User Manual

Start with the [Quick Start](Quick-Start) for your first drink. Use this manual to find a control or answer a specific question.

---

## Table of Contents

1. [Getting Started](#1-getting-started)
2. [Connecting Your Machine and Scale](#2-connecting-your-machine-and-scale)
3. [The Idle Screen](#3-the-idle-screen)
4. [Recipes](#4-recipes)
5. [Beans, Equipment and Grind](#5-beans-equipment-and-grind)
6. [Profiles](#6-profiles)
7. [Espresso](#7-espresso)
8. [Steam](#8-steam)
9. [Hot Water and Flush](#9-hot-water-and-flush)
10. [Shot History](#10-shot-history)
11. [Layout Editor](#11-layout-editor)
12. [Screensavers](#12-screensavers)
13. [AI Assistant](#13-ai-assistant)
14. [MCP Server (AI Agent Control)](#14-mcp-server-ai-agent-control)
15. [Web Server (Remote Access)](#15-web-server-remote-access)
16. [Automation](#16-automation)
17. [Home Screen Widget](#17-home-screen-widget)
18. [Data Management](#18-data-management)
19. [Settings Reference](#19-settings-reference)
20. [Themes and Language](#20-themes-and-language)
21. [Accessibility](#21-accessibility)
22. [Troubleshooting](#22-troubleshooting)
- [Appendix A: Keyboard Shortcuts](#appendix-a-keyboard-shortcuts)
- [Appendix B: Glossary](#appendix-b-glossary)
- [Appendix C: Supported Scales](#appendix-c-supported-scales)
- [Appendix D: File Locations (Advanced)](#appendix-d-file-locations-advanced)
- [Appendix E: Settings and Options](#appendix-e-settings-and-options)
- [Appendix F: Editors, Presets and Widget Options](#appendix-f-editors-presets-and-widget-options)
- [Appendix G: Belka PORTAL](#appendix-g-belka-portal)

---

## 1. Getting Started

### Installation

Download Android, macOS, Windows and Linux builds from [GitHub Releases](https://github.com/Kulitorum/Decenza/releases). For iPhone or iPad, use the [App Store](https://apps.apple.com/us/app/decenza/id6757874586). See [[Installation]] for platform-specific steps and permissions.

### First Launch

Power on the DE1, fully close the de1app, then open Decenza. It scans for the machine automatically. Only one app can hold the Bluetooth connection at a time.

### Automatic Updates

Check **Settings → About** for your version and available updates. Enable **Include beta versions** there if you want prereleases. iOS updates come through the App Store.

## 2. Connecting Your Machine and Scale

### Connecting the DE1

![Connection settings](images/current/settings-connections.png)

1. Power on the DE1 or Bengle and fully close the de1app.
2. Open Decenza and wait for it to connect.
3. If needed, open **Settings → Connections → Scan for Devices**.

The status bar shows the connection state. Decenza reconnects to a previously connected machine when it becomes available.

### Connecting a Scale

Turn on your scale and enable its Bluetooth mode. In **Settings → Connections**, scan and select it to save it for future connections. A saved scale reconnects automatically; tapping **Scale not found** requests another scan. A Bengle's built-in scale needs no setup and is used whenever no other scale is connected.

**Forget** removes the saved pairing. Without a physical scale, the optional virtual scale estimates cup weight from the DE1's flow sensor; it is less accurate than a real scale.

### Updating a Half Decent Scale

When an update is available, **Update** appears beside **Forget**. Read the release notes and tap **Start update**. Keep the scale powered and within WiFi range until it restarts. Older scale firmware may ask you to confirm on the scale's display.

### Updating a DiFluid refractometer

For a connected R2 or RS Extract, tap **Check** beside it and sign in with your DiFluid account; **Update** then appears whenever DiFluid has newer firmware. Enter a 2.4 GHz WiFi network and its password and tap **Start update**. The refractometer downloads and installs the update itself and switches off when done.

A Belka PORTAL conductivity sensor is covered in [Appendix G](#appendix-g-belka-portal).

### The Connection Logs

The machine and scale panels show connection events for the current session. **Clear** empties the on-screen view; it does not erase the saved diagnostic log. **Share Log** exports the full system log. In the browser, download the ZIP and attach it separately when asking for help.

### Scale Status in the Top Bar

| Display | Meaning / action |
|---|---|
| Weight | Connected; tap to tare |
| Scale not found | Tap to scan again |
| Weight ending in `g~` | Virtual-scale estimate from machine flow |

For connection problems, see the [[FAQ#connecting-to-the-de1-and-scales|FAQ]].

## 3. The Idle Screen

![The Home screen](images/current/home.png)

The default Home screen has **Recipes, Beans, Steam and Hot Water** in the center, with **Profiles, Flush, History, Equipment, Sleep and Settings** on the bottom bar. Your layout may differ; change it in **Settings → Layout**.

### Tap Interactions

| Control | Tap | Double-tap or long-press |
|---|---|---|
| Recipes | Show recent recipes | Open Recipes |
| Beans / Steam / Hot Water | Show bags or presets | Open the full page |
| Profiles | Show favorite profiles | Open Profiles |
| Recipe or preset pill | Select it | Depends on the preset |
| Shot Plan | Open Brew Settings | — |
| Weight readout | Tare | Open Brew Settings |

These are the default gestures. Button gestures can be changed in the Layout Editor.

### Recipe Pills

Tap **Recipes**, then a recipe pill to load the drink. Arrows appear when more recipes are available than fit. A dimmed pill means its bag is finished; the recipe can still be selected.

Double-tap **Recipes** for the full list. With no recipes yet, tapping it opens the page directly.

### The Other Pill Rows

**Beans** switches bags, **Profiles** loads favorite profiles, and **Steam** and **Hot Water** select pitcher or vessel presets. Changing a recipe's bag, profile or equipment deactivates that recipe. Tap its pill again to restore the saved drink.

### Status Bar (Top)

The default bar shows brew temperature, scale weight, machine status, water level and time. Tap weight to tare; double-tap it for Brew Settings. Use Brew Settings to change the brew temperature.

### Brew-by-Ratio Dialog

Double-tap the weight readout and edit **Ratio** in Brew Settings. The **Ratio** quick-select widget opens the ratio chooser directly. A ratio follows your dose: 17.5 g at 1:2 gives a 35 g target. See [Yield](#yield-a-fixed-weight-or-a-ratio).

## 4. Recipes

A recipe saves a drink: profile, bag, equipment, dose, yield, temperature, grind, and optional milk or hot-water settings. You can also brew with a profile alone.

### Activating a Recipe

Tap its pill or card to load the whole drink. Dose and grind changes are remembered automatically. Yield and temperature changes alter the current brew setup; use **Update Recipe** in Brew Settings to save them to the recipe.

Changing a profile, bag, equipment, pitcher or water vessel specified by the recipe deactivates it. Selecting the same item again does not. Tap the recipe again to restore its settings. The selected pitcher stays selected when a recipe is deactivated or a recipe without a pitcher is selected.

### Creating a Recipe

![The recipe wizard](images/current/recipe-wizard.png)

Have your bag and equipment details ready; you can also add a bag during the wizard.

1. Double-tap **Recipes**, then tap **Recipe** beside **Add**. On an empty page, choose **Build from scratch**.
2. Choose the drink type, bag and profile. Select equipment when asked; with one package it may be selected for you.
3. Check dose (coffee in), yield (drink out), brew temperature and grind. Choose a pitcher or water vessel for drinks that need one.
4. On **Summary**, tap any component to correct it. Give the recipe a unique name and tap **Save**.
5. Tap its card to activate it. Home’s Shot Plan shows the drink ready to brew.

Selections move the wizard forward; breadcrumb chips let you revisit earlier choices. **Start from a good shot** instead opens History so you can build from a saved result.

### Finding and Organizing Recipes

![Recipes](images/current/recipes.png)

Search by name, coffee, roaster or profile. Words can match different fields: `ethiopia dflow` can match the coffee and profile together. Sort by use date, creation date, coffee, profile or name; the arrow reverses the order. **Show archived** includes archived recipes.

### Auto-Load: Coming Home to One Drink

Tap the **pin** on a recipe card to make it your default. It loads at app start, when the DE1 wakes, and after the chosen number of idle minutes on Home. Set the timeout to **0 / Never** to disable only the idle trigger.

You can pin a favorite profile instead, using its **⋮ → Set Auto-Load** menu. Only one recipe or profile can be pinned at a time. Pinning another replaces the previous choice.

### Coffee vs. Tea Recipes

Tea recipes use bags created as **Bag of Tea**. They store leaf dose and brewing temperature, with no grind. Choose **Just hot water — no profile** for tea brewed by dispensing hot water instead of running a profile.

### Milk and Hot Water (Americano, Long Black)

On Summary, use **Add/Remove milk** or **Add/Remove hot water**. Older recipes may show saved steam or water settings even when the corresponding block is off; review or remove them there. Milk settings include milk weight and a preset. Added water requires a vessel; select, add or edit it here. Espresso recipes offer fixed water or an editable **2× / 2.5× / 3×** or custom ratio to target espresso yield, defaulting to **2.5×** (40 g → 100 g water). Save the vessel, then the recipe; other recipes keep their settings.

An Americano adds water after espresso; a long black adds it before. **Latte + Water** includes both milk and water, with water before espresso.

An Americano or long black is one tap: start it and the second step follows automatically, so put a cup under both the group head and the water spout. To make just the first step, tap **Skip** on its page. On a machine with the group head controller active, the Americano needs Early access firmware 1359, and the long black needs a later Decent firmware.

### Grind: the Recipe's Own

Each recipe remembers its own grind and, on adjustable grinders, RPM. The first suggestion comes from your last shot of this coffee and profile on the recipe's grinder; failing that, from the UGS suggestion or that grinder's other shots. Changing grind while the recipe is active updates it automatically.

### Bag Links and Automatic Relinking

A recipe links to one physical bag. Finishing or restocking a bag can move matching recipes to an open bag of the same coffee. A toast confirms an automatic move.

If its card says **Bag finished — tap to choose beans**, tap the message to choose a replacement. The recipe remains usable with its saved grind while the bag is missing.

### Editing, Cloning, and Archiving

Use **Edit** to reopen Summary or **Clone** to make a variation. Recipes without shots can be deleted; used recipes are archived so their shot history remains intact. Turn on **Show archived** and tap **Restore** to bring one back.

### Promote a Good Shot to a Recipe

In History, tap **Recipe** beside a shot's **Load** button, or **Save as recipe** on its detail page. The wizard opens prefilled from that shot; review and save it. Shots already made with a recipe do not offer this button. Tap their recipe name to find related shots instead.

### The Shot Plan / Recipe Card Widget

Shot Plan summarizes the next drink and opens Brew Settings when tapped. In steam context it shows the steaming plan. Amber values mark overrides; cleaning profiles show a warning to keep coffee out of the portafilter.

In **Settings → Layout**, open the widget's options to choose the details, their order, sentence or stacked presentation, and whether to show only the final yield.

### Recipes on the Web and via AI

The browser has the same recipe cards and actions as the app. Connected AI apps can also manage and activate recipes within their configured [MCP permissions](#14-mcp-server-ai-agent-control).

## 5. Beans, Equipment and Grind

### Bean Bags

![Bean bags](images/current/beans.png)

Keep one inventory entry for each physical bag:

1. Double-tap **Beans**, then choose **Bag of Coffee** or **Bag of Tea**.
2. Search for the coffee and select a match, or choose **Enter manually**. For tea, search your past tea bags or enter its details.
3. Check the name and roast date, then add dose and any storage details you want to keep.
4. Tap **Save**. Select the bag’s card when you want to brew with it.

The active bag supplies bean details for new shots and remembers its dose. There is no separate preset to save.

| Action | Use it to |
|---|---|
| Edit | Change bean details, dose and storage dates |
| Find in Bean Base | Look up the coffee's details |
| Bag finished | Remove it from the active list; used bags retain their history |
| Restock | Create a new bag with the same coffee and a new roast date |
| Show finished | Find, restock or restore finished bags |

Search by roaster, coffee or other details, and use the sort button to change order.

To replace an empty bag, tap **Bag finished**, then **Restock** on its card under **Show finished**. Check the new bag’s roast date and details and **Save**; this creates a separate bag while keeping the old shots. If you already have a bag of that roast date, Decenza reopens it instead.

To track freezing, tap **Freeze** on the bag and choose its freezer date. Tap **Thaw** and choose a date when a portion comes out; repeat for each new portion. Earlier shots keep their original dates. **Out of freezer** records how the beans are stored between uses.

### Filling In a Coffee's Details

Bean Base is the shared coffee catalogue; searching it does not need an API key.

1. Open a bag’s **Edit** form and search its coffee name in **Bean Base**.
2. Select the matching coffee/roaster, check the filled details, then **Save**.
3. If no match exists, enter the name manually. With an AI provider configured in **Settings → AI**, paste the product URL and tap **Get info from page**, or use **Find page & get info** with an empty URL.
4. Review the result and **Save**. Your own field edits are preserved.

A linked bag stays editable. **Unlink** removes the catalogue link; **Revert to Bean Base data** restores the catalogue’s details after confirmation.

If no bag photo comes from the web, tap **Add photo** next to **Get info from page** on a saved bag and choose a picture. A photo you add is never replaced by one from the web.

On a shot's review page, **Link to Bean Base** fills missing bean details. For an older shot, it changes that shot only. Correcting the latest shot may also update the next brew if you have not changed its beans since.

### Dialing Suggestions

Tap **Suggestions** on a coffee bag to see settings from your own history and matching Visualizer community shots. **Apply** creates and selects a recipe; **Create recipe** opens the editor first. The **Minimum enjoyment** setting in **Shot Upload** controls which rated community shots qualify.

### Equipment Packages

![Equipment packages](images/current/equipment.png)

An equipment package is a saved grinder, basket and preparation setup.

1. Double-tap **Equipment**, then tap **Equipment** beside **Add**.
2. Enter a name if useful, choose your grinder and burrs, and add basket and preparation details. A basket-only package works for tea.
3. Tap **Save**, then select the package to use it for the next brew. Its info button shows the saved gear and last grind/RPM.

Changing a used package to different grinder gear creates a replacement and retires the old package. Filling previously missing gear details can update it in place. Used packages can be archived/restored; unused ones can be deleted.

### The Grind Picker

Tap a grind value in Brew Settings, a recipe or shot to open the same picker. Spin the wheel, tap a value above or below to select it, or use the keyboard button to type a value. The wheel learns increments from your history with that grinder; typed values are kept exactly.

Adjustable-RPM grinders show an RPM field too. An untouched dimmed RPM suggestion does not set an RPM. Clear a typed field to remove its value. **Done** applies your changes; **Cancel** discards them.

### Grind Calibration (UGS)

UGS ranks profiles from finer to coarser grind. Decenza learns a calibration for each equipment package from shots of the same bag across several profiles, then suggests a starting grind when you create a recipe.

To supply anchors, mark a good fine-profile shot as **fine anchor** and a coarser one as **coarse anchor**, using the same bag and RPM. They must be at least two UGS steps apart. If a shot cannot pair with the anchor you already have (a new bag, for example), the app offers to clear the anchors and start again from that shot. The Equipment card’s **Grind calibration** section shows coverage and lets you clear anchors. Its guide button opens the [UGS guide](https://videoblurb.com/UGS/).

### Genius Grind

Genius Grind is a widget you add in **Settings → Layout**. It shows a grind for the active coffee and profile, worked out from your shots of that coffee; shots rated under 50 are ignored. Tap it to try another coffee or profile, and **Apply** to switch to them and set the grind.

## 6. Profiles

A profile controls pressure, flow and temperature through a shot. Choose one within a recipe or load it directly from **Profiles**.

### Profile Types

| Type | Controls |
|---|---|
| D-Flow | Filling, infusing and pouring phases |
| A-Flow | Pressure saturation followed by flow control |
| Pressure | Pressure with preinfusion and decline |
| Flow | Flow with a pressure limit |
| Advanced | Individual profile frames |

### Finding a Profile

![Profiles](images/current/profiles.png)

Double-tap **Profiles**. Search or combine filters for favorites, source and beverage type. Cards show temperature, yield and your use history; recommendations appear when a bean is selected.

Tap a card to load it; long-press a card to preview its graph. The **⋮** menu contains editing and management actions. **+** imports or creates profiles.

### Favorites and Pills

Tap a card's **star** to make it a favorite. Favorites appear as pills on Home. **Favorites…** sets their order: alphabetical, recently used or a custom drag order. The separate **Sort** control changes only the list you are viewing.

### Auto-Load Profile

On a favorite profile, choose **⋮ → Set Auto-Load**. Use the status strip to change the idle timeout or clear it. Profile and recipe auto-load share one selection; see [Auto-Load](#auto-load-coming-home-to-one-drink).

### Auto-Favorites

Auto-Favorites groups combinations from shot history, such as bean, profile and grinder. **Load** restores a shot’s setup, **Show** opens its matching shots in History, and **Info** shows the group’s statistics. The gear controls grouping, list size, unrated entries and whether Brew Settings opens after loading. Add its button through the Layout Editor if it is not on Home.

### Importing Profiles

To import from the de1app, the source profiles must be available on the device you are using.

1. Double-tap **Profiles → + → Tablet** (**File** on iOS).
2. Select the file or folder if asked, then review the discovered profiles.
3. Tap **Import** for one, or **Import All New** for missing profiles. **Update** and **Update All** replace imported versions that differ from the source; review before overwriting your changes.
4. Return to **Profiles** and select the imported profile. Check its beverage type in the editor if it was inferred incorrectly.

For Visualizer, first connect your account in **Settings → Shot Upload**, then choose **Profiles → + → Visualizer** and select the profile to import.

### Editing Profiles

To change an existing profile:

1. Double-tap **Profiles** and open **⋮ → Edit Profile** on its card. For a read-only built-in, use **Copy Profile** to make your own version first.
2. Change the needed parameters and check the updated graph.
3. Go Back and choose **Save As** for a named copy, **Save** to update your editable profile, or **Discard** to leave it unchanged.

To create one, open **Profiles → + → New Profile**, choose Pressure, Flow, D-Flow, A-Flow or Advanced, then edit and save it as above. Discarding the draft leaves your active profile unchanged.

### Renaming Profiles

Choose **⋮ → Rename Profile** on an editable profile. Rename changes that profile in place; **Save As** creates a copy. To rename a built-in profile, copy it first.

### Profile Knowledge

The sparkle button opens guidance about a profile's intended curves and grind. Modified copies may show **Based on…** and a list of changes from the original. The guidance describes the original; review your changes before applying it.

### The Profile Editors

![A profile editor](images/current/profile-editor.png)

D-Flow, A-Flow, Pressure and Flow have dedicated editors. Advanced exposes each frame's temperature, pressure or flow goal, transition and exit conditions. Select a frame on the graph to edit it.

Pressure frames can limit flow, and flow frames can limit pressure. **Settings** and **Limits** contain the profile-wide values and stop targets.

### Built-in Profiles

Built-in profiles are bundled with the app and are read-only. Use **Copy Profile** to make an editable version. **Update All** on the Tablet import page updates changed imported profiles, rather than the bundled originals.

### Recommended Dose

Set **Dose** in a simple editor, or enable **Recommended dose** in Advanced. Dose is resolved in this order: **active recipe → active bag → profile recommendation**. A source without a dose is skipped. Edit dose in Brew Settings to update the active recipe or bag.

## 7. Espresso

### Brew Settings Dialog

![Brew Settings](images/current/brew-settings.png)

Tap **Shot Plan** or double-tap the **weight readout** to open Brew Settings. Set dose, ratio or stop weight, temperature offset, and grind/RPM. Without a recipe, you can also switch profile, bag and equipment here. With a recipe active, those become a single recipe selector.

#### Yield: a fixed weight or a ratio

Edit **Stop at** for a fixed target or **Ratio** for a target that follows dose. Whichever row you edit last is kept; the other shows the calculated result. At 1:2, changing dose from 18 g to 17.5 g changes the target from 36 g to 35 g.

Use **Update Recipe** or **Update Bag** to remember the yield. Without either, the target stays in the current brew setup without changing a saved recipe or bag. A ratio stays when you switch to another profile of the same beverage group; a fixed-weight override does not.

Temperature changes also stay in the current brew setup. To save them, use **Update Recipe** when a recipe is active, or **Update Profile** otherwise. Amber values differ from the baseline that **Clear** restores.

### Dose Auto-Capture

Tare the empty scale first. In Brew Settings, place your empty dose cup on it and tap **Weigh** on the **Dose cup** row. Later, a stable reading with beans in that cup captures dose automatically, without taring first. Set cup weight to 0 to turn this off and use **Get from scale** manually.

The bell toggles a capture sound. Capturing dose updates a ratio target but leaves a fixed-weight target unchanged.

### Temperature Override

Open **Brew Settings** by tapping Shot Plan or double-tapping weight. Adjust **Temp Delta**: +1° makes every step 1° hotter; −1° makes every step 1° cooler. Press **OK** to apply it to the current brew setup, or use the update button to save the change. **Clear** restores the baseline. The override does not disappear automatically after one shot.

For a shortcut, add **Temp Quick-Select** in the Layout Editor; tap it to choose a nearby temperature.

### Starting a Shot

1. Select a recipe, or choose a profile and check Brew Settings.
2. Grind, dose and lock in the portafilter; place the cup on the scale.
3. Press **Espresso** on the GHC. On a headless machine, use the on-screen control or **E**.
4. Decenza opens the extraction screen and stops at the enabled target.

### Headless Machines (no GHC)

Without a Group Head Controller, operation pills start the machine: tap an unselected preset to select it, then tap it again to start. An already selected preset starts on one tap. The active operation screen has a **Stop** button.

The **Mini GHC** layout widget gives direct Espresso, Steam, Hot Water, Flush and Stop buttons. It is disabled when a physical GHC is active. [Keyboard shortcuts](#appendix-a-keyboard-shortcuts) are also available. The browser follows the same machine-control rules.

### Extraction Views

Use the chart icon to choose **Shot Chart** or **Cup Fill**. The chart shows live curves, targets and frame markers; tap legend entries to hide or show curves. **Skip** advances a frame. During the shot, weight-adjustment buttons change this shot's target without saving a new default.

Pressure and flow share the left axis. Tap the right-axis labels to cycle its quantity. **Flow Scale** magnifies flow, weight flow and flow goal together; pressure and numeric readings stay unchanged. At 2× or 3×, use the right Flow axis for true flow values.

**Advanced Curves** adds mix temperature, resistance and conductance options. Live view settings are in the view selector; saved-shot and comparison charts use the **gear → Graph Options** menu. These graph preferences are shared.

### Stop-at-Weight (SAW)

SAW stops the pump early to allow for the last drips. It learns separately for each profile, scale and basket, updating after batches of three qualifying shots. Keep the cup still while the final weight settles.

Set a target in Brew Settings or the profile editor. View or reset learning in **Settings → Calibration → Weight Stop Timing**. Accuracy depends on the scale and shot; it is not a fixed guarantee.

### Stop-at-Volume (SAV)

Set the profile's volume target to stop from the DE1's flow measurement; 0 disables it. With **Prefer weight over volume** off, either enabled weight or volume target can stop the shot. With it on and a Bluetooth scale paired, SAV is ignored.

### Auto Flow Calibration

With a Bluetooth scale connected, Decenza learns a flow-calibration factor for each profile. It evaluates an update after five qualifying shots; very small changes are left alone. New profiles can start from the learned global factor.

Open **Settings → Calibration → Flow Calibration** to view or clear factors or turn automatic calibration off. A toast confirms an update. Manual calibration uses **Save**; Back discards the draft.

### Post-Shot Review

![Shot review](images/current/shot-review.png)

After a shot, review its graph, quality badges and results. Tap a badge or **Shot Summary** for details. The review timer is in **Settings → Machine**.

Record rating, taste, body, notes, dose, yield and TDS. EY is calculated from TDS, dose and yield. A paired DiFluid R1, R2 or RS Extract adds **Read TDS** and saves the sample temperature beside EY; wait for the completed reading before expecting it to save.

**Added water** shows an Americano or long black's dispensed amount and **Water temp (set)**. Grams are scale-measured; millilitres are estimated from flow. Older shots may say **Amount not recorded**, and skipped water says **Not dispensed**; espresso yield stays separate.

Bean and equipment controls correct the shot's recorded setup; grind/RPM and other metadata remain editable. When leaving the latest shot, Decenza can offer to copy your corrections to the next shot including any saved recipe or equipment dial changes. Choose **Leave next shot unchanged** or **Update next shot**; choosing beans never loads that bag's other brew settings. The offer is skipped if you already changed the next-shot setup, and older-shot edits affect only that shot.

At the bottom, download **Shot Data (JSON)**, the **Recorded Profile (JSON)** or the **Debug Log**. Browser downloads save to the device running the browser.

### Auto Test (DiFluid R2)

Turn on **Auto Test** beside your R2 in **Settings → Connections** to measure when it detects a sample. Readings may take longer while temperature settles. The setting is stored on the refractometer and stays enabled when you use it elsewhere.

## 8. Steam

### Steaming Workflow

Select a preset and wait for the heater to warm. Place the wand in the milk and start Steam on the GHC, or use the on-screen control on a headless machine. Steam stops at the time limit or when stopped manually. With a Bengle's milk probe, it stops at the Steam page's **Stop at milk temperature** instead. Remove the pitcher, wipe the wand and purge.

### The Live Steaming Screen

The live page shows elapsed/target time, progress and steam flow. **−5 s / +5 s** adjusts this steam; the flow slider remains live. The chart button switches to a steam graph.

On a headless machine, **Stop** also purges by default. With **Two-tap to stop steaming** enabled, the first tap stops and the second purges. On a GHC machine, use the physical Stop button.

### Steam Presets

![Steam presets](images/current/steam.png)

1. Double-tap or long-press **Steam** on Home.
2. Tap **+** to add a pitcher, or hold/double-click a preset to edit its name. Select a pitcher to adjust its temperature, duration and flow.
3. Use **Back** when finished. The selected preset appears in the Steam pill row on Home.

**Heater off** shuts the steam heater down; this built-in entry cannot be renamed or removed.

### Weight-Timed Steaming

![Weight-timed steaming settings](images/current/steam-weight-timing.png)

This sets the stop time from the amount of milk. You need a connected scale and an empty-pitcher weight for each pitcher. It does **not** measure milk temperature. Open it from Steam, or search Settings for **weight-timed steaming**. If **Heater off** is selected, choose a pitcher to show its weight and rate controls.

**Set it up once:**

1. Double-tap **Steam** on Home and select your preset.
2. Place the **empty pitcher** on the scale and tap **Weigh** beside **Empty pitcher weight**. You can also type the weight. Decenza saves it for this pitcher; you do this once, not before each drink.
3. Turn on **Enable weight-timed steaming**. Return to Home and tap **Steam**, or tap the pitcher button at the top of your latest shot review.
4. Put at least 50 g of milk in the pitcher and place it on the scale. Wait for the milk weight to be captured, then lift the pitcher. If it is not captured, check the scale connection and saved empty-pitcher weight, and keep the scale still.
5. Steam the milk and stop when it reaches the temperature you want. For this first calibration, stop it yourself rather than relying on an uncalibrated time.
6. When steaming finishes, tap **Save rate** on the completion screen, or **Use last steam** on the Steam settings page later. **Steam rate** now shows seconds per gram, and weight timing is enabled.

![Steam rate and Use last steam](images/current/steam-rate.png)

**Each time you steam:**

1. Tap **Steam** on Home, or tap the **pitcher button** at the top of the latest shot review. Select your saved pitcher.
2. Place the pitcher with milk on the scale. Decenza captures the milk weight automatically—no tare is needed. On Home, the pitcher row and steam plan show the amount and planned time; in shot review, the pitcher button shows the amount.
3. Lift the pitcher, then steam as usual. When finished, wipe and purge the wand.

![The Home screen showing the milk weight and planned steam time](images/current/steam-milk-home.png)

![The shot-review pitcher button showing the captured milk weight](images/current/steam-milk-review.png)

Each pitcher has its own steam rate, so add one for each milk or target temperature. A new pitcher copies the selected pitcher's rate; weigh it empty, steam with it, then tap **Save rate**. Recalibrate if you change its flow or temperature enough to change steaming speed. A manual time adjustment lasts until you lift the pitcher. Turning weight timing off returns to the preset's fixed duration.

On shot review, long-press the pitcher button to choose a different pitcher. A Weight widget set to **Net milk** also shows milk alone.

### Live Steam Coaching

On the Steam page, enable the coaching banner, spoken cues or both. **Stretch**, **Roll**, **Almost** and **Done** pace the steam using the milk-derived target time. Coaching requires weight-timed capture; it does not run from a fixed preset time. The DE1 does not measure milk temperature.

### Auto-Flush After Steaming

In **Settings → Machine**, set **Auto flush wand** to purge after a delay. **Two-tap to stop steaming** separates manual stop and purge, giving you time to remove the pitcher.

### Purge Button

After steaming, the Steam page shows **Purge** and **Done** for 10 seconds; tap **Purge** to blow out the wand and close the page when it finishes. The steam row on the idle page also has a **Purge** pill after **Heater off**, which keeps you on the idle page. Purge works from the app even on a machine with the group head controller active.

### Steam Heater Management

Configure **Settings → Machine → Steam Heater**:

| Keep warm when idle | Let the recipe decide | Result |
|---|---|---|
| On | Off | Keep the heater warm |
| On | On | Follow the selected pitcher and recipe timing |
| Off | On | Follow the selected pitcher and recipe timing |
| Off | Off | Warm only when you request Steam |

With **Let the recipe decide** on, selecting a pitcher starts heating immediately. To delay heating, enable **Wait until the first shot to heat steam** on the recipe summary. The heater stays warm between drinks until you select **Heater off**, choose a recipe without a pitcher, or the machine sleeps. After sleep, a delayed recipe waits for the first shot again.

### Steam Health

**Settings → Calibration → Steam Health** shows pressure and temperature drift from your machine's baseline. Follow its cleaning prompts if performance changes. Use **Reset** after cleaning or descaling to establish a new baseline.

## 9. Hot Water and Flush

### Hot Water

![Hot Water settings](images/current/hot-water.png)

1. Double-tap or long-press **Hot Water** on Home.
2. Select a vessel, or tap **+** to add one. Choose **Weight (g)** for a scale-measured amount or **Volume (ml)** for the machine's flow measurement.
3. Set the amount, temperature and flow. Use **Back** when finished; your vessel settings are saved.
4. Put the vessel under the outlet. Start Hot Water on the GHC; on a headless machine, tap the selected vessel pill to dispense.

Hold or double-click a preset to edit it. Standalone vessels use fixed amounts, starting at **100 g**; configure ratios inside a recipe. Editing another vessel keeps the current selection. During a weight-based pour with a scale, **−10 g / +10 g** changes this pour's target without changing the saved vessel.

### Flush

Double-tap or long-press **Flush**, choose a preset and set its duration and flow. Use **Back** to return Home. Start the flush on the GHC; on a headless machine, tap the selected preset pill.

During a flush, **−5 s / +5 s** changes its duration within 1–45 seconds. The next flush returns to the saved preset.

## 10. Shot History

### Browsing Shot History

![Shot history](images/current/history.png)

Tap **History**. Rows show the shot's local date/time, recipe or profile, beans, dose, yield, time, grind and rating. Upload status and quality dots identify uploaded or flagged shots.

Tap **>** for detail, **Load** to restore the setup, or a recipe name to filter to its shots. **Clear** removes that filter. Tick multiple shots to compare them. Selections remain active when search or sorting hides a shot; use **Clear** in the selection controls to start over.

### Searching and Filtering

Type coffee, roaster, profile, grinder, recipe or notes into the search bar. Numeric filters accept an exact value, range or minimum:

| Filter | Example |
|---|---|
| Rating | `rating:70+` |
| Dose / yield (g) | `dose:16-18 yield:30-40` |
| Duration (s) | `time:25-35` |
| TDS / EY (%) | `tds:1.3-1.5 ey:18-22` |
| Recipe name | `recipe:"morning latte"` |
| Bag details | `bag:"guji 2026-07"` |
| Quality flags | `channeling:yes`, `grind:yes`, `skipframe:yes`, `puckfailed:yes` |

Combine filters with text, such as `ethiopia dose:18 rating:70+`. **Keywords** shows the full syntax; tap an entry to insert it. **Save** stores a search and **Saved** recalls one. Tap a recipe name on a row when you want that exact recipe rather than a name match.

### Viewing a Shot

The detail page has the same controls as [Post-Shot Review](#post-shot-review). Swipe the graph or use **Newer Shot / Older Shot** to move through history. Downloads and **Delete Shot** are at the bottom.

### Comparing Shots

1. In **History**, tick the boxes beside two or more shots, then tap **Compare**.
2. Read **What you changed** and **Shot results** for differences from the base shot. The oldest starts as the base; tap another shot's chip to change it.
3. Drag across the graph to inspect values. **Align pours** lines up the start of each pour; the eye button hides a shot without removing it from the comparison.

The summary above the graph shows each displayed shot’s grind, dose and saved brew temperature; a dash means the value is unavailable. You can also open a comparison from a shot's detail page. Toggle curve and phase chips to simplify the graph. In a web browser, bookmark a comparison to reopen it later.

Water amounts appear in the results; water temperature settings follow the changed/unchanged inputs. Amount differences are shown only between complete results with matching units.

### Loading from History

**Load** restores a shot's profile and bean/equipment settings for the next brew. Check Brew Settings before starting if you want to change the restored targets.

### Visualizer.coffee Upload

1. Open **Settings → Shot Upload** and enter your Visualizer account details.
2. Tap **Test Connection**. Continue only after the connection succeeds.
3. Enable automatic upload and choose a minimum shot duration, or leave it off and use **Upload** on individual shot pages.

Uploads include the shot's curves, bean/grinder details, rating and notes. To include AI advice, copy it into the shot's Notes before uploading.

With **Auto-update shots** on, supported edits on Visualizer return to Decenza. Unsynced local edits are preserved. Coffee Management can also synchronize bags and their archive state.

### Decent Account Upload

Connect your decentespresso.com account under **Settings → Shot Upload → Decent Account**. Shots are filed under the connected DE1's serial number. If an older machine does not report one, Decenza uses the machine registered to your account and asks if there are several. Sign out and in again if an upload reports a missing serial.

### AI Shot Analysis

Tap **AI Advice** on a shot to discuss it with the configured in-app provider. **Discuss** opens your selected external AI app. See [AI Assistant](#13-ai-assistant) and [Discuss Shot](#discuss-shot).

## 11. Layout Editor

Open **Settings → Layout** in the app or browser to change Home. If Settings is off-screen, long-press the **Idle** page title to reach it. With a screen reader, activate the title instead.

### Editing Layouts

![Layout settings](images/current/settings-layout.png)

1. Open **Settings → Layout** and find the zone you want to change, such as Status Bar or Bottom Bar.
2. Tap **+**, search for a widget and select it. Drag its chip to change the order or move it to another zone.
3. Select a chip and use its gear, or long-press it, to change its options. Check the preview as you work.
4. Use **Back** to return Home and check the result. Layout changes apply as you make them; options windows with **Save / Cancel** keep a draft until you save.

**Reset to Default** restores the default layout after confirmation. The [options appendix](#appendix-f-editors-presets-and-widget-options) explains the less-used controls.

### Available Zones

The top and bottom bars, left/center/right content areas and lower-mid bar each have options. Set alignment, style and, for bars, distribution. Zone presets can fill a brew bar or compact status bar. An empty lower-mid bar takes no space.

### Available Widgets

| Group | Examples |
|---|---|
| Actions | Recipes, Beans, Profiles, Steam, Hot Water, Flush, History, Equipment |
| Brew readouts | Temperature, weight, dose, milk, ratio, grind, profile, Shot Plan |
| Status | Machine state, water level, clock |
| Appearance | Custom Text, weather, screensaver, spacer |

Readout options select text or icon-led presentation. Weight also offers gross, net beans, net milk or context-aware data. Use a widget's options to see the controls available for that instance.

### Custom Text Widget

Custom Text accepts HTML and live variables:

| Variable | Value |
|---|---|
| `%TEMP%` / `%STEAM_TEMP%` | Brew / steam temperature |
| `%PRESSURE%` / `%FLOW%` | Pressure / flow |
| `%WEIGHT%` / `%DOSE%` / `%RATIO%` | Weight / dose / ratio |
| `%PROFILE%` | Active profile |
| `%TIME%` / `%DATE%` | Time / date |

For example: `<b>%PROFILE%</b><br>%DOSE% g`.

#### Widget Actions

Assign tap, long-press or double-tap actions in the widget's options. Actions can open a page, tare, load a profile or start an operation when the machine supports it. The filtered-History actions follow the active recipe, coffee, bag or profile.

Custom, screensaver and Shot Plan editors keep a draft until **Save**; **Cancel** discards it. Readout and Sleep options apply immediately. If another window changes the layout, **Reload** discards your draft and opens the current version.

#### Gestures on the built-in buttons

Built-in buttons can also have custom long-press and double-click actions. For buttons whose full page is reached by gesture, one gesture remains reserved to open it. **Default** restores normal behavior; **None** silences an available gesture. History, Favorites and Settings open their pages on tap, leaving both gestures available.

### Library

Save a widget, zone, layout or theme in **Library**. Select an entry and **Apply** to restore it; widgets and zones go into the selected zone. The library is shared by the app and browser.

## 12. Screensavers

![Screensaver settings](images/current/settings-screensaver.png)

Open **Settings → Screensaver**, choose a display type and set dimming and sleep times. Videos/images, Flip Clock, 3D Pipes, Shot Map, Strange Attractors and a blank display are available. Decenza manages the display timeout while it runs.

The app and browser share sleep/wake state. Opening the browser while the host sleeps shows its screensaver; waking either screen wakes the machine. Ordinary browsing remains independent, while machine operations open their operation screen on both.

### Uploading Custom Media

Use **Settings → Screensaver → Upload Media** and choose photos or videos from the device you are using; you can select several at once. The limit is 500 MB per file. Select the personal-media category to use your uploads. **Manage my media** lists your uploads so you can delete them one at a time.

### Screensavers as Layout Widgets

Non-video screensavers are also available as Home widgets. Add one in **Settings → Layout**.

## 13. AI Assistant

### Setup

The in-app assistant needs access to an AI provider. A ChatGPT or Claude chat subscription does not supply an API key for this feature.

1. Open **Settings → AI** and choose a provider and model. The page shows an estimated cost.
2. Obtain an API key from that provider's developer account, enter it and tap **Test Connection**. Ollama uses a server address and model name instead.
3. After a successful test, open a shot in History and tap **AI Advice**. Tell it how the coffee tasted and what you want to improve.

OpenAI offers **GPT-6.2 Sol** (default), **GPT-6 Luna** (lowest cost), and **GPT-6.1 Terra** (half Sol’s token price). Standard input/output prices per million tokens are $2/$10, $0.10/$0.50, and $1/$5 respectively ([OpenAI pricing](https://developers.openai.com/api/docs/pricing), checked December 22, 2026). At three shots a day, estimated costs are about $0.20/month for Luna and $1.40/month for Terra; conversation length and caching affect the bill.

Use **Advanced** only if you have a compatible server with its own address. To connect the Claude or ChatGPT app instead, use [Connect AI Apps](#14-mcp-server-ai-agent-control); that is a separate setup.

### Using the Dialing Assistant

Open **AI Advice** from a shot or add an AI-chat button to Home. The assistant receives shot curves, profile and bean details to help with dialing in. Tell it how the coffee tasted; curves cannot supply that information.

Conversations survive app restarts. If a request fails, your message remains available and **Retry** sends it again.

### Taste intake (tap, don't type)

For a shot you have not rated or described, the assistant offers Taste, Body and Overall choices. Select any that apply and tap **Ask**, or **Skip** to type. These choices are saved with the shot. Turn the panel off using **Ask how it tasted** in **Settings → AI**.

## 14. MCP Server (AI Agent Control)

MCP connects an external AI app to Decenza's data and controls. Configure it in **Settings → AI → Connect AI Apps (MCP)**. This is separate from the in-app AI provider.

### Before You Start

You need Decenza running on the device connected to the DE1, an internet connection for remote access, and an account in the AI app you want to use. You do not need a provider API key for this connection.

Open **Settings → AI → Connect AI Apps (MCP)**. MCP is the connection that lets another AI app read your shots and request actions. Start with **Look only** if you only want advice; you can change permissions later.

### Remote Access — the recommended setup

![Example connection checklist; select the access level that fits your needs](images/current/mcp-ready.png)

**First, prepare Decenza:**

1. In **Settings → Connections → Network**, turn on **Enable Network**.
2. Open the **Tailscale sign-in link**. Sign in or create a Tailscale account and authorize this Decenza device.
3. Return to Decenza and open **Set up Tailscale Funnel (one-time)…**. Follow its instructions to enable HTTPS certificates and Funnel for the device. Wait for **Active — public Funnel URL ready**.
4. Open **Settings → AI → Connect AI Apps (MCP)**. Choose **Your AI app** and turn on **Enable Remote Access** in **Ready to connect**. Under **What AI apps can do**, choose **Look only**, **Ask before acting** or **Full control**.
5. Under **Connect it**, wait for **Link ready**, then **Copy link**. This is the **MCP connector link**, not the ordinary web-page address. Keep it private: the secret in the link grants access.

**Then add it to your AI app:**

- **Claude:** open **Customize → Connectors**. Choose **Add → Custom → Web** (some accounts say **Add custom connector**). Name it **Decenza**, paste the copied server URL and continue. Choose **No sign in**, then **Add** and **Connect**. Enable Decenza in the chat's connector menu. See [Claude's connector instructions](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities).
- **ChatGPT on the web:** open **Plugins → + → Add custom MCP server**. Name it **Decenza**, paste the link under **Connection**, and choose **No authentication**. Review the warning and create the plugin. Install/connect it, then type **@Decenza** in a new chat and select it. Account or workspace restrictions may prevent adding custom servers. See [OpenAI's setup instructions](https://developers.openai.com/api/docs/guides/custom-mcp-server).

**Check it works:** ask, “Use Decenza to tell me the machine's current state and active profile.” A reply with live machine details confirms the connection. Keep Decenza and its device online for later chats. If the link is not ready, return to the Tailscale status; if the AI cannot find Decenza, check that you enabled it in that chat.

**New connector link** cancels the old link immediately. After using it, replace the saved link in your AI app too.

![The private connection link and QR code are obscured here](images/current/mcp-link.png)

### Alternative: Claude Desktop on the same WiFi

For local access, enable **AI → Advanced → Local network MCP**. Open the setup page shown there and follow the generated instructions for your computer. Restart Claude Desktop afterward and ask for the machine's current state to check the connection.

Local MCP permits access from your network. Leave it off if you only use Remote Access.

### Access Levels

The main choices combine access and confirmation:

| Choice | What it means |
|---|---|
| Look only | Read machine state and shots; change nothing |
| Ask before acting | Also control the machine; a start request asks on the Decenza device |
| Full control | Also change profiles and settings without Decenza asking first |

For separate controls, open **Advanced… → Access and confirmation**:

| Level | Allows |
|---|---|
| Monitor Only | Read machine state, shots, profiles and settings |
| Control | Also control operations, scale and connections, and run backups |
| Full Automation | Also edit profiles/settings and perform broader data changes |

### Confirmation

These separate choices are under **Advanced… → Access and confirmation**.

| Choice | Behavior |
|---|---|
| None | Allowed commands run immediately |
| Dangerous Only | Machine starts ask on the device; profile/settings changes ask in chat |
| All Control | Also asks before wake, sleep, stop and skip-frame commands |

Device confirmation dialogs time out if unanswered. Routine actions such as taring and backups may run without another prompt. Your AI app may also ask permission. Keep these choices appropriate for who has the connector link.

### What the AI Can Do

Within its permissions, an AI can read live state and shot history, compare shots, manage recipes/bags/equipment, edit profiles, change settings and request machine operations. Sensitive settings such as API keys and passwords are excluded. Machines with an active GHC still require physical start buttons.

### Dialing In with Claude Desktop

Ask the connected AI to review your latest shot and suggest one change. Tell it the taste and ask it to record the result or apply the agreed adjustment. Your AI app's plan and usage limits apply.

### Discuss Shot

**Discuss** on a shot opens the AI app selected in **Settings → AI → Your AI app**. With MCP connected, the AI reads the shot directly; otherwise Decenza copies a summary to paste. Choose **None** to hide the button. A Discuss layout widget opens it for the most recent shot.

### Security and Limits

MCP is off until enabled. Access levels and machine-state checks are enforced by Decenza. Keep remote links private, and replace a link if it has been shared unintentionally. Remote MCP does not expose the browser interface unless **Remote Web Access** is also enabled.

## 15. Web Server (Remote Access)

### Enabling

Turn on **Settings → Connections → Network → Enable Network**. Open the HTTPS address shown there from another device on the same network; the default port is 8888.

The browser uses the same screens as the app. Settings changes affect the host app, while each browser keeps its own navigation and unfinished forms. File pickers use the device running the browser; downloads save there too. Copied links to saved shots, recipes and profiles reopen those records. The former HTML interface and its old bookmarks are no longer available; open the address shown in Settings to use the current interface.

### Remote Web Access

To use Decenza’s browser interface away from home:

1. Keep Decenza running on the device connected to the DE1. In **Settings → Connections → Network**, enable **Network**.
2. Use the Tailscale sign-in link and complete **Set up Tailscale Funnel**. Wait for **Active — public Funnel URL ready**; the [MCP setup steps](#remote-access--the-recommended-setup) explain this shared preparation.
3. Turn on **Remote Web Access**. Open its link on your phone/computer, or scan the QR code.
4. Check that Decenza’s Home screen opens. Use **Require authenticator code** if you want an extra sign-in code.

Keep the web link private: it grants access. **Rotate** replaces it and signs out browsers using the old one. The web link and MCP connector link are separate.

### Fullscreen and Home Screen

Use the fullscreen icon at the right of the header. On iPhone, use Safari's **Share → Add to Home Screen**, enable **Open as Web App**, then launch the icon. Turn off Portrait Orientation Lock for landscape. Fullscreen changes only that browser.

### HTTPS and authenticator login

The server uses HTTPS and redirects HTTP requests. A local connection may show a self-signed certificate warning; trust it only when you recognize your own Decenza device. The MCP setup guide supplies client certificate-trust steps when needed.

Enable **Require authenticator code** in **Settings → Connections → Network** for an additional sign-in code. If the device's network address changes, its certificate may be renewed.

## 16. Automation

### MQTT (Home Automation)

You need a running **MQTT broker**—the message service used by your home automation—and its address, port and login details.

1. Open **Settings → MQTT** and enter **Broker Host**, **Port** and any username/password.
2. If the broker uses encryption, enable **Encrypted connection (TLS)** and use its secure port. Paste its CA certificate, or tap **Load from file**, if required.
3. Enable MQTT and tap **Connect** if it is not already connected. Check that the connection status succeeds before continuing.
4. For Home Assistant 2024.11 or later, enable **Auto-Discovery** and tap **Publish Discovery Now**. Check Home Assistant’s MQTT integration for the Decenza device and its controls.
5. Adjust **Publish Interval** and **Retain Messages** if your automation needs different update behavior.

The integration provides state sensors, profile/recipe selectors and operation controls. With the default Base Topic, publish a profile name to `decenza/profile/set` to select it.

### Auto-Wake / Auto-Sleep

In **Settings → Screensaver → Auto-Wake**, select days, wake time and **Stay awake** duration, up to 12 hours. The stay-awake window overrides the normal idle timeout, including when the machine was switched on manually during that window. Outside it, the idle timeout applies. A Bengle keeps both itself, so they also work while the tablet is off.

For example, 7 AM plus eight hours keeps the machine awake until 3 PM. Reduce **Stay awake** if it stays hot longer than intended.

### Decenza Pocket (Companion App)

[Decenza Pocket](https://github.com/Kulitorum/DecenzaPocket/releases) puts Decenza, wake/sleep and a ready alert on your phone. It needs [Remote Web Access](#remote-web-access): in Pocket, scan the QR code shown there. Rotating the web link unpairs Pocket until you scan the new one.

## 17. Home Screen Widget

The iOS and Android widget shows machine state and temperature; larger sizes also show the most recent saved espresso. It is read-only: tap it to open Decenza.

### What it shows

The widget changes its temperature display with the machine state. **Disconnected** means the app has no DE1 connection. An **updated N min ago** message marks older data. Steam sessions and unsaved shots do not replace the last-shot summary.

### Adding the widget — iOS

Long-press the Home Screen, open the widget picker and search **Decenza**. Choose Small or Medium and add it. Open Decenza once after installation or an update so it can publish status. Requires iOS 18 or later.

### Adding the widget — Android

Long-press Home, choose **Widgets**, then drag **Decenza** onto the screen. Resize it for more detail. Open Decenza at least once on the current boot. Requires Android 9 or later.

### How updates work

Decenza must run and connect to the DE1 to supply status. Android updates promptly on state changes; iOS schedules widget refreshes and may briefly show older data. If it is stuck, open Decenza and check the machine connection.

## 18. Data Management

### History & Data Settings

Open **Settings → History & Data** for transfer, backup/restore, de1app import and shot-file export. Account and upload controls are in **Shot Upload**.

### Device-to-Device Transfer

1. Keep both devices open on the same network. On the **old/source** device, turn on **Settings → Connections → Network → Enable Network**.
2. On the **new/target** device, open **Settings → History & Data → Import from Another Device…**.
3. Search for and select the source device. Choose **Import All**, or select individual data types.
4. Start the import and wait for its completion message before closing either app. Check History and Profiles on the new device afterward.

You can transfer shots, profiles, settings, media and AI history across supported platforms. Keep a backup of the source until you have checked the new device.

**Import All** merges incoming data with existing data. **Replace All** replaces current data after you confirm; it cannot be undone. Custom strings for the selected language transfer when the source is up to date; use the language file export and import for older devices or other languages.

### Backup and Restore

![History and data settings](images/current/settings-data.png)

**Make a backup:**

1. Open **Settings → History & Data** and tap **Backup Now**.
2. Wait for the backup to finish. Select it in **Restore backup**, then tap **Save Backup to This Device** to keep a separate copy.
3. Check that the file downloaded to the device you are using. Keep a copy somewhere outside the Decenza device before reinstalling or changing devices. Set **Backup time** for daily backups.

**Restore a backup:** Use a `.zip` or `.dcbackup` archive. Standalone `.db` backups are no longer supported.

1. Open the same page. Select a dated backup and tap **Restore Backup**, or use **Restore Backup from This Device** to choose a saved file.
2. Choose the data to restore. Leave **Merge** on to keep existing shots and add missing ones; replacing removes current data in the selected categories.
3. Review the confirmation, start the restore and wait for the result. Open History to check the restored shots.

**Export Shots to File** writes Visualizer-format JSON copies to the history folder. Those are an archive, not the app's working database.

### Importing from the DE1 App

For profiles, open **Profiles → + → Tablet**. For shots, use **Settings → History & Data → Import from DE1 App** and select the de1app folder. Shot metadata is imported with the history.

### Recover Shots from Visualizer

1. Connect your account in **Settings → Shot Upload**, then find **Recover Shots from Visualizer**.
2. Choose **From** and **To** dates; both days are included.
3. Tap **Retrieve** and wait for the imported, skipped and failed counts. Open History to check the recovered shots.

Existing local shots are skipped. You can repeat a range to retry failures without duplicating them.

### Obsidian Integration

The repository's `obsidian-plugin/` connects to Decenza's local REST API to browse and embed shot data in an Obsidian vault.

## 19. Settings Reference

Use the magnifier before the tabs to search by name or purpose—for example, **weight-timed steaming**. Results open the control’s destination, including controls outside Settings. Before you type, recent results make it easy to return to a control.

### Connections

Connect the DE1, scales and refractometers; manage network access and view connection logs. **Keep scale connected when DE1 sleeps** controls whether the scale stays connected during sleep. With a Half Decent Scale, its WakeOnWeight mode can wake it when you place a cup on it.

### Machine

![Machine settings](images/current/settings-machine.png)

Configure steam-heater behavior, water-level display and refill warning, temperature units, review timeout, theme mode and screen zoom. Desktop builds also offer Simulation Mode.

**USB Charger** controls the DE1's front USB power port. Smart Charging applies only to a tablet powered from that port. **Show temperatures in Fahrenheit** changes display and entry units throughout the app.

**Shot Map** shares approximate shot locations when enabled. Use **Manual city** to place the marker without GPS; **Test** previews it.

On a Bengle, **Cup Warmer** heats the plate on top and can start before Auto-Wake, so that the cups are warm by then. **Lights** sets the colours of the front and rear lights, awake and asleep.

### Maintenance

Open **Settings → Machine → Maintenance** for **Descaling Wizard** or **Transport Mode**. Follow the wizard's preparation, cooling and rinse steps. Transport Mode drains water for storage or shipping; pull the tank forward when prompted.

A Bengle may ask for a **Piston Purge**, for example after transport, and makes no drinks until it is done. Fill the tank, empty the drip tray, open it here and press **Start**.

In these workflows, **Back** leaves the page without ending the operation. Use its **Finish**, **Cancel**, **Done** or **Stop** control as shown.

### Calibration

![Calibration settings](images/current/settings-calibration.png)

| Control | Purpose |
|---|---|
| Auto calibration | Learn flow calibration from qualifying scale-measured shots |
| Weight Stop Timing | View/reset adaptive weight-stop learning |
| Heater Calibration | Configure steam warm-up and nominal heater voltage |
| Sensor Calibration | Compare pressure/temperature with an external instrument |
| Enable virtual scale | Estimate weight from DE1 flow without a Bluetooth scale |
| Prefer weight over volume | Ignore volume stopping when a Bluetooth scale is paired |
| Steam Health | View drift and reset the clean-machine baseline |

### The other tabs

| Tab | Main controls |
|---|---|
| History & Data | Transfer, backups, restore and imports |
| Themes | Colors, presets and advanced appearance |
| Layout | Home zones, widgets and Library |
| Screensaver | Display, dimming, media and Auto-Wake |
| Shot Upload | Visualizer/Decent accounts, upload and recovery |
| AI | Provider, model and external AI connections |
| MQTT | Broker and Home Assistant integration |
| Lang & Access | Language, translations and spoken feedback |

### Debug

**Save log ZIP** exports diagnostics. **Troubleshooting data → Download latest backup** saves the latest backup to your current device; create a fresh one in **History & Data** if needed. The same card offers **Save shot database** and **Show memory usage**. The AI conversation archive opens saved chats for download; **Get Help** saves the selected chat and opens a GitHub issue to attach it to. For an Android **debug build**, **Upload & Install APK** installs a selected APK after confirmation.

**Retranslate selected language** refreshes all of that language with your AI provider, including manual edits. Review the result before submitting it to the community.

### About

Check app version, build and platform here. **Check Now** looks for updates; **Include beta versions** opts into prereleases. **DE1 Firmware → Manage** opens the firmware manager.

### DE1 Firmware Updates

Open **Settings → About → DE1 Firmware → Manage** to choose stable or early-access firmware; downgrades are also supported. Decent withdrew firmware 1363, so a machine on it is offered an update, even though the current builds have lower numbers. Firmware is bundled with Decenza and transferred over Bluetooth. Below the bar, you can see the percentage and estimated upload time remaining (verification follows). Other Bluetooth devices disconnect temporarily and reconnect afterward. Keep the machine powered and connected until the process finishes, then power-cycle when asked.

### Language

Select a language in **Lang & Access**. **Export JSON** saves that language; **Import JSON** merges matching-language translations. Select the intended language first.

### Accessibility

**Lang & Access** contains spoken feedback, phase announcements and extraction tick sounds. See [Accessibility](#21-accessibility) for gestures and text sizing.

## 20. Themes and Language

### Changing the Theme

1. Open **Settings → Themes**. Choose a color role, then change it with a hex value or sliders; the app updates immediately.
2. Use **+ Save** to keep the result as a named preset. **Default Dark / Default Light** restores a built-in theme, and **Random Theme** makes a new palette.
3. Open **Advanced theme controls** for font sizes and CRT effects. For a background image or pattern, use **Settings → Machine → Theme Mode → Background** instead.

Presets remember glass chrome and background choices. **Settings → Layout → Library** holds saved themes and community entries. Personal background images must be transferred separately.

### Glass Chrome

**Settings → Machine → Theme Mode → Glass chrome** softens bars and controls. With an image or last-shot background, cards become translucent automatically. The setting works across light and dark themes.

### Backgrounds

Open **Settings → Machine → Theme Mode → Background**. Choose a color, pattern, image or last-shot chart, check the preview and **Apply**. **None** returns to the theme background.

Color backgrounds adjust text and card colors for readability. Images include your uploads and downloaded screensaver images. Last-shot backgrounds update after espresso; graph pages use a plain background to avoid overlapping charts.

### Language and Accessibility

Choose a language in **Settings → Lang & Access**; changes apply immediately. **Browse & Customize Strings** edits individual translations. Missing translations fall back to English, with an option to fill gaps using your AI provider. Use **Submit to Community** on this tab to share your changes.

English (US) keeps your existing English customizations. When a language has no community translation yet, choose **AI Translate** to fill its missing strings with your configured AI provider. Review the results before using **Submit to Community**; translation uploads must be enabled in Debug settings.

Spoken feedback is configured on the same tab. See [Accessibility](#21-accessibility).

## 21. Accessibility

### TalkBack (Android) and VoiceOver (iOS)

![Language and accessibility settings](images/current/settings-accessibility.png)

Use your screen reader's standard gestures: select a control to hear it and double-tap to activate it. Swipe between controls as usual. In **Settings → Lang & Access**, configure spoken values, phase announcements and extraction tick sounds.

### Font Scaling

Open **Settings → Machine → Screen Zoom** to configure zoom by screen. Navigate to the screen and use the floating control to adjust it.

### Font Sizes

Use **Settings → Themes → Advanced theme controls → Font sizes** for headings, body text, labels, captions, small print, readouts and the timer. **Reset font sizes** restores their defaults without changing theme colors. If text is clipped or overlapping, try resetting sizes and zoom.

## 22. Troubleshooting

See the [[FAQ]] for common operating problems and [[Installation]] for installation issues. For Bluetooth trouble, first close the de1app completely and check Android permissions and battery optimization.

### Getting Debug Logs

![Debug settings](images/current/settings-debug.png)

| Problem | What to export |
|---|---|
| App or connection | **Settings → Debug → Diagnostic log → Save log ZIP** |
| One shot | **History → shot → Download Shot Data (JSON)** |
| Recorded profile | **Download Recorded Profile (JSON)** on that shot |
| AI conversation | **Settings → Debug → AI conversation archive → Browse saved AI conversations** |
| Shot database | **Settings → Debug → Troubleshooting data → Save shot database** |
| Latest backup | **Settings → Debug → Troubleshooting data → Download latest backup** |

Shot pages also offer **View Shot Debug Log → Download Debug Log** in Advanced mode. Browser downloads save on the device running the browser. AI archives can include messages and the system prompt; review them before sharing.

### Submitting Bug Reports

Open a [GitHub issue](https://github.com/Kulitorum/Decenza/issues) with the app version, device/OS, steps to reproduce and relevant log or shot export. Add a screenshot when it helps show the problem. For questions, use the [Decent Diaspora community](https://3.basecamp.com/3671212/buckets/7351439/messages/9472074660).

## Appendix A: Keyboard Shortcuts

For desktop (Windows, macOS, Linux) or users with Bluetooth/USB keyboards attached to a tablet:

| Key | Action |
|-----|--------|
| **E** | Start Espresso |
| **S** | Start Steam |
| **W** | Start Hot Water |
| **F** | Start Flush |
| **Space** | Stop current operation / Go to Idle |
| **P** | Sleep machine |
| **← / →** | Shot review: newer / older shot |

---

## Appendix B: Glossary

| Term | Definition |
|------|------------|
| **BLE** | Bluetooth Low Energy — wireless protocol used by the DE1 and scales |
| **D-Flow** | Profile type: flow-driven extraction with pressure limit |
| **A-Flow** | Profile type: hybrid pressure-then-flow extraction |
| **SAW** | Stop-At-Weight — stops early to allow for drips into the target yield |
| **SAV** | Stop-At-Volume — stops the shot when DE1 flow sensor reaches target volume |
| **GHC** | Group Head Controller — the physical buttons on the DE1 machine |
| **Headless** | A DE1 without a GHC; the app or web server provides all control |
| **DYE** | Describe Your Espresso — metadata standard (bean, grinder, tasting notes) |
| **MQTT** | Message Queuing Telemetry Transport — IoT/home-automation protocol |
| **MCP** | Model Context Protocol — standard for AI agents to interact with tools |
| **Visualizer.coffee** | Community website for sharing and analyzing espresso shot data |
| **Frame** | One extraction step; a profile can have multiple frames run sequentially |
| **Recipe Profile** | A profile created in a visual editor (D-Flow, A-Flow, Pressure, Flow) |
| **Auto-Favorites** | Dynamic pill row populated from recent bean+profile combinations in history |
| **UGS** | Universal Grind Setting — a 0–8 ranking of profiles by grind, used for [grind calibration](#grind-calibration-ugs) |

---

## Appendix C: Supported Scales

The app includes drivers for these scale families and models:

- Decent Scale
- Skale (v1 and v2)
- Acaia Lunar / Pearl / Pyxis
- Felicita Bluetooth scales
- Eureka Precisa
- Bookoo Themis
- SmartChef
- Atom Heart Éclair
- Difluid Microbalance and Microbalance Ti
- Hiroia Jimmy
- Solo Barista
- Timemore
- Varia Aku
- Half Decent Scale
- Bengle built-in scale

Support depends on the model and Bluetooth protocol; a brand name does not guarantee every model works. Check [GitHub issues](https://github.com/Kulitorum/Decenza/issues) for an unlisted scale.

---

## Appendix D: File Locations (Advanced)

Use **Settings → History & Data** to export or back up your data. Use **Settings → Debug** for logs. These controls work in the browser too, saving files to the device you are using.

The shot database is `shots.db`; profiles are JSON files in the app’s profiles folder. Preferences use the platform’s settings store, so there is no universal `settings.json` path. Prefer the built-in export tools, especially on Android and iOS where direct access is restricted.

## Appendix E: Settings and Options

Use the magnifier in Settings to find any control below. The app and browser share settings; files are chosen from or downloaded to the device you are using. Most switches and completed field edits apply immediately; dialogs with Save/Apply keep a draft until you use that button. Controls appear only when their device, platform or feature is available. A disabled button usually needs a connection, account or completed prerequisite shown beside it.

### Connections options

| Card / controls | What to do and what changes |
|---|---|
| **Network — Enable Network, web address** | Turn the network server on, then open the displayed HTTPS address from another device on your network. Turning it off ends network access. |
| **Require authenticator code; Set up / Remove authenticator** | Set up an authenticator, scan its setup code and enter the requested verification code. Enable the requirement to protect browser sign-in. Removing the setup also signs out existing web sessions. |
| **Remote Web Access** | Enable it after Tailscale setup to reach the browser interface away from home. Open or copy the generated link; keep it private. **Rotate** replaces the link and signs out browsers using the old one. |
| **Tailscale sign-in / Copy login URL / Funnel setup / Sign out** | Open or copy the login link and authorize this Decenza device in your Tailscale account. Follow Funnel setup for public HTTPS access. Sign out clears this device’s Tailscale identity; sign in again to reconnect. |
| **Machine — discovered machines, connection status, USB connection** | Turn Bluetooth on, scan, then select your DE1. USB-capable platforms also let you enable scans for USB-connected devices or disconnect the active USB connection. |
| **Machine and USB logs** | Read connection events when pairing fails. Clearing a view leaves the saved diagnostic log intact. |
| **Scales / Refractometer — Scan for Devices, Known Devices, Available Devices** | Turn on the accessory, scan and select it. Known devices are remembered for reconnection; **Forget** removes the selected scale or refractometer from that saved list. |
| **Update Half Decent Scale** | Appears for a connected compatible scale with an eligible update. Read the notes, request the update and keep the scale powered within WiFi range until it restarts. |
| **Refractometer Check / Update** | For a DiFluid R2 or RS Extract. Sign in to DiFluid once, then update over 2.4 GHz WiFi. |
| **Refractometer Auto Test** | On a supported R2, enable sample-triggered measurements instead of pressing Read TDS each time. The choice is stored on the refractometer. |
| **Scale connection alerts; Keep scale connected when DE1 sleeps** | Choose whether a lost scale raises a popup and whether to retain the connection during machine sleep. Turning retention off lets battery scales sleep. |
| **Tare scale to zero; Add a WiFi scale by IP address or name** | Tare an unloaded scale before weighing. For a supported WiFi scale not discovered automatically, enter its address or network name in the add dialog. |
| **PORTAL device** | Select the discovered sensor to pair it. Its panel shows connection/readings and lets you forget it. Raw EC has unverified units. |
| **Bluetooth scale log / Share Log** | Read scale, refractometer and PORTAL connection events. Share Log exports the full diagnostic log, rather than just the visible panel. |

### Machine options

| Card / controls | What to do and what changes |
|---|---|
| **Battery Charging — USB Charger** | Controls the DE1’s front USB power port. Leave it off when the device is powered elsewhere. |
| **Smart Charging Mode** | With USB charging enabled, choose **Off** for continuous charging, **On** for the 55–65% band, or **Night** for 90–95%. These control a tablet charged by the DE1. |
| **Steam Heater — Keep warm when idle; Let the recipe decide** | Choose continuous preheating or recipe-led heating. [Steam Heater Management](#steam-heater-management) shows how the switches combine. |
| **Auto flush duration; Two-tap to stop steaming** | Set the delayed wand purge, or separate manual stop and purge into two presses. Remove the pitcher before purging. |
| **Shot Map — Enable, Location access, Manual city, Test** | Enable sharing to the community map. Grant location access when needed, or enter a city instead. Test previews the approximate location to be shared. |
| **Maintenance — Descaling Wizard, Transport Mode** | Open the required workflow and follow its preparation and completion prompts. Back leaves the page; use the workflow’s Stop/Cancel/Finish control to end it. |
| **Theme Mode — Follow system theme; Dark / Light theme** | Follow the device’s appearance or choose the dark and light variants to use. |
| **Glass chrome; Background** | Enable softer/translucent controls. Open Background to preview a color, pattern, image or last-shot chart and Apply it. |
| **Extraction View** | Choose Shot Chart or Cup Fill as the extraction display. The extraction page can switch views too. |
| **Shot Review Timer; Edit After Shot; Clear Notes on Start** | Set the return-to-Home delay, whether review opens after extraction, and whether the next shot starts with empty notes. |
| **Screen Zoom — Configure zoom per screen** | Enable the floating zoom control, visit the screen to resize and adjust it there. Different screens keep separate zoom values. |
| **Launcher Mode — Use as Home Screen** *(Android)* | Enable Decenza as a Home-screen launcher and complete Android’s default-launcher selection if requested. |
| **Water Level — Show in milliliters** | Switch the tank readout between height-based and volume display. Refill-kit machines show supply status appropriate to that setup. |
| **Temperature unit — Fahrenheit** | Change both displayed and entered temperatures. Stored shot temperatures remain in Celsius. |
| **Water Refill Threshold** | Set the tank level at which a refill warning appears. |
| **Refill Kit — Auto / Off / On** | Normally leave Auto to detect the refill kit. Off/On override detection for your setup. |
| **Simulation Mode** *(builds with simulator)* | Use the app without a physical DE1. Turn it off before trying to operate your real machine. Mobile release builds do not include it. |

### Calibration options

| Card / controls | What to do and what changes |
|---|---|
| **Flow Calibration — Auto calibration** | Turn on learning from scale-measured shots. Updates use qualifying shots; not every shot changes the factor. |
| **Reset auto calibration for current profile; Open Flow Calibration** | Reset the active profile’s factor, or open manual calibration. Follow its measurement steps, then Save; Back discards the manual draft. |
| **Weight Stop Timing — Reset profile / Reset all** | View the learned stop lead time. Reset profile clears that profile’s learning across every basket; Reset all clears all learned timing. New qualifying shots teach it again. |
| **Heater Calibration** | Open steam warm-up controls. Change nominal heater voltage only when the detected value is wrong; follow the calibration page’s prompts. |
| **Sensor Calibration** | Use the pressure or temperature workflow with a suitable external gauge or thermometer. Enter the instrument reading and follow the test/recheck prompts. |
| **Built-in Scale Calibration** *(Bengle)* | Calibrate the machine's own scale in three steps. You need a weight you know exactly. |
| **Virtual Scale — Enable virtual scale** | Estimate cup weight from machine flow when no Bluetooth scale is connected. It cannot match a good physical scale’s accuracy. |
| **Prefer weight over volume** | With a Bluetooth scale paired, ignore volume stopping and use weight stopping. Turn off to let either enabled limit stop the shot. |
| **Steam Health — Reset Baseline** | Review performance drift. Reset after cleaning/descaling so future comparisons use the clean-machine baseline. |

### History and data options

| Card / controls | What to do and what changes |
|---|---|
| **Shot History — Open Shot History** | Opens the list for searching, editing and comparing saved shots. |
| **Import from DE1 app / ZIP / folder; Overwrite existing** | Choose the available source and review the import. Leave Overwrite off to retain existing records; enable it only when replacing matching imports is intended. Cancel import stops an active import. Cancel folder selection releases a picker that did not finish. |
| **Import from Another Device…** | On the source enable Network. On the destination open this control, find/select the source and choose which data to import. |
| **Daily Backup — Backup time** | Set the daily time. On Android, use Grant permission if the card says storage permission is missing. |
| **Backup Now; Restore backup selector** | Create a backup immediately, then select the dated entry you want to save or restore. |
| **Save Backup to This Device; Cancel saving** | Download the selected backup to your current computer/phone. Cancel stops that save operation. Keep a separate copy before reinstalling. |
| **Restore Backup / Restore Backup from This Device** | Restore a selected host backup or choose a file from the current device. Review data types and merge/replace choices before confirming. Replacement deletes the current data in the selected categories. |
| **Your Data — Factory Reset** | Permanently resets app settings and data after confirmation. Existing backup files are retained; make and download a current backup first if you want to recover your setup. |
| **Export Shots to File** | Enable JSON copies of shots in the history folder for your own archive. Decenza continues to use its database, rather than reading those copies back. |

### Theme options

| Card / controls | What to do and what changes |
|---|---|
| **Theme tools; Advanced theme controls** | Open font sizing, CRT appearance and reset controls. Choose Reset font sizes when only text sizing needs restoring; a theme reset also changes colors. |
| **Theme Colors** | Select the color role you want to change before using the editor. |
| **Hex value / Copy / Paste / Color picker** | Enter a hex color, use sliders, copy the selected color or paste a saved one. The current screen shows the result. |
| **Retry color change / Discard unfinished change** | If a color save fails or conflicts with another window, retry it or discard the pending edit before continuing. |
| **Save Theme; Preset themes; Random Theme** | Save a named preset, apply an existing one, or generate a random palette. Presets retain supported appearance choices; your personal images are separate files. |

### Layout options

| Control | What to do and what changes |
|---|---|
| **Home Screen Layout; Reset to Default** | Select a zone to edit, or restore the default layout after confirmation. |
| **Status Bar (All Pages)** | Add compact readouts shown throughout the app. |
| **Top Bar Left / Right; Center Top / Action Buttons / Info** | Arrange Home’s upper areas, main buttons and information widgets. |
| **Lower Mid Bar; Bottom Bar Left / Right** | Place a brew-readout strip or bottom navigation/actions. The lower-mid area occupies no space when empty. |
| **Widget library** | Save and apply individual widgets, zones, layouts or themes. Select the destination zone before applying a widget or zone. |

For adding/reordering widgets, options, gestures and drafts, see [Layout Editor](#11-layout-editor). Widget-specific choices are listed in the following options appendix.

### Screensaver options

| Card / controls | What to do and what changes |
|---|---|
| **Screen — Sleep after / Auto-Sleep** | Set idle minutes before machine sleep/screensaver behavior; 0 means Never. A scheduled stay-awake window can override it. |
| **Screensaver — Dim after / Dim amount** | Choose when the screensaver dims and how much. These controls apply when a screensaver is enabled. |
| **Auto-Wake — day selector, enable day, hour/minute** | Select a day, enable its schedule, then set its wake time. Repeat for each day you want. |
| **Stay awake after auto-wake; duration** | Enable and set the period that overrides normal idle sleep after the scheduled wake time. |
| **Video Category; Refresh categories** | In Videos & Images mode, choose the collection to show. Refresh reloads available categories. |
| **Info overlay; Link button label / URL** | Choose which information appears on the screensaver. Enable its link button, then enter the displayed label and destination URL. |
| **Screensaver type** | Choose Turn Screen Off, Videos & Images, 3D Pipes, Flip Clock, Strange Attractors or Shot Map. Only settings for the chosen type appear. |
| **Pipes speed / Camera rotation** | Change the pipe animation and camera motion in 3D Pipes. |
| **3D perspective** | Change the Flip Clock’s perspective effect. |
| **Shot Map — Shape / Texture** | Choose Flat or Globe where 3D rendering is available; choose Dark, Bright or Satellite map texture. |
| **Shot Map — Profiles / Day-Night** | Show profile information and the daylight/night boundary on the map. |
| **Cache Videos; cache/status readouts** | Decide whether to retain downloaded videos. Category, video count and cache usage show what is available locally. |
| **Show Date** *(personal media)* | Overlay date information when showing your own images/videos. |
| **Upload Media / Cancel upload** | Choose one or more files from your current device, up to 500 MB each. Cancel stops an active transfer. |
| **Manage my media** | List your uploaded files and delete one; tap Delete twice to confirm. |
| **Refresh videos; Clear personal media** | Refresh collection media, or delete uploaded personal media after confirmation. Clearing personal media removes those uploaded files. |

### Shot Upload options

| Card / controls | What to do and what changes |
|---|---|
| **Visualizer login / Sign up** | Enter account credentials and test the connection. Sign up opens Visualizer in your browser if you need an account. |
| **Visualizer — Upload missing shots** | Open the missing-shot uploader to send local shots not already uploaded. Review its selection before starting. |
| **Recovery start/end dates; Retrieve** | Select an inclusive date range to retrieve missing history from Visualizer. Existing local shots are skipped. |
| **Decent Account login / View my shots** | Connect your decentespresso.com account, then open its shot page in a browser to check uploads. |
| **Decent Account — Upload missing shots** | Send past local shots missing from that connected account. This is separate from Visualizer’s missing-shot upload. |
| **Auto-upload shots** | Send qualifying new shots automatically to connected upload accounts. |
| **Auto-update shots** | Synchronize supported later edits. Visualizer edits can return to Decenza; unsynced local edits are preserved. |
| **Minimum upload duration** | Skip aborted/short shots below the selected time. |
| **Community suggestions — Search the community / Minimum enjoyment** | Enable matching community-shot suggestions and set the minimum rating they must meet. |

### AI options

| Card / controls | What to do and what changes |
|---|---|
| **AI Advisor Config — Provider / API key / Get key / Clear key** | Select the service, obtain API access using its link, and enter the key. Clear removes the stored key for that provider. Chat subscriptions do not automatically include API access. |
| **AI model** | Choose a currently offered model and check the displayed cost estimate. |
| **Ollama endpoint / model / Refresh models** | Enter the address of your running Ollama server, refresh its model list and select an installed model. |
| **Test Connection; Continue Chat** | Test the selected service configuration, then open the conversation. |
| **Advanced endpoint** | For a compatible OpenAI/Anthropic server, enter its endpoint and Save. Cancel keeps the previous endpoint. |
| **Ask how it tasted** | Show the Taste/Body/Overall prompt before discussing an unrated shot. |
| **Connect AI Apps — Your AI app** | Select the destination for Discuss. Choose None to hide it or Custom URL to supply your own destination. |
| **Custom discuss-shot URL; Claude session URL / Clear** | Supply the requested URL for that integration. A Claude remote-control session uses the URL from its setup instructions; Clear removes the saved session URL. |
| **Ready to connect — Network, local MCP, remote access, Tailscale, own URL** | Use the checklist buttons to open missing prerequisites. Enable the required access route; a custom tunnel needs your own URL in Advanced. |
| **What AI apps can do** | Choose Look only, Ask before acting or Full control. These set permissions and confirmation together; review them before sharing a connector link. |
| **Connect it — copy link / Open Claude or ChatGPT setup** | Copy the connector link and follow the numbered instructions for your chosen AI app. Its open button takes you to that app’s connection settings. |
| **New connector link / Rotate** | Replace the remote MCP link and invalidate the old one. It is separate from the Remote Web Access link. |
| **Advanced AI app options** | Set access and confirmation separately, choose Tailscale or your own URL, and configure local-network MCP. See [MCP setup](#14-mcp-server-ai-agent-control) before granting control. |

### MQTT options

| Card / controls | What to do and what changes |
|---|---|
| **Enable MQTT; Broker Host / Port** | Enter your broker’s address and listening port, enable MQTT, then Connect. |
| **Encrypted connection (TLS); CA certificate / Load from file / Clear** | Use TLS with the broker’s secure port. Paste or load a required CA certificate for a private/self-signed broker; Clear removes the stored CA. |
| **Username / Password / Clear password** | Enter broker credentials when required. Clear removes the saved password. Re-enter the saved password when asked before changing broker details. |
| **Base Topic / Client ID** | Match the topic prefix used by your automations and give the MQTT connection its client identity. |
| **New device ID** | Give a restored second Decenza installation a distinct Home Assistant identity so it does not take over the original device’s entities. |
| **Connect / Disconnect** | Start or end the broker connection; status shows the result. |
| **Publishing — Publish Interval / Retain Messages** | Set telemetry frequency and whether the broker keeps the latest values for new subscribers. |
| **Auto-Discovery / Publish Discovery** | Enable Home Assistant entity discovery or publish the discovery definitions immediately. |

### Language and accessibility options

| Card / controls | What to do and what changes |
|---|---|
| **Languages — select / Add / Delete** | Choose the UI language, add one for translation, or delete the selected language and its translations after confirmation. English cannot be deleted. |
| **Update translations** | Retrieve available community translations. Check progress and retry messages if the connection fails. |
| **Browse & customize strings** | Find a phrase, edit its translation and finish the edit to save it. |
| **Import / Export JSON; Cancel transfer** | Export the selected language or merge a matching-language JSON file. Cancel stops an active file transfer. |
| **Submit to Community** | Upload your translation contribution when submission is available. Review your edits first. |
| **Enable Accessibility / Voice Announcements** | Enable Decenza’s screen-reader/audio support and spoken shot progress. Use the device’s TalkBack or VoiceOver settings for its system screen reader. |
| **Frame Tick Sound / Tick sound / Tick volume** | Enable a sound at profile-frame transitions, choose its sound and set volume. |
| **Enable During Extraction** | Turn live spoken extraction updates on or off. |
| **Announcement mode / Update Interval** | Choose Time + Milestones, Timed Updates or Weight Milestones. Set the timed interval when using timed updates. |

### About options

| Card / controls | What to do and what changes |
|---|---|
| **Current Version / build / Manual / Support This Project** | Check the installed build, open this manual or visit the project’s support page. |
| **Auto-check for updates / Include beta versions** | Choose automatic checks and whether prereleases should be offered. iOS app updates remain in the App Store. |
| **DE1 Firmware — Manage** | Open the firmware manager to check installed/available firmware, choose a channel and follow update/downgrade prompts. |
| **Release Notes — Check Now / Download & Install** | Check app and supported scale-firmware updates, then install an offered app update where the platform supports it. |
| **Open GitHub release / What’s New** | Open the release’s download page or read its change notes before installing. |

### Debug and developer options

| Card / controls | What to do and what changes |
|---|---|
| **Diagnostic log — Save log file / Save log ZIP / Cancel** | Save readable diagnostic text or a support ZIP. Cancel stops an active download. Review logs before sharing them. |
| **Troubleshooting data — Download latest backup / Save shot database / Show memory usage** | Download the newest available backup to your current computer/phone, save a ZIP copy of the current shot database, or view memory usage. If no backup is available, create one in History & Data. |
| **AI conversation archive** | Browse saved conversations and export selected text or JSON without replacing your active chat. **Get Help** saves the selected chat and opens a GitHub issue. |
| **Local APK installation** *(Android debug host only)* | Choose **Upload & Install APK**, select the APK and confirm the host installation. Not offered by ordinary release builds. |
| **Window resolution** *(Windows debug builds)* | Choose a window-size preset: Decent Tablet, 7-inch/10-inch Tablet, iPad 10.2-inch, iPad Pro 11-inch/12.9-inch, Desktop HD or Desktop Full HD. |
| **Simulation Toggles** *(debug builds)* | Test a headless machine, hide the GHC simulator window or enable a simulated scale. The scale toggle appears while machine simulation is on. |
| **Profile Converter; Overwrite existing profiles** *(debug builds)* | Choose source DE1 profiles and convert them to native format. Leave Overwrite off to keep existing converted files; enable it only when replacing them is intended. |
| **Shot Database — Import and merge / Import and replace** *(debug builds)* | Choose another database. Merge adds shots; Replace overwrites the current data. Back up first and review the confirmation before replacement. |
| **Translation Developer Tools — Enable upload / Translate and upload all languages** *(debug builds)* | Enable community submission or run bulk translation/upload. Bulk translation uses configured AI access; review its scope before starting. |

### Profile auto-load option

This search result opens **Profiles**, rather than a Settings tab. On a favorite profile choose **⋮ → Set Auto-Load**, then set its idle-revert minutes in the status strip. It also loads at startup and wake; 0 disables only idle reversion. Clear it from the strip to stop auto-loading. Pinning a recipe replaces the profile choice.


## Appendix F: Editors, Presets and Widget Options

These controls appear in the page or editor for the item you are changing. For everyday tasks, start with the relevant chapter above. In an editor, **Save As** makes a copy; **Save** updates an editable item. **Use Unsaved** tries profile edits without saving them. If a save fails, keep the window open and correct the problem before trying again.

### Brew Settings and the recipe wizard

| Option | What to do / what it changes |
|---|---|
| Profile, Beans, Equipment | Choose the extraction, physical bag and gear for the next brew. Changing an ingredient specified by the active recipe deactivates it. |
| Recipe | With a recipe active, switch the whole drink instead of choosing those components separately. |
| Temp Delta | Raise or lower all profile temperatures by this amount. It is an offset, not the final brew temperature. |
| Dose | Enter grams of dry coffee. **Get from scale** reads the scale. |
| Dose cup / Weigh / bell | Store the empty cup's weight for automatic dose capture; 0 turns it off. The bell controls the capture sound. |
| Ratio / Stop at | Edit one to choose a ratio-based or fixed-weight target. The other is calculated. |
| Update Recipe / Update Bag | Save a yield to the recipe or bag shown. Update Recipe can also save temperature. |
| Update Profile | Save the temperature to the shared profile when no recipe is active. Other recipes using that profile may be affected. |
| Grind / RPM | Record the grinder setting and, where supported, its speed. **Done** accepts; **Cancel** discards. |
| Clear / Cancel / OK | Restore baseline values, abandon the dialog's edits, or apply them to the next brew. Changes can write through to the active bag or recipe; they are not a substitute for cloning a recipe before experimenting. |
| Drink type | In the recipe wizard, choose espresso, filter, a milk/water drink, or tea; this determines which steps appear. |
| Milk / Hot water | Add or remove those parts on Summary. Choose a pitcher or vessel; water goes before or after espresso as shown. A drink with both uses water first. |
| Name / Save | Give the recipe a distinct name and save it; saving does not start the machine. |

### Pressure and Flow profile editors

Use **Profiles → ⋮ → Edit Profile**. Copy a built-in profile before changing it. A phase is one part of the shot, such as wetting the coffee or pouring. Time is in seconds, pressure in bar, flow in milliliters per second, and weight in grams.

| Control | Meaning |
|---|---|
| Dose | Suggested dry-coffee amount; a recipe or bag can take priority. |
| Preinfusion: Max duration, Flow rate, Exit pressure | How long to wet the coffee, the water speed, and the pressure that ends that phase sooner. |
| Hold: Time, Pressure or Flow | How long to hold the main extraction target, and its value. |
| Flow limit / Pressure limit | Cap the other measurement while controlling pressure or flow. |
| Decline: Time, end Pressure or Flow | How long to move toward the final extraction target. |
| Temperature | Set the temperatures for the start, preinfusion, hold and decline phases. |
| Stop at weight | The profile's overall cup-weight target. Check Brew Settings for a recipe or bag override. |
| Profile title / beverage type / notes | Identify the profile and describe when to use it. |

### D-Flow and A-Flow profile editors

These editors show the phases on a graph. The labels and extra fields vary with the profile type.

| Control | Meaning |
|---|---|
| Dose | Suggested dry-coffee amount. The ratio beside it is calculated from dose and target weight. |
| Infuse: Temp / Pressure | Temperature and pressure while the puck is being wetted. |
| Infuse: Time / Volume / Weight | Advance when the first enabled limit is reached. |
| Pour: Temp / Flow / Pressure | Pour temperature, requested flow and pressure limit. |
| Pour: Time | The A-Flow pressure ramp-up duration. |
| Stop at weight / Stop at volume | Overall stop targets. Volume is offered for D-Flow; weight is available for both. |
| Ramp Down | A-Flow option adding a declining pressure phase. |
| Flow Up | A-Flow option using a rising flow ramp rather than a flat extraction. |
| 2nd Fill | A-Flow option adding another fill phase. |

### Advanced profile editor

Select a frame on the graph or frame list. A frame is one machine instruction; **Add**, **Copy** and **Delete** change the sequence. Reorder frames to change when they run.

| Control | Meaning |
|---|---|
| Frame name | Label for this step. |
| Temperature / Sensor: Coffee or Water | Target and the temperature sensor used to control it. Coffee targets basket temperature; Water targets mixed-water temperature. |
| Goal: Pressure or Flow | Which measurement the machine controls, and the requested value. |
| Transition: Fast or Smooth | Change to the new target quickly or ramp toward it. |
| Maximum: duration / volume / weight | End this step at the enabled limit; these are frame limits, not the overall shot target. A displayed **off** disables that limit. |
| Flow limit / Pressure limit | Cap flow in a pressure step or pressure in a flow step. |
| Move on if… / Exit type / Value | Enable an early exit when pressure or flow goes over/under the chosen threshold. |
| Popup message | Text displayed during that frame. |
| Name / description / beverage type | Profile identity, explanation and drink category. |
| Settings: global temperature | Shift all frame temperatures together, preserving their differences. |
| Settings: Recommended dose | Enable and set the profile's suggested coffee dose. |
| Limits: Preheat tank | Requested tank-preheat temperature. |
| Limits: Preinfusion ends after step | Choose the last preinfusion step, separating preinfusion from the pour. |
| Limits: Stop at volume / weight | Overall targets. Volume stopping uses the pour after preinfusion. Check **Prefer weight over volume** if a scale is paired. |
| Limits: Flow range limit / Pressure range limit | Fine-tune how the opposite measurement is limited. Leave the profile's existing values unless you know the change you need. |

### Pitcher, vessel and flush presets

| Page / option | Meaning |
|---|---|
| All preset rows: + / hold or double-click / drag | Add a named preset, edit its name or delete where offered, and change its order. |
| Steam: Duration / Steam Flow / Temperature | Fixed stop time, steaming strength and boiler temperature. |
| Steam: Empty pitcher weight / Tare / Weigh / Clear | Weigh and save the empty pitcher once. **Clear** removes its saved weight; **Tare** zeros the scale if you need it for another task. |
| Steam: weight timing / Steam rate / Use last steam | Enable milk-based timing; set the selected pitcher's seconds per gram by hand or learn it from its last weighed steam. |
| Steam: coaching banner / spoken cues | Independent on-screen and spoken help during milk-timed steaming. |
| Hot Water: Weight or Volume / Temperature / Flow Rate | How much to dispense, how hot and how fast. Weight mode uses the scale. |
| Flush: Duration / Flow Rate | How long and how fast to flush. |
| Live time/weight adjustment buttons | Change the running operation's target without rewriting the preset. |

### Shot review and graph options

| Control | Meaning |
|---|---|
| Rating / Taste / Body / Notes | Record enjoyment and what you tasted. These help later comparisons and AI advice. |
| Dose / Out / TDS / EY | Dry coffee, beverage weight, measured dissolved-solids percentage, and calculated extraction percentage. |
| Read TDS / Auto Test | Read a paired refractometer manually, or let an R2 begin when it senses a sample. |
| Beans / Equipment / Grind / RPM / Beverage type / Barista / date | Correct what was recorded for this shot. Eligible latest-shot corrections are offered for the next brew when you leave. |
| Recipe / Save as recipe | Turn a shot without a linked recipe into a reusable drink. |
| Load / Upload / AI Advice / Discuss | Restore the brew setup, send to the upload service, ask the in-app assistant, or open the external AI app. |
| Shot Summary / quality badges | Read the automated extraction findings. |
| History sort / direction | Order by Date, Profile, Roaster, Coffee, Rating, Ratio, Duration, Dose or Yield; reverse with the direction arrow. |
| Save / Saved searches | Save the current search text, recall a saved search, or remove one from the saved list. Removing a search does not delete shots. |
| Selected shots: Delete | Remove the selected shots after reviewing the confirmation. |
| Curve and phase chips | Show or hide lines and step markers. |
| Show Phase Indicator / Show Stats | Show or hide the current extraction phase and live measurements on the shot screen. |
| Advanced Curves | Make additional temperature, resistance and conductance curves available. |
| Flow Scale: 1× / 2× / 3× | Magnify flow curves for readability; numbers still show real flow. |
| Right-axis labels | Change which measurement uses that axis. |
| Compare: base chip / Align pours / eye | Choose the reference shot, line up pour starts, or hide one graph. |
| Compare: page arrows | Move through additional selected shots while keeping the base visible. |
| Download / Debug Log / Delete Shot | Save a copy, inspect diagnostics, or remove the shot after confirmation. |

### Zone options in Layout

Open **Settings → Layout**, then the zone's options menu.

| Option | Choices / effect |
|---|---|
| Distribution | **Packed** keeps items together; **Equal width** gives each equal space; **Spaced** spreads them out. Available for bar zones. |
| Alignment | Left, center or right within the zone. |
| Style | Standard, Surface or Accent bar. Changes the zone's themed appearance. |
| Item size | Compact or Large where the zone offers it. |
| Fill with Brew bar / Compact status bar | Populate a zone with a ready-made group of controls. |
| Clear zone / Reset to default | Empty that zone or restore its original contents. |
| Position and scale controls | Move or resize the corresponding zone in the preview where offered. |

### Readout and action widget options

Select the widget chip and open its gear. Only options supported by that widget appear.

| Option | Meaning |
|---|---|
| Display | **Value only** or **Icon + value**. |
| Color | Use the theme/default or a chosen color for this widget. Profile Name offers color without a display-mode choice. |
| Scale data mode: Gross weight | Show the full scale reading. |
| Net beans / Net milk | Subtract the stored dose cup or pitcher weight. |
| Context-aware | Show net milk while steaming, otherwise net beans. |
| Expected output | Show the target beverage weight rather than the live scale reading; tapping it opens Brew Settings. |
| Show ratio | Add or hide the 1:X ratio beside scale weight. |
| Gestures | Choose actions for long-press and double-click. A gesture needed to reach a button's own page stays reserved. **Default** restores behavior; **None** turns an available gesture off. |
| Sleep: Long-press to quit / Ask before quitting / Show icon | Control the extra quit gesture and the button's appearance. Quitting is ignored in the browser. |

### Shot Plan, Last Shot and screensaver widgets

| Widget option | Meaning |
|---|---|
| Shot Plan: Shown / Available | Add or remove dose/yield, profile, temperature, roaster, coffee, grind, roast date and recipe; drag to reorder. |
| Sentence style / Stacked details | Show a sentence or separated details; put the extra details on another line. |
| Final yield only | Hide the profile-default-to-target arrow and show the effective target. |
| Steam plan | Show the steaming plan in steam context. |
| Last Shot: Width / axis labels / frame labels | Size the chart and choose whether its axes and step names appear. |
| Flip Clock: Size | Adjust the clock size. |
| Shot Map: Width / Background | Adjust its width and follow the global background choice, or use Dark, Bright or Satellite. |
| Other screensavers | Some have no additional widget settings. |

These editors use **Save / Cancel**. **Reload** replaces an unsaved draft with the current layout if another window changed it.

### Custom Text widget

Pick an icon, or tap **Choose image** to use your own PNG, JPEG, WebP or SVG, such as a logo. Type the text (optional with an image), and check both **Full** and **Bar** previews. Formatting tools set bold, italic, S/M/L/XL text size, left/center/right alignment, text color and background color; **No Bg** removes the background. **Insert…** adds a live variable. Assign each gesture's action, then **Save**. **Cancel** discards the draft.

The following optional variables insert live values; ordinary buttons do not need them. Temperature values follow your selected °C/°F unit.

| Variable | Inserts |
|---|---|
| `%TEMP%` | Current brew temperature |
| `%STEAM_TEMP%` | Steam heater temperature, or Off |
| `%PRESSURE%` | Pressure (bar) |
| `%FLOW%` | Flow (ml/s) |
| `%WATER%` | Water (%) |
| `%WATER_ML%` | Water (ml) |
| `%WEIGHT%` | Weight (g) |
| `%SHOT_TIME%` | Shot Time (s) |
| `%TARGET_WEIGHT%` | Target Wt (g) |
| `%VOLUME%` | Total shot water volume (ml) |
| `%POUR_VOLUME%` | Pour-phase water volume (ml) |
| `%PREINFUSION_VOLUME%` | Preinfusion water volume (ml) |
| `%PROFILE%` | Profile Name |
| `%STATE%` | Machine State |
| `%TARGET_TEMP%` | Target Temp |
| `%SCALE%` | Scale Name |
| `%TIME%` | Time (HH:MM) |
| `%DATE%` | Date |
| `%RATIO%` | Brew Ratio |
| `%DOSE%` | Dose (g) |
| `%GRIND%` | Grind Setting |
| `%RPM%` | Grinder RPM |
| `%GRINDER%` | Grinder Model |
| `%MACHINE_READY%` | Ready/Not ready |
| `%MACHINE_READY_COLOR%` | Ready Color |
| `%CONNECTED%` | Online/Offline |
| `%CONNECTED_COLOR%` | Status Color |
| `%DEVICES%` | Devices |
| `%MACHINE_CONNECTED%` | Machine On/Off |
| `%SCALE_CONNECTED%` | Scale On/Off |

### Widget action choices

Choose these under an action widget's **Gestures**, or the Custom Text widget's **Actions**. **None** leaves a gesture without an action. Some choices appear only in the relevant screen context. Starting operations still requires a headless machine; a machine with active GHC buttons must be started at the machine. Quit has no effect in a browser.

| Choice | What happens |
|---|---|
| Go to Settings | Open Settings. |
| Go to History | Open all shot history. |
| Go to History (this recipe) | Show shots from the active recipe. |
| Go to History (this bean) | Show this coffee across its bags. |
| Go to History (this bag) | Show the active physical bag only. |
| Go to History (this profile) | Show shots using the current profile. |
| Go to Profiles | Open the profile list. |
| Go to Profile Editor | Open the current profile’s editor. |
| Go to D-Flow Editor | Open the D-Flow editor. |
| Go to Recipes | Open the recipe list. |
| Go to Equipment | Open equipment packages. |
| Go to Descaling | Open the descaling wizard. |
| Go to AI Settings | Open AI configuration. |
| Go to Visualizer | Open the Visualizer profile browser. |
| Go to Favorites | Open Auto-Favorites. |
| Go to Steam | Open Steam. |
| Go to Hot Water | Open Hot Water. |
| Go to Flush | Open Flush. |
| Go to Bean Info | Open bag inventory. |
| Go to Espresso | Open the espresso page. |
| Go to Flow Calibration | Open flow calibration. |
| Go to Profile Import | Open profile import. |
| Go to Shot Review | Open shot review. |
| Sleep | Put the machine to sleep. |
| Start Espresso | Start the loaded espresso setup. |
| Start Steam | Start the selected steam setup. |
| Start Hot Water | Start the selected water setup. |
| Start Flush | Start the selected flush. |
| Stop (Idle) | Stop the operation and return to idle. |
| Tare Scale | Zero the scale. |
| Scan for Devices | Search for supported devices, including available USB/WiFi transports. |
| Open Brew Settings | Open the next-brew settings. |
| Toggle Steam (temporary) | Temporarily switch steam heating on or off. |
| Toggle Charging Mode | Cycle through Off, On and Night charging modes. |
| Upload last shot | Upload or update the latest saved shot to active upload destinations. |
| Disconnect DE1 | Disconnect the machine. |
| Load Profile | Choose which profile this action loads. |
| Previous Profile | Return to the previous profile. |
| Quit App | Close the native app. |

### Bag and equipment forms

Open a bag’s **Edit** button or choose **Bag of Coffee / Bag of Tea** in inventory. Edit the fields you need and **Save**. **Cancel** leaves the saved bag unchanged.

| Bag field / control | What to record |
|---|---|
| Roaster / Coffee; Brand / Tea | The producer and product name. These identify the coffee or tea in history. |
| Roasted / Roast level | Coffee roast date and level. |
| Bean Base search / URL / Get info / Find page | Look up coffee details or retrieve a product page. Review the filled fields before saving. |
| Origin / Region / Farm / Producer | Where the coffee was grown and who produced it. |
| Variety / Elevation / Process / Harvest | Coffee variety, growing elevation, processing method and harvest. |
| Quality score / Purchased at / Tasting notes | Optional product details. These are separate from your rating of a particular shot. |
| Tea: Type / Garden / Cultivar / Flush | The tea’s style, source and harvest details. |
| Tea: Brew temp / Leaf (g/100ml) / Steep time | Starting brewing instructions used when creating a tea recipe. |
| Stored frozen / Frozen / Thawed / Opened | Storage and current-portion dates. **Out of freezer** records counter, airtight container, vacuum-sealed or fridge storage. |
| Dose / Yield / Ratio | Remember starting amounts for this bag. Editing yield or ratio chooses the fixed-weight or ratio target. |
| Notes / Unlink / Revert to Bean Base data | Keep your notes, remove the catalogue link, or restore catalogue details. Revert discards your detail edits and saves after confirmation. |

For equipment, open Equipment and tap **Equipment** beside **Add**, or use a package’s **Edit** button. **Name** is optional; choose **Grinder brand**, **Grinder model**, **Burrs**, **Basket brand/model** and any preparation methods, then **Save**. Preparation switches are WDT, Shaker, Leveler / spinner, Puck piercing (Porcupress, Hog), Puck screen, Bottom paper filter, Top paper filter and RDT (spritz). Equipment’s info window shows the gear, basket details and last grind/RPM; use Brew Settings or a grind field to change the dial.

### Quick selectors and favorite lists

| Dialog / option | How to use it |
|---|---|
| Ratio presets | Tap the Ratio widget, then choose Ristretto, Normale or Lungo. **Edit** changes the three preset ratios; selecting one sets the next-brew ratio. Use Update Recipe/Bag in Brew Settings to save it into that drink. |
| Temperature quick selector | Add Temp Quick-Select to Home, tap it and choose a nearby temperature. Choosing the profile’s temperature clears that override. |
| Grind/RPM picker | Spin or use the keyboard button to type. **Done** commits, **Cancel** discards, and an empty typed field clears the value. |
| Favorites Order | On Profiles, tap **Favorites…**. Choose A–Z, Recently used or Custom; drag Custom entries into order, then **Done**. Cancel keeps the old order. |
| Auto-Favorites: Group by | Open its gear. Choose Bean only, Profile only, Bean + Profile + Equipment, Bean + Profile + Grind setting, or the latter plus Weight. Weight grouping separates dose ranges. |
| Auto-Favorites: Max items / Hide unrated / Open brew settings after load | Limit list size, omit combinations without a rating, or open Brew Settings when loading one. Changes apply from this settings window. |

### Calibration dialogs and firmware

| Dialog / controls | What they do |
|---|---|
| Manual Flow Calibration: shot arrows / Multiplier | Choose a saved shot. Adjust the multiplier until flow agrees with weight flow during its steady pour; **Reset to 1.0** restores the default factor. **Save** keeps the draft; Back discards it. |
| Sensor Calibration: test / instrument reading / Apply correction | Select pressure or temperature from Calibration and prepare the external instrument named by the page. Run its test profile as instructed, enter the instrument reading and choose **Apply correction**. Review **Write** confirmation, then rerun to check agreement. |
| Heater idle temperature / Warmup flow / Test flow / Test time-out | Expert controls for heater warm-up behavior. Keep the existing values unless you know the required correction. |
| Fan temperature threshold | Set the temperature below which the fan is suppressed; 0 is **Always on**. |
| Nominal heater voltage | Select the machine’s correct 120 V or 230 V rating. Change it only if the reported value is wrong or missing. |
| Defaults for cafe / Done | Apply the cafe defaults for heater parameters, or close the calibration window. Voltage is separate from these defaults. |
| Firmware: early-access choice / Check now / Update, Downgrade or Reflash | Choose the firmware channel, check available firmware and review the proposed action. Follow the transfer and restart prompts. Reflash installs the same version again. |

### Background, font and screen-effect dialogs

Open **Machine → Theme Mode → Background**, select an option and check the preview before **Apply**. **Cancel** keeps the previous background.

| Background choice | Effect |
|---|---|
| None / Colours | Use the theme background or a coffee-inspired color preset. |
| Pattern | Choose None, Grain, Dot Grid, Pinstripe, Twill, Weave or Linen over a color. |
| Last Shot / Last Shot (Advanced) | Use the latest shot chart as wallpaper, with basic or additional diagnostic curves. |
| Images | Choose an uploaded image or an available downloaded screensaver image. |

Open **Themes → Advanced theme controls** for the following. Changes apply as you adjust them; **Close** leaves those changes in place.

| Control group | Options |
|---|---|
| Font sizes | Heading, Title, Subtitle, Body, Label, Caption, Small, Value and Timer. Reset font sizes restores these without changing colors. |
| CRT / Pip-Boy | Turn the screen effect on to reveal its adjustments. |
| Scanlines / noise | Scanline intensity and size; Noise and Noise detail. |
| Glow / edges | Glow/bloom, Glow start, Colour fringing and Vignette. |
| Motion / glass | Line jitter, Flicker, Glitch lines and Glass reflection. |
| Color treatment | Phosphor tint, Gain, Contrast, Saturation and Hue shift. |
| Reset CRT parameters | Restore the screen-effect adjustments to their defaults. |
| Flash selected colour / Reset theme | Highlight the selected color’s uses, or restore theme colors and font sizes after confirmation. |

## Appendix G: Belka PORTAL

An optional conductivity sensor. Pair it in **Settings → Connections → Scan for Devices**, choose how it is mounted, and use **Forget** to remove it. In Advanced mode its raw EC and temperature appear on the shot graph and in Shot Review; EC is not TDS.

For estimated TDS/EY, save refractometer TDS on several shots of the same coffee made with a physical scale. Estimates appear only once those references predict each other better than their average, and never for shots with measurement warnings or outside the measured range.
