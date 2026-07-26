# Decenza — Frequently Asked Questions

*Compiled from the Decent Diaspora community discussion thread (1,100+ comments, January–April 2026), ordered by how often each question came up.*

---

## Table of Contents

- [Connecting to the DE1 and Scales](#connecting-to-the-de1-and-scales) *(most common issue)*
- [Installation](#installation)
- [Profiles](#profiles)
- [Recipes and Beans](#recipes-and-beans)
- [Espresso and Stop-at-Weight](#espresso-and-stop-at-weight)
- [Steam, Hot Water, and Flush](#steam-hot-water-and-flush)
- [Shot History](#shot-history)
- [The Idle Screen and Main Interface](#the-idle-screen-and-main-interface)
- [Troubleshooting](#troubleshooting)
- [Web Server and Remote Access](#web-server-and-remote-access)
- [Auto-Wake and Sleep](#auto-wake-and-sleep)
- [AI Assistant](#ai-assistant)
- [Screensavers](#screensavers)
- [Themes and Customization](#themes-and-customization)
- [Accessibility (TalkBack / VoiceOver)](#accessibility-talkback--voiceover)
- [Data Migration and Backup](#data-migration-and-backup)
- [Miscellaneous](#miscellaneous)

---

## Connecting to the DE1 and Scales

*→ [Manual: Connecting Your Machine and Scale](Manual#2-connecting-your-machine-and-scale) · [Troubleshooting](Manual#21-troubleshooting)*

This is by far the most common support topic in the community.

### Q: The app says "no device found" and won't connect to my DE1.
The most common cause is that **the DE1 app (de1app) is still running in the background** and holds the Bluetooth connection. On Android, press the square "recent apps" button, find the de1app card, and swipe it closed completely. Then restart Decenza.

### Q: My scale shows as "Simulated scale" and I can't connect to the real one.
Go to **Settings → Connections** and tap **"Scan for Devices"**. Make sure the de1app is fully closed first, as it may be holding the BLE connection to the scale.

### Q: The "Scale not found" indicator is showing. How do I reconnect?
Tap the red **"Scale not found"** text in the top status bar to trigger an immediate re-scan. From v1.2.1 onwards, automatic scale reconnect is also built in.

### Q: Can I run Decenza at the same time as the DE1 app?
They can coexist as installed apps, but **only one can be connected to the machine at a time**. Always fully close (not just minimize) the DE1 app before using Decenza.

### Q: Does Decenza support my scale?
Decenza supports a wide range of Bluetooth scales: Decent Scale, Skale (v1 and v2), Acaia Lunar/Pearl, Felicita, Eureka Precisa, Bookoo, Atom Heart Éclair, Difluid, Hiroia, Solo Barista, Timemore, Varia Aku, and more. → [Manual: Supported Scales](Manual#appendix-c-supported-scales)

### Q: Do I need to give Location permission on Android?
Yes. Android requires the Location permission for Bluetooth Low Energy scanning. Grant it when prompted on first launch, or go to Android Settings → Apps → Decenza → Permissions.

### Q: Decenza takes a long time to connect on startup, or keeps disconnecting.
Try: (1) Fully close the de1app. (2) Disable battery optimization for Decenza — Android Settings → Battery → Battery Optimization → find Decenza → "Don't optimize". (3) If problems persist, reboot both the tablet and the DE1.

---

## Installation

*→ [Manual: Getting Started](Manual#1-getting-started)*

### Q: Where do I download Decenza?
Download the latest release from **https://github.com/Kulitorum/Decenza/releases**. On Android, tap the `.apk` file on your tablet to install. On Windows and macOS, download and run the installer. On Linux, use the AppImage.

### Q: Will the APK run on the stock Decent Teclast tablet that came with my machine?
Yes. The developer uses a Teclast tablet himself. It works well. For a similarly priced alternative, consider a Samsung Galaxy Tab A9, Lenovo Tab One, or the Decent M50mini (~$100 range).

### Q: The APK won't install — it says the package is invalid or won't update.
This can happen when Android considers the new version a "downgrade" from a previously installed version. Uninstall the old version first, then reinstall from the latest APK on GitHub.

### Q: Is Decenza available for iOS / iPad?
Yes. It is available on the **Apple App Store** (search "Decenza"). iOS releases are usually a few days behind Android because Apple requires app review for each update.

### Q: Is there a macOS or Windows version?
Yes. macOS, Windows, and Linux AppImage builds are all in every GitHub release.

### Q: Is Decenza free?
On Android, Windows, macOS, and Linux — yes, completely free. On iOS, there is a $10 charge to help offset the Apple Developer Program fee and hardware costs.

### Q: Is Decenza open source?
Yes. The source code is on GitHub: https://github.com/Kulitorum/Decenza

### Q: Why isn't Decenza on the Google Play Store?
The Decent-supplied Teclast tablet does not support the Play Store, so it was not a priority. The GitHub APK and the app's built-in update mechanism work well for most users.

---

## Profiles

*→ [Manual: Profiles](Manual#4-profiles)*

### Q: How do I add a profile to my favorites so it appears as a pill on the main screen?
Double-tap or long-press the Profiles button → find the profile in the list → tap the **star icon** to mark it as a favorite. Starred profiles appear as "pills" on the idle screen.

### Q: How do I edit a profile?
Long-press or double-tap a pill on the idle screen (or double-tap the Profiles button and select the profile) to open the editor. When you exit, you will be asked to **Discard**, **Save As** (new name), or **Overwrite** the existing profile.

### Q: How do I create a new profile from scratch?
Open any profile in the editor, make your changes, and choose **"Save As"** with a new name when exiting. Decenza does not have a blank "create from scratch" option — always start from an existing profile.

### Q: How do I import profiles from the DE1 app?
Double-tap the Profiles button → tap **"Tablet"** (or "Import from DE1 App") → it will scan for the de1app folder and import all profiles.

### Q: How do I import profiles from Visualizer.coffee?
Double-tap Profiles → select **"Visualizer"** from the import options. Enter your Visualizer credentials in Settings first.

### Q: I have a profile that stops the shot at the wrong time.
Check the profile's stop-at-weight (SAW) and stop-at-volume (SAV) settings in the profile editor. A value of **0 means disabled**. If both are set, whichever triggers first stops the shot. If shots stop unexpectedly early, look for a SAV value that was unintentionally set.

### Q: Can I preview a profile's graph before selecting it?
Yes — **long-press** a profile pill (the buttons that appear when you tap the Profiles button) to see a popup graph preview of the profile.

### Q: What are Auto-Favorites?
Auto-Favorites automatically tracks your unique **bean + profile combinations** from shot history and presents them as a quick-access list. Enable and configure it from the Auto-Favorites screen. One tap loads all settings — profile, dose, bean info, grinder — from a past shot.

### Q: Why does "Update All" appear and what does it do?
If new versions of built-in profiles were released with an app update, **Update All** re-imports them. You can also long-press an individual profile to force-reimport just that one.

### Q: Can I set a recommended dose for a profile?
Yes. In the profile editor (top section), enable **"Recommended dose"** and enter a value. When this profile is selected, the dose is set from it — unless an active recipe or an active bean already carries one. The order is **recipe → bean → profile**, and a source with no dose is skipped rather than counting as zero. See *[Manual: Recommended Dose](Manual#recommended-dose)*.

### Q: I loaded a profile with a recommended dose and my dose didn't change. Why?
Because a recipe or a bean was active, and both outrank the profile — the dose belongs to the coffee and the drink, not to the way the shot is pulled. Change it in **Brew Settings**, which writes back to whichever of the two is active. (In older versions a profile switch *did* overwrite it, and because a dose edit writes through, it also rewrote what that bean or recipe remembered.)

---

## Recipes and Beans

*→ [Manual: Recipes](Manual#5-recipes)*

### Q: What is a "recipe" and how is it different from a profile?
A **recipe** is the whole drink saved as one tap — it bundles a profile *plus* a specific bag of beans, the equipment package, dose/yield/temperature, grind, and any milk or hot-water steps. A profile only describes how the shot is pulled; a recipe ties everything together so one tap loads the entire drink. You can still brew with just a profile — recipes are optional.

### Q: My idle screen now leads with "Recipes" instead of Espresso. What happened?
Decenza 2.0 defaults to a recipes-first idle screen; the Espresso/Profiles button moved to the bottom bar (it works exactly as before). If you upgraded, you were shown a one-time offer to switch — you can always rearrange things yourself in **Settings → Layout**.

### Q: How do I make a recipe?
Tap **Recipes** on the idle screen (double-tap to open the full page), then **Add Recipe**. A short wizard walks you through drink type → beans → profile → details. Or turn a great shot into a recipe: tap the **Recipe** button next to **Load** on any Shot History row.

### Q: How do I look up a coffee's details so I don't have to type them?
Two ways, and the second is the backup for the first:
1. **Search by name** — in the bean/bag editor, search the coffee against the community **Bean Base** (Loffee Labs / Visualizer) and pick the match; roaster, origin, process, and tasting notes fill in automatically.
2. **Paste the product URL** — if the coffee isn't found in search, paste the roaster's product-page URL and tap **Get info from page**. Decenza reads the page (falling back to your AI provider for script-rendered shop pages) and fills in the empty fields, including the photo. *(URL extraction needs an AI provider configured in Settings → AI.)*

### Q: Can I track tea, not just coffee?
Yes. On the Bag Inventory page tap **Add Tea** (instead of Add Coffee). Tea bags store steeping temperature and leaf dose, and you can make a **tea recipe** — including a "Just hot water — no profile" tea that brews by starting Hot Water. Tea details can be looked up by name or pulled from a vendor URL, exactly like coffee.

### Q: What happened to "bean presets"?
They became **bean bags** — one card per physical bag in your inventory. The active bag *is* your bean state (no separate "save preset" step), each bag remembers its own grind, and bags carry freeze/thaw dates. Double-tap **Beans** to open the Bag Inventory.

### Q: A recipe says "Bag finished — tap to choose beans." What do I do?
That recipe's bag is no longer in your inventory. It still works (it uses that bag's last grind), but tap the message to point it at a current bag. Decenza also re-links recipes automatically when you finish or restock a bag.

---

## Espresso and Stop-at-Weight

*→ [Manual: Espresso](Manual#6-espresso)*

### Q: How does Stop-at-Weight (SAW) work?
Decenza monitors the scale and sends a stop command slightly before the target weight is reached, compensating for the drip that continues after the pump stops. From v1.2.11, **adaptive SAW** automatically learns your scale's lag time after 4–5 shots and converges to within ~0.3g accuracy. → [Manual: Stop-at-Weight](Manual#stop-at-weight-saw)

### Q: My shots overshoot the target weight significantly.
The adaptive SAW calibration (v1.2.11+) will tune itself to your scale over a few shots. You can view and reset the learned value in **Settings → Calibration → Weight Stop Timing**. Scales with higher Bluetooth latency may take longer to converge.

### Q: How do I set a brew-by-ratio target?
**Double-tap** the weight readout (brown/orange text in the top status bar) to open the Brew dialog. Set your dose and desired ratio; the yield is calculated automatically.

### Q: Can I use volume-based stopping even when a scale is connected?
Yes. In the profile limits settings, set the volume target to your desired value and set the weight target to 0 (disabled).

### Q: How do I override the temperature for a single shot without editing the profile?
**Double-tap** the temperature display on the main screen to set a per-shot temperature override. An override indicator appears; tap and press "Clear" to remove it.

### Q: What do keyboard shortcuts do?
Useful for headless DE1 users or those with external keyboards/macro pads:
- **E** — Start Espresso
- **S** — Start Steam
- **W** — Start Hot Water
- **F** — Start Flush
- **Space** — Stop / Go to Idle
- **P** — Sleep

---

## Steam, Hot Water, and Flush

*→ [Manual: Steam](Manual#7-steam) · [Hot Water and Flush](Manual#8-hot-water-and-flush)*

### Q: How does steaming work in Decenza?
Select the Steam preset from the main screen. The steamer runs until the configured time expires. Remove the container, wipe the wand, then press Stop on the GHC (or the screen stop button on headless machines). The DE1 then automatically purges the steam wand.

### Q: Is there a one-tap auto-purge after steaming?
Yes. From v1.2.0, enable **"Auto flush wand"** in **Settings → Machine**. The purge runs automatically after a configurable delay without requiring a GHC button press. Stopping by hand is already one press — stop and purge happen together unless you enable **"Two-tap to stop steaming"**, which splits them.

### Q: How do I keep the steam heater off when I don't steam often?
In **Settings → Machine**, disable **"Keep heater on when idle"**. The steam heater will only activate when you actually start a steam operation, saving energy.

### Q: The steam is still heating up even with "Keep heater on when idle" turned off.
This was a bug fixed in v1.2.9. Update to the latest version.

---

## Shot History

*→ [Manual: Shot History](Manual#9-shot-history) · [Data Management](Manual#17-data-management)*

### Q: How do I import my shot history from the DE1 app?
Go to Settings → Data and use the **"Import from DE1 App"** option. It imports shot files from the de1app folder and converts them to Decenza's database format, including all DYE data.

### Q: How do I compare shots?
In the shot history view, select shots and tap **Compare**. The comparison view shows 3 shots at a time with left/right navigation arrows when more are selected, so you can compare as many as you like.

### Q: What is the numeric search syntax in shot history?
From v1.5.5, you can filter shots with expressions like `rating>80`, `dose>17`, `yield<40`, `tds>9`, `ey>19`.

### Q: How do I upload shots to Visualizer.coffee?
Enter your Visualizer **username/email and password** in **Settings → Visualizer** (or via the web interface settings). Enable **auto-upload** to send shots automatically, or upload individual shots from the shot history view.

### Q: What is the shot map at decenza.coffee?
When you pull a shot, the profile name and an approximate location (±11 km) are published to **http://decenza.coffee** — a community map of Decent shots worldwide. You can disable this or set a custom location in Settings.

---

## The Idle Screen and Main Interface

*→ [Manual: The Idle Screen](Manual#3-the-idle-screen) · [Layout Editor](Manual#10-layout-editor)*

### Q: How does the main screen work?
On a fresh 2.0 install the idle screen leads with **Recipes** and shows a center row of **Recipes, Beans, Steam, and Hot water** buttons (Profiles and Flush live in the bottom bar; the layout is customizable in Settings → Layout). Tapping a button once reveals "pill" buttons for your recipes/presets. Double-tapping or long-pressing opens the full page for that function.

### Q: How do I tare the scale from the idle screen?
**Single-tap** the weight readout (brown/orange text) in the top status bar.

### Q: How do I change what's shown on the idle screen?
From v1.3.0, the **Layout Editor** lets you freely configure the idle screen. Access it via Settings → Layout, or the web interface burger menu → Layout Editor. Widgets include action buttons, temperature, weight, weather, custom text (supports HTML and template variables like `%TEMP%`, `%STEAM_TEMP%`, `%PRESSURE%`), flip clock, and more. → [Manual: Layout Editor](Manual#10-layout-editor)

### Q: I have a headless DE1 (no physical GHC buttons). How do I start and stop operations?

A **headless** DE1 has no Group Head Controller — the app is the sole control surface. Decenza handles this fully:

**Starting operations from the screen:**
1. **Single-tap** an operation button (Recipes, Steam, Hot Water, or Profiles/Flush from the bottom bar) — the pill row for that function slides out showing your recipes/presets
2. Tap a pill to start:
   - Already-selected pill (highlighted): one tap starts immediately
   - Unselected pill: first tap selects it (turns blue); second tap starts the operation
3. Long-press the main button to open full settings for that function

A **Stop** button appears on screen during any active operation.

**Mini GHC layout widget**: In the **Layout Editor** (Settings → Layout), add the **"Mini GHC"** widget to your idle screen. This places five compact buttons — Espresso, Steam, Hot Water, Flush, and Stop — directly on the layout for instant access without navigating the pill menus. The widget is automatically enabled on headless machines and dimmed on machines with a physical GHC.

**Keyboard shortcuts** (for an external keyboard or macro pad):
- **E** — Start Espresso · **S** — Steam · **W** — Hot Water · **F** — Flush
- **Space** — Stop / Idle · **P** — Sleep

**Steam stop & purge**: One button press stops steaming and purges the wand. To split that into two taps, enable **"Two-tap to stop steaming"** in Settings → Machine.

**Remote control**: The web interface includes a **Remote Control** page that walks you through mirroring the tablet's screen onto your computer, so you can drive Decenza with a mouse and keyboard. The tablet needs a one-time Android debugging setup first — the page explains it, and so does [the manual](Manual#remote-control-screen-mirroring). **Decenza Pocket** extends remote control over the internet.

→ [Manual: Headless Machines](Manual#headless-machines-no-ghc)

---

## Troubleshooting

*→ [Manual: Troubleshooting](Manual#21-troubleshooting)*

### Q: The app is stuck in simulation mode after I installed it.
Close Decenza completely, then close the de1app completely. Reopen Decenza — it should find your machine via Bluetooth. If still simulated, go to Settings → Machine and check the simulator toggle.

### Q: Shots stop way too early (before the target weight/yield).
Check the profile's **stop-at-volume (SAV)** setting in the profile editor — if it is set to a low value it will stop the shot early. Set it to 0 to disable volume-based stopping if you only want stop-at-weight. Also verify the stop-at-weight target matches your intended yield.

### Q: The graphs don't appear during shots — the screen stays on the idle view.
Common causes: (1) No BLE connection — confirm firmware version shows in Settings → Bluetooth. (2) Missing permissions — reinstall and grant all permissions including Location. (3) Battery optimization — exclude Decenza in Android Settings → Battery. (4) Animation scales set to 0x in Developer Options — restore to 1x.

### Q: My machine shows a purple flashing group head.
The DE1 received an empty or invalid profile. Re-import your profiles with the **Overwrite** option from the full profiles list.

### Q: The app won't update properly / I see strange behaviour after an update.
Reinstall the APK directly from the GitHub releases page for a clean install.

### Q: How do I get debug logs for a bug report?
1. Enable the web server: Settings → Data → Enable Server
2. Open `http://<tablet-ip>:8888` in a browser
3. Burger menu → Debug → Download Log (system log)
4. For shot-specific issues: open the shot in the web interface → debug log link at the bottom of the shot page

### Q: How do I submit a bug report?
Open an issue at **https://github.com/Kulitorum/Decenza/issues**. Include: Decenza version, device model and OS version, steps to reproduce, system debug log, and a shot debug log if the issue is shot-related.

---

## Web Server and Remote Access

*→ [Manual: Web Server](Manual#14-web-server-remote-access)*

### Q: How do I enable the web server?
Go to **Settings → Data → Enable Server**. The IP address and port (8888) will be shown. Access from any browser on the same network: `http://<tablet-ip>:8888`

### Q: What can I do in the web interface?
View and search shot history, view shot graphs, download shots, upload to Visualizer, edit the idle screen layout, browse/share community widgets, back up and restore all data, manage AI API keys, upload images/videos for screensavers, and view live debug logs.

### Q: Can I control the machine remotely through the web interface?
Yes. The web interface includes a power switch (burger menu) to wake or sleep the DE1. MQTT support is also available for home automation integration.

### Q: Can I update the Decenza app through the web interface?
Yes. From the web interface burger menu, you can upload a new APK directly to the tablet and install it.

### Q: Is the web server accessible over the internet?
From v1.5.5, you can secure it with **HTTPS and TOTP** (authenticator app) for internet access. Decenza Pocket is a simpler remote control option for most users.

---

## Auto-Wake and Sleep

*→ [Manual: Automation](Manual#15-automation)*

### Q: Can Decenza automatically wake the machine at a scheduled time?
Yes. From v1.2.0, go to **Settings → Screensaver → Auto-Wake** to set a scheduled wake time and an auto-shutoff time.

### Q: Is there a remote wake app so I can turn on the machine from anywhere?
Yes — **Decenza Pocket** (https://github.com/Kulitorum/DecenzaPocket/releases) is a companion app for Android and iOS that lets you wake/sleep the machine remotely, with a live screenshot view of the tablet. It works over the internet once paired on WiFi.

### Q: There are two sleep timers — how do they work?
There is a **normal idle timer** and a **"stay awake" window** (for the auto-wake period). Both must expire before the machine goes to sleep. If you set "Stay awake for 2 hours," the machine stays on for that window even if the normal idle timer expires first.

---

## AI Assistant

*→ [Manual: AI Assistant](Manual#12-ai-assistant)*

### Q: How do I use the AI assistant?
Go to **Settings → AI** and enter an API key for your preferred provider (OpenAI, Anthropic/Claude, Google Gemini, Ollama, or OpenRouter). Once configured, the AI chat is available on the main screen and in shot history/detail views.

### Q: Which AI provider is recommended?
The developer prefers Anthropic (Claude) as it tends to understand espresso well. All major providers work. Ollama is supported for local/offline AI at no API cost.

### Q: Does the AI conversation persist between sessions?
From v1.2.9, AI conversation history persists across app restarts, enabling multi-session dialing-in conversations.

### Q: Can the AI control the machine (MCP)?
Yes, from v1.5.5. Decenza includes a **Model Context Protocol (MCP) server** that lets AI agents like Claude Desktop read machine state, shot history, and control the machine. Full documentation and an installer are included in the GitHub release. → [Manual: MCP Server](Manual#mcp-server-ai-agent-control)

---

## Screensavers

*→ [Manual: Screensavers](Manual#11-screensavers)*

### Q: What screensavers does Decenza include?
Flip clock, 3D pipes, Strange Attractors, shot map (decenza.coffee), custom image/video slideshow (upload via web server), and a blank screen option.

### Q: How do I upload my own images or videos for the screensaver?
Enable the web server in **Settings → Data → Enable Server**. Open the web URL in any browser on your network. In the burger menu, choose **"Upload images"**.

### Q: How do I get the screensaver to work? My screen just goes blank.
Decenza has an option to override the Android system screen-off timeout — enable it in Settings. The screensaver activates when the machine is sleeping. On first run, video screensavers download from the internet and may take a moment.

---

## Themes and Customization

*→ [Manual: Themes and Language](Manual#19-themes-and-language)*

### Q: How do I change the app theme colors?
Go to **Settings → Theme**. Adjust colors with sliders or hex codes, or use the **random color palette generator** for a harmonious AI-designed scheme.

### Q: What languages is Decenza available in?
Approximately 66 languages, using the device system language by default. Override in Settings → Preferences → Language. To customize individual translation strings: Settings → Preferences → "Browse and customize strings."

---

## Accessibility (TalkBack / VoiceOver)

*→ [Manual: Accessibility](Manual#20-accessibility)*

### Q: Does Decenza support screen readers?
Yes. Full TalkBack (Android) and VoiceOver (iOS) accessibility is a core design goal. Blind users can operate the machine independently — selecting profiles, starting/stopping shots, and receiving audio feedback during extraction.

### Q: How does the accessibility interaction model work?
Decenza uses a **first-tap-to-announce, second-tap-to-activate** pattern. The first tap on any element reads its label, value, and state aloud; the second tap activates it. Value inputs announce the parameter name and units when changed.

---

## Data Migration and Backup

*→ [Manual: Data Management](Manual#17-data-management)*

### Q: How do I move all my data to a new tablet or phone?
On your current device: Settings → Data → Enable Server. On the new device: Settings → Data → Search for Devices. Select the source device → **Import All** transfers profiles, shots, settings, and AI conversations. Works across all platforms (Android → iOS, Android → Windows, etc.).

### Q: How do I back up my data?
From v1.5.5, Decenza performs **automatic daily backups** of all data. For a manual backup: web interface burger menu → Backup → Download ZIP.

### Q: Can I restore from a backup?
Yes. Web interface burger menu → Restore → upload a backup ZIP → select which data types to restore (you can restore profiles only, shots only, etc.).

---

## Miscellaneous

*→ [Manual: Automation](Manual#15-automation) · [Settings Reference](Manual#18-settings-reference)*

### Q: Can Decenza connect to Home Assistant or other home automation systems?
Yes. From v1.2.0, Decenza has an **MQTT client** that publishes machine state and receives commands. Configure it in **Settings → MQTT**. You can switch profiles remotely by publishing to the `decenza/profile/set` MQTT topic (v1.2.9+).

### Q: Is there an Obsidian plugin?
Yes. From v1.3.3, an Obsidian plugin lets you browse and embed shot data in your Obsidian vault. Find it in the GitHub repository under `obsidian-plugin/`.

### Q: Does the AI advice get included when I upload to Visualizer.coffee?
Yes. If you discuss a shot with the AI and then upload it, the AI's recommendation is included in the Visualizer upload metadata.

### Q: Can I use Decenza in a cafe setting?
For single-station home and semi-pro use it works very well. Commercial multi-user cafe deployments may benefit from waiting for additional stability testing.
