# Decenza User Manual

---

## Table of Contents

1. [Getting Started](#1-getting-started)
2. [Connecting Your Machine and Scale](#2-connecting-your-machine-and-scale)
3. [The Idle Screen](#3-the-idle-screen)
4. [Profiles](#4-profiles)
5. [Espresso](#5-espresso)
6. [Steam](#6-steam)
7. [Hot Water and Flush](#7-hot-water-and-flush)
8. [Shot History](#8-shot-history)
9. [Layout Editor](#9-layout-editor)
10. [Screensavers](#10-screensavers)
11. [AI Assistant](#11-ai-assistant)
12. [MCP Server (AI Agent Control)](#12-mcp-server-ai-agent-control)
13. [Web Server (Remote Access)](#13-web-server-remote-access)
14. [Automation (MQTT, Auto-Wake, Decenza Pocket)](#14-automation)
15. [Home Screen Widget](#15-home-screen-widget)
16. [Data Management](#16-data-management)
17. [Settings Reference](#17-settings-reference)
18. [Themes and Language](#18-themes-and-language)
19. [Accessibility](#19-accessibility)
20. [Troubleshooting](#20-troubleshooting)
- [Appendix A: Keyboard Shortcuts](#appendix-a-keyboard-shortcuts)
- [Appendix B: Glossary](#appendix-b-glossary)
- [Appendix C: Supported Scales](#appendix-c-supported-scales)
- [Appendix D: File Locations](#appendix-d-file-locations-advanced)

---

## 1. Getting Started

### Installation

Decenza is available for multiple platforms. Follow the guide for your device.

#### Android (Tablets & Phones)

1. Download the APK from the [GitHub Releases page](https://github.com/Kulitorum/Decenza/releases)
2. On your device, enable "Install unknown apps" for your browser in Android Settings → Apps → (your browser) → Install unknown apps
3. Open the APK file to install
4. Grant the following permissions when prompted:
   - **Bluetooth** — to connect to the DE1 machine and scale
   - **Location** — required on Android for Bluetooth scanning (OS restriction)
   - **Files** — for importing profiles and managing backups
5. Exclude Decenza from battery optimization: Android Settings → Battery → Battery Optimization → Decenza → "Don't optimize"

> **If the APK won't install**: If Android reports the package as invalid or refuses to update, it may be treating the new version as a "downgrade" from a previous install. Uninstall the old version first, then install fresh from the latest APK.

#### iOS

1. Open the App Store and search for **"Decenza"**
2. Tap **Get** and authenticate with Face ID or Apple ID (**$10** — iOS is the only paid platform, to offset Apple Developer fees)
3. Grant Bluetooth permissions when prompted
4. Tap **Open** to launch

> iOS releases are usually a few days behind other platforms due to Apple's review process.

#### macOS / Windows / Linux

1. Download the installer from [GitHub Releases](https://github.com/Kulitorum/Decenza/releases)
2. **macOS**: Open the `.dmg` file and drag Decenza to Applications
3. **Windows**: Run the `.exe` installer
4. **Linux**: Use the AppImage (make executable: `chmod +x Decenza*.AppImage`, then run)
5. Launch Decenza from your applications menu

### First Launch

On first launch, Decenza opens to the idle screen and starts scanning for your DE1 via Bluetooth. If the de1app was previously running, **close it completely** first — only one app can hold the Bluetooth connection at a time.

### Automatic Updates

Decenza checks GitHub Releases for new versions and shows a prompt when an update is available. You can also update via the web interface (see [Web Server](#13-web-server-remote-access)). iOS updates go through the App Store and typically arrive 2–3 days after other platforms.

To opt into **beta releases**, go to **Settings → About** and enable **"Include beta versions"**. Beta builds contain the latest features and fixes but may have rough edges — they are intended for users who want to stay on the cutting edge and are comfortable with the occasional issue. For a stable daily driver, leave this off and stick to full releases.

Decenza is free and open source (Android, macOS, Windows, Linux). The source code is at [github.com/Kulitorum/Decenza](https://github.com/Kulitorum/Decenza).

---

## 2. Connecting Your Machine and Scale

### Connecting the DE1

1. Power on the DE1
2. **Fully close** the de1app if it was running (Android: press the recent-apps button and swipe it away)
3. Open Decenza — it automatically scans for the DE1 on startup
4. Connection status is shown in the **top status bar** (shows firmware version when connected)

If auto-connect fails, go to **Settings → Connections** and tap **Scan Devices**.

**Reconnecting**: The app attempts automatic reconnection when a previously connected DE1 comes back into range after a restart.

![Settings Connections tab showing Machine and Scales/Refractometer panels](images/settings-connections.jpeg)

### Connecting a Scale

Decenza supports a wide range of Bluetooth scales (see [Appendix C](#appendix-c-supported-scales)).

1. Power on the scale and put it in pairing/Bluetooth mode (consult your scale's manual)
2. Decenza auto-scans on startup
3. If the scale is not found, tap the red **"Scale not found"** indicator in the top bar
4. Or go to **Settings → Connections → Scan Devices**

From v1.2.1, Decenza automatically reconnects to a scale if it disconnects mid-session.

> **Note**: If no scale is connected, Decenza uses a virtual "flow scale" derived from the DE1's flow sensor — useful for stop-at-volume but less accurate for stop-at-weight.

### Scale Status in the Top Bar

| Indicator | Meaning |
|-----------|---------|
| Weight readout (brown/orange text) | Scale connected; tap to tare |
| "Scale not found" (red) | Tap to re-scan |
| "Simulated scale" | No physical scale; using flow data |

### Troubleshooting Connection Issues

| Symptom | Solution |
|---------|----------|
| App says "no device found" | Close the de1app completely (it holds the BLE connection) |
| Scale shows as "Simulated" | Close the de1app; then tap "Scale not found" to scan |
| Connects then immediately disconnects | Disable battery optimization for Decenza; move tablet closer to machine |
| Repeated reconnect loops | Power-cycle the DE1 |

---

## 3. The Idle Screen

The idle screen is your home base in Decenza.

![Idle screen](images/idle-screen.png)

### Tap Interactions

Decenza uses a consistent tap vocabulary throughout the app. Learning these gestures once means you can navigate any screen:

| Gesture | Typical effect |
|---------|---------------|
| **Single tap** | Quick action — show pills, select a preset, tare the scale |
| **Double-tap** | Open the full settings or configuration screen for that element |
| **Long-press** | Same as double-tap in most places; also used to reveal a preview (e.g., long-press a profile pill to see its graph before loading it) |

**Key examples on the idle screen:**

| Element | Single tap | Double-tap / Long-press |
|---------|-----------|------------------------|
| Espresso button | Show favorited profile pills | Open full profile list |
| Steam / Beans / Hot Water | Show preset pills | Open full settings for that function |
| A profile or preset pill | Load it onto the machine | Preview its graph |
| Temperature readout | — | Set a per-shot temperature override |
| Weight readout | Tare the scale | Open brew-by-ratio dialog |

> **Note:** Flush is accessible from the **bottom bar** (not a main tile), along with History, Favorites, and Settings.

### Profile Pills

When you tap Espresso, a row of **pill buttons** appears showing your favorited profiles. Tap a pill to upload that profile to the DE1. **Long-press** a pill to see a graph preview popup.

![Idle screen with Espresso profile pills](images/idle-screen-pills.png)

Tapping **Beans** shows your bean presets as pills for quick switching between coffees. The bottom info line shows the active profile, last shot settings, and dose/yield for the selected bean:

![Idle screen with bean preset pills showing three coffee presets](images/idle-beans-pills.png)

Tapping **Hot Water** or **Steam** shows similar pill rows for those presets:

![Idle screen with Hot Water preset pills](images/idle-hot-water-pills.png)

### Bean Presets

Bean presets store your coffee information — roaster, coffee name, roast date and level, grind setting, and barista. Double-tap the **Beans** button to open the full bean management page.

![Beans page showing bean preset list and detail form](images/beans.png)

Create and edit presets from this page. The active preset's details are automatically attached to each shot as DYE metadata. The grinder itself is no longer part of the bean — it lives in a separate **equipment package** (see below).

### Bean Bags

Beans are tracked as **bags** — each bag is one physical bag of coffee in your inventory. Double-tapping **Beans** opens the **Bag Inventory** page (one card per bag, plus **Add New Bag**). The active bag's details attach to every shot, and its grind dial-in is remembered per bag — switching bags restores that bag's last setting.

![Bag Inventory page showing bag cards with roaster, roast date, freeze state, and Find in Bean Base / Bag finished / Edit / Thaw actions](images/bag-inventory.png)

Each bag card offers:
- **Edit** (pencil) — open the Edit Bag dialog to change roaster, coffee, roast date/level, grind setting, dose, notes, and equipment.
- **Find in Bean Base** — look the coffee up in the Bean Base and link its canonical roaster/origin/process details. Once a bag is linked, this is replaced by an **info** (ⓘ) button that shows those details.
- **Bag finished** — remove a used-up bag from inventory. Shot history is kept; the bag simply leaves the active list. (A bag with linked shots can't be deleted outright — use **Bag finished** instead.)

**Freezing**: set a **frozen date** when editing a bag you're freezing. Frozen bags then show a **Thaw** button — tap it when you take the beans back out to record the defrost date. Both dates are recorded on the bag and carried onto its shots. Once thawed, the card shows **"Def Nd"** (days since defrost); before that, a frozen bag simply reads **Frozen**.

**Change Beans**: from the Brew Settings dialog, tap **Change Beans** to switch the active bag or add a new one. The same fields (including freeze state and equipment) are captured for the next pulls.

### Equipment Packages

Your grinder lives in an **equipment package** — a saved grinder setup (brand, model, burr set) you can switch between independently of your beans. Double-tap the **Equipment** button on the idle screen to open the equipment page, where you add, edit, and remove packages.

![Equipment page showing package cards with grinder, burrs, grind setting, RPM, and RPM-adjustable label, plus Add Equipment / Remove / Edit](images/equipment-page.png)

A package's grinder identity is frozen once it has been used in a shot: editing the grinder on a used package creates a new package and retires the old one (kept for history, so past shots still show the grinder they were actually pulled on). The **grind setting** and **RPM** stay editable and are remembered per package — switching packages restores that package's last dial.

The active package's grinder is attached to each shot. You can switch packages from the equipment page, from the Brew Settings dialog, or while editing a bean bag. Anywhere the equipment line appears you'll find an **info** button (view the package's contents) next to a **Switch / Add** button. RPM is shown only when the grinder supports adjustable RPM.

![Equipment info dialog showing the package name, grinder, burrs, and last grind setting with RPM](images/equipment-info.png)

### Status Bar (Top)

- **Temperature** — group head temperature; double-tap to set a per-shot override
- **Weight readout** — current scale weight; single-tap to tare, double-tap to open brew-by-ratio dialog
- **Connection indicator** — machine online/offline
- **Water level** — tank level (where supported)

### Brew-by-Ratio Dialog

Double-tap the weight readout to open this dialog:
- Set **dose** (or tap "Get from scale" with an empty portafilter)
- Set **ratio** (e.g., 1:2)
- **Yield** calculates automatically, or override it manually

---

## 4. Profiles

Profiles control how the DE1 pulls espresso shots.

### Profile Types

| Type | Description | Best for |
|------|-------------|----------|
| **D-Flow** | Flow-driven extraction with pressure limit, 3-phase | Conceptual "coffee-first" workflow |
| **A-Flow** | Hybrid: pressure saturation then flow ramp, optional 2nd fill | Complex extractions |
| **Pressure** | Classic pressure-controlled with preinfusion and decline | Traditional espresso |
| **Flow** | Constant flow with pressure limiter | Consistent, reproducible pulls |
| **Advanced** | Full frame-by-frame editor: every parameter per step | Expert dialing-in |

Decenza auto-detects the correct editor from the profile title and type field.

### Favorites and Pills

Profiles you use regularly should be added to **favorites**. Favorites appear as pills on the idle screen for one-tap access.

1. Double-tap the Espresso button → browse profiles → tap the **star icon** next to a profile
2. Starred profiles appear in the pill row on the idle screen
3. **Long-press** any pill to see a graph preview popup before committing

![Profiles page showing Selected list and Favorites panel](images/profiles.png)

### Auto-Load Profile

Pin a single profile as the one Decenza always **comes home to**. Useful if you keep one profile as your daily default but occasionally swap to an experimental one for a single shot — auto-load brings the default back without you walking through the profile picker.

**To set the auto-load profile:**

1. Open the profile selector (double-tap Espresso, or pick **Profiles** from the menu).
2. Find your default profile in the Selected list. Tap the **⋮ (overflow)** button on its row.
3. Choose **Set Auto-Load**.

A pin icon appears next to the profile's title on the row, and a status strip pops in above the view filter showing the pinned profile name, a revert-minutes input, and a clear (×) button. The toast `Auto-load set to <name>` confirms.

**When auto-load fires:**

- **On app start.** Decenza loads the pinned profile once during startup, so the first profile you see after opening the app is always the one you pinned — never whatever was active when you last closed it.
- **When the DE1 wakes from sleep.** If the machine went to sleep on a one-off profile, the auto-load profile is restored automatically the next time the DE1 comes out of sleep.
- **After N idle minutes on the Idle screen.** If you've walked away from the machine and left it on a non-default profile, Decenza reverts to your pinned profile after the configured timeout. Touch input, navigating to another screen, and any machine activity all reset the timer; the count only runs while the Idle screen is showing and the machine is between operations.

**Adjusting the idle timeout:** use the minutes spinner in the strip. Range is 0..60. Setting it to **0** ("Never") disables the inactivity trigger only — the startup and wake-from-sleep triggers still fire.

**To disable auto-load** entirely, tap the **×** button on the strip, or open the overflow menu on the pinned row and choose **Disable Auto-Load**.

**Notes:**

- Only profiles in the **Selected** list are eligible. If you hide, de-select, or delete the pinned profile, auto-load is cleared and a toast (`Auto-load profile is no longer available`) confirms.
- Decenza only loads the auto-load profile when it differs from the currently active profile, so triggering it a second time when it's already active is a no-op.
- Auto-load and the idle revert-minutes setting round-trip through settings backup and restore.

### Auto-Favorites

Auto-Favorites tracks your unique **bean + profile combinations** from shot history and presents them as a dynamic pill row. Enable and configure it from the Auto-Favorites screen. One tap loads all settings — profile, dose, bean info, grinder — from a past shot.

![Auto-Favorites page showing combinations list with Info, Show, and Load buttons](images/auto-favorites.png)

Tap **Info** to see the combination's history, **Show** to preview the shot graph, or **Load** to restore all settings. Configure the list by tapping the gear icon:

![Auto-Favorites Settings dialog with Group by, Max items, and toggle options](images/auto-favorites-settings.png)

- **Group by** — choose the grouping key (Bean + Profile + Grinder + Burrs is the default)
- **Max items** — cap the number of combinations shown (default 20)
- **Hide unrated favorites** — suppress combinations with no rated shots
- **Open brew settings after load** — show the brew settings dialog automatically when you tap Load

### Importing Profiles

**From the DE1 app** (on the same tablet):  
Double-tap Espresso → Import → **"Tablet"** — scans the de1app profile folder.

**From a file** (JSON or TCL):  
Double-tap Espresso → Import → **"Import File"** — file picker.

**From Visualizer.coffee**:  
Double-tap Espresso → Import → **"Visualizer"** (requires credentials in Settings).

When importing, choose: **Add new** (no overwrites) or **Overwrite** (replaces profiles with matching names).

### Editing Profiles

1. Long-press or double-tap a pill on the idle screen to open the editor
2. Alternatively: double-tap Espresso → find profile in list → open editor
3. Adjust parameters; the profile graph updates live as you edit
4. Press Back when done — choose: **Discard**, **Save As** (new name), or **Overwrite**

To **create a new profile**: edit any existing profile and choose "Save As" with a new name.

To **edit a non-favorited profile**: temporarily add it to favorites, edit it, then unfavorite.

The **D-Flow Editor** is a simplified 3-phase visual editor (Filling → Infusing → Pouring) with per-phase temperature, pressure, and transition controls:

![D-Flow Editor showing 3-phase graph with Filling, Infusing, Pouring and parameter panel](images/profile-dflow-editor.png)

The **Advanced Editor** gives full frame-by-frame control:

![Advanced Editor showing frame list graph, frame parameters panel, and profile description](images/profile-advanced-editor.png)

Each frame (Prefill, Fill, Compressing, Dripping, Pressurize, Extraction start, Extraction…) is a column on the graph. Select a frame to edit its parameters on the right:

- **Temperature** — target brew temperature; sensor: Coffee (group head) or Water (inlet)
- **Goal** — what the DE1 controls: Pressure or Flow; set the target value
- **Transition** — how to ramp from the previous value to the target
- **Exit conditions** — when to advance to the next frame (pressure/flow/weight/time thresholds)

**Settings** button (top-right) sets global temperature and stops. **Limits** sets SAW/SAV targets. The bottom bar shows Read-Only status, frame count, and stop limits. Built-in profiles are read-only — use **Copy** to duplicate a frame or **Save As** to create an editable copy.

### Built-in Profiles

Decenza ships with the same built-in profiles as the de1app (Classic, Adaptive, Spring Lever, D-Flow variants, Cleaning/Descale, etc.). These can be updated via the **"Update All"** button that appears when a new app version includes profile changes. To force-reimport a single built-in profile, long-press it in the profile list.

### Recommended Dose

In the profile editor (top section), enable **"Recommended dose"** and enter a value. When this profile is selected, the dose is automatically set.

---

## 5. Espresso

### Brew Settings Dialog

Before starting a shot, tap the **settings icon** (gear) next to the active profile pill, or access it via the Espresso button long-press, to open the Brew Settings dialog — a quick-access overlay for per-shot overrides without entering the full profile editor.

![Brew Settings dialog showing profile, beans, temp, dose, ratio, stop weight, the Equipment line with info and Switch buttons, and the Grind setting + RPM fields](images/brew-settings.png)

Fields available:
- **Profile** — switch profiles without leaving the idle screen
- **Roaster / Coffee** — update bean information
- **Temp** — per-shot temperature override
- **Dose** — grams of coffee in
- **Ratio** — brew ratio (yield auto-calculates from dose × ratio)
- **Stop at** — stop-at-weight target (g)
- **Equipment** — the active equipment package (grinder); tap the **info** button to view its contents or **Switch** to change it
- **Grind setting / RPM** — per-shot dial-in (RPM appears only for adjustable-RPM grinders)

### Temperature Override

You can also set a temperature override without opening the Brew Settings dialog: double-tap the temperature display on the idle screen. An override indicator appears next to the readout; tap it and press **Clear** to remove the override.

### Starting a Shot

1. Tap the **Espresso pill** on the idle screen to select a profile
2. On machines with a GHC (Group Head Controller): press the Espresso button on the machine
3. On headless machines (no GHC): use the on-screen button, or keyboard shortcut **E**
4. The screen switches to the extraction view

### Headless Machines (no GHC)

A **headless** DE1 has no physical Group Head Controller — the app is the sole control surface. Decenza is designed to work fully without a GHC.

**Starting operations from the idle screen:**

1. **Single-tap** the operation button (Espresso, Steam, Hot Water, or Flush) — the pill row for that function slides out showing your configured presets
2. Tap a **pill**:
   - If the pill is already selected (highlighted): one tap starts the operation immediately
   - If the pill is not yet selected: first tap selects it (turns blue); second tap starts
3. Long-press the main operation button to open the full settings for that function

A **Stop** button appears on the active operation screen (shot, steam, hot water, flush) for headless machines.

**Mini GHC layout widget**: The Layout Editor (Settings → Layout) includes a **"Mini GHC"** widget — five compact buttons (Espresso, Steam, Hot Water, Flush, Stop) you can place anywhere on the idle screen for instant one-tap access. The widget is active only on headless machines; it is dimmed and non-functional when a physical GHC is detected.

**Keyboard shortcuts** (useful with an external keyboard or macro pad):

| Key | Action |
|-----|--------|
| **E** | Start Espresso |
| **S** | Start Steam |
| **W** | Start Hot Water |
| **F** | Start Flush |
| **Space** | Stop / go to Idle |
| **P** | Sleep |

**Steam — single press stop & purge**: In **Settings → Machine**, enable **"Headless — Single press to stop & purge"** to combine the stop and wand-purge steps into one button press.

**Remote control**: The web interface (**Settings → History & Data → Enable Server**, then open `http://<tablet-ip>:8888` → burger menu → **Remote Control**) lets you start and stop operations from any browser. **Decenza Pocket** extends this over the internet.

### Extraction Views

Tap the chart icon (top-right) to toggle between **Shot Chart** and **Cup Fill** views.

**Shot Chart** — live graph of all sensor curves as extraction progresses:

![Live espresso shot graph showing pressure, flow, temp, and weight curves during Pouring phase](images/espresso-live-graph.png)

The bottom bar shows real-time readouts: Time, Pressure (with target), Flow (mL/s), Temperature (°C), Weight flow (g/s), and current weight vs. target. **+10g** adds 10g to the SAW target on the fly; **Skip** advances to the next profile frame immediately.

The curves shown are:

| Curve | Color | Description |
|-------|-------|-------------|
| Pressure | Blue | Pump pressure (bar) vs. profile target |
| Flow | Green | Water flow rate (mL/s) vs. profile target |
| Temperature | Orange | Brew water temperature (°C) |
| Weight | Brown | Cup weight from scale (g) |
| Target weight | Dashed | SAW stop target |

**Frame markers** (vertical lines) mark transitions between profile frames. Tap any legend item (v1.5.5+) to toggle that curve on/off.

**Cup Fill** — 3D animated cup that fills as espresso pours:

![Live espresso cup fill view showing coffee filling a glass cup with current and target weight](images/espresso-live-cup.png)

The current phase label (e.g. "rise and hold") appears top-left. Tap the chart icon to switch back to the graph.

### Stop-at-Weight (SAW)

SAW sends a stop command to the DE1 just before the target weight is reached, compensating for drip that continues after the pump stops.

From **v1.2.11**, **Adaptive SAW** automatically learns your scale's characteristic lag after 4–5 shots and converges to ±0.3g accuracy. View or reset the learned value in Settings → Calibration → Weight Stop Timing.

**To set the target weight**:
- Set it in the profile editor (yield/target weight field), or
- Use the brew-by-ratio dialog (double-tap the weight readout)

### Stop-at-Volume (SAV)

SAV uses the DE1's internal flow measurement. Set the target volume in the profile editor. Set to **0 to disable**. SAV and SAW are independent — whichever triggers first stops the shot.

### Auto Flow Calibration

The DE1's flow sensor accuracy varies across flow rate ranges and differs between individual machines. An uncalibrated sensor produces inaccurate yield readouts on screen and makes Stop-at-Weight less precise, because SAW relies on flow data to predict drip after the pump stops.

Other DE1 apps solve this with a manual calibration tool: pull a shot into a container on a scale, compare the sensor reading to the scale reading, and adjust a slider. **Decenza calibrates automatically, per profile, with no manual steps.**

After each shot where a Bluetooth scale was connected, Decenza scans the shot data for a *steady-state window* — a continuous stretch where pressure is stable, the scale and flow sensor are both measuring meaningful values, and the scale data is sufficiently recent. It then compares what the scale measured against what the profile targeted (for flow-controlled profiles) or what the sensor reported (for pressure-controlled profiles), correcting for the density of water at brew temperature (0.963 g/ml at ~93°C).

Rather than updating the calibration factor after every shot — which would cause the machine to pull the next shot slightly differently, making comparison unreliable — Decenza accumulates results across **5 shots**, then applies the median as a blended update. The median is naturally resistant to outlier shots (channeling, partial pucks, scale bumps).

**Per-profile calibration.** Because the sensor error varies at different flow rates, Decenza maintains a separate calibration factor per profile rather than one global value. It also tracks a global median across all espresso profiles, so a newly-created profile starts close to correct immediately without needing 5 shots to converge from zero.

A brief toast appears whenever a calibration updates: "Flow cal updated for Filter 3: 1.00 → 1.08". The active factor for the loaded profile is shown on the Profile Info page with an "auto" label. If a factor lands in an unusually high range (possible on v1337+ firmware), it's shown in amber as a prompt to verify scale accuracy.

**Auto flow calibration is on by default.** It requires no setup beyond pairing a Bluetooth scale. To view per-profile factors, clear a specific profile's calibration, or disable the feature entirely, go to **Settings → Calibration → Flow Calibration**.

### Post-Shot Review

After a shot completes, the Shot Review screen opens automatically (configurable in Settings → Machine → Shot Review Timer).

**Part 1 — Graph and extraction quality:**

![Shot Review graph tab showing extraction curves, Clean extraction badge, and Shot Summary button](images/shot-review-graph.png)

The graph is identical to the Shot Detail view. A **Clean extraction** badge (or a warning badge) appears based on automated quality detection. Tap **Shot Summary** for an AI-readable text summary, or the sparkle icon for AI dial-in advice.

**Part 2 — Phase summary, rating, and measurements:**

![Shot Review showing Phase Summary table, Rating slider, Notes field, and Measurements row](images/shot-review-rating.png)

- **Phase Summary** — per-phase duration, avg pressure, avg flow, and weight contribution
- **Rating** — drag the slider or tap 25/50/75/100 shortcuts
- **Notes** — free-form tasting notes
- **Measurements** — Dose, Out (yield), TDS%, EY% (auto-calculates from TDS + dose/yield)

**Part 3 — Bean, equipment, and dial-in metadata:**

![Shot Review metadata: read-only Beans and Equipment lines with Change Beans / Change Equipment and an info button, plus Grind setting, Beverage type, Barista, Preset, and Shot date (an RPM field sits next to Grind setting for adjustable-RPM grinders)](images/shot-review-metadata.png)

All fields carry forward from the active bean preset and profile. The ↑ arrow next to each field pushes the value back to the bean preset. The **Equipment** line is read-only — it shows the package the shot was pulled on, with an **info** button and a **Change Equipment** button to re-point the shot to a different package. The **grind setting** and **RPM** remain editable (RPM only for adjustable-RPM grinders). Tap **Upload to Visualizer** to send immediately; **AI Advice** or **Discuss** to open AI analysis.

You can edit any of these fields on any historical shot later by opening it from Shot History.

---

## 6. Steam

### Steaming Workflow

1. Tap the **Steam pill** on the idle screen
2. The DE1 heats the steam boiler to the configured temperature
3. A progress bar shows warm-up (when current temp < target − 5°C)
4. Insert the steam wand into the milk pitcher
5. On the GHC: press the Steam button to begin
6. Steam runs until the configured time expires or you stop it manually
7. Remove the pitcher, wipe the wand
8. Press Stop on the GHC — the DE1 **automatically purges the steam wand**

![Steam settings page with pitcher presets, duration, flow, and temperature](images/steam.png)

### Steam Presets

Manage steam configurations in **Settings → Steam → Pitcher Presets**. Each preset has:
- **Name** (e.g., "Small pitcher", "Cortado")
- **Temperature** — target steam heater temp (typically 140–160°C)
- **Duration** — auto-stop timeout (seconds)

Presets appear as pills on the idle screen. Tap a pill to load it and begin heating.

### Auto-Flush After Steaming

From **v1.2.0**: enable **"Auto flush wand"** in **Settings → Machine**. The purge runs automatically after a configurable delay without requiring a GHC button press.

**"Headless — Single press to stop & purge"**: Combines stop and purge into one button press. Useful for machines without a GHC and for anyone who prefers one-step cleanup.

### Steam Heater Management

**"Keep heater on when idle"** (Settings → Machine):

| Setting | Behavior |
|---------|----------|
| **Enabled** (default) | Steam boiler stays warm during idle — faster start |
| **Disabled** | Boiler turns off when idle — saves energy, adds heat-up wait |

### Steam Health

Scale builds up in the DE1's steam circuit gradually — typically over weeks or months — and the machine gives no warning until performance noticeably degrades. **Decenza tracks your machine's steam performance over time and warns you early**, before the milk texture or steaming speed changes in ways you'd notice.

After 5 steam sessions, Decenza establishes a personal pressure baseline calibrated to your machine's specific hardware, your steam flow setting, and your water quality. Every subsequent session is compared against that baseline:

- **Pressure trending upward** — Rising pressure at the same flow rate indicates restriction in the steam circuit. The two most common causes are limescale from water mineral deposits and milk residue from inadequate wand purging. Decenza shows a warning bar and, once the drift is significant, a cleaning notification.
- **Sudden pressure drop** — After a descale or steam-wand clean, Decenza detects the step change and automatically resets the baseline. A two-session confirmation prevents a single outlier from triggering a false reset.
- **Temperature spike** — A sustained temperature excursion above 180°C during steaming triggers a separate warning independent of pressure tracking.

Pressure readings are **normalized across different steam flow settings**, so switching between a light cortado steam and a full pitcher steam doesn't cause false alerts. The warning bars in **Settings → Calibration → Steam Health** show exactly how far your current readings have drifted from your personal baseline.

Tap **Reset** in the Steam Health panel after descaling or deep-cleaning the steam wand to clear history and start a fresh baseline on your clean machine.

No other DE1 app tracks steam health longitudinally. The DE1 machine itself only reports hardware-level faults — Steam Health catches the slow drift of a machine that's scaling up, while there's still time to act.

---

## 7. Hot Water and Flush

### Hot Water

Tap the **Hot Water pill** on the idle screen to show vessel presets (e.g., Cup, Mug). Tap a preset to start dispensing. Double-tap or long-press to configure:
- **Weight (g) / Volume (ml)** — toggle between weight-based or volume-based stop
- **Temperature** — typically 92–95°C
- **Flow Rate** — dispensing speed

![Hot water settings page with vessel presets and temperature controls](images/hot-water-settings.png)

Manage presets by tapping **+** in the preset row, or hold/double-click an existing preset to edit it.

### Flush

Tap **Flush** in the **bottom bar** to flush the group head. You can configure presets (e.g., Quick, Normal, Thorough) in the Flush settings page:
- **Duration** — how long to flush (e.g., 3–10 seconds)
- **Flow Rate** — how fast water flows (high = more aggressive clean)

![Flush page showing Quick, Normal, Thorough presets with Duration and Flow Rate controls](images/flush.png)

---

## 8. Shot History

### Browsing Shot History

Tap the **History button** on the idle screen, or browse via the web interface at `http://<tablet-ip>:8888`.

![Shot history list showing search bar, Keywords button, and shot entries with Load/E/> buttons](images/shot-history.png)

Each row shows date/time, profile name, bean (grind setting), dose → yield, duration, and upload status (☁ = uploaded to Visualizer). Tap **Load** to restore all settings from that shot. Tap **E** to edit the shot's metadata. Tap **>** to open the full shot detail.

Check multiple shots (tap the checkbox on the left) to enable **Compare** mode.

### Searching and Filtering

Type in the search bar to filter by bean name, profile, roaster, grinder, or notes. Tap **Keywords** for the full search syntax reference:

![Search Syntax dialog showing keyword filters for rating, dose, yield, time, tds, ey, and quality flags](images/shot-history-search.png)

**Numeric keyword syntax:**

| Keyword | Field | Example |
|---------|-------|---------|
| `rating:` | Enjoyment (0–100) | `rating:70+` |
| `dose:` | Dose weight (g) | `dose:16-18` |
| `yield:` | Yield weight (g) | `yield:30-40` |
| `time:` | Duration (seconds) | `time:25-35` |
| `tds:` | TDS | `tds:1.3-1.5` |
| `ey:` | Extraction yield (%) | `ey:18-22` |

**Quality flag keywords:** `channeling:yes`, `temp:yes`, `grind:yes`, `skipframe:yes`

**Range syntax**: `N` (exact), `N-M` (range), `N+` (minimum)

**Combine with text**: `ethiopia dose:18 channeling:yes`

Tap a keyword in the dialog to insert it into the search bar. Tap **Save** to save the current search as a preset; **Saved** to recall saved searches.

### Viewing a Shot

Tap **>** on any history row to open the shot detail. The full extraction graph shows labeled curves and frame markers:

![Shot detail graph showing pressure, flow, temp, weight curves with frame labels](images/shot-detail-graph.png)

Tap any legend dot to toggle that curve on/off. The bottom bar shows **AI Advice** (dial-in suggestions) and **Discuss** (open-ended AI chat about this shot).

Scroll down below the graph to see the shot summary — duration, dose, output, ratio, rating, phase summary, beans, and grinder info:

![Shot detail metadata showing dose, output, ratio, beans and grinder info](images/shot-detail-metadata.png)

- **Re-Upload** — re-send to Visualizer.coffee
- **View Debug Log** — BLE frame-level log for troubleshooting
- **Delete Shot** — permanently removes the shot

### Comparing Shots

Tap **Compare** from the history list. The comparison view overlays graphs and shows a side-by-side data table; it displays 3 shots at a time with navigation arrows when more are selected.

![Compare Shots graph view with overlaid curves and frame markers for two shots](images/shot-compare-graph.png)

Each shot gets its own line style (solid / dashed). Tap any curve label to toggle it. Colored vertical markers show where each shot's frames transitioned.

![Compare Shots data table with side-by-side duration, dose, output, ratio, bean, and grinder](images/shot-compare-table.png)

The data table shows duration, dose, output, ratio, rating, bean, grinder, and roast date side by side.

### Loading from History

Tap a shot → press **"Load"**. This restores the profile and all bean/grinder settings from that shot, making it the active configuration for the next shot.

### Visualizer.coffee Upload

![Visualizer settings showing account credentials and upload options](images/settings-visualizer.png)

1. Enter your Visualizer **username/email and password** in **Settings → Visualizer**
2. Tap **"Test Connection"** to verify credentials
3. Enable **"Auto-Upload Shots"** to send each shot automatically after completion
4. **Minimum Duration** — skip aborted shots shorter than this (default 6s)
5. **Default Shot Rating** — pre-fill the rating slider for new shots
6. Or tap **Re-Upload** on any individual shot detail to upload manually

All DYE metadata (bean, grinder, enjoyment, notes) is included in the upload. If you discussed the shot with the AI assistant, the AI's recommendation is also included in the upload metadata.

### AI Shot Analysis

From any shot detail view, tap the **AI button** to discuss that shot with the AI assistant. The AI receives the full shot data as context.

---

## 9. Layout Editor

The Layout Editor (v1.3.0+) lets you customize every zone of the idle screen.

Access: **Settings → Layout**, or the web interface burger menu → **Layout Editor**.

![Layout settings page showing Status Bar widget list and live preview](images/settings-layout.png)

### Available Zones

- **Top bar**: Status indicators
- **Left / Center / Right zones**: Main content area
- **Bottom bar**: Action buttons, settings, history shortcut

### Available Widgets

| Widget | Description |
|--------|-------------|
| Action Buttons (Espresso/Steam/Water/Flush) | Main operation buttons with pill rows |
| Temperature | Group head temperature readout |
| Weight | Scale weight readout |
| Water Level | Tank level indicator |
| Online Status | Connection indicator |
| Custom Text | HTML text with template variables |
| Weather | 4-hour compact or 24-hour scrollable forecast |
| Flip Clock | Retro split-flap clock display |
| Spacer | Empty space for layout control |

### Custom Text Widget

The Custom Text widget supports **template variables** for live data:

| Variable | Description |
|----------|-------------|
| `%TEMP%` | Group head temperature (°C) |
| `%STEAM_TEMP%` | Steam temperature (°C) |
| `%PRESSURE%` | Current pressure (bar) |
| `%FLOW%` | Current flow rate (mL/s) |
| `%WEIGHT%` | Current scale weight (g) |
| `%PROFILE%` | Active profile name |
| `%DOSE%` | Dose (g) |
| `%RATIO%` | Brew ratio |
| `%TIME%` | Current time (HH:MM) |
| `%DATE%` | Current date |

Example:
```html
<span style="color:orange; font-size:48px; font-weight:bold">%STEAM_TEMP%°</span>
<br><span style="color:grey; font-size:18px">Steam Temperature</span>
```

The AI assistant can generate custom text HTML for you — describe what you want and it will write the code.

### Community Widget Library

The Widget Library (v1.4.1+) in the web interface lets you browse, download, and share layout widgets with the community through decenza.coffee.

---

## 10. Screensavers

Screensavers activate after a configurable idle timeout.

**Available screensavers:**

| Type | Description |
|------|-------------|
| **Video/Images** | Loops uploaded videos and images |
| **Flip Clock** | Retro split-flap clock |
| **3D Pipes** | Windows 95-style animated pipes |
| **Shot Map** | Live community map from decenza.coffee |
| **Strange Attractors** | Animated mathematical attractor patterns |
| **Turn off display** | Blank screen (most power-efficient) |

Configure in **Settings → Screensaver**:

![Screensaver settings with Auto-Wake schedule, Video Category selector, and Display type](images/settings-screensaver.png)

- **Screen: Sleep after** — how long before the screen turns off completely
- **Screensaver: Dim after / Dim amount** — when and how much to dim before full sleep
- **Auto-Wake** — scheduled wake days/time, plus the **Stay awake** duration that keeps the machine on after it wakes (see [Auto-Wake / Auto-Sleep](#14-automation))
- **Video Category** — select which video/image category to rotate
- **Display Type** — Videos & Images, Flip Clock, 3D Pipes, Shot Map, Strange Attractors, or Turn off
- **Override system screen timeout** — enable this so Decenza controls the screen; without it, Android's own screen-off timer may blank the display before the screensaver activates

### Uploading Custom Media

1. Enable the web server: **Settings → Data → Enable Server**
2. Open `http://<tablet-ip>:8888` in a browser
3. Burger menu → **Upload images**
4. Uploaded content rotates in the screensaver

### Screensavers as Layout Widgets

From v1.4.1, non-video screensavers (including the flip clock) are also available as **layout widgets**, so you can display them directly on the idle screen.

---

## 11. AI Assistant

### Setup

![AI Settings showing provider selector, API key field, and estimated cost](images/settings-ai.png)

1. Go to **Settings → AI**
2. Choose a provider:
   - **Anthropic (Claude)** — Recommended; strong espresso reasoning (~$0.01/shot)
   - **OpenAI (ChatGPT)** — Widely used alternative
   - **Google Gemini** — Budget option
   - **OpenRouter** — Access multiple models via one API key
   - **Ollama** — Local/offline AI at no API cost
3. Enter your **API key** (obtained from the provider's developer console)
4. Tap **"Test Connection"** to verify
5. Tap **"Continue Chat"** to open the AI conversation panel

### Using the Dialing Assistant

The AI assistant is accessible from:
- Shot detail views (tap the AI button)
- The post-shot review screen
- A dedicated chat button (if added to the layout)

The AI receives your full shot data as context — curves, profile, bean info, history — and can suggest grind adjustments, temperature changes, or profile switches.

From **v1.2.9**, conversation history persists across app restarts for multi-session dialing-in.

---

## 12. MCP Server (AI Agent Control)

From **v1.6.0**, Decenza includes a **Model Context Protocol (MCP) server** — a standard that lets external AI agents like Claude Desktop connect directly to your DE1. Unlike the in-app AI (which sends requests to a cloud provider through a chat interface), an MCP-connected AI runs locally and has direct, real-time access to the machine.

The MCP server exposes a broad tool set across seven categories — machine state, machine control, shot history, profiles, settings, scale, and BLE devices — plus seven live resources for push notifications. An external AI agent can do nearly everything the on-screen UI can do: start shots, edit profiles, switch themes, scan for BLE devices, trigger backups, and more.

### Setting Up

The MCP server runs inside Decenza on **any platform** (Android tablet, iOS, Windows, macOS, Linux). Claude Desktop on your **Mac or Windows computer** connects to it over your local WiFi network. The Claude iOS and Android apps are not currently supported as MCP clients.

#### On the tablet — turn both servers on first

> **Important:** complete both of the steps below in Decenza before you open anything in your computer's browser. The setup page lives inside the running app — if either toggle is off, the page won't load (web server off) or the install will fail later (MCP off).

1. **Enable the web server.** Go to **Settings → Data → Enable Server** (see [§13 Web Server](#13-web-server-remote-access)). The MCP server runs on the same port (8888) and shares its authentication, so the web server has to be on for any `/mcp/*` URL to respond.
2. **Enable MCP.** Go to **Settings → AI → MCP Server** and toggle **Enable MCP Server**. The MCP endpoint (`http://<tablet-ip>:8888/mcp`) becomes reachable; access level and confirmation defaults are set on this page too.

Confirm both are on before moving to the computer.

#### On your computer

3. **Install [Claude Desktop](https://claude.ai/download)** if you don't already have it. Mac or Windows only.
4. **Open `http://<tablet-ip>:8888/mcp/setup` in a browser.** This page is generated by Decenza itself, detects your OS, and shows the exact install command to copy. It also displays the live MCP enabled/disabled status, the active tool count, and uninstall instructions. If the page doesn't load, the web server is still off — go back to step 1.
5. **Run the install command in a terminal.** It will be one of:
   - **macOS / Linux:** `curl -fsSL http://<tablet-ip>:8888/mcp/install.sh | bash`
   - **Windows (PowerShell):** `powershell -c "irm http://<tablet-ip>:8888/mcp/install.ps1 | iex"`

   The script installs **Node.js** if you don't already have it, then writes the Decenza MCP server entry into Claude Desktop's config so Claude can find your DE1 over the network.
6. **Quit and reopen Claude Desktop** so it picks up the new MCP server.
7. **Ask Claude:** *"What's the current state of my espresso machine?"* If you see live water level, profile, and machine phase in the answer, you're connected.

To remove the connection later, the same `/mcp/setup` page shows the matching uninstall command.

### Access Levels

Three tiers of permission control how much the AI can do:

| Level | What the AI can do |
|-------|--------------------|
| **Monitor Only** | Read machine state and live telemetry, browse shot history, read profiles and settings — no control |
| **Control** | Everything above, plus: wake/sleep the machine, start/stop espresso/steam/hot water/flush, skip frames, tare the scale, run backups, scan and connect BLE devices, control MQTT |
| **Full Automation** | Everything above, plus: switch profiles, edit profile parameters, create/delete profiles, change settings, delete shots, apply themes |

### Confirmation

Decenza uses a **hybrid confirmation system** because you may be at the machine (physically tending a shot) or at your desk (chatting with the AI):

| Setting | Behavior |
|---------|----------|
| **None** | All allowed commands execute immediately |
| **Dangerous Only** | Machine-start operations (espresso, steam, hot water, flush) show a dialog **on the tablet** with a 15-second auto-deny timeout. Profile and settings changes ask the AI to confirm with you **in chat** before re-calling the tool. |
| **All Control** | Every control and write command requires confirmation through the appropriate channel |

The two channels exist by design: when you're at the machine, the dialog goes where your eyes are; when you're at your desk, the AI confirms in the conversation you're already having.

### What the AI Can Do

#### Machine state and live telemetry

- Current phase (idle, heating, ready, pouring…), connection status, water level (ml + mm), firmware version, active profile name
- Live pressure, flow, temperature, scale weight, and goal values
- During an active shot, the full time-series so far (not just the latest sample), so the AI can detect channeling or stalling mid-shot
- Steam-system health metrics (recent steam-out events, water-supply observations) for diagnosing steam-pour quality

#### Shot history

- List shots with filters: date range, profile, bean, enjoyment rating, paginated
- Full shot record with curves for any shot
- Per-shot debug log (BLE frames, phase transitions, stop-at-weight events, flow calibration entries) for deep diagnostic work
- Compare shots side by side with auto-computed diffs — 3 at a time with sliding-window navigation
- Update any metadata field — enjoyment, notes, dose, yield, bean info, grinder settings, barista, TDS, EY
- Delete shots *(Full Automation only)*

#### Profiles

- List all available profiles
- Read the active profile and its editable recipe parameters (tailored to its editor type — D-Flow, A-Flow, Pressure, Flow, Advanced)
- Switch the active profile
- Edit recipe parameters (temperature, flow targets, dose, yield, etc.) — frames are regenerated and uploaded to the machine automatically
- Save edits to disk
- Create a new blank profile in any editor type
- Delete a profile (built-in profiles revert to the original built-in version)

#### Machine control *(Control level or above)*

- Wake or sleep the DE1
- Start espresso, with optional **per-shot brew overrides** — dose, yield, temperature, grind — that match the BrewDialog you'd see in the UI; overrides apply to that shot only and do not permanently change the profile
- Start steam, hot water, or flush
- Stop the current operation
- Skip to the next profile frame

> **Note:** machine-start commands only fully work on DE1 v1.0 *headless* machines. Most machines with a Group Head Controller (GHC) require a physical button press to start a shot.

#### Scale *(Control level or above)*

- Get current weight and flow rate
- Tare (zero) the scale
- Start, stop, or reset the scale's built-in timer

#### BLE devices *(Control level or above)*

- List discovered DE1 machines and scales
- Start a fresh BLE scan
- Connect to a DE1 by BLE address
- Connect or disconnect a scale
- Read the live connection status of the DE1 and scale

#### Settings — full read/write parity

The AI can read every setting Decenza exposes and write any setting that is not sensitive (API keys and passwords are excluded). Coverage spans every Settings tab:

- **Preferences** — theme mode, dark/light theme names, auto-sleep, post-shot review timeout, extraction view, smart charging, steam options, refill kit override, per-screen scale, flow calibration
- **Connections** — saved DE1 and scale addresses, scale type, USB scale toggle, known scales
- **Espresso / Steam / Water / Flush** — temperatures, durations, presets, target volumes, vessel sizes
- **DYE (Dial Your Espresso)** — dose, bean info, grinder, burrs
- **Screensaver** — type, timeout, brightness, custom video selection
- **Accessibility** — TalkBack/VoiceOver options, TTS volume, tick sounds, extraction announcements
- **AI** — provider, model, MCP toggles, Discuss Shot app
- **History / Data** — grouping, sort order, backup/restore
- **Themes** — apply a preset theme by name (`Default Dark`, `Default Light`, or any user-created theme)
- **Home Automation (MQTT)** — broker URL, topic, enabled toggle, plus connect/disconnect/publish-discovery actions
- **Update / Language / Battery / Heater / Auto-favorites** — full coverage

The AI can also reset stop-at-weight learning data and clear flow calibration multipliers from the settings tools.

#### Housekeeping *(Control or Full Automation level)*

- **Backup** — `backup_now` triggers an immediate backup of the database, settings, profiles, and media files
- **Apply theme** — switch to a preset theme by name *(Full Automation)*
- **MQTT** — connect to or disconnect from the broker, and publish Home Assistant discovery messages
- **Debug log** — fetch the persisted app debug log for diagnostics (paginated)

#### Live updates (push notifications)

The MCP server exposes **resources** the AI can subscribe to for real-time updates without polling:

| Resource | What changes trigger a notification |
|---|---|
| `decenza://machine/state` | Phase changes (idle → heating → ready → pouring …), connection events, water-level updates |
| `decenza://machine/telemetry` | 1 Hz throttled live pressure / flow / temperature / weight during a shot |
| `decenza://shots/recent` | A new shot is saved — used for the dialing-in flow |
| `decenza://profiles/active` | The active profile changes |
| `decenza://profiles/list` | A profile is added, edited, or deleted |
| `decenza://debug/log` | Full persisted debug log + memory snapshot (on demand) |
| `decenza://debug/memory` | RSS, peak RSS, QObject count, memory samples (on demand) |

This is what makes "Claude noticed I just pulled a shot" possible — the dialing-in flow uses `decenza://shots/recent` to detect new shots without polling.

### Dialing In with Claude Desktop

The most powerful use case is using Claude Desktop as your shot-by-shot dialing advisor:

1. Pull a shot — Claude is notified instantly via the `decenza://shots/recent` resource
2. Claude calls `dialing_get_context` and gets the full picture in one call: shot curves, profile recipe, per-profile knowledge, your last several shots with the same profile family, bean metadata, grinder context (your observed setting range and step size), and espresso reference tables
3. Claude analyzes the shot using its own reasoning and suggests changes
4. If you approve, Claude calls `settings_set` to adjust grind, dose, temperature, or yield directly — or `profiles_set_active` to suggest a different profile
5. Tell Claude how the shot tasted — it records your notes via `shots_update` and tracks your dialing progress across sessions

Unlike the in-app AI, there is no per-shot API cost: Claude Desktop runs locally and calls tools directly. Claude can also maintain a long conversation across many shots without context trimming.

### Discuss Shot

The **Discuss** button on the shot review screen and shot detail page opens your preferred AI app. When MCP is connected, that AI immediately has full shot context via the MCP tools and can start advising without you pasting anything.

You can also add a **Discuss layout widget** to your idle screen via the Layout Editor — tap once and the configured AI app opens with the most recent shot in scope, no shot-review navigation needed.

Configure which app opens in **Settings → AI → Discuss Shot**: Claude, Claude Desktop, ChatGPT, Gemini, Grok, a custom URL, or None to hide the button entirely. When MCP is not connected, tapping Discuss copies a formatted shot summary to the clipboard for pasting into any AI chat.

### Security and Limits

The MCP server is **disabled by default** — you must explicitly enable it. It runs on the same port as the web server (8888). If you secure the web server with HTTPS + TOTP authentication, the MCP server inherits the same protection.

Server-side limits:

- **Rate limit** — max 60 control + settings calls per minute per session (read tools are unrestricted)
- **Sessions** — max 8 concurrent MCP sessions; max 4 concurrent SSE (push-notification) streams
- **Idle timeout** — a session that goes 30 minutes without activity is cleaned up
- **Access enforcement** — tools outside the configured access level are filtered from the tool list and rejected if called anyway
- **State validation** — control tools verify the machine is in a valid state before executing (e.g., you cannot start espresso unless the DE1 is in Ready)

---

## 13. Web Server (Remote Access)

### Enabling

**Settings → Data → Enable Server** → toggle on. The IP address and port (default 8888) are shown.

Access from any browser on the same network: `http://<tablet-ip>:8888`

![Web interface showing shot history grid with search bar, Keywords button, and shot cards](images/web-shot-history.png)

The web interface shows shots as cards in a grid — profile, dose → yield, ratio, time, bean, and rating. The same keyword search syntax works here as in the app. Click any card to open the full shot graph and metadata.

The burger menu (☰, top-right) gives access to everything else:

![Web interface burger menu showing Put to Sleep, Remote Control, Layout Editor, Theme Editor, Backup and more](images/web-menu.png)

| Menu item | Function |
|-----------|---------|
| Put to Sleep | Sleep the DE1 remotely |
| Shot History | Return to shot list |
| Remote Control | Control the DE1 from the browser |
| AI and Web Service Connections | Configure AI provider and Visualizer credentials |
| Download Database | Download raw SQLite shots database |
| Upload Screensaver Media | Add images/videos for the screensaver |
| Layout Editor | Customize the idle screen layout |
| Theme Editor | Adjust colors (full preview, CRT shaders) |
| Download Backup | Full data ZIP backup |
| Restore Backup | Restore from a ZIP |
| AI Conversations | Browse AI chat history |
| Debugging Tools | View/download debug logs |
| Community Widget Library | Browse, download, and share layout widgets |
| Update App | Upload a new APK directly from the browser |

### Security (HTTPS + TOTP)

From **v1.5.5**, secure the web server for internet access:

1. Enable **HTTPS** in server settings
2. Set up **TOTP** (a 2-factor authentication code from an authenticator app like Google Authenticator)
3. Access now requires the TOTP code on each login

---

## 14. Automation

### MQTT (Home Automation)

Decenza can publish machine state to an MQTT broker (e.g., Home Assistant, Node-RED).

![MQTT settings showing broker config, publishing options, and Home Assistant auto-discovery](images/settings-mqtt.png)

**Configure in Settings → MQTT:**
- Broker address and port
- Username/password (if required)
- **Publish Interval** — how often to send telemetry (default 1 second)
- **Retain Messages** — broker keeps last value for new subscribers
- **Home Assistant Auto-Discovery** — automatically creates sensors and switches in HA; tap "Publish Discovery Now" to trigger immediately

**Published topics:**
- `decenza/phase` — current machine phase ("idle", "heating", "ready", "espresso", etc.)
- `decenza/pressure` — pressure (bar)
- `decenza/flow` — flow rate (mL/s)
- `decenza/temperature` — brew water temperature (°C)
- `decenza/water_level` — tank level

**Remotely switch profiles** (v1.2.9+): publish a profile name to `decenza/profile/set`.

### Auto-Wake / Auto-Sleep

Schedule the DE1 to turn on automatically and stay on through your morning.

**Settings → Screensaver → Auto-Wake:**
- Choose the **days** and the **wake time** (e.g., 7:00 AM)
- Set the **Stay awake** duration — how long to keep the machine on after the wake time (e.g., 8 h; up to 12 h)

**How the stay-awake window works:**

- The window runs from the wake time to *wake time + Stay-awake duration* — e.g. wake 7:00 AM, stay awake 8 h → the machine stays on until 3:00 PM.
- **Inside the window the machine stays on no matter what.** The schedule takes priority over the normal auto-sleep timeout, so the machine won't drop to sleep just because nobody pulled a shot for a while.
- This holds even if the app wasn't running at the exact wake minute, you turned the machine on yourself, or the tablet had paused the app in the background. The window is checked against the clock continuously, not armed once at the wake moment.
- A window may run past midnight — e.g. wake 10:00 PM, stay awake 8 h → on until 6:00 AM.
- **Outside the window**, the normal auto-sleep / idle timeout applies as usual.

> **Upgrading from an older version:** the machine now reliably stays on for the **full** duration you set. Earlier versions could sleep early (typically after the idle timeout) when the app wasn't running at the exact wake time — common on tablets that suspend the app overnight. If the machine now stays hot longer than you're used to, lower the **Stay awake** duration in **Settings → Screensaver**.

### Decenza Pocket (Companion App)

**Decenza Pocket** ([GitHub releases](https://github.com/Kulitorum/DecenzaPocket/releases)) is a separate Android/iOS app for remote monitoring and control:

- Wake or sleep the machine from anywhere in the world (after initial WiFi pairing)
- View a live screenshot of the tablet
- Home-screen widget for one-tap power toggle

**Setup**: Install Pocket on your phone and connect to the same WiFi as the tablet — the devices pair automatically. After pairing, Pocket works over the internet.

---

## 15. Home Screen Widget

*New in v1.7.6.*

The Home Screen widget shows your DE1's current state and most recent espresso at a glance, without opening the app. Available on **iOS** and **Android**. Tap the widget to open Decenza.

### What it shows

- **Machine state** — `Sleep`, `Idle`, `Heating`, `Ready`, `Preheating`, `Pouring`, `Steaming`, `Hot Water`, `Flushing`, and so on.
- **Temperature**, rendered for the current state:
  - Heating → `Heating 84 → 93 °C` (current → target)
  - Ready → `Ready · 93 °C`
  - Steaming → `138 °C steam`
- **Last shot** (medium/large sizes only) — yield and duration of your most recent saved espresso, e.g. `Last: 36.1g · 28s`.
- **Connection / freshness**:
  - When Decenza isn't connected to the DE1, the widget shows `Disconnected — Tap to open`. It never displays a temperature as if it were current when the app is disconnected.
  - When the displayed data is older than about 3 minutes the widget appends `updated N min ago` so you can tell at a glance it's not live.

Two widget sizes are supported on iOS (Small and Medium); Android widgets are resizable. The **Small** size shows only the machine state and temperature — long state labels would otherwise be truncated. **Medium** and larger sizes also show the last-shot summary and the freshness line.

> The widget is **read-only** — it doesn't control the machine. Tap it to open the app for anything else.

### Adding the widget — iOS

1. Long-press an empty area of the Home Screen until the icons jiggle.
2. Tap the **+** button at the top-left, then search for **Decenza**.
3. Pick a size (Small or Medium), tap **Add Widget**, then **Done**.

> **Requires iOS 17 or later** and Decenza installed from the App Store. After installing or updating Decenza, open the app once so it can publish its first status snapshot — the widget will then start showing real values.

### Adding the widget — Android

1. Long-press an empty spot on the Home Screen and choose **Widgets**.
2. Scroll to **Decenza** and drag it onto the Home Screen.
3. Drag the corner handles to resize. Taller widgets reveal the last-shot and freshness lines.

> **Requires Android 9 (API 28) or later.** The widget reads data the running app writes, so Decenza needs to have run at least once on the current boot for the widget to show live status.

### How updates work

- **Android**: while Decenza is running and connected to the DE1 (including when the app is in the background, thanks to the BLE foreground service), the widget refreshes promptly on every state change.
- **iOS**: while Decenza is connected (including backgrounded, thanks to Bluetooth background mode), the widget reads the latest snapshot the app publishes. iOS refreshes widgets on its own schedule; an instant push refresh from the app isn't currently supported on iOS, so during very fast state changes you may briefly see slightly stale data — the freshness line keeps it honest.

The widget shows the most recent **saved** espresso. Aborted shots and steam sessions don't update the last-shot line.

### Troubleshooting

- **Widget is stuck on "Disconnected"** while the app is connected:
  - On **iOS**, force-quit and reopen Decenza so it republishes the snapshot.
  - On either platform, make sure the device hasn't been low on memory (the OS can reclaim the app process; once Decenza re-runs the widget will update).
- **Last shot isn't updating**: the widget shows the most recent shot that was **saved** to Shot History. If you have auto-save turned off and don't keep the shot, the widget won't display it.
- **Widget isn't in the picker**: open Decenza at least once after a fresh install or update, then return to the widget picker. On iOS, also confirm you're on iOS 17 or later.

---

## 16. Data Management

### History & Data Settings

![History & Data settings showing shot history, backup, share data, and export options](images/settings-history-data.png)

This settings tab centralizes all data management: Auto-Favorites, Auto-Upload to Visualizer, device-to-device transfer, backup/restore, and DE1 app import.

### Device-to-Device Transfer

Transfer all data (profiles, shots, settings, AI conversations) between two Decenza devices over WiFi — works across platforms (Android → iOS, Android → Windows, etc.).

1. **Source device**: Settings → Data → **Enable Server**
2. **Target device**: Settings → Data → **Search for Devices**
3. Select the source device from the list
4. Choose what to import: **All**, or individually (Profiles, Shots, Settings, Media, AI history)
5. Tap **Import** — data transfers over WiFi

### Backup and Restore

**Automatic backups** (v1.5.5+): Decenza backs up all data daily. Backups survive app reinstalls.

**Manual backup**: Web interface burger menu → **Backup** → download a `.zip` file.

**Restore**: Web interface burger menu → **Restore** → upload a `.zip` → select which data types to restore.

### Importing from the DE1 App

**Profiles**: Double-tap Espresso → Import → **"Tablet"** — scans the de1app profile folder on the same device.

**Shot history**: Settings → Data → **Import from DE1 App** — converts de1app shot files to Decenza's SQLite database, including all DYE metadata.

### Obsidian Integration

From **v1.3.3**, an Obsidian plugin lets you browse and embed shot data in your Obsidian vault. Find it in the GitHub repository under `obsidian-plugin/`. Connect it to Decenza's REST API over your local network.

---

## 17. Settings Reference

### Connections

![Connections settings showing Machine status and Scales/Refractometer panel](images/settings-connections.jpeg)

- **Machine** — DE1 connection status, firmware info; BLE scan
- **Scales / Refractometer** — shows connected device, known devices list, Forget button
- **Serial USB** — poll for USB-connected DE1 (disable to save battery)
- **Scale connection alerts** — popup when scale disconnects
- **Keep scale connected when DE1 sleeps** — recommended off for battery-only scales

### Machine

![Machine settings part 1: Battery Charging, Steam Heater, Theme Mode, Extraction View, Water Level](images/settings-machine-1.png)

![Machine settings part 2: Shot Map, Shot Review Timer, Screen Zoom, Refill Kit, Pocket Integration, Simulation Mode](images/settings-machine-2.png)

- **Battery Charging** — Smart Charging Mode: Off (always charge), On (55–65%), Night (90–95%) to extend battery lifespan
- **Steam Heater** — Keep heater on when idle; Auto flush wand after N seconds; Two-tap to stop steaming
- **Theme Mode** — Follow system theme; choose Dark and Light theme variants
- **Extraction View** — Shot Chart or Cup Fill visualization during espresso
- **Water Level** — Show in ml; Water Refill Threshold (mm)
- **Shot Map** — Share shots on the global map at decenza.coffee; location is approximated to ±11 km for privacy
- **Shot Review Timer** — Return to idle after N minutes of reviewing a shot
- **Screen Zoom** — Configure zoom per screen
- **Pocket Integration** — Allow Decenza Pocket app remote viewing/control
- **Simulation Mode** — Use the app without a connected DE1

### Calibration

![Calibration settings showing flow calibration, Weight Stop Timing, Heater Calibration, and Steam Health](images/settings-calibration-1.png)

- **Flow Calibration** — per-profile multiplier written to the DE1 flow sensor. When auto calibration is enabled (default), this updates automatically after every 5 qualifying shots using your Bluetooth scale as ground truth. The current factor and "auto" or "global" source label are shown on the Profile Info page. Tap **Clear** to reset a profile's calibration; toggle **Disable auto calibration** to manage the multiplier manually. See [Auto Flow Calibration](#auto-flow-calibration).
- **Weight Stop Timing** — the learned drip lead time for Stop-at-Weight. Adapts automatically after 4–5 shots; tap **Reset** to clear and let it re-learn (e.g., after changing your scale or basket).
- **Heater Calibration** — fine-tune the steam heater's warm-up behaviour for consistent steam temperature from first use.
- **Enable virtual scale** — use DE1 flow data as a simulated scale when no Bluetooth scale is connected. Flow-derived weight is less accurate than a real scale but enables SAW and yield tracking without hardware.
- **Prefer Weight over Volume** — when a Bluetooth scale is paired, ignore SAV and rely on SAW alone. Useful when scale accuracy is higher than the DE1 flow sensor for your profile type.
- **Steam Health** — longitudinal tracking of steam pressure and temperature. Shows warning bars when readings drift from your clean-machine baseline, indicating scale buildup in the steam circuit. Tap **Reset** after descaling to establish a new baseline. See [Steam Health](#steam-health).

### Shot History

- **Auto-Favorites** — enable dynamic pill row from recent bean+profile combinations
- **Auto-upload to Visualizer** — send each shot automatically

### AI

- **Provider** — OpenAI, Anthropic, Gemini, OpenRouter, Ollama
- **API Key** — stored locally, never uploaded
- **Model** — provider-specific model selection
- **MCP Server** — enable for external AI agent control
- **Auto-show after shot** — dial-in suggestions after each extraction

### Data

- **Enable Server** — web server toggle; shows IP and port
- **Search for Devices** — device-to-device transfer
- **Backup Now / Restore** — manual backup/restore

### Theme

- Color customization and palette generator (see [Themes](#18-themes-and-language))

### About

The **About** tab (Settings → About) shows the current app version, build number, and platform. It also surfaces DE1 firmware status and the software update panel.

![Settings About tab showing version, DE1 firmware status, and software update controls](images/settings-about.png)

- **Current Version** — app version, build number, and platform (Android/iOS/Windows/etc.)
- **DE1 Firmware** — shows the current firmware version with an "Up to date" or "Update available" indicator. Tap **Manage** to open the Firmware tab, where you can check for updates, install them over Bluetooth, or downgrade. Decenza updates the DE1 directly — **you do not need the original Decent tablet or any other app.** See [DE1 Firmware Updates](#de1-firmware-updates).
- **Software Updates** — Check Now, Download & Install, or What's New; update notes displayed inline
- **Auto-check for updates** — polls for new releases hourly
- **Include beta versions** — opt into pre-release builds
- **Support This Project** — link to support the developer

### DE1 Firmware Updates

Decenza includes a complete DE1 firmware updater. **No Decent tablet, no de1app, no other software needed** — you can keep your machine's firmware current from any phone, tablet, or computer where Decenza is installed.

Updates transfer over Bluetooth in three phases: erase the inactive flash bank, upload the new firmware in chunks, then verify. The DE1 uses **dual-bank flash** — the currently-running firmware is never touched until verification succeeds, so a failed or interrupted update cannot brick the machine. A power-cycle after verify switches the active bank to the new firmware.

Two firmware channels are available:

| Channel | Description | Who should use it |
|---------|-------------|-------------------|
| **Stable** (default) | The same firmware Decent ships to all de1app users | Everyone |
| **Nightly** (opt-in) | Pre-release builds from Decent's nightly channel | Testers and early adopters |

**Update time on Android** is typically 15–20 minutes — Android's BLE stack serialises write acknowledgements at ~30 ms each, and a firmware image is ~29,000 chunks. On macOS and desktop platforms the same update takes 2–3 minutes. The upload runs in the background; you can use other parts of the app while it proceeds.

Decenza checks for a new firmware version 30 seconds after startup (at most once per week). The check is a lightweight HTTP request that only downloads the 64-byte header — the full ~580 KB image is only downloaded when you tap "Update now".

Downgrading is supported (matching de1app behaviour) — the Firmware tab labels the action "Downgrade now" and shows both the installed and available version.

To manage firmware: **Settings → About → DE1 Firmware → Manage**.

### Language

- System language or manual override
- Browse and customize individual translation strings

### Accessibility

- Text-to-Speech enable/disable
- Tick sounds during extraction
- Phase announcement settings

---

## 18. Themes and Language

### Changing the Theme

Go to **Settings → Themes**. The left panel lists all color roles; tap one to edit it on the right.

![Themes settings showing color role list, HLS sliders, and Random Theme button](images/settings-themes.png)

- **Color list** — Background, Surface, Primary, Primary Contrast, Secondary, Text, and more
- **Edit panel** — enter a hex code or use RGB/HLS sliders; Copy/Paste for sharing exact values
- **Default Dark / Default Light** — reset to built-in defaults
- **+ Save** — save the current color as a named preset
- **Random Theme** — generate a harmonious color palette instantly

For CRT shaders, live preview, and additional theme options, use the web interface: enable the web server and visit `/themes`.

### Language and Accessibility

![Lang & Access settings showing language list, translation panel, and accessibility controls](images/settings-lang-access.png)

**Languages**: Decenza is translated into approximately 66 languages and automatically uses your device's system language. To add, update, or switch a language: **Settings → Lang & Access → Languages**. Tap **"Browse & Customize Strings"** to edit individual translation strings.

**Accessibility**: Enable screen reader support, voice announcements, and frame tick sounds from the right panel. See [Section 19](#19-accessibility) for full details.

---

## 19. Accessibility

### TalkBack (Android) and VoiceOver (iOS)

Decenza provides full screen reader support. Blind users can operate the machine completely independently.

**Interaction model:**
- **First tap** — announces the element's label, value, and state
- **Second tap** — activates the element

This means navigating the app feels natural with TalkBack/VoiceOver's standard swipe-to-next/previous gestures.

**During extraction:** Value inputs announce the parameter name and units when changed (e.g., "Brew temperature: 93°C"). Each profile frame transition is signaled with a configurable **tick sound**.

**Configuring accessibility:**
- **Settings → Accessibility** — enable/disable TalkBack integration, audio feedback, tick sounds, and specific announcements

### Font Scaling

Each page has an individual **zoom setting** in the Layout Editor, letting you scale text independently per zone.

---

## 20. Troubleshooting

### Cannot Connect to DE1

1. Fully close the de1app (not just minimize)
2. Wake the DE1 (press its power button)
3. Restart Decenza
4. Check Bluetooth is enabled on the tablet
5. Check Location permission is granted (required for BLE on Android): Android Settings → Apps → Decenza → Permissions
6. Disable battery optimization for Decenza

### Cannot Connect to Scale

1. Ensure the scale is on and in pairing mode
2. Tap the "Scale not found" banner in the top bar
3. Or: Settings → Connections → Scan Devices
4. Make sure the de1app is fully closed
5. Some scales require being within 30cm for initial pairing

### Graphs Not Appearing During Shots

1. Verify DE1 connection shows firmware version in Settings → Connections
2. Check Location and Bluetooth permissions
3. Disable battery optimization for Decenza
4. If Android Developer Options has animation scales set to 0x, restore them to 1x
5. Reinstall from the latest APK

### Shots Stop Unexpectedly Early

Check the profile's **stop-at-volume (SAV)** and **stop-at-weight (SAW)** settings in the profile editor. A value of **0 disables** that stop condition. If both are non-zero, whichever triggers first stops the shot.

### Purple Flashing Group Head

The DE1 received an empty or invalid profile. Re-import your profiles from the profile list using the **Overwrite** option.

### App Behaves Strangely After Update

Reinstall the APK directly from the [GitHub releases page](https://github.com/Kulitorum/Decenza/releases) for a clean install.

### Getting Debug Logs

1. **Settings → Data → Enable Server**
2. Open `http://<tablet-ip>:8888` in a browser
3. Burger menu → **Debug** → Download Log (system log)
4. For shot-specific issues: open a shot in the web interface → debug log link at the bottom of the shot page

### Submitting Bug Reports

If you've found a bug, open an issue at **https://github.com/Kulitorum/Decenza/issues**. Include:
- Decenza version number
- Device model and Android/iOS version
- Steps to reproduce
- System debug log
- Shot debug log (if shot-related)
- Screenshot or screen recording if helpful

If you're not sure whether something is a bug or just unexpected behaviour, the **[Decent Diaspora community on Basecamp](https://3.basecamp.com/3671212/buckets/7351439/messages/9472074660)** is the best place to ask — other users and the developer are active there and can help you figure out if it needs a GitHub issue.

---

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

---

## Appendix B: Glossary

| Term | Definition |
|------|------------|
| **BLE** | Bluetooth Low Energy — wireless protocol used by the DE1 and scales |
| **D-Flow** | Profile type: flow-driven extraction with pressure limit |
| **A-Flow** | Profile type: hybrid pressure-then-flow extraction |
| **SAW** | Stop-At-Weight — stops the shot when scale reaches target yield |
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

---

## Appendix C: Supported Scales

Decenza supports 13+ Bluetooth scales, including:

- Decent Scale
- Skale (v1 and v2)
- Acaia Lunar / Pearl / Pyxis
- Felicita Arc and others
- Eureka Precisa
- Bookoo
- Atom Heart Éclair
- Difluid
- Hiroia
- Solo Barista
- Timemore
- Varia Aku
- Hario V60
- Weightman

If your scale is not listed, check the [GitHub issues page](https://github.com/Kulitorum/Decenza/issues) — community members have contributed support for additional models.

---

## Appendix D: File Locations (Advanced)

For users who need to access Decenza's files directly:

| Data | Path |
|------|------|
| Profiles | `{AppData}/profiles/` (`.json` files) |
| Shot database | `{AppData}/shots.db` (SQLite) |
| Settings | `{AppData}/settings.json` |
| Debug logs | `{AppData}/debug.log` |
| Media | `{AppData}/media/` |

**Platform-specific AppData paths:**
- **Android**: `/data/data/io.github.kulitorum.decenza_de1/` (requires root to access directly; use app's Backup feature instead)
- **iOS**: In the app's sandboxed container (use app's Backup feature)
- **macOS**: `~/Library/Application Support/io.github.kulitorum.decenza_de1/`
- **Windows**: `%APPDATA%\DecentEspresso\Decenza\`
- **Linux**: `~/.local/share/DecentEspresso/Decenza/`

> On Android and iOS, direct file access is restricted by OS sandboxing. Use Decenza's built-in Backup/Restore and Import/Export features instead of accessing files directly.

---

*For the latest changes, community discussion, and bug reports, visit the [GitHub repository](https://github.com/Kulitorum/Decenza).*
