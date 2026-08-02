# Decenza User Manual

> **New here?** Start with the **[Quick Start](Quick-Start)** — it takes you from install to your first drink in a few minutes. This manual is the full reference for when you want the details.

---

## Table of Contents

1. [Getting Started](#1-getting-started)
2. [Connecting Your Machine and Scale](#2-connecting-your-machine-and-scale)
3. [The Idle Screen](#3-the-idle-screen)
4. [Profiles](#4-profiles)
5. [Recipes](#5-recipes)
6. [Espresso](#6-espresso)
7. [Steam](#7-steam)
8. [Hot Water and Flush](#8-hot-water-and-flush)
9. [Shot History](#9-shot-history)
10. [Layout Editor](#10-layout-editor)
11. [Screensavers](#11-screensavers)
12. [AI Assistant](#12-ai-assistant)
13. [MCP Server (AI Agent Control)](#13-mcp-server-ai-agent-control)
14. [Web Server (Remote Access)](#14-web-server-remote-access)
15. [Automation (MQTT, Auto-Wake, Decenza Pocket)](#15-automation)
16. [Home Screen Widget](#16-home-screen-widget)
17. [Data Management](#17-data-management)
18. [Settings Reference](#18-settings-reference)
19. [Themes and Language](#19-themes-and-language)
20. [Accessibility](#20-accessibility)
21. [Troubleshooting](#21-troubleshooting)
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

Decenza checks GitHub Releases for new versions and shows a prompt when an update is available. You can also update via the web interface (see [Web Server](#14-web-server-remote-access)). iOS updates go through the App Store and typically arrive 2–3 days after other platforms.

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

From v1.2.1, Decenza automatically reconnects to a scale if it disconnects mid-session. Retries start
quickly (5 s, then 30 s, then once a minute) and slow to once every 5 minutes if the scale stays away
for about ten minutes — it is almost certainly switched off at that point, and the constant scanning
costs battery. Anything that suggests you are back at the machine restarts the fast retries
immediately: waking the DE1, dismissing the screensaver, switching back to the app, or tapping
**Scan Devices**.

> **Note**: If no scale is connected, Decenza uses a virtual "flow scale" derived from the DE1's flow sensor — useful for stop-at-volume but less accurate for stop-at-weight.

### The Connection Logs

Both panels on **Settings → Connections** — Machine, and Scales/Refractometer — carry a
live log of what that device is doing. They are the first place to look when something
will not connect.

Each shows the **current session only**, and only the lines worth reading: lifecycle
events, discovery outcomes, connects and disconnects, transport fallbacks, and
problems. The frame-by-frame protocol detail is still recorded — it is in the log file
you can share, just not on screen.

- The scale panel covers **scales and refractometers** together, since both are paired
  from that panel.
- **Clear** empties the view you are looking at. It does not delete anything from the
  log file, does not affect the other panel, and new lines keep arriving.
- **Share Log** sends the **full system log**, not just the panel you are looking at.
  That is deliberate: when a scale fails to connect, what was happening on the machine
  and the network at that moment is usually part of the answer.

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

> **New in 2.0:** a fresh install leads with **Recipes** (see [§5 Recipes](#5-recipes)) — the center row is **Recipes · Beans · Steam · Hot water**, with Profiles and Flush in the bottom bar. The screenshots and tap tables below show the classic **Profiles-led** arrangement; both work the same way, and you can switch or rearrange either in the [Layout Editor](#10-layout-editor). New here? Start with the **[Quick Start](Quick-Start)**.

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
| Profiles button | Show favorited profile pills | Open full profile list |
| Steam / Beans / Hot Water | Show preset pills | Open full settings for that function |
| A profile or preset pill | Load it onto the machine | Preview its graph |
| Temperature readout | — | Set a per-shot temperature override |
| Weight readout | Tare the scale | Open brew-by-ratio dialog |

> **Note:** Flush is accessible from the **bottom bar** (not a main tile), along with History, Favorites, and Settings.

### Profile Pills

When you tap Profiles, a row of **pill buttons** appears showing your favorited profiles. Tap a pill to upload that profile to the DE1. **Long-press** a pill to see a graph preview popup.

![Idle screen with profile pills](images/idle-screen-pills.png)

Tapping **Beans** shows your bean bags as pills for quick switching between coffees — five at a time, and if you have more, **prev/next arrows** beside the row page through the rest in most-recently-used order (the arrows appear only when there's another page). The bottom info line shows the active profile, last shot settings, and dose/yield for the selected bean:

![Idle screen with bean bag pills showing three coffee bags](images/idle-beans-pills.png)

Tapping **Hot Water** or **Steam** shows similar pill rows for those presets:

![Idle screen with Hot Water preset pills](images/idle-hot-water-pills.png)

### Bean Bags

Beans are tracked as **bags** — each bag is one physical bag of coffee (or tea) in your inventory. Double-tapping **Beans** opens the **Bag Inventory** page, with one card per bag and two creation buttons, **Add Coffee** and **Add Tea** (a bag's type is set at creation and can't be changed afterward).

There is no separate "save preset" step: the **active bag *is* your bean state**. Whatever bag is selected supplies the roaster, coffee, roast date/level, dose, and grind attached to every shot, and any edit you make to those fields writes straight back to the bag. Each bag remembers its own grind dial-in — switching bags restores that bag's last setting. Bags live in the shot-history database, so they carry through device transfer and backup/restore. (The grinder is *not* part of the bag — it lives in a separate **equipment package**, see below.)

![Bag Inventory page showing bag cards with product thumbnails, roaster, coffee, roast date, shot count, and freeze state, plus the Add Coffee and Add Tea buttons](images/bag-inventory.png)

Each bag card shows a product **thumbnail** (pulled automatically from the roaster's page when available, or a beans-icon placeholder), the roaster and coffee, roast date, shot count, and freeze state, and offers:

- **Edit** (pencil) — opens the **Change Beans** editor to change identity, roast level, grind/RPM (via the [grind picker](#the-grind-picker)), dose, notes, equipment, and the full **Bean details** section (origin, region, farm, producer, variety, elevation, process, harvest, quality score, place of purchase, tasting notes, and a product link).
- **Find in Bean Base** — look the coffee up and link its canonical details (see [Bean Base linking](#bean-base-canonical-bean-linking)). Once linked, this becomes an **info** (ⓘ) button; editing a linked bag never breaks the link, and a **Revert to Bean Base data** action restores the original canonical values if you change your mind.
- **Bag finished / Archive** — a bag with no shots deletes outright; a bag with shots is **archived** instead, so shot history is never orphaned. Either way the bag leaves the active list while its shots are kept.

**Filling in details automatically.** In the Change Beans editor you don't have to type everything. **Search the coffee or tea by name** to pull its details from the community Bean Base, or — when it isn't found — paste the product page's URL and tap **Get info from page** to extract them (a two-stage extraction that falls back to your AI provider for script-rendered shop pages, and can grab the product photo). This is covered in full under [Looking Up Beans and Tea](#looking-up-beans-and-tea-search-first-url-as-backup).

![The Change Beans editor: a "Search Loffee Labs Bean Base" field at the top, editable Roaster/Coffee/Roasted/Roast level fields, an expandable Bean details section, and a Frozen bag toggle with frozen/defrosted dates](images/change-beans-editor.png)

**Freezing**: set a **frozen date** when editing a bag you're freezing. A frozen bag's card reads **Frozen** and shows a **Thaw** button — tap it and pick the date you took beans back out (the picker defaults to today, the usual answer). After thawing, the card shows the thaw date and its age, e.g. **"Thawed 12 Jun (3d)"**. Both dates ride onto every shot as permanent thermal history.

The thaw date tracks the **current portion**, not the bag — so if you freeze in portions and pull one out at a time, the bag stays **Frozen** and **Thaw** stays available: tap it again each time you pull a new portion, and it overwrites the thaw date with that day's. Earlier portions aren't lost — every shot keeps the dates that were true when it was pulled.

**Out-of-freezer storage**: the Change Beans editor has an **Out of freezer** dropdown — *Counter*, *Airtight container*, *Vacuum-sealed*, or *Fridge* — recording how the beans are kept when they're **not** in the freezer. It's always available, whatever the Frozen toggle says, because it's as much a *plan* as a description: set it on a bag you're freezing and it records where the beans go once you thaw them. Freezing never clears it.

**Mark Opened**: once beans are actually out of the freezer — a never-frozen bag, or a frozen bag whose current portion you've thawed — the card shows a **Mark Opened** button, the counterpart of **Thaw**. Tap it and pick the date the current portion started being used; the picker defaults to today. The card then reads **"Opened 8 Jul (3d)"**. Before you've pulled the first portion, a frozen bag shows only **Thaw** — nothing is out yet to have been opened.

If you freeze in portions and pull them out one at a time, a thawed bag keeps **both** buttons, and they record different things: **Thaw** for the *next* portion coming out (the bag stays frozen — thawing one portion doesn't empty the freezer), **Mark Opened** for the current portion leaving its airtight container. Both are things you'll do repeatedly, which is why each picker defaults to today rather than to whatever you entered last time.

Recording when a bag was opened, and how it's stored, lets the AI advisor reason about freshness properly — and it works both ways: a *recently* opened or thawed bag is often still gassy/under-rested (it may choke the puck and want a slightly coarser grind for the first few days), not simply "fresher." Storage type and opened date ride onto every shot alongside the freeze dates.

**Change Beans from a brew**: the Brew Settings dialog has a **Change Beans** button to switch the active bag or add a new one on the spot.

### Bean Base (Canonical Bean Linking)

A bag can be **linked** to a canonical coffee entry in the community **Bean Base** (Loffee Labs / Visualizer). Linking enriches your shot history, Visualizer uploads, and the AI advisor with the coffee's roaster, origin, region, process, variety, and tasting notes — without you typing them. Search is keyless; you don't need an API key.

You can link from two places:

- **A bag card** — tap **Find in Bean Base**, search by name, and pick the match.
- **A shot's review page** — when the shot's bean isn't linked yet, a **Link to Bean Base** link appears just under the bean name. Tapping it opens a search **already filled in with that shot's coffee**, so the match is usually one tap away. On an **older shot** this is a lightweight link — it enriches *only that shot's* bean snapshot: **no new bag is added to your inventory** and your active bag is left untouched. On your **most recent** shot the same link runs the full **Change Beans** flow instead, where linking the just-pulled bag is the intended "wrong bag" fix. Either way the "sticky" active-bean link only follows for your most recent shot, so editing an older shot never disturbs your current bean setup. (The **Change Beans** button is always there too, for actually switching or adding a bag.)

![Post-shot review with the Bean Base search bar open, showing results as "Roast name (Roaster)" rows with a Bean Base chip](images/beanbase-search-review.png)

Because near-duplicate entries are common, results are shown as **"Roast name (Roaster)"** so you can tell them apart. A few things to know:

- **The link is a badge, not a lock.** Linked bags stay fully editable — nothing greys out. Type over any field, or **Unlink**, whenever you like; editing never breaks the link, and **Revert to Bean Base data** restores the original canonical values.
- **Snapshots, not references.** Every shot stores the full bean details at link time, so your history never changes if the community entry is later edited or removed.

![A linked bean's Bean Base details: product photo, Origin, Process, Roast level, and a "View at roaster" link](images/beanbase-linked.png)

When a search comes up empty, fall back to the URL path described under [Looking Up Beans and Tea](#looking-up-beans-and-tea-search-first-url-as-backup).

### Equipment Packages

An **equipment package** is a saved, switchable setup that bundles three things — a **grinder** (brand, model, burrs), a **basket**, and **puck prep** (WDT, shaker, puck screen, bottom paper filter, RDT/spritz). It's independent of your beans, so you can change grinders or baskets without touching bean data. Double-tap the **Equipment** button on the idle screen to open the equipment page, where you add, edit, and remove packages.

![Equipment page showing package cards with grinder, burrs, basket, puck prep, grind setting, and RPM, plus Add Equipment / Remove / Edit](images/equipment-page.png)

A package's grinder identity is frozen once it has been used in a shot: editing the grinder on a used package creates a new package and retires the old one (kept for history, so past shots still show the grinder they were actually pulled on). The **grind setting** and **RPM** stay editable and are remembered per package — switching packages restores that package's last dial.

The active package is attached to each shot. You can switch packages from the equipment page, from the Brew Settings dialog, or while editing a bean bag. Anywhere the equipment line appears you'll find an **info** button (view the package's contents) next to a **Switch / Add** button. RPM is shown only when the grinder supports adjustable RPM. A package can be **basket-only (grinder-less)** — useful for tea.

![Equipment info dialog showing package name, Grinder, Burrs, Last grind (with RPM), Basket, Basket details, and Puck prep rows](images/equipment-info.png)

The info dialog lists the package name, **Grinder**, **Burrs**, **Last grind** (with RPM for adjustable grinders), **Basket**, **Basket details**, and **Puck prep** (summarized, e.g. "WDT · Shaker"); empty rows are hidden.

**Each package in your inventory needs its own name.** Naming a package is optional — leave it blank and Decenza shows the grinder instead — but if you do type a name that another package is already using, **Save** is disabled and a short "That name is already in use" note appears under the field until you change it. Two packages sharing a name are impossible to tell apart when switching. The check ignores capitalisation and surrounding spaces, so "Espresso Setup" and "espresso setup " count as the same name. **Removed packages don't count**, so removing one frees its name, and re-saving a package under its own name always works. The rule applies wherever a package is created or renamed, including from the web interface or by an AI assistant. Note this is separate from the older rule that stops you creating two packages with identical *gear* — that one compares the grinder, basket and puck prep rather than the name.

### Status Bar (Top)

- **Temperature** — group head temperature; double-tap to set a per-shot override
- **Weight readout** — current scale weight; single-tap to tare, double-tap to open brew-by-ratio dialog
- **Connection indicator** — machine online/offline
- **Water level** — tank level (where supported)

### Brew-by-Ratio Dialog

Double-tap the weight readout (or tap the Ratio quick-select widget) to open the ratio chooser. Picking a ratio (e.g., 1:2) **arms a ratio for the next brew**: the stop-at-weight target is calculated from the dose you actually weighed, and it keeps following the dose — weigh 17.5 g instead of 18 g and a 1:2 target moves from 36 g to 35 g automatically. (Previously the pick was converted to a fixed weight on the spot and stopped following the dose.) Picking a ratio never changes a recipe or a bean by itself — see [Yield: a fixed weight or a ratio](#yield-a-fixed-weight-or-a-ratio).

### The Grind Picker

**Grind and RPM are set the same way everywhere in Decenza.** Wherever a grind appears — the Grind quick-select widget on the idle screen, Brew Settings, the bag editor, the recipe wizard, and the post-shot review — you tap the value and the same picker opens. There are no grind text boxes to type into any more; the picker holds both ways of entering a value.

**Spin to choose.** The picker opens on picker wheels centred on the current value. The steps between values **match how you actually dial your grinder** — Decenza learns the increment from your own shot history for that grinder, so if you move in quarter-steps the wheel offers 8.5, 8.75, 9, 9.25 rather than whole numbers. There's nothing to configure: the step is a property of the grinder, learned automatically (and it ignores a stray mistyped setting rather than being thrown off by it). Before you've logged enough shots to establish an increment — or with no grinder selected — it steps by 1. Spinning is unlimited: you can travel from an espresso grind all the way to a filter grind in one go without closing the picker.

**Or type it.** Tap the **keyboard button** in the picker's header to swap the wheels for text fields, and the button again to swap back. Typing is the faster route when the value you want is a long way from where you are, or when it sits *between* the steps — Decenza keeps exactly what you type. Nothing is rounded to the nearest step, and nothing is rejected: any value your grinder can actually be set to is a value you can enter, including a setting **finer than zero** on a grinder whose zero is a mark you calibrated yourself (a Niche Zero, for instance). When you switch back to the wheels they re-centre on what you typed, so you can fine-tune from there.

If a grind has never been set — a brand-new bag or a new recipe — the picker centres the wheel on your **typical setting for that grinder** (the middle of what you've dialled before) so you can spin straight from there over the full range, rather than being limited to just the handful of settings you've used. If you've never used that grinder at all, there's nothing to spin around yet, so the picker simply **opens ready to type** — type the first value and the wheel fills in around it.

**Clearing a value.** Empty a field in the keyboard view and press Done to clear that value. This is how you record "no RPM set" or remove a grind you no longer want stored.

**Nothing is applied until you press Done.** Cancel discards. The dialog deliberately ignores taps outside it and the Escape key, so a stray tap can't throw away a half-made change.

**RPM.** If your grinder has an adjustable **motor RPM** (e.g. a Turin DF-series or an Option-O), the picker shows both halves of the dial-in together — the pill reads `8.75 · 900`, and the picker has a Grind wheel and an RPM wheel side by side. The RPM steps are learned from your history the same way the grind steps are. Fixed-RPM grinders show the grind alone, and the RPM half never appears for them.

When a grinder is RPM-capable but you have never set an RPM, the RPM wheel parks on a neutral middle value shown **dimmed** — that greyed-out number is a starting point to spin from, not a value that has been set. Press Done without touching it and no RPM is recorded. Spin it (or type one) and it becomes a real value, shown in the normal highlighted style.

**Which grinder's steps?** The picker always uses the grinder that owns the value you're editing — the grinder recorded on *that shot* when you're editing shot history, the package selected for *that recipe* in the recipe wizard, the bag's own equipment in the bag editor. So reviewing a shot pulled on a different grinder offers that grinder's steps and notation, not your current one's.

**On the web interface**, the grind and RPM fields on the shot, bean, and recipe pages offer the same suggested values as a dropdown on the field, while remaining ordinary text boxes you can type anything into. The web deliberately keeps text entry rather than copying the wheels, because it's used with a keyboard.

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

1. Double-tap the Profiles button → browse profiles → tap the **star icon** next to a profile
2. Starred profiles appear in the pill row on the idle screen
3. **Long-press** any pill to see a graph preview popup before committing

![Profiles page showing Selected list and Favorites panel](images/profiles.png)

### Auto-Load Profile

Pin a single profile as the one Decenza always **comes home to**. Useful if you keep one profile as your daily default but occasionally swap to an experimental one for a single shot — auto-load brings the default back without you walking through the profile picker.

**To set the auto-load profile:**

1. Open the profile selector (double-tap the Profiles button, or pick **Profiles** from the menu).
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
- A profile and a recipe auto-load are mutually exclusive — see [Auto-Load Recipe](#auto-load-recipe) in the Recipes section. Pinning a recipe silently clears a pinned profile, and vice versa.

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
Double-tap Profiles → Import → **"Tablet"** — scans the de1app profile folder.

**From a file** (JSON or TCL):  
Double-tap Profiles → Import → **"Import File"** — file picker.

**From Visualizer.coffee**:  
Double-tap Profiles → Import → **"Visualizer"** (requires credentials in Settings).

When importing, choose: **Add new** (no overwrites) or **Overwrite** (replaces profiles with matching names).

### Editing Profiles

1. Long-press or double-tap a pill on the idle screen to open the editor
2. Alternatively: double-tap Profiles → find profile in list → open editor
3. Adjust parameters; the profile graph updates live as you edit
4. Press Back when done — choose: **Discard**, **Save As** (new name), or **Overwrite**

To **create a new profile**: edit any existing profile and choose "Save As" with a new name.

To **edit a non-favorited profile**: temporarily add it to favorites, edit it, then unfavorite.

### Renaming Profiles

To change a profile's name without making a copy, open the profile selector (double-tap Profiles), tap the **⋮ (overflow)** button on a profile's row, and choose **Rename**. This changes the display title in place — favorites, auto-load, and history references all stay intact, and if the profile is currently loaded the editor and idle headers update immediately.

Rename works for every editable profile type (D-Flow, A-Flow, Pressure, Flow, and Advanced). **Built-in profiles are read-only** and don't offer Rename — use **Copy** / **Save As** to create an editable copy instead. ("Save As" always *copies* the profile; Rename keeps the single profile and just relabels it.)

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

In the profile editor (top section), enable **"Recommended dose"** and enter a value. When this profile is selected, the dose is set from it — **unless something more specific already has a say.**

Three things can carry a dose, and they take precedence in this order:

1. **The active recipe** — a recipe is a whole drink you chose deliberately, so its dose wins.
2. **The active bean** — each bag remembers the dose you last dialed for it.
3. **The profile's recommended dose** — used when neither of the above supplies one.

So loading a profile while a recipe or a dosed bean is active **leaves your dose alone**. This is deliberate: the dose belongs to the coffee and the drink, not to the way the shot is pulled. Before this, a profile switch overwrote both — and because a dose edit writes through, it quietly rewrote what that bean or recipe *remembered*, not just the number on screen.

A source holding no dose is skipped rather than counted as zero, so a grind-only recipe, or a bean you have never dialed, still lets the profile's recommendation through.

To change the dose, edit it in **Brew Settings** — it writes back to whichever of the recipe or bean is active. Loading a different profile is not a way to change the dose.

---

## 5. Recipes

A **recipe** is the whole drink saved as a single one-tap object. Where a *profile* only describes how the shot is pulled and a *bag* only describes what coffee you have, a recipe ties them together with everything else the machine needs into one named beverage:

- the **profile** (how the shot is pulled),
- a **specific bag** from your inventory (not just "a bean" — the exact bag, so two bags of the same coffee at different ages stay distinct),
- the **equipment package** (grinder + basket),
- **dose, yield, and brew temperature**,
- **grind** — the recipe's own dial (and RPM, for RPM-capable grinders),
- an optional **milk / steam** block,
- an optional **hot-water** block (what turns a shot into an Americano or long black, or brews a hot-water tea),
- a **drink type** (espresso, filter, americano, long black, latte/cappuccino, latte + water, or tea).

Think of it as an *optionality ladder*: a profile alone always brews; beans and equipment are optional things you can track; a recipe is the top rung that says "this exact drink, made this exact way, from this exact bag." Nothing ever *requires* a recipe — you can still brew with just a profile — and a recipe can be as thin as you like (a bean-less, equipment-less recipe is valid). Every recipe needs a profile, with one exception: a **hot-water tea** recipe has no profile at all — the "brew" is you starting Hot Water.

> **Not to be confused with the Recipe *Editor*.** The profile Recipe Editor (the simplified D-Flow 3-phase profile editor) is a *profile* tool — see [Profiles](#4-profiles). This section is about whole-drink Recipes, which are new in 2.0.

### The Recipes-First Idle Screen (new in 2.0)

In 2.0 the idle screen leads with **Recipes**. On a fresh install the center row is **Recipes · Beans · Steam · Hot water**, with the Shot Plan widget directly beneath it and the Profiles button moved to the bottom bar.

![Recipes-first idle screen: center row of Recipes, Beans, Steam, and Hot water buttons, a Shot Plan summary below, and the Profiles button on the bottom bar](images/recipes-idle-default.png)

- **Tap Recipes** to slide out a pill row of your **most-recently-used recipes** — five at a time, each with a drink-type icon (a stale recipe's pill is dimmed but still works). Tap a pill to **activate** that whole drink. If you have more than five, **prev/next arrows** appear beside the row so you can page through the rest in most-recently-used order; the arrows show only when there's another page.
- **Double-tap or long-press Recipes** (or tap it when you have no recipes yet) to open the full **Recipes page**.

![Recipes mode selected on the idle screen with a pill row of recent recipes, one marked active and one dimmed as "bag finished"](images/recipe-pills.png)

**One-time upgrade offer (existing users).** If you're upgrading from an earlier version, Decenza shows a one-time **"Try the recipes-first layout?"** dialog. Accepting (**Upgrade layout**) is non-destructive — it puts Recipes front and center, moves Profiles to the bottom bar (it works exactly as before), and removes the Auto-Favorites button (still reachable from the [Layout Editor](#10-layout-editor)) — while keeping every other customization you've made. Choosing **Keep my layout** dismisses it for good. If you have no recipes yet but do have shot history, the same dialog offers to build a **starter recipe from your last shot** (choose **Espresso** or **Milk drink**).

### Activating a Recipe

Tapping a recipe — from an idle pill, the Recipes page, the web interface, or an AI agent — loads the **entire drink** in one step. Activation sets, in order: the **profile → the linked bag** (its beans and roast date apply; a recipe with no beans clears the bag selection) **→ equipment package → the recipe's own grind → dose → yield and temperature → the milk block → the hot-water block**. For a milk drink it also starts warming the steam heater in the background. The active recipe is marked with an **Active** badge on its card and a highlighted pill.

- **Milk recipes hold the steam heater warm** while active (it takes several minutes to heat), so it's ready when you are. Switching to a milk-less recipe or deactivating releases the hold.
- **Editing while active writes through**: changing dose, grind, milk, or the hot-water vessel updates the active recipe in place. **Yield and temperature are the exception** — dialing them in Brew Settings adjusts the *next brew only*, exactly as with a plain profile; to save the shown value into the recipe, tap the **Update Recipe** button (see [Brew Settings](#brew-settings-dialog)). Re-activating the recipe restores its saved values.

  The same line applies to **beans**: a bean still remembers your grind, RPM, and dose automatically (dial-in — things you physically did), but its **yield no longer updates itself**. Older versions silently learned the bean's yield from every Brew Settings OK *and* every saved shot; now it changes only when you press **Update Bag**. If a bean used to "remember your yield" on its own, that's the behaviour that was removed — it was also the mechanism that quietly drifted a bean's dose/yield pair into a ratio nobody chose. Changing the **profile, bag, or equipment** deactivates it (re-selecting the same one does not).

### Creating a Recipe

Recipes are built and edited in one page, the **Recipe Wizard**. Open it from **Add Recipe** on the Recipes page, from **Clone** on a card, or from the **Recipe** button on a shot (see below).

The wizard walks **drink-type-first** through a series of one-thing-per-screen windows — **Drink type → Beans → Profile → Equipment → Dose, yield, temp & grind → Steam and/or Hot water (only for drinks that have them) → Summary** — and **auto-advances** as you tap (there is no Next button; picking a tile moves you straight on). Breadcrumb chips at the top let you jump back to the Drink/Beans/Profile steps. The **Summary is also the edit page**, and tapping a card on it reopens *exactly that window* — so **creating a recipe and editing one use the same screens.**

1. **Drink type** — Espresso, Filter, Americano, Long black, Latte/Cappuccino, **Latte + Water**, or Tea. This sets sensible defaults (which blocks are on, which profiles are offered) but never locks you in — the Summary always has **Add/Remove milk** and **Add/Remove hot water** buttons. *Latte + Water* is a milk drink with an added shot of hot water (its tile shows both the steam and water icons); the water goes in **before** the espresso and is pre-set for you — there's no before/after choice to make.

   ![Recipe wizard Drink type step: a grid of drink-type tiles with icons, and breadcrumb chips across the top](images/recipe-wizard-drinktype.png)

2. **Beans** — a tile grid, one tile per open bag (photo, roaster, coffee, roast date + age). Two open bags of the same coffee appear as **separate tiles**, so picking one links *exactly that bag*. Ghost tiles at the end offer **Add a new coffee…** (or **Add a new tea…**) and **No bean**.

   ![Recipe wizard Beans step: a grid of bag tiles with photos, roaster, and roast age, plus "Add a new coffee…" and "No bean" tiles at the end](images/recipe-wizard-beans.png)

3. **Profile** — filtered to profiles that suit the drink type and grouped under **Used with this bean → Recommended → All profiles**, with a short reason on the recommended ones.

   ![Recipe wizard Profile step: profiles grouped under "Used with this bean", "Recommended", and "All profiles" headers with reason tags](images/recipe-wizard-profile.png)

4. **Equipment** — your grinder/basket packages as tiles (plus a **None** tile), with the current one highlighted; tap one to pick it and move on. Your active package is preselected, and if you only have **one** package the wizard fills it in and skips this window entirely — there's nothing to choose. Equipment comes **first** because the grind window's **RPM** field only appears for an RPM-capable grinder. *(The grind and RPM values themselves belong to the recipe and are set on the next window, not here.)*

5. **Dose, yield, temp & grind** — the recipe's own numbers, shown ready to edit: dose; the yield as a fixed weight **or** a ratio of the dose (whichever field you edited last is kept, and the other shows the calculated value dimmed); a temperature offset; and the grind (with RPM for RPM-capable grinders). A hint line tells you where the numbers came from (your last shot with this bean+profile, the profile's recommended values, or a tea's brewing instructions), and a grind hint shows the bag's latest dial plus a *direction only* ("start finer/coarser") when the chosen profile differs. **Reset to profile** reverts to the profile's own numbers. *(Tea has no grind; hot-water tea shows volume and temperature instead of a dose/yield.)*

6. **Steam / Hot water** — shown only for a drink that carries that block. **Steam** lists your pitcher presets as tiles (tap to pick and move on); **Hot water** works the same way — your water vessels are tiles, and tapping one picks it and moves on. Above them, two tiles set whether the water pours **after** the espresso (Americano) or **before** it (long black); that choice is prefilled from the drink type, so most of the time the vessel is your only tap — and switching it switches the drink between **Americano** and **long black**, since that is the only thing that separates them. A drink carrying **both milk and hot water** always pours the water first, so it offers no order choice at all. Either block can also be added or removed from the Summary.

7. **Summary** — the edit page. A live **Recipe card** (see [the widget section](#the-shot-plan--recipe-card-widget) below) sits above a set of component cards, each showing what it holds and opening **its own window** when tapped: **Equipment** (the package — grinder, basket, puck prep — but not the recipe's own grind/RPM), **Dose, yield, temp & grind**, **Bean** (its photo, roaster, and roast detail), **Profile** (its type — e.g. D-Flow — plus an **(i)** info button and the **AI knowledge-base** button), and the **Steam** / **Hot water** cards when present. Equipment sits above the numbers card, matching the walk. **Add/Remove milk**, **Add/Remove hot water**, and **Save** are here too.

   The **name** field at the top is filled in for you as you build — the bean, the drink type, and the profile, e.g. *"Yirgacheffe Latte · Cremina"*. Including the profile keeps recipes for one bean made several ways apart at a glance and easy to find (see [Finding and Organizing Recipes](#finding-and-organizing-recipes)). If you already have a recipe with that exact name, Decenza adds the distinguishing number — the ratio, yield, or dose — instead of a bare "2". Type your own name at any point and the app stops suggesting; your text is never overwritten.

   **Each active recipe needs its own name.** If you type a name another recipe is already using, **Save** is disabled and a short "That name is already in use" note appears under the field until you change it — two recipes with the same name are impossible to tell apart in the recipe cards, the quick-switch pills, and the Shot Plan. The check ignores capitalisation and surrounding spaces, so "Morning Capp" and "morning capp " count as the same name. **Archived recipes don't count**, so archiving one frees its name for something new, and re-saving a recipe under its own name always works. The same rule applies when you rename or clone a recipe, and it applies equally to recipes created from the web interface or by an AI assistant.

   ![Recipe wizard Summary: a WYSIWYG recipe card above tappable component cards, with Add/Remove milk and Add/Remove hot water buttons and a Save action](images/recipe-wizard-summary.png)

With no recipes yet, the Recipes page instead shows two starter tiles — **Start from a good shot** (opens Shot History) and **Build from scratch** (opens the wizard).

### Finding and Organizing Recipes

Once you've built up more recipe cards than fit on one screen, a **search and sort bar** appears above the grid:

- **Search** — start typing to filter the cards. The search matches a recipe's **name**, its **coffee** (roaster or coffee name), and its **profile**, so "ethiopia", a roaster's name, or a profile title all narrow the list. You can type **several words**, and each can match a **different field** — "Yirg Df" keeps the recipes whose coffee is a *Yirgacheffe* **and** whose profile is *D-Flow*, the same multi-word idea as Shot History search. Punctuation is ignored, so the short "df" still finds *D-Flow*. Because the auto-suggested name already carries the profile, typing part of a profile (e.g. "crem" for *Cremina*) finds every recipe on it. Tap the **✕** to clear it and show everything again. Searching is per-visit — it always starts empty when you open the page.
- **Sort** — tap the sort button to order the cards by **Date used** (the default — most recently used first), **Date created**, **Coffee**, **Profile**, or **Name**. The arrow button next to it flips between ascending and descending. Your choice is remembered for next time.

Both the search filter and the sort order apply to the archived recipes too (tap **Show archived** to reveal them). If a search matches nothing, the page says so rather than showing an empty grid.

### Auto-Load Recipe

Pin a single recipe as the one Decenza always **comes home to** — the same idea as [Auto-Load Profile](#auto-load-profile), but for a whole recipe (profile, bag, equipment, dose/yield/temp, grind, and steam) instead of just a profile.

**To set the auto-load recipe:** on the Recipes page, tap the **pin icon** on a recipe's card — it sits just to the left of the **Edit** button. The pin tints to show it's the current auto-load target, and a compact **Auto-load** row appears on that card with a revert-minutes stepper. A toast confirms the change.

**When auto-load fires:** the same three triggers as Auto-Load Profile — on app start, when the DE1 wakes from sleep, and after N idle minutes on the Idle screen. The revert-minutes timeout is shared between the two features, so adjusting it from either surface (a recipe card or the profile strip) updates the other.

**Only one auto-load at a time:** a profile and a recipe auto-load are mutually exclusive. Pinning a recipe clears any previously pinned profile, and pinning a profile clears any previously pinned recipe — whichever you set most recently wins. The switch is silent (a toast names what changed); there's no confirmation step.

**To disable:** tap the pin again on the card that's currently pinned.

**Notes:**

- Only non-archived recipes can be pinned. Archiving or deleting the pinned recipe clears auto-load immediately.
- Decenza only re-activates the auto-load recipe when it differs from the currently active recipe.
- Unlike Auto-Load Profile, the pinned recipe itself does not round-trip through settings backup — it's a device-specific reference, the same as the active recipe/bag. The shared revert-minutes timeout does round-trip.

### Looking Up Beans and Tea (search first, URL as backup)

When you add a new coffee or tea from the wizard's Beans step (or from the Bag Inventory), Decenza tries hard to fill in the details for you so you don't have to type them. There are two paths, and the second is the backup for when the first comes up empty:

1. **Search by name first (the primary path).** In the bag editor, search the coffee or tea by name against the community **Bean Base** (Loffee Labs / Visualizer). Results show as **"Roast name (Roaster)"** so you can tell near-duplicate entries apart; tap the right one to pull in roaster, origin, region, process, variety, and tasting notes. For tea, the search also pulls **brewing numbers** (steeping temperature, leaf-per-100 ml, steep time) that then seed the recipe's Details step.

2. **Paste a URL when search finds nothing (the backup).** If the coffee or tea isn't in the database — new roaster, small producer, a tea vendor — paste the product page's **URL** into the bag and tap **Get info from page**. Decenza extracts the details in **two stages**: first it reads the page text directly; if the page is script-rendered (many modern shop pages are), it automatically falls back to asking your configured AI provider to fetch the page itself (you'll see *"Page is script-rendered — asking the AI to fetch it…"*), and it can even recover the product photo. Only empty fields are filled, so anything you've already typed is left alone. *(Requires an AI provider configured in [AI Assistant](#12-ai-assistant).)*

![Bag editor with a product URL entered and the "Get info from page" button, showing the second-stage "Page is script-rendered — asking the AI to fetch it…" status](images/bag-url-extract.png)

Both paths write into the **bag**, so the details carry into the recipe, onto every shot, and into your Visualizer uploads. See [Bean Bags](#bean-bags) and [Bean Base linking](#bean-base-canonical-bean-linking) for the full bag workflow.

### Coffee vs. Tea Recipes

Tea recipes use **tea bags** (bags created with **Add Tea**). They never store a grind, their equipment package can be grinder-less (basket only), and the Profile step includes a **"Just hot water — no profile"** row that produces a profile-less hot-water tea — the brew is simply starting Hot Water. Details prefill from the tea bag's brewing data (steeping temperature and leaf dose).

### Milk and Hot Water (Americano, Long Black)

Any recipe can carry a **milk block**, a **hot-water block**, both, or neither — use the Add/Remove buttons on the Summary.

- **Milk** stores a milk weight and a snapshot of the chosen steam-pitcher preset; cards show it as a weight (e.g. "200 g milk"). See [Steam](#7-steam).
- **Hot water** makes an **Americano** (water *after* the shot, the default) or a **long black** (water *before*). The amount, temperature, and flow come from the selected **water vessel** — there's no separate per-recipe water amount. See [Hot Water and Flush](#8-hot-water-and-flush).
- **Both together** make a **Latte + Water** — a milk drink with an added shot of hot water. Pick it straight from the Drink type step (or add milk and water to any recipe on the Summary). For this drink type the water is fixed to pour *before* the espresso, so there's no before/after choice.

### Grind: the Recipe's Own

Every recipe has **its own grind** (and RPM, when the grinder supports it). When you create a recipe, the grind field starts from the linked bag's current dial — or from your last shot with that bean and profile, when one exists — as an editable default; from then on the value belongs to the recipe. Adjusting the grind while a recipe is selected keeps the recipe up to date automatically, and the bag always remembers the last grind dialed with it, so a new recipe for the same bag starts from where you left off. There is no follow/pin choice to make. (Clearing the grind while creating a recipe re-arms that default — the bag's dial fills back in the next time you pick a bag.)

### Bag Links and Automatic Relinking

Because a recipe links a **specific bag**, Decenza keeps the link healthy for you — silently, with no dialogs:

- **When you finish a bag**, its recipes roll onto the newest open bag of the same coffee.
- **When you restock**, matching recipes wake up and re-home to the new bag.
- A guard protects deliberate two-bag comparisons (it won't collapse two recipes onto one bag).
- Every automatic move shows a brief **toast** ("recipe(s) moved to &lt;bag&gt;").

A recipe whose bag is no longer in inventory is **stale**: it still lists and activates fully (with its own grind), but its card reads **"Bag finished — tap to choose beans"** and its idle pill dims. Tap the stale affordance to open a bag picker scoped to just that recipe (a tea recipe only sees tea bags) and re-point the link.

![A stale recipe card showing "Bag finished — tap to choose beans" in a warning color](images/recipe-card-stale.png)

### Editing, Cloning, and Archiving

The Recipes page shows your recipes as cards.

![The Recipes page: a grid of recipe cards, one with an Active badge, each with edit / clone / archive actions and a "Show archived" toggle](images/recipes-page.png)

- **Edit** (pencil) — reopens the wizard on the Summary.
- **Clone** — opens the wizard as **"Copy of &lt;name&gt;"** with the name ready to rename — handy for building a family of variants.
- **Delete vs. Archive** — a recipe with **no shots** shows a trash icon and deletes outright; a recipe with **any shots** shows **Archive** instead, so its history provenance is never broken. A **Show archived (N)** toggle reveals archived cards, each with a **Restore** button. (Archiving an active recipe deactivates it first.)

### Promote a Good Shot to a Recipe

When a shot comes out great, turn it into a reusable recipe. A **Recipe** button appears next to **Load** on Shot History rows, in the Shot Detail header, and on Auto-Favorites rows. It opens the wizard on the Summary, prefilled from that shot — profile, the shot's own bag, dose/yield/temperature, grind, and any milk/hot-water snapshots — so a good shot round-trips into a one-tap drink.

The button is hidden on shots that were **already made with a recipe** — those don't need creating, they need [editing](#editing-cloning-and-archiving). Tap the recipe's name on the row to find its other shots.

![A Shot History row showing the new "Recipe" button next to the Load button](images/shot-recipe-button.png)

### The Shot Plan / Recipe Card Widget

Two surfaces share one rendering engine: the **Recipe card** (on the Recipes page and as the wizard's live Summary) and the **Shot Plan** widget (on the idle screen, e.g. the *"Brew 36.0 → 40.0 g…"* line beneath the mode buttons). The Shot Plan widget summarizes the drink you're about to brew, swaps to a steam plan in steam context, and **opens Brew Settings when tapped**.

You configure the widget per instance in the [Layout Editor](#10-layout-editor):

- **Ordered items (chip editor)** — reorder and toggle which facts appear: dose/yield, profile, temperature, roaster, coffee, grind, roast date, recipe (roast date and recipe are off by default). A chip's presence shows the item; its position orders it. The **Recipe** chip shows the active recipe's (drink) name, and shows nothing when no recipe is active.
- **Sentence** — render a readable line, e.g. *"Brew 36.0 g of Espresso, using &lt;profile&gt; at 92 °C,"* with the rest trailing. If you swap the **Profile** chip out for **Recipe**, the recipe name takes the profile's place in that same slot: *"Brew 36.0 g of Espresso, using &lt;recipe&gt; at 92 °C."* (Show both chips and the profile keeps the slot while the recipe name trails.) When there's no profile and no active recipe, the line reads as the recipe itself from the beans: *"Brew 40.0 g of Espresso at 92 °C from 18.0 g of &lt;Roaster&gt; &lt;Bean&gt;."*
- **Stacked details** — push the trailing details onto their own line below the sentence.
- **Final yield only** — show just the effective target yield instead of the "profile-default → target" arrow.

When a **deliberate override** is active, only that item tints amber — the temperature, and/or the yield's *"36.0 → 40.0 g"* arrow — while the rest of the line keeps its normal color. It's the same amber the Brew Settings values use, and it clears the same way (switch profiles or recipes, or tap Clear in Brew Settings). A cleaning/descale profile replaces the plan with a **"no coffee in the portafilter!"** warning. Grind shows RPM only when RPM was actually recorded and the grinder supports it.

### Recipes on the Web and via AI

Recipes are available from the [web interface](#14-web-server-remote-access) (list, create, edit, activate) and to AI agents through the [MCP server](#13-mcp-server-ai-agent-control) (`recipe_list`, `recipe_get`, `recipe_create`, `recipe_create_from_shot`, `recipe_clone`, `recipe_update`, `recipe_archive`, and `recipe_activate` — which loads the whole drink exactly like tapping a pill).

---

## 6. Espresso

### Brew Settings Dialog

Before starting a shot, tap the **settings icon** (gear) next to the active profile pill, or access it via the Profiles button long-press, to open the Brew Settings dialog — a quick-access overlay for per-shot overrides without entering the full profile editor.

![Brew Settings dialog showing profile, beans, temp, dose, ratio, stop weight, the Equipment line with info and Switch buttons, and the Grind setting + RPM fields](images/brew-settings.png)

Fields available:
- **Profile** — switch profiles without leaving the idle screen
- **Roaster / Coffee** — update bean information
- **Temp Delta** — per-shot temperature override, shown as an offset from the profile; its **Update Profile** button bakes the shown temperature into the profile itself
- **Dose** — grams of coffee in
- **Ratio** — brew ratio; edit it and the stop-at weight derives from it (dose × ratio) and follows the dose
- **Stop at** — stop-at-weight target (g); edit it and the ratio becomes the derived display value
- **Equipment** — the active equipment package (grinder); tap the **info** button to view its contents or **Switch** to change it
- **Grind setting / RPM** — per-shot dial-in (RPM appears only for adjustable-RPM grinders)

#### Yield: a fixed weight or a ratio

The **Ratio** and **Stop at** rows are two views of one choice: your yield is *either* a fixed weight (36 g, no matter the dose) *or* a ratio of the dose (1:2 — the target follows the beans you actually weighed). **Whichever row you edited last is the one that's kept**; the other shows the calculated consequence. There is no mode switch — editing a row *is* the choice.

A single **Update** button sits next to whichever row is kept, and moves when you edit the other row — that's also how you convert a recipe from a fixed yield to a ratio (or back): edit the row you want, then press Update. The button's label says where it saves, following the same order the brew resolves from:

- **Update Recipe** — a recipe is active and the value saves into it;
- **Update Bag** — no recipe (or the recipe defines no yield of its own): the value saves onto the active **bean**, so it comes back whenever you select that bean — the useful home for a yield when you brew without recipes;
- no button — no recipe and no bean; the dialed value still applies to the next brew.

A profile is never a save target here anymore: profiles hold a plain target weight only (they're shared and exported, and can't hold a ratio), so **"Update Profile" for the stop-at weight moved to the Profile Editor and Simple Profile Editor**, where the profile itself is edited. (The Temp Delta row's Update Profile button is unchanged.)

Two things follow from a ratio being kept rather than a weight:

- **A ratio survives a profile switch.** 36 g was about *that* profile; 1:2 is 1:2 on any profile, so switching profiles keeps a dialed ratio and re-derives the target — a persistent brew-by-ratio mode with nothing to configure.
- **A ratio recipe follows the scale.** Weigh your beans and the target updates; a fixed-weight recipe stays put (see the behaviour note under Dose Auto-Capture).

**Amber means "Clear resets it."** Each editable value shows in the normal text color at its baseline and turns **amber** when it differs from what the **Clear** button would restore — the profile temperature, the bag's remembered dose, and the recipe's or bean's own yield (or the profile target when neither defines one). (The Dose cup value is never tinted; Clear doesn't touch it.) The same amber marks the overridden item on the Shot Plan widget, so the two surfaces always agree.

**With a recipe active** the dialog slims down: the recipe owns the profile, beans, and equipment, so those three rows are replaced by a single **Recipe** row that quick-switches between your recipes — picking a different one activates that whole drink and re-fills the dialog's values. The dial-in fields work exactly as before; the Temp Delta button reads **Update Recipe** (it saves the temperature offset into the *recipe* — the shared profile is never touched, so sibling recipes on the same profile are unaffected), and the single yield/ratio **Update Recipe** button saves the kept row — a fixed weight or a ratio — into the recipe. A yield or temperature tweak committed with just OK applies to the next brew only — re-activating the recipe restores its saved values.

### Dose Auto-Capture

You don't have to type your dose. Set your **dose cup of beans on the scale**, and when the weight settles Decenza fills in the dose automatically. No buttons.

> **Changed behaviour**: a dose capture updates the **dose only**. If your yield is a **ratio**, the stop-at target re-derives from the new dose (1:2 on 17.5 g → 35 g); if it's a **fixed weight**, it now **stays put**. Older versions silently rewrote a fixed yield using the last-tapped ratio preset on every capture — if your target used to move after weighing beans and no longer does, this is why, and it's deliberate: weighing beans is a measurement, and a measurement never changes what you asked for. Dial a ratio if you want the target to follow the dose.

To enable it, set your empty dose cup's weight once: on the **Dose cup** row in Brew Settings, place the empty cup on the scale and tap **Weigh**. (A saved cup weight of 0 means the feature is off and only the manual **"Get from scale"** button is shown.) Decenza then subtracts the cup weight from the reading, so it captures the beans even if the scale wasn't zeroed first.

A short **capture "ding"** can confirm the reading — it's **off by default**; toggle it with the bell icon on the Dose cup row.

### Temperature Override

You can also set a temperature override without opening the Brew Settings dialog: double-tap the temperature display on the idle screen. The override is applied as a **delta across every step of the profile** (not just the first), so the whole shot shifts up or down by the same amount. An override indicator appears next to the readout; tap it and press **Clear** to remove the override.

### Starting a Shot

1. Tap the **Profiles button** on the idle screen and tap a profile pill to select a profile
2. On machines with a GHC (Group Head Controller): press the Espresso button on the machine
3. On headless machines (no GHC): use the on-screen button, or keyboard shortcut **E**
4. The screen switches to the extraction view

### Headless Machines (no GHC)

A **headless** DE1 has no physical Group Head Controller — the app is the sole control surface. Decenza is designed to work fully without a GHC.

**Starting operations from the idle screen:**

1. **Single-tap** the operation button (Profiles, Steam, Hot Water, or Flush) — the pill row for that function slides out showing your configured presets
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

**Steam — stopping and purging**: One press of Stop both stops the steam and purges the wand. If you would rather confirm the purge as a separate step, enable **"Two-tap to stop steaming"** in **Settings → Machine** — the first tap stops the steam, the second purges the wand.

**Remote control**: Mirror the tablet onto your computer and drive it with a mouse and keyboard — enable the web server, open `http://<tablet-ip>:8888` → burger menu → **Remote Control**, and follow the setup guide there ([details](#remote-control-screen-mirroring); the tablet needs a one-time debugging setup first). **Decenza Pocket** extends control over the internet.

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

**Advanced curves.** The **Advanced** toggle — in the view selector on the shot review and shot detail pages — adds extra diagnostic curves to the legend, on this live chart as well as the review and detail charts. Each curve is off until you switch it on, and all of them stay hidden while Advanced is off:

| Curve | Description |
|-------|-------------|
| Mix temp | The actual temperature of the water reaching the puck. Its gap from basket temperature reflects group head thermal stability. |
| Mix temp goal | What the machine was *aiming* the incoming water at. Read it against Mix temp to see how well that target was held. Only recorded from v2.0 on — older shots show no line. |
| Resist(P/F), Resist(P/F²) | Puck resistance. Rising = puck tightening, falling = puck opening, erratic = channeling. |
| Conduct(F²/P) | Puck conductance — flow² / pressure. |
| dC/dt | Rate of change of conductance. Post-shot only; spikes reveal channeling that other curves miss. |

**Cup Fill** — 3D animated cup that fills as espresso pours:

![Live espresso cup fill view showing coffee filling a glass cup with current and target weight](images/espresso-live-cup.png)

The current phase label (e.g. "rise and hold") appears top-left. Tap the chart icon to switch back to the graph.

### Stop-at-Weight (SAW)

SAW sends a stop command to the DE1 just before the target weight is reached, compensating for drip that continues after the pump stops.

From **v1.2.11**, **Adaptive SAW** automatically learns your scale's characteristic lag after 4–5 shots and converges to ±0.3g accuracy. View or reset the learned value in Settings → Calibration → Weight Stop Timing.

**To set the target weight**:
- Set it in the profile editor (yield/target weight field),
- dial a fixed weight or a ratio in Brew Settings (see [Yield: a fixed weight or a ratio](#yield-a-fixed-weight-or-a-ratio)), or
- use the brew-by-ratio dialog (double-tap the weight readout) to arm a ratio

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

At the top of both Shot Review and Shot Detail, **amber marks what was overridden when that shot was pulled**: the temperature in the title highlights if the shot ran with a temperature override, and the yield in the dial-in line under the title highlights if the target was dialed off the profile's default. Both read from the shot's own record — the current dial never changes how a saved shot displays.

**Part 2 — Phase summary, rating, and measurements:**

![Shot Review showing Phase Summary table, Rating slider, Notes field, and Measurements row](images/shot-review-rating.png)

- **Phase Summary** — per-phase duration, avg pressure, avg flow, and weight contribution
- **Rating** — drag the slider or tap 25/50/75/100 shortcuts
- **Notes** — free-form tasting notes
- **Measurements** — Dose, Out (yield), TDS%, EY% (auto-calculates from TDS + dose/yield). If you've paired a DiFluid refractometer (**R1** or **R2**), a **Read TDS** button measures and fills in TDS directly; it reads **"R1 Off"** / **"R2 Off"** when the device is asleep.

  A reading usually takes a few seconds, but can take considerably longer if you've just loaded the sample. That's expected: a refractometer has to compensate for the sample's temperature, so the R2 keeps re-measuring and won't report a figure until the prism has settled. Let it finish — the value it lands on is the reliable one.

### Auto Test (DiFluid R2)

With **Auto Test** switched on, the R2 starts measuring by itself as soon as it detects a sample on the prism — you don't press anything on the device or in Decenza. The reading arrives in the shot review the same way a button-press reading does.

Turn it on under **Settings → Connections**, on the row for your paired refractometer. The button reads **Auto Test: On** or **Auto Test: Off**, and you can change it whenever you like — Decenza remembers your choice and applies it to the refractometer the next time it connects, so the R2 doesn't need to be switched on and nearby at the time.

Because Auto Test fires the instant the sample lands, it always catches the prism mid-temperature-change, so these readings take longer than a manual one on an already-warm prism — around 15–20 seconds. In exchange you can't take a reading too early by mistake.

Auto Test is a setting stored on the refractometer itself, so it stays on until you turn it off, even if you use the R2 with something else. It's off by default.

**Part 3 — Bean, equipment, and dial-in metadata:**

![Shot Review metadata: read-only Beans line with Change Beans, then Grind setting, Beverage type, Barista, Preset, and Shot date, with the read-only Equipment card and Change Equipment at the bottom (an RPM field sits next to Grind setting for adjustable-RPM grinders)](images/shot-review-metadata.png)

All fields carry forward from the active bean bag and profile. The ↑ arrow next to each field pushes the value back to the bag. The **grind setting** and **RPM** are editable (RPM only for adjustable-RPM grinders). The **Equipment** card sits at the bottom of the section and is read-only — it shows the package the shot was pulled on, with a **Change Equipment** button to re-point the shot to a different package. Tap **Upload to Visualizer** to send immediately; **AI Advice** or **Discuss** to open AI analysis.

This is also where you **link the shot's coffee to the Bean Base**. When the bean isn't linked, tap the **Link to Bean Base** link under the bean name — the search opens pre-filled with this shot's coffee, so you don't have to retype a name the shot already knows. On an **older shot** this enriches *only this shot* with canonical roaster/origin/process details — no new bag is created and your active bag is untouched; on your **most recent** shot it also updates your active bean. The **Change Beans** button remains for switching or adding a bag. If the coffee isn't found, use the URL fallback. See [Bean Base linking](#bean-base-canonical-bean-linking).

You can edit any of these fields on any historical shot later by opening it from Shot History.

---

## 7. Steam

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

### The Live Steaming Screen

Once steam is running the page switches to a live view:

- **Countdown** — elapsed against target, e.g. `8.8s / 65s`, with a progress bar beneath. While the boiler is still warming up this shows current against target *temperature* instead.
- **−5 s / +5 s** — nudge the running steam time up or down. See [Weight-Timed Steaming](#weight-timed-steaming) for how a manual nudge interacts with auto-capture.
- **Steam Flow** — the flow slider stays live, so you can go flatter or foamier mid-pour. Low = flat, high = foamy.
- **Preset pills** — switch pitcher preset without leaving the screen.
- **Stop** — shown on headless machines (no GHC), where the tablet is the only control. It stops the steam, purges, and returns you to the idle screen. With **"Two-tap to stop steaming"** enabled it becomes two-stage: the first tap stops, and the button then reads **Purge** for the second. On a machine with a GHC there is no on-screen stop button — press Stop on the GHC, which stops the steam and automatically purges the wand.
- **Chart toggle** (top right) — swaps the countdown for a live steam graph. The Stop button (on headless machines) remains available in both views.

### Steam Presets

Manage steam configurations in **Settings → Steam → Pitcher Presets**. Each preset has:
- **Name** (e.g., "Small pitcher", "Cortado")
- **Temperature** — target steam heater temp (typically 140–160°C)
- **Duration** — auto-stop timeout (seconds)

Presets appear as pills on the idle screen. Tap a pill to load it and begin heating.

### Weight-Timed Steaming

A fixed steam duration over-steams a half-full pitcher and under-steams a full one. **Weight-timed steaming** scales the auto-stop time to the amount of milk on the scale, so different pitcher fills all finish at the right temperature.

![The Steam page's Weight-timed steaming section: an "Enable weight-timed steaming" toggle with an explanation of how milk weight scales the steam time](images/steam-weight-timed.png)

Enable it in **Settings → Steam**. The steam editor then exposes a few extra rows (in order: Duration → Steam Flow → **Milk pitcher** → Reference milk → Baseline → Expected time → Auto-capture → Temperature):

- **Milk pitcher** — your empty pitcher's weight. Set it once with **Weigh** (place the empty pitcher on the scale) or type it in. Net milk is computed by subtracting this from the scale reading, so a saved pitcher weight is required for the feature to work.
- **Reference milk / Baseline** — the milk weight ↔ duration pairing the scaling is based on. Calibrate it from a real pour with **"Use as baseline"** (`Last: Xg → Ys`).
- The steam time is then `clamp(round(duration × milk ÷ referenceMilk), 5, 120) s`.

When you set a pitcher of milk on the scale, Decenza auto-captures the net milk weight (a settled-weight detector, with an optional capture sound) and applies the scaled time at steam start. A manual **±5 s** adjustment is respected and survives auto-capture until you lift the pitcher off the scale, change pitchers, or end the session.

Turning the toggle **off** falls back to the preset's fixed duration; your calibration is kept, so flipping it back on resumes instantly. The last measured milk weight is also available as a **Milk Weight** layout widget (see [Layout Editor](#10-layout-editor)).

> Concept credited to DSx2 / Damian-AU.

### Live Steam Coaching

Decenza can coach you through steaming **as it happens** — short, calm cues timed to the pour. This is a local, real-time helper, separate from the (post-shot) AI advisor. Because the DE1 can't measure milk temperature, the cues are paced against the target steam time, and there are four of them, each firing at most once per steam:

| Cue | When | Meaning |
|-----|------|---------|
| **Stretch** | at the start | Keep the tip near the surface — stretch/fold in air |
| **Roll** | ~⅓ through | Submerge the tip — roll and texture |
| **Almost** | near the end | Almost there — get ready |
| **Done** | at steam stop | Steam done (fired from the machine, not a guess) |

**Coaching only runs when the steam time was derived from your milk weight** — that is, when [weight-timed steaming](#weight-timed-steaming) captured the pitcher on the scale. A fixed preset duration tells the app nothing about how much milk is in the pitcher, so pacing off it could confidently steer you wrong. Without a milk-derived time you'll see a single info pill: **"No coaching — milk weight not captured."**

Both cue channels are **off by default** and live in a **Coaching** section on the Steam page:

- **Show coaching banner** — an on-screen pill, tinted by urgency.
- **Speak coaching cues** — spoken aloud (works with the banner off, and independently of the accessibility screen-reader switch).

![Steam page Coaching section with the "Show coaching banner" and "Speak coaching cues" toggles and an explanatory summary](images/steam-coaching-settings.png)

### Auto-Flush After Steaming

From **v1.2.0**: enable **"Auto flush wand"** in **Settings → Machine**. The purge runs automatically after a configurable delay without requiring a GHC button press.

**"Two-tap to stop steaming"**: By default a single press of Stop both stops the steam and purges the wand. Enabling this splits it in two — the first tap stops the steam, the second purges — which is useful if you want a moment to lift the pitcher clear before the purge fires.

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

## 8. Hot Water and Flush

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

## 9. Shot History

### Browsing Shot History

Tap the **History button** on the idle screen, or browse via the web interface at `http://<tablet-ip>:8888`.

![Shot history list showing search bar, Keywords button, and shot entries with Load/E/> buttons](images/shot-history.png)

Each row shows date/time, profile name, bean, and then a line of numbers — dose → yield, **Time**, and **Grind** (with RPM when recorded) — plus upload status (☁ = uploaded to Visualizer). Tap **Load** to restore all settings from that shot. Tap **E** to edit the shot's metadata. Tap **>** to open the full shot detail.

**Shots made with a recipe show the recipe.** When a drink was pulled with a recipe active, the row leads with the drink-type icon and the **recipe's name** in place of the profile, and the profile moves down beside the bean — so nothing is lost, and the name you gave the drink is what you see first. An **archived** recipe's name is dimmed; its shots stay in history as normal.

**Tap the recipe name** on a row to show every shot made with that recipe. This matches on the recipe itself rather than its name, so renaming a recipe never splits its history, and two recipes that happen to share a name stay separate. A banner shows the active filter — tap **Clear** to return to the full list.

Because a shot made with a recipe already has one, the **Recipe** button (which creates a recipe *from* a shot) is hidden on those rows.

Check multiple shots (tap the checkbox on the left) to enable **Compare** mode.

### Searching and Filtering

Type in the search bar to filter by bean name, profile, roaster, grinder, recipe name, or notes. Tap **Keywords** for the full search syntax reference:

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
| `recipe:` | Recipe name | `recipe:"dad tuesday"` |

**Quality flag keywords:** `channeling:yes`, `temp:yes`, `grind:yes`, `skipframe:yes`

**Recipe keyword:** `recipe:` narrows to the **recipe name only**, unlike plain typing — which also looks at beans, profile, grinder and notes and so pulls up more than you might expect.

| Form | Example | Matches |
|------|---------|---------|
| Single word | `recipe:dad` | every recipe whose name contains "dad" — both *Dad Monday* and *Dad Tuesday* |
| Quoted | `recipe:"dad tuesday"` | only *Dad Tuesday* — use this when names share a first word |

Quotes are only needed when the text has spaces. Either form matches **part** of a name, so `recipe:"hometown blend latte"` finds *Hometown Blend Latte · D-Flow / Q* without typing the whole thing. To pin down one exact recipe with no guesswork, tap its name on a row instead.

**Range syntax**: `N` (exact), `N-M` (range), `N+` (minimum)

**Combine with text**: `ethiopia dose:18 channeling:yes`, or `rating:70+ recipe:dad`

Tap a keyword in the dialog to insert it into the search bar. Tap **Save** to save the current search as a preset; **Saved** to recall saved searches.

### Viewing a Shot

Tap **>** on any history row to open the shot detail. The full extraction graph shows labeled curves and frame markers:

![Shot detail graph showing pressure, flow, temp, weight curves with frame labels](images/shot-detail-graph.png)

Tap any legend dot to toggle that curve on/off. The bottom bar shows **AI Advice** (dial-in suggestions) and **Discuss** (open-ended AI chat about this shot).

Scroll down below the graph to see the shot summary — duration, dose, grind setting (with RPM when recorded), output, ratio, rating, phase summary, beans, and grinder info:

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
5. Or tap **Re-Upload** on any individual shot detail to upload manually

All DYE metadata (bean, grinder, enjoyment, notes) is included in the upload. If you discussed the shot with the AI assistant, the AI's recommendation is also included in the upload metadata.

### AI Shot Analysis

From any shot detail view, tap the **AI button** to discuss that shot with the AI assistant. The AI receives the full shot data as context.

---

## 10. Layout Editor

The Layout Editor (v1.3.0+) lets you customize every zone of the idle screen.

Access: **Settings → Layout**, or the web interface burger menu → **Layout Editor**.

![Layout settings page showing Status Bar widget list and live preview](images/settings-layout.png)

> **Can't reach Settings?** If you've packed the bottom bar so full that the Settings button is pushed off the edge of the screen, **long-press the page title** (the "Idle" text in the top status bar) to open Settings directly. From there you can remove a widget or **Reset to Default** to get the bar back in order. The long-press works only on the idle screen, and an ordinary tap does nothing — so it won't fire by accident. With TalkBack or VoiceOver running, simply activating the page title opens Settings, since a long-press isn't available there.

### Editing Layouts

Add a widget to a zone, then arrange it:

- **Reorder by drag-and-drop** — drag a widget chip to a new spot within its zone. (Earlier versions used select-then-arrow buttons; those are gone.)
- **Widget picker** — adding a widget opens a picker with labeled categories and a type-to-filter field.
- **Per-widget options** — any configurable widget shows a **gear** indicator on its chip; tap it (or long-press the chip) to open its options. Only one widget's options panel is open at a time.
- **Remove** — a configured widget asks for confirmation before it's removed, and **Reset to Default** is confirmed too.
- **Live preview** (in-app editor) — a scaled, faithful preview of the home screen sits beside the editor and updates as you edit. (The web editor has no preview — you're already looking at the device.)

### Available Zones

- **Top bar (status bar)** — compact readouts shown on every page
- **Left / Center / Right zones** — the main idle content area
- **Lower-mid bar** — a full-width band just above the bottom action bar; empty by default (reserves no height until you add to it). A good place for a "brew bar" of readouts.
- **Bottom bar** — action buttons, settings, history shortcut

Every zone has its own **options** (open the zone's options button, or long-press / double-click its label):

- **Distribution** — packed / equal-width / spaced. Offered for the bar zones only: the center zones size their buttons from a fixed cell, so there is nothing for it to change there.
- **Alignment** — left / center / right
- **Style** — theme-driven presets: standard / surface / accent bar. The status bar and the lower-mid bar take a full background; the other zones restyle their text.
- **Populate presets** — one-tap fills: **Fill with Brew bar** (accent band with the five brew readouts) and, on the status bar, **Compact status bar**. Plus **Clear zone** and **Reset to default**.

### Available Widgets

| Widget | Description |
|--------|-------------|
| Action Buttons | Main operation buttons (Profiles/Steam/Water/Flush) with pill rows |
| Machine Status | Machine phase / connection state — shows "Disconnected" when offline (replaces the old separate **Online Status** widget) |
| Temperature | Group head temperature readout |
| Steam Temperature | Steam boiler temperature readout |
| Weight | Scale weight readout (see data modes below) |
| Dose Weight | Measured dose (g) |
| Milk Weight | Last measured milk weight (g), from weight-timed steaming |
| Profile Name | Active profile name |
| Ratio | Tappable `1:x.x` pill that opens the ratio chooser |
| Clock | Current time, updating each second; respects the 12/24-hour setting |
| Water Level | Tank level indicator |
| Custom Text | HTML text with template variables (see below) |
| Weather | 4-hour compact or 24-hour scrollable forecast |
| Flip Clock | Retro split-flap clock display (also available as a screensaver) |
| Sleep | Put the machine to sleep |
| Spacer | Empty space for layout control |

**Display mode (text vs icon).** The readout widgets (Machine Status, Temperature, Steam Temperature, Weight, Water Level, Clock, and others) each have a per-instance **Display mode** — show the value as **text**, or icon-led with a small glyph. Set it from the widget's options (long-press → display-mode popup). This lets the same readout look compact on the status bar and full-size in a center zone.

**Scale data mode.** The Weight widget additionally offers a **data mode**: **gross**, **net beans** (minus the dose-cup tare), **net milk** (minus the pitcher), or **context-aware** (picks automatically based on what you're doing).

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

## 11. Screensavers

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
- **Auto-Wake** — scheduled wake days/time, plus the **Stay awake** duration that keeps the machine on after it wakes (see [Auto-Wake / Auto-Sleep](#15-automation))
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

## 12. AI Assistant

### Setup

![AI Settings showing provider selector, API key field, and estimated cost](images/settings-ai.png)

1. Go to **Settings → AI**
2. Choose a provider. **Claude, OpenAI and Gemini all give good dial-in advice** — pick whichever you already have an API key for:
   - **Anthropic (Claude)**
   - **OpenAI (ChatGPT)**
   - **Google Gemini** — usually the cheapest of the three
   - **OpenRouter** — Access multiple models via one API key
   - **Ollama** — Local/offline AI at no API cost

   A shot analysis costs somewhere between well under a cent and about six cents, depending entirely on which provider and model you pick — Gemini's default is the cheapest, Claude's the most expensive, with OpenAI in between. On Claude, follow-up questions within an hour of the first one cost much less, because the bulk of the prompt is served from cache. Settings → AI shows a running estimate for the model you have selected.

   (Earlier versions of this page singled Claude out as the recommended choice for shot analysis. That was based on testing from several model generations ago and no longer holds.)
3. Enter your **API key** (obtained from the provider's developer console)
4. Tap **"Test Connection"** to verify
5. Tap **"Continue Chat"** to open the AI conversation panel

Some providers offer more than one model. When they do, a **Model** dropdown appears under the provider with a short hint, and the provider card's subtitle updates to the selected model. The **first option in each list is the recommended default**:

| Provider | Default | Other options |
|----------|---------|---------------|
| **Anthropic (Claude)** | Sonnet 5 | **Sonnet 4.6** — the previous generation |
| **OpenAI (ChatGPT)** | GPT-5.6 Terra | **GPT-5.6 Luna** — much cheaper, and did as well in testing<br>**GPT-5.4** and **GPT-5.4 mini** — the previous generation |
| **Google Gemini** | 2.5 Flash — more available (fewer "high demand" errors) | **3.5 Flash** — the most capable |

On OpenAI, GPT-5.6 Terra is both cheaper and newer than GPT-5.4, so there is little reason to pick the older pair; they stay on the list because they are a known quantity. In side-by-side testing the two 5.6 models flagged a failed shot in the recent history that both 5.4 models missed.

If you have never picked a model you get the default, and it moves when the recommendation changes. **If you have explicitly chosen one, your choice is kept** — a new default never overrides it.

**OpenRouter** takes a free-text model ID and **Ollama** takes an endpoint + model name. The chosen model also syncs with the [web settings page](#14-web-server-remote-access) and is readable/writable by AI agents via the [MCP server](#13-mcp-server-ai-agent-control) (`aiModel`, `aiModelDisplay`, `aiAvailableModels`).

![Settings → AI showing the provider button row with a provider selected and the Model dropdown expanded (e.g. Anthropic → Sonnet 4.6 / Sonnet 5) with its hint line](images/settings-ai-model.png)

### Using the Dialing Assistant

The AI assistant is accessible from:
- Shot detail views (tap the AI button)
- The post-shot review screen
- A dedicated chat button (if added to the layout)

The AI receives your full shot data as context — curves, profile, bean info, history — and can suggest grind adjustments, temperature changes, or profile switches.

From **v1.2.9**, conversation history persists across app restarts for multi-session dialing-in.

If a request fails (for example, the AI service is briefly overloaded), your typed message is **kept** and a **Retry** button appears in the error box — tap it to re-send the same question without retyping.

### Taste intake (tap, don't type)

The one thing the AI can't read from your shot's curves is how it actually **tasted** — and that's the single biggest clue for what to change next. So when you open the assistant for a shot you haven't discussed or rated yet, a quick **tap-only** panel appears instead of the keyboard:

- **Taste** — *Sour · Balanced · Bitter* (sour usually means under-extracted → go finer/hotter/longer; bitter means the opposite)
- **Body** — *Thin · Medium · Heavy*
- **Overall** — the same 25/50/75/100 rating used elsewhere

Tap what fits — every row is optional — and press **Ask**. The app turns your taps into the opening question ("Here's how this shot tasted… what do you think?") and sends it with the shot attached, so the AI dives straight into advice instead of first asking how it tasted. Prefer to type? Tap **Skip** and you're in the normal chat. The panel appears for any shot you haven't rated or described yet — including a brand-new shot while you're mid-conversation about the same beans, since each shot tastes a little different and is worth capturing. Once you've recorded a taste or rating for a shot, opening the assistant for it takes you straight to the chat.

Your taps aren't only for the chat: they're saved to the shot (the rating, plus the taste and body) exactly as if you'd entered them on the review screen, so they enrich your dial-in history and — if you have Visualizer auto-upload on — upload to visualizer.coffee as the standard tasting-assessment scores (acidity, bitterness, mouthfeel). You can turn the panel off under **Settings → AI** (*"Ask how it tasted"*); with it off, the AI button opens the chat directly as before.

The same **Taste** and **Body** choices also appear on the **post-shot review** screen next to the rating, so you can record them there whether or not you use the assistant.

---

## 13. MCP Server (AI Agent Control)

From **v1.6.0**, Decenza includes a **Model Context Protocol (MCP) server** — a standard that lets external AI agents like Claude Desktop connect directly to your DE1. Unlike the in-app AI (which sends requests to a cloud provider through a chat interface), an MCP-connected AI runs locally and has direct, real-time access to the machine.

The MCP server exposes a broad tool set across seven categories — machine state, machine control, shot history, profiles, settings, scale, and BLE devices — plus seven live resources for push notifications. An external AI agent can do nearly everything the on-screen UI can do: start shots, edit profiles, switch themes, scan for BLE devices, trigger backups, and more.

### Setting Up

The MCP server runs inside Decenza on **any platform** (Android tablet, iOS, Windows, macOS, Linux). Claude Desktop on your **Mac or Windows computer** connects to it over your local WiFi network (below). From **v2.0**, the **Claude and ChatGPT mobile apps** can also connect — from anywhere, not just your home network — using the built-in **Remote Access** connector ([see below](#remote-access-from-anywhere)).

#### On the tablet — turn both servers on first

> **Important:** complete both of the steps below in Decenza before you open anything in your computer's browser. The setup page lives inside the running app — if either toggle is off, the page won't load (web server off) or the install will fail later (MCP off).

1. **Enable the web server.** Go to **Settings → Data → Enable Server** (see [§14 Web Server](#14-web-server-remote-access)). The MCP server runs on the same port (8888) and shares its authentication, so the web server has to be on for any `/mcp/*` URL to respond.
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

### Remote Access (from anywhere)

The setup above works over your **local WiFi**. From **v2.0**, Decenza can also make the MCP server reachable over the **public internet**, so the **Claude and ChatGPT mobile apps** can control your DE1 when you're away from home. It is **off by default** and fully opt-in. Only the tokenized MCP connector is exposed — nothing else on your device — and the link is protected by a secret token you can rotate or revoke at any time.

Configure it in **Settings → AI → MCP Server → Remote Access**, or from the [web settings page](#14-web-server-remote-access) (easier on a computer with a keyboard). There are two methods:

- **Tailscale (built-in)** — the simplest option, with no server of your own to run. Decenza runs an embedded [Tailscale](https://tailscale.com) node and publishes a stable, private public link of the form `https://decenza-<device>.<your-tailnet>.ts.net/mcp/<token>`. One-time setup:
  1. Turn on **Enable remote access** and choose **Tailscale**.
  2. Open the **sign-in link** shown and authorize the device on your (free) Tailscale account.
  3. In the [Tailscale admin console](https://login.tailscale.com/admin), enable **Funnel** (Access controls → add the Funnel node attribute) and **HTTPS certificates** (on the DNS page). Funnel is what makes the link reachable from the public internet.
  4. When the status shows **Active — public link is live**, copy the connector URL.

  *(The built-in Tailscale method ships on Android, iOS, and macOS. On Windows and Linux, use the Custom method below.)*

- **Custom** — if you already run your own tunnel or reverse proxy (Cloudflare Tunnel, an nginx reverse proxy, ngrok, etc.), enter its public HTTPS base URL and Decenza appends the tokenized path, giving a connector URL of `https://your-domain/mcp/<token>`.

**Adding it to your AI app.** The AI app's cloud backend dials the connector URL, which is why a public link (not your LAN address) is required — and why it works from anywhere once configured.

- **Claude (mobile or desktop):** go to **Settings → Connectors → Add** (top-right) and paste the connector URL. No authentication is needed — the secret token in the URL is the credential.
- **ChatGPT (configured on the web, then usable on mobile):** custom MCP connectors require a paid plan (Plus, Pro, Business, Enterprise, or Education) and can only be *added* from the web app, not the phone app.
  1. On **chatgpt.com**, open **Settings → Security and login** and turn on **Developer mode**.
  2. Go to **Settings → Plugins** (or **chatgpt.com/plugins**) and click **+** to create a new developer-mode app.
  3. Paste the connector URL as the **MCP server URL**, and set **Authentication** to **No Authentication** (the token in the URL is the credential).
  4. Save — ChatGPT connects and lists the Decenza tools. The connector is then available from the ChatGPT mobile app too.

  On Business/Enterprise workspaces an administrator may first need to allow custom connectors under **Workspace Settings → Permissions & Roles**.

**Rotating the token.** The **Rotate token** button issues a fresh token and immediately kills the old connector URL, dropping any live connection. Use it if a URL ever leaks, then paste the new URL into your AI app.

**Signing out of Tailscale (fixing a login loop).** In Tailscale mode a **Sign out of Tailscale** button appears under the Remote Access settings. It clears this device's stored Tailscale identity. Use it if the sign-in link keeps failing — for example if you see *"Device with nodekey … already exists; please log out explicitly"* or *"403 — User is not authorized to view this auth request."* Those errors mean the device is still bound to a Tailscale account (or a deleted tailnet) that no longer matches the one you're signing in with. To recover:

1. In your web browser, sign in to the [Tailscale admin console](https://login.tailscale.com/admin) with the account you want the tablet on (use a private/incognito window if the browser is stuck on the wrong account), and under **Machines** delete the old `decenza-<device>` entry if it's there.
2. In Decenza, tap **Sign out of Tailscale** and confirm. This wipes the stored identity and shows a fresh sign-in link.
3. Open that fresh link and authorize with the intended account, then enable **Funnel** for the device as in the setup steps above.

> **Note:** Remote Access exposes only the MCP connector — the same [access-level](#access-levels) and [confirmation](#confirmation) gating below still applies to everything the AI does. It does not open the web interface, or anything else, to the internet.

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

#### Recipes, bags, and equipment

- **Recipes** — list, read, create, create-from-a-shot, clone, update, and archive whole-drink recipes; **activate** a recipe (loads the entire drink — profile, bag, equipment, grind, dose/yield/temp, milk, and hot water — exactly like tapping its pill)
- **Bean bags** — list, select, create, and update bags; extract bean details from a product URL
- **Equipment packages** — list, select, and update the grinder/basket/puck-prep package
- **Steam pitchers and water vessels** — list, add, update, delete, and select presets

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

## 14. Web Server (Remote Access)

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
| Recipes | Browse and edit drink recipes |
| Beans | Browse and edit bean bags |
| Equipment | Grinders, baskets, and other gear |
| Remote Control | Setup guide for mirroring the tablet screen to your computer — see [below](#remote-control-screen-mirroring) |
| AI and Web Service Connections | Configure the AI provider, Visualizer credentials, MQTT, and — from **v2.0** — the [MCP server and Remote Access](#13-mcp-server-ai-agent-control) (access level, connector URL, token rotation) |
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

### Remote Control (screen mirroring)

The **Remote Control** menu item is a setup guide, not a control panel. It walks you through [scrcpy](https://github.com/Genymobile/scrcpy) — a free, open-source tool that mirrors the tablet's screen into a window on your computer, where you can drive Decenza with your mouse and keyboard. Everything the tablet can do, you can do from that window.

The page fills in your tablet's IP address automatically and gives you copy-buttons for each command.

**The tablet needs a one-time setup first.** Android refuses debugging connections over WiFi until you enable them and authorise your computer — without this, `adb connect` fails with *"connection refused"* / error 10061:

1. **Developer options** — **Settings → About tablet**, tap **Build number** seven times.
2. **Debugging** — **Settings → System → Developer options**, turn on **USB debugging** (and **Wireless debugging** on Android 11+).
3. **Authorise the computer** — either:
   - **With a cable:** plug the tablet in, unlock the screen, tick **Always allow from this computer** on the *"Allow USB debugging?"* prompt and tap **Allow**, then run `adb tcpip 5555` and unplug. Works on any Android version.
   - **Wirelessly (Android 11+):** tap the words **Wireless debugging** (not the toggle) → **Pair device with pairing code**, then run `adb pair <ip>:<port>` with the port shown on the tablet and type the six-digit code.

Then `adb connect <tablet-ip>:5555` and `scrcpy`.

> **After a tablet reboot** `adb tcpip 5555` is forgotten — repeat the cable step. Wireless pairing survives a reboot, but the port changes, so check the **Wireless debugging** screen for the current one. Note that the pairing port and the connect port are two different numbers.

Useful scrcpy options: `--stay-awake`, `--turn-screen-off` (saves the tablet's battery), `--max-size 1024` (smoother over WiFi), `--window-title "DE1"`.

### Security (HTTPS + TOTP)

From **v1.5.5**, secure the web server for internet access:

1. Enable **HTTPS** in server settings
2. Set up **TOTP** (a 2-factor authentication code from an authenticator app like Google Authenticator)
3. Access now requires the TOTP code on each login

---

## 15. Automation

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

## 16. Home Screen Widget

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

## 17. Data Management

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

**Profiles**: Double-tap Profiles → Import → **"Tablet"** — scans the de1app profile folder on the same device.

**Shot history**: Settings → Data → **Import from DE1 App** — converts de1app shot files to Decenza's SQLite database, including all DYE metadata.

### Recover Shots from Visualizer

If shots are missing from this device's history but exist in your Visualizer.coffee account — after a device swap, a fresh install, or a gap in auto-upload — you can pull them back down by date range.

1. Make sure your Visualizer account is connected: **Settings → Visualizer** (enter your username and password). The recovery section is disabled until credentials are set.
2. In the same tab, scroll to **Recover Shots from Visualizer**.
3. Pick a **From** and **To** date (the range defaults to the last 30 days). The range is inclusive of both days.
4. Tap **Retrieve**. Decenza lists the shots in that range, downloads each full shot (telemetry + metadata + profile), and imports the ones you don't already have.

A progress line reports how many were imported, how many were skipped (already present), and how many failed. Shots you still have locally are **skipped automatically**, so it's safe to re-run the same range — re-running only fills in what's missing and never creates duplicates. Recovered shots include their curves, frame markers, DYE metadata, and taste notes, exactly as if they'd been saved on this device.

If a shot fails on a temporary network hiccup it's retried automatically; anything still counted as *failed* at the end can be picked up by simply running the recovery again. For very large libraries, choose a more recent range if you're told there are too many shots to search through.

### Obsidian Integration

From **v1.3.3**, an Obsidian plugin lets you browse and embed shot data in your Obsidian vault. Find it in the GitHub repository under `obsidian-plugin/`. Connect it to Decenza's REST API over your local network.

---

## 18. Settings Reference

### Connections

![Connections settings showing Machine status and Scales/Refractometer panel](images/settings-connections.jpeg)

- **Machine** — DE1 connection status, firmware info; BLE scan
- **Scales / Refractometer** — shows connected device, known devices list, Forget button
- **Serial USB** — poll for USB-connected DE1 (disable to save battery)
- **Scale connection alerts** — popup when scale disconnects
- **Keep scale connected when DE1 sleeps** — recommended off for battery-only scales

### Machine

![Machine settings part 1: Battery Charging, Steam Heater, Theme Mode, Extraction View, Water Level](images/settings-machine-1.png)

![Machine settings part 2: Shot Map, Shot Review Timer, Screen Zoom, Refill Kit, Pocket Integration, Simulation Mode (desktop only)](images/settings-machine-2.png)

- **Battery Charging** — Smart Charging Mode: Off (always charge), On (55–65%), Night (90–95%) to extend battery lifespan
- **Steam Heater** — Keep heater on when idle; Auto flush wand after N seconds; Two-tap to stop steaming
- **Theme Mode** — Follow system theme; choose Dark and Light theme variants; **Glass chrome** — make cards and bars translucent under any theme; **Background** — pick one of twenty built-in colours and patterns, or your own image, applied across every page. See [Backgrounds](#backgrounds) below
- **Extraction View** — Shot Chart or Cup Fill visualization during espresso
- **Temperature unit** — **Show temperatures in Fahrenheit (°F)** (default off = Celsius). Display only: temperatures are always stored in Celsius, but this changes how they're shown and entered everywhere — brew and temperature dialogs, the Shot Plan, live shot graphs, and shot history and comparison views all follow it.
- **Water Level** — Show in ml; Water Refill Threshold (mm)
- **Shot Map** — Share shots on the global map at decenza.coffee; location is approximated to ±11 km for privacy
- **Shot Review Timer** — Return to idle after N minutes of reviewing a shot
- **Screen Zoom** — Configure zoom per screen
- **Pocket Integration** — Allow Decenza Pocket app remote viewing/control
- **Simulation Mode** — Use the app without a connected DE1. Desktop only (Windows, macOS, Linux): the simulator is not included in the Android and iOS releases, so this setting does not appear on a tablet or phone
- **Maintenance** — Descaling Wizard and Transport Mode. See [Maintenance](#maintenance).

### Maintenance

The **Maintenance** card on Settings → Machine is the home for machine-upkeep operations.

**Descaling Wizard** — guides you through descaling the DE1's boiler, group head, and steam system using the machine's built-in descale routine. Prepare a 5% citric acid solution (the wizard shows the exact water and citric-acid amounts), disable the steam heater and wait for it to cool below 60 °C, remove the steam tip, then start. Follow the on-screen steps; when the cycle finishes the wizard shows detailed rinsing instructions — rinse thoroughly, as leftover citric acid must be flushed out completely. You can repeat the cycle until the solution is used up. The wizard was previously reached from the Profiles page; it now lives here.

**Transport Mode** — drains all water from inside the machine so it can be safely powered off, stored, or shipped — for example before a vacation, or if the machine may be exposed to freezing temperatures. Wake the machine and let it warm up to ready temperature first (on current firmware the drain won't start while the machine is still heating), then start Transport Mode and follow the prompts, pulling the water tank forward when asked so the machine draws air instead of water. The machine pumps until it runs dry and stops on its own. When draining finishes: if the machine ran until no more water came out, it is empty and ready to power off for transport; if you stopped it early, it may still hold water — run Transport Mode again to finish draining.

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

- Color customization and palette generator (see [Themes](#19-themes-and-language))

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

- System language or manual override, applied immediately without restarting
- Browse and customize individual translation strings

### Accessibility

- Text-to-Speech enable/disable
- Tick sounds during extraction
- Phase announcement settings

---

## 19. Themes and Language

### Changing the Theme

Go to **Settings → Themes**. The left panel lists all color roles; tap one to edit it on the right.

![Themes settings showing color role list, HLS sliders, and Random Theme button](images/settings-themes.png)

- **Color list** — Background, Surface, Primary, Primary Contrast, Secondary, Text, and more
- **Edit panel** — enter a hex code or use RGB/HLS sliders; Copy/Paste for sharing exact values
- **Default Dark / Default Light** — reset to built-in defaults
- **+ Save** — save the current color as a named preset
- **Random Theme** — generate a harmonious color palette instantly

For font sizes, CRT shaders, live preview, and additional theme options, use the web interface: enable the web server and visit `/theme`.

### Glass Chrome

**Settings → Machine → Theme Mode → Glass chrome** makes cards, bars and dialogs translucent so
whatever is behind them shows through. It is an option rather than a theme, so it works with any
theme — the defaults or one of your own — and it stays on when you switch themes or between light
and dark. It is always on when a background image or the last-shot chart is set, since solid
panels sitting on a picture look like slabs.

### Backgrounds

**Settings → Machine → Theme Mode → Background** opens a chooser with two sections.

**Colours** are nineteen built-in backgrounds named after coffee and the things around it, from
darkest to lightest: **French Roast**, **Cold Brew**, **Espresso**, **Green Bean**,
**Ristretto**, **Cast Iron**, **Walnut** and **Barista**; the lighter darks **Machine Steel**
and **Denim Apron**; and the milk-and-cup range **Brushed Steel**, **Cortado**, **Latte**,
**Oat Milk**, **Crema**, **Cappuccino**, **Steam**, **Flat White** and **Porcelain**. They
exist for anyone who wants something other than the stock dark blue but finds a full-screen
photo too busy to work in front of.

**Patterns** are a separate choice — **Grain**, **Dot Grid**, **Pinstripe**, **Twill**,
**Weave** and **Linen** — and any of them can sit on any colour, so the two rows together give
you every combination. Each pattern tile previews itself on the colour you have selected.

Every colour is available whatever theme you are on, light or dark. Text, icons and card
colours are worked out from the background you pick, so a pale background stays readable under
a dark theme and vice versa. One consequence worth knowing: while a background colour is
selected it decides the text colour, so a custom text colour set in the theme editor is not
used. Your accent and graph colours still come from your theme, but the ones that have to be read
as text — the accent, and the warning, error and success colours — are deepened as far as they
need to be to stay legible on a pale background, keeping their hue. On a dark one they are left
exactly as your theme sets them.

**Images** are your own uploads plus any stock screensaver images already downloaded to this
device. Stock images appear here gradually as the background download progresses; if screensaver
image caching is turned off, none will ever appear.

**Last shot** turns the chart of your most recent espresso into the wallpaper. There are two
entries: **Last Shot** draws the basic curves, and **Last Shot (Advanced)** adds the advanced
ones (resistance, conductance, mix temperature). Which curves appear follows the same legend
toggles as the Shot Review page — hide a curve there and it disappears from the wallpaper too.
The picture updates by itself the moment a shot finishes. The entry you pick decides basic vs
advanced; the Advanced toggle on the review page itself does not repaint the app. Patterns do
not apply over the chart, and pages that draw a graph of their own (the live shot page, shot
review, the profile editors and a few others) show a plain background instead, so you never see
two charts on top of each other. With no shots in history the app simply shows your theme's
background colour until you pull one.

A background image, a colour preset and the last-shot chart are one choice: picking any of them
clears the others. Picking **None** returns to your theme's own background colour. Highlighting
a tile previews it live; nothing is saved until you tap **Apply**.

Because a preset overrides the background colour your theme sets, choosing a theme — or editing
the background colour in the theme editor — clears the preset, so the newer choice is the one you
see.

### Language and Accessibility

![Lang & Access settings showing language list, translation panel, and accessibility controls](images/settings-lang-access.png)

**Languages**: Decenza is translated into approximately 66 languages and automatically uses your device's system language. To add, update, or switch a language: **Settings → Lang & Access → Languages**. Tap **"Browse & Customize Strings"** to edit individual translation strings.

Switching language takes effect immediately, across the whole app — there is no need to restart. If you edit an individual string, that change appears as soon as you save it.

**Incomplete translations**: community translations are works in progress, so a language may not
cover every phrase in the app — anything not yet translated falls back to English. When you switch
to a language with gaps, Decenza tells you how complete it is and offers to translate the remainder
using your own configured AI provider. Choose **Translate** to fill the gaps (progress is shown, and
you can stop at any time), or **Not Now** to carry on with English fallbacks. If you have not set up
an AI provider, the message points you to **Settings → AI**; you are only asked once per language
per session.

Translations produced this way are stored on your device. To share them with other users, use
**Browse & Translate Strings… → Submit**.

**Accessibility**: Enable screen reader support, voice announcements, and frame tick sounds from the right panel. See [Section 20](#20-accessibility) for full details.

---

## 20. Accessibility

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

### Font Sizes

The size of each kind of text in the app — headings, titles, body text, labels, captions, the large
readout values, and the shot timer — can be set individually. These controls live in the **web
interface only**: enable the web server (**Settings → Web Server**), then visit `/theme` from a
browser on the same network and use the **Font Sizes** panel.

| Text role | Default | Where you see it |
|---|---|---|
| Heading | 32 px | Page titles |
| Title | 24 px | Section and dialog titles |
| Subtitle | 18 px | Sub-headings |
| Body | 18 px | Ordinary text |
| Label | 14 px | Field labels, table cells |
| Caption | 12 px | Small print, hints |
| Value | 48 px | Large readouts (pressure, flow, weight) |
| Timer | 72 px | The shot timer |

Changes apply immediately on the tablet, so you can watch the effect as you drag a slider.

**Reset** next to the Font Sizes heading restores all eight to their defaults and leaves your theme
colours untouched. The separate **Reset to Default** button at the bottom of the page is broader —
it clears your theme colours *and* your font sizes together.

If text looks cramped, clipped, or overlaps its container, oversized font sizes are the first thing
to check: the layout adapts to larger text, but very large values in a small window leave little
room. Resetting the font sizes is the quickest way to rule this out.

---

## 21. Troubleshooting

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
- Difluid Microbalance and Microbalance Ti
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
