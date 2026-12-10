# Decenza — Frequently Asked Questions

Quick answers to common questions. See [[Manual]] for controls and [[Installation]] for setup.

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
- [Home Screen Widget](#home-screen-widget)
- [Screensavers](#screensavers)
- [Themes and Customization](#themes-and-customization)
- [Accessibility (TalkBack / VoiceOver)](#accessibility-talkback--voiceover)
- [Data Migration and Backup](#data-migration-and-backup)
- [Miscellaneous](#miscellaneous)

---

## Connecting to the DE1 and Scales

### Q: The app says "no device found" and won't connect to my DE1.

Fully close the de1app, which may still hold the Bluetooth connection. Power on the DE1, then use **Settings → Connections → Scan for Devices**.

### Q: My scale shows as "Simulated scale" and I can't connect to the real one.

Turn on your scale, fully close other scale apps, then scan and select it in **Settings → Connections**.

### Q: The "Scale not found" indicator is showing. How do I reconnect?

Tap the indicator to scan again. Saved scales also reconnect automatically.

### Q: Can I run Decenza at the same time as the DE1 app?

Both can be installed, but only one can connect to the DE1 at a time. Fully close the other app before switching.

### Q: Does Decenza support my scale?

See the [supported-scale list](Manual#appendix-c-supported-scales), including Decent, Half Decent, Acaia, Skale, Felicita, Bookoo and others.

### Q: Do I need to give Location permission on Android?

Grant the Bluetooth and Location permissions requested by Decenza. Find them later in **Android Settings → Apps → Decenza → Permissions**.

### Q: Decenza takes a long time to connect on startup, or keeps disconnecting.

Close competing apps and disable battery optimization for Decenza in Android settings. If it persists, restart the DE1 and tablet, then [export a log](Manual#getting-debug-logs).

---

## Installation

### Q: Where do I download Decenza?

Use [GitHub Releases](https://github.com/Kulitorum/Decenza/releases) for Android, macOS, Windows and Linux, or the [App Store](https://apps.apple.com/us/app/decenza/id6757874586) for iPhone/iPad. See [[Installation]] for steps.

### Q: Will the APK run on the stock Decent Teclast tablet that came with my machine?

Yes, on supported Android versions. Check [[Installation]] for requirements and tablet setup.

### Q: The APK won't install — it says the package is invalid or won't update.

Download the APK again and check that it is the intended release. Back up before considering an uninstall; uninstalling may remove app data. See [[Installation]] for troubleshooting.

### Q: Is Decenza available for iOS / iPad?

Yes, through the [App Store](https://apps.apple.com/us/app/decenza/id6757874586).

### Q: Is there a macOS or Windows version?

Yes. Desktop builds, including Linux AppImage, are on [GitHub Releases](https://github.com/Kulitorum/Decenza/releases).

### Q: Is Decenza free?

Android and desktop builds are free. Check the App Store for current iOS pricing.

### Q: Is Decenza open source?

Yes: [source code](https://github.com/Kulitorum/Decenza).

### Q: Why isn't Decenza on the Google Play Store?

Android distribution uses the GitHub APK and built-in updates, including for Decent tablets without the Play Store.

---

## Profiles

### Q: How do I add a profile to my favorites so it appears as a pill on the main screen?

Double-tap **Profiles** and tap the card’s **star**. **Favorites…** sets pill order.

### Q: How do I edit a profile?

Open **Profiles → ⋮ → Edit Profile**. Copy a read-only built-in profile first. Save or discard when leaving the editor.

### Q: How do I create a new profile from scratch?

Open **Profiles → + → New Profile**, choose an editor type and save your draft.

### Q: How do I import profiles from the DE1 app?

Open **Profiles → + → Tablet** (**File** on iOS) on the device containing the profiles.

### Q: How do I import profiles from Visualizer.coffee?

Connect your account in **Settings → Shot Upload**, then choose **Profiles → + → Visualizer**.

### Q: Can I preview a profile's graph before selecting it?

Long-press its card in the full **Profiles** page.

### Q: What are Auto-Favorites?

A quick list of setups from shot history, grouped by bean, profile and other selected fields. **Load** restores one; the gear changes grouping and list options.

### Q: Why does "Update All" appear and what does it do?

On the Tablet import page, it replaces imported profiles that differ from the source. It does not update the app’s bundled originals.

### Q: Can I set a recommended dose for a profile?

Set **Dose** in a simple editor or **Recommended dose** in Advanced. The active recipe takes priority, then the bag, then the profile recommendation.

### Q: I loaded a profile with a recommended dose and my dose didn't change. Why?

An active recipe or bag already supplies the dose. Change it in **Brew Settings** to update that source.

---

## Recipes and Beans

### Q: What is a "recipe" and how is it different from a profile?

A profile controls the extraction. A recipe adds beans, equipment, grind, dose/yield/temperature and optional milk or water settings. [Recipes](Manual#4-recipes) are optional.

### Q: My idle screen now leads with "Recipes" instead of Espresso. What happened?

That is the default layout. Profiles is on the bottom bar; rearrange buttons in **Settings → Layout**.

### Q: How do I make a recipe?

Double-tap **Recipes**, then tap **Recipe** beside **Add**. Or use **Recipe** beside a History shot’s **Load** button to start from that shot.

### Q: How do I look up a coffee's details so I don't have to type them?

Search Bean Base in the bag editor. If needed, paste the product URL and tap **Get info from page**; this uses your configured AI provider.

### Q: Can I track tea, not just coffee?

Yes. Create **Bag of Tea**, then a tea recipe. **Just hot water — no profile** makes a recipe for dispensing brewing water.

### Q: What happened to "bean presets"?

Use **bean bags**, one per physical bag. Double-tap **Beans** for inventory; each bag remembers its dose and storage dates.

### Q: A recipe says "Bag finished — tap to choose beans." What do I do?

Tap the message to choose a current bag. The recipe remains usable with its saved grind.

---

## Espresso and Stop-at-Weight

### Q: How does Stop-at-Weight (SAW) work?

It stops early to allow for drips and learns in batches of three qualifying shots per profile, scale and basket. Keep the cup still while weight settles.

### Q: My shots overshoot the target weight significantly.

Check the target and scale connection, and leave the cup still after stopping. Review or reset learning in **Settings → Calibration → Weight Stop Timing**.

### Q: How do I set a brew-by-ratio target?

Double-tap weight to open **Brew Settings**, then edit **Ratio**. At 1:2, 17.5 g in targets 35 g out. **Update Recipe/Bag** saves it.

### Q: Can I use volume-based stopping even when a scale is connected?

Turn off **Settings → Calibration → Prefer weight over volume**, set a volume target and disable weight stopping with a target of 0.

### Q: How do I change the brewing temperature without editing the profile?

Open **Brew Settings**, change **Temp Delta**, then **OK**. The change stays across shots; **Clear** restores the baseline. Loading a profile also resets its temperature override. The Temp Quick-Select widget is another shortcut.

### Q: What do keyboard shortcuts do?

**E/S/W/F** start espresso/steam/water/flush; **Space** stops; **P** sleeps. Starting operations requires a headless machine or simulation.

---

## Steam, Hot Water, and Flush

### Q: How does steaming work in Decenza?

Select a pitcher, wait for warm-up, then start Steam on the GHC or headless control. After steaming, remove the pitcher, wipe and purge the wand.

### Q: How do I weigh milk for steaming?

After the one-time pitcher setup, tap **Steam** on Home or the pitcher button in your latest shot review. Place the pitcher with milk on the scale; Decenza captures the milk weight. Lift the pitcher and steam. You do not need to tare the scale each time. See [Weight-Timed Steaming](Manual#weight-timed-steaming).

### Q: Is there a one-tap auto-purge after steaming?

Set **Auto flush wand** in **Settings → Machine** for a delayed purge. **Two-tap to stop steaming** separates manual stop and purge.

### Q: How do I keep the steam heater off when I don't steam often?

Turn off **Keep warm when idle** in **Settings → Machine → Steam Heater**. **Let the recipe decide** can still preheat for milk recipes. **Heater off** shuts it down now.

### Q: Why did the steam heater turn off when I picked an espresso recipe?

**Let the recipe decide** is on and that recipe has no pitcher. Add one or disable that setting.

---

## Shot History

### Q: How do I import my shot history from the DE1 app?

Use **Settings → History & Data → Import from DE1 App** and select its folder.

### Q: How do I compare shots?

Tick two or more in **History → Compare**. Tap a chip to change the base; **Align pours** lines up pour starts.

### Q: What is the numeric search syntax in shot history?

Examples: `rating:70+`, `dose:16-18`, `time:25-35`, `channeling:yes`. Combine with text. **Keywords** shows the [full syntax](Manual#searching-and-filtering).

### Q: How do I upload shots to Visualizer.coffee?

Connect your account in **Settings → Shot Upload**. Enable auto-upload or use **Upload** on a shot.

### Q: What is the shot map at decenza.coffee?

An optional community map using approximate locations. Configure it or set a **Manual city** in **Settings → Machine → Shot Map**.

---

## The Idle Screen and Main Interface

### Q: How does the main screen work?

Tap an operation button for recipe/preset pills; double-tap or long-press for its full page. The [layout](Manual#11-layout-editor) is customizable.

### Q: How do I tare the scale from the idle screen?

Tap the weight readout.

### Q: How do I change what's shown on the idle screen?

Open **Settings → Layout** to add, move or remove widgets and change their options.

### Q: I have a headless DE1 (no physical GHC buttons). How do I start and stop operations?

Tap a preset to select it, then tap again to start. An already selected preset starts immediately. Use on-screen **Stop**, or add **Mini GHC** in Layout.

---

## Troubleshooting

### Q: The app is stuck in simulation mode after I installed it.

On desktop, turn off **Settings → Machine → Simulation Mode** and scan in Connections. Mobile releases have no machine simulator. Pair a real scale separately if weight says Simulated.

### Q: Shots stop at the wrong time — usually too early.

Check Brew Settings and both profile stop limits. With **Prefer weight over volume** off, either enabled limit stops the shot; with it on and a Bluetooth scale paired, SAV is ignored.

### Q: The graphs don't appear during shots — the screen stays on the idle view.

Check the DE1 connection in **Settings → Connections**. On Android, check permissions and battery optimization. If connected but still stuck, export a diagnostic log.

### Q: My machine shows a purple flashing group head.

Check that a valid profile is loaded. Try selecting a built-in profile again; if it persists, save a diagnostic log for support.

### Q: The app won't update properly / I see strange behaviour after an update.

Restart and check **Settings → About**. Install the intended release over the existing app. Back up before uninstalling.

### Q: How do I get debug logs for a bug report?

Use **Settings → Debug → Diagnostic log → Save log ZIP**. For one shot, use **Download Shot Data (JSON)** on its detail page.

### Q: How do I submit a bug report?

Open a [GitHub issue](https://github.com/Kulitorum/Decenza/issues) with version, device/OS, reproduction steps and relevant log or shot export.

---

## Web Server and Remote Access

### Q: How do I enable the web server?

Enable **Settings → Connections → Network → Enable Network** and open its HTTPS address on another device on the same network.

### Q: What can I do in the web interface?

Use the same screens as the app. Changes affect the device running Decenza; files upload from or download to the device running your browser.

### Q: Can I control the machine remotely through the web interface?

Yes, with the same machine-control rules. GHC machines require physical start buttons; headless machines have on-screen controls.

### Q: Can I update the Decenza app through the web interface?

Use **Settings → About** for normal updates. Android debug builds also offer **Settings → Debug → Upload & Install APK**; installation happens on the Android host.

### Q: Is the web server accessible over the internet?

Enable **Remote Web Access** in **Connections → Network** and complete Tailscale setup. Keep its link private; **Rotate** invalidates it. Add **Require authenticator code** for extra sign-in protection.

### Q: The Tailscale sign-in link keeps failing ("nodekey already exists", or "403 — not authorized").

Check the intended account in the [Tailscale console](https://login.tailscale.com/admin). Remove the stale device entry, sign out of Tailscale in Decenza, then sign in again and complete Funnel setup.

---

## Auto-Wake and Sleep

### Q: Can Decenza automatically wake the machine at a scheduled time?

Set days, time and **Stay awake** duration in **Settings → Screensaver → Auto-Wake**.

### Q: Is there a remote wake app so I can turn on the machine from anywhere?

[Decenza Pocket](https://github.com/Kulitorum/DecenzaPocket/releases) provides wake/sleep, a ready alert and Decenza on your phone. Pair it by scanning the Remote Web Access QR code.

### Q: There are two sleep timers — how do they work?

The Auto-Wake **Stay awake** window overrides the idle timer. Outside it, normal idle sleep applies. Shorten the window if the machine stays hot too long.

---

## AI Assistant

### Q: How do I use the AI assistant?

In **Settings → AI**, choose a provider/model, enter its API key and **Test Connection**. Ollama uses a local server instead. Open **AI Advice** on a shot.

### Q: Which AI provider is recommended?

Choose from the models listed in **Settings → AI**, where estimated cost is shown. Ollama uses a local server. API access is separate from chat-app subscriptions.

### Q: Does the AI conversation persist between sessions?

Yes, conversations survive app restarts.

### Q: Can the AI control the machine (MCP)?

Configure **Settings → AI → Connect AI Apps (MCP)**. Your access level and confirmation choices determine what it can do.

---

## Home Screen Widget

### Q: The widget is stuck on "Disconnected" but the app is connected.

Open Decenza and check its DE1 connection. If needed, restart the app; iOS widget refreshes may take time.

### Q: The widget's last shot isn't updating.

It shows the latest saved espresso. Unsaved shots and steam sessions do not update it.

### Q: Decenza isn't in the widget picker.

Open the app once after installing/updating. The widget requires iOS 18+ or Android 9+.

---

## Screensavers

### Q: What screensavers does Decenza include?

Videos/images, Flip Clock, 3D Pipes, Strange Attractors, Shot Map and a blank-display option.

### Q: How do I upload my own images or videos for the screensaver?

Use **Settings → Screensaver → Upload Media**, then select the personal-media category. Files can be up to 500 MB each.

### Q: How do I get the screensaver to work? My screen just goes blank.

Check **Settings → Screensaver → Type** and the sleep/dim times. Choose a screensaver rather than **Turn Screen Off** if you want visible content.

---

## Themes and Customization

### Q: How do I change the app theme colors?

Use **Settings → Themes** for sliders, hex colors, presets and **Random Theme**.

### Q: What languages is Decenza available in?

See **Settings → Lang & Access → Languages**. Switching applies immediately; missing translations fall back to English.

---

## Accessibility (TalkBack / VoiceOver)

### Q: Does Decenza support screen readers?

Yes: TalkBack on Android and VoiceOver on iOS. Configure spoken feedback in **Settings → Lang & Access**.

### Q: How does the accessibility interaction model work?

Use standard screen-reader gestures: select a control to hear it, then double-tap to activate.

---

## Data Migration and Backup

### Q: How do I move all my data to a new tablet or phone?

Enable Network on the source. On the target, open **Settings → History & Data → Import from Another Device…**, select the source and choose what to import.

### Q: How do I back up my data?

In **Settings → History & Data**, tap **Backup Now**, then **Save Backup to This Device**. Schedule daily backups there too.

### Q: Can I restore from a backup?

Use **Restore Backup** for a dated host backup, or **Restore Backup from This Device**. Review data types and merge/replace mode before confirming.

---

## Miscellaneous

### Q: Can Decenza connect to Home Assistant or other home automation systems?

Yes, through **Settings → MQTT**. Configure the broker and Home Assistant discovery there.

### Q: Is there an Obsidian plugin?

Yes, in the repository’s `obsidian-plugin/` folder.

### Q: Does the AI advice get included when I upload to Visualizer.coffee?

To include advice, copy it into the shot’s **Notes** before uploading. Shot notes are included in Visualizer uploads.
