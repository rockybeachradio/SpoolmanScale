# FORK INFO
What is diffrnet compared to Niko's Repo? The Display UI and some improvements. <br>
I am more on the side of KIS and designed the UI with what I need for my day by day usage. As everybody is different, I created the UI in a way that both layout can life side by side.<br>
Details about what is different compared to the Niko's Repo can be found in the release notes or on this readme page. <br>
<br>

Branch with the changes: slim-ui - https://github.com/rockybeachradio/SpoolmanScale/tree/slim-ui <br>
As my Fork is using Niko's Main Branch as base, I will update mine with his releases. When i find the time to do so.<br>
<br>

A Pull Request is created in Niko's Repo to merge my adaptions: https://github.com/Niko11111/SpoolmanScale/pull/132 <br>
<br>
<br>




# Simplified UI

> [!NOTE]
> This fork ([rockybeachradio/SpoolmanScale](https://github.com/rockybeachradio/SpoolmanScale), branch `slim-ui`) builds on SpoolmanScale **v0.9.3** and adds a decluttered main display. Versions are named like the original plus a suffix, e.g. `v0.9.3-slim.5`.

The **Slim layout** shows just two large cards on the 480×320 display: on the left *which spool* is on the scale, on the right *how much is left on it*. Everything else (details, location, drying, AMS …) is one tap on the left card or the gear icon away. A small **HH:MM clock** sits in the top centre of the header (hidden until the time is synced; switch it off under *Settings › Display › Layout › Show clock*).

| | |
|---|---|
| <img src="docs/slim-ui/01-no-spool.png" width="360"><br>**1 · No spool** – scale empty. Right: tap to tare. Connection problems show up as small status pills in the **top-left corner** (see below); an available update appears there too, as a tappable **↓ Update** pill that jumps straight to the GitHub update screen.<br><br><img src="docs/slim-ui/01b-no-spool-badges.png" width="360"><br>**1 · No spool, with status pills** – problems with **WiFi** (red), **Bluetooth** (red) or **FilaMan / Spoolman** (amber) appear as pills in the top-left corner and disappear again once the connection is back. When a new firmware is available, the amber clickable **↓ Update** pill joins them (State 1 only). | <img src="docs/slim-ui/02a-no-nfc-tag.png" width="360"><br>**2a · Spool without NFC tag** – tapping the left card opens *Spool by ID*. Right: the gross weight. |
| <img src="docs/slim-ui/02b-unknown-nfc.png" width="360"><br>**2b · Unknown NFC tag** – tapping the left card opens the *New / Copy* menu (new spool by maker & filament, enter ID, active spools, archived spools, new from database); the tag on the scale is linked to the spool you pick or create. | <img src="docs/slim-ui/03-spool-recognized.png" width="360"><br>**3 · Spool recognized** – left card in the filament colour, right: net weight, progress bar and a green bar to save the weight. **Tapping the left card opens the spool / filament details** (the *More info* screen). |
| <img src="docs/slim-ui/04-spool-removed.png" width="360"><br>**Spool removed** – after lifting the spool, a countdown appears on the right. Tapping *Back to Home* ends the wait at once; if the spool is put back in time, the card disappears again. With a hold time of 0 s the scale returns to *No spool* immediately, without this card. | |

## Menus behind the left card

| | |
|---|---|
| <img src="docs/slim-ui/05-spool-by-id.png" width="360"><br>**2a → Spool by ID** – tapping the left card of *Spool without NFC tag* opens the number pad. Type the spool ID (shown in Spoolman / FilaMan and on the label) and tap *Search*; with an empty field the button reads **+ New spool** and starts the *New / Copy* menu instead. | <img src="docs/slim-ui/06-new-copy-menu.png" width="360"><br>**2b → New / Copy menu** – tapping the left card of *Unknown NFC tag* opens this menu: **New from Filament** (maker & filament), **Enter Spoolman ID**, **Active spools**, **Archived spools** and **New from database** (filament database, when your backend provides one). The tag on the scale is linked to whatever you pick or create. |
| <img src="docs/slim-ui/11-new-spool-maker.png" width="360"><br>**New spool from filament · step 1: manufacturer** – the *New / Copy* menu can also **create brand-new spools for filaments that already exist**. Started from *+ New spool* on the ID pad, the menu offers **New from Filament**; step 1 lists your manufacturers with the number of spools you have of each. | <img src="docs/slim-ui/11-new-spool-picker.png" width="360"><br>**New spool from filament · step 2: filament** – strictly the chosen manufacturer's filaments, one row per filament with colour swatch, material and name (and how many spools of it exist). Tap one and confirm: the new spool is created in FilaMan / Spoolman and the NFC tag on the scale is linked to it. |

## Settings

| | |
|---|---|
| <img src="docs/slim-ui/07-settings-layout.png" width="360"><br>**Settings › Display › Layout** – switch between the **Slim** two-card main screen and **Detail**, the unchanged original display. The change applies immediately and is saved. The **Show clock** switch below turns the top-centre clock of the Slim screen on or off. | <img src="docs/slim-ui/10-github-update.png" width="360"><br>**Firmware Update → GitHub Update** – tapping *Firmware Update* under *System* opens **GitHub Update** directly and **automatically checks GitHub** for a new version as soon as WiFi is up. *Check for Updates* sits side by side with **Upload via web browser**, and the *Auto check* / *Pre-release* options below are iOS-style switches. When an update is found, the clickable **↓ Update** pill also appears in the top-left corner of State 1. |
| <img src="docs/slim-ui/08-settings-switches-slider.png" width="360"><br>**iOS-style switches and the hold-time slider** (*Settings › Spools & Scale*) – every on/off option has a switch on the right of its row (here *Location on removal* with its **?** help circle). Only the switch itself reacts to a tap, and an active row stays neutral: the green switch alone shows the state. Right below sits the **0–60 s** slider *Spool stays shown after lifting*. | <img src="docs/slim-ui/09-settings-timeouts.png" width="360"><br>**Scroll-protected sliders** (*Settings › Display*) – brightness plus **Dim after**, **Screen off after** and **Deep sleep after** are sliders (0 = never, value shown live, saved when you let go). Scrolling a list with a finger that lands on a slider scrolls the list and leaves the value untouched; only a horizontal drag or a plain tap sets it. |





# What's new?

- **Compact Diagnostics screen** *(slim.8)* – under **Settings › System › Diagnostics**: live 1 s overview of Scale (net weight, raw, calibration), NFC reader & last UID, WiFi (SSID, IP, RSSI), active Backend, Free Heap / PSRAM, and System uptime / firmware version.
- **Settings Backup & Restore (JSON)** *(slim.8)* – under **Web UI › Settings › System**: export all NVS settings as `spoolmanscale-backup.json` and restore them anytime (100% NVS-compatible with upstream).
- **Consolidated 7-step Inter typography** *(slim.8)* – 7 Inter sizes (`12 · 14 · 16 · 18 · 22 · 28 · 48 px`, incl. French supplement) save ~280 KB Flash (~60.1% used) while keeping both Slim and Detail layouts proportional.
- **Slim / Detail switch** – under **Settings › Display › Layout**. Slim is the default; *Detail* is the unchanged original display. The switch takes effect immediately and is saved.
- **Adjustable hold time** – under **Settings › Spools & Scale**, directly below *Location on removal* *(moved in slim.5; it applies to both layouts)*: a slider from **0 s (instant) to 60 s** in 1 s steps (default 60 s). It sets how long a lifted spool (known or unknown NFC tag, or selected by ID) stays on screen before the scale returns to *No spool* – long enough to confirm the location or AMS slot. At 0 s the scale returns to *No spool* as soon as the spool is lifted.
- **iOS-style toggle switches** – every on/off option in the Settings now has a switch on the right of its row. Only a tap on the switch itself toggles it; tapping the row or scrolling (including the coasting of the list after a swipe) never changes a setting, and the list no longer jumps back to the top when you toggle something.
- **Neutral toggle rows** *(slim.4)* – a settings row with a switch no longer gets a coloured border or subtitle when it is on; the green switch alone shows the state.
- **Simpler firmware update** *(slim.4)* – **Settings › System › Firmware Update** opens **GitHub Update** directly and checks for a new version automatically when WiFi is up. Next to *Check for Updates* sits a new **Upload via web browser** button for the browser upload page; *Back* from there returns to GitHub Update, and *Back* from GitHub Update returns to System (or to the main screen when it was opened with the **↓ Update** pill).
- **"Saved" confirmation** *(slim.4)* – on screen 3, the green bar shows a calm **✓ Saved** for 1.5 s after a weight was written to FilaMan / Spoolman (manual *Save* or Auto-Weight).
- **No flicker at 0 s hold time** *(slim.4)* – with the hold time at 0 s the scale waits ~250 ms after the tag is gone before falling back to *No spool*. A tag that is read again in that window keeps screen 3 exactly as it is; no return card appears.
- **Sliders for the display timeouts** *(slim.4)* – **Dim after**, **Screen off after** and **Deep sleep after** (Settings › Display) are sliders now (0 = never, live value, saved when you let go). Moving one past its neighbour pushes the neighbour along, so dim < off < sleep always holds.
- **Time zones with cities** *(slim.4)* – the time zone list is sorted west to east, shows the UTC offset (and the summer-time offset) with typical cities, e.g. *UTC+1 / +2 – Berlin, Paris, Rome*, and has more zones (UTC−11 … UTC+12, incl. half-hour zones).
- **Help for "Location on removal"** *(slim.4)* – a **?** next to the switch explains what ON and OFF do.
- **Hold time moved to Spools & Scale** *(slim.5)* – the *Spool stays shown after lifting* slider now sits in **Settings › Spools & Scale** right below *Location on removal*, as a card in the look of the list rows (title, live value, slider, hint; saved when you let go). **Settings › Display › Layout** is left with just the Slim / Detail switch.
- **Scroll-protected sliders** *(slim.5)* – scrolling a settings list with a finger that happens to land on a slider no longer moves it: a vertical drag (or a touch that just stops a coasting list) scrolls the list and leaves the value – and anything coupled to it, like the dim / off / sleep timeouts – exactly as it was, and nothing is saved. A horizontal drag or a plain tap still sets the slider, and while you drag it the list stays put.
- **Neutral Graphite colour scheme** *(slim.6)* – the whole UI now uses a calm, neutral graphite palette (background #0F1115, cards #181B22, borders #2A2F3A, text #F3F4F6) with blue (#3B82F6) as the accent, green for switches that are on and for *Save*, amber for warnings and the update pill, red for errors. The filament colour on the left card is untouched. Sub-screen headers show a borderless blue back arrow with the title right beside it, and the weight on screen 1–3 is a large number with a smaller, muted **g** next to it. The UI font is now **Inter** (Medium up to 22 px, SemiBold from 24 px) instead of Montserrat, with the same glyph set (German and French letters, all symbols); line heights are pinned to the old values so nothing moves. All other layout is unchanged; the preview images were re-rendered to match.
- **Update shortcut on screen 1** – the amber **↓ Update** pill in the badge row opens the GitHub update screen directly; *Back* returns to the main screen.
- **German, English, French** – all Slim layout texts follow the scale's language, just like the original.
- **Simplified create flow (2b / 2c)** – manufacturer → filament → new spool in FilaMan or Spoolman. It works with an NFC tag (which gets linked) and without one (the new spool is taken over by ID).
- **Reworked "New / Copy" menu** – up to five equal tiles in a 3×2 grid, in this order: *New from Filament* (maker & filament), *Enter Spoolman ID*, *Active spools*, *Archived spools* and *New from database* (when your backend offers one), with the X at the top right and, when started from *Spool by ID*, a back arrow at the top left.
- **Lifting the spool leaves the *Spool by ID* flow** *(slim.13)* – a spool without an NFC tag has no tag whose loss would tell it is gone, so the scale does: lift the spool off the scale during *Spool by ID* (the number pad) or the *New / Copy* menu and lists started from it, and after the hold time the scale returns to the start screen. Put it back in time and nothing happens; a running write, create or question is never interrupted. In the *New / Copy* menu the first tile now reads **New from Filament** and wraps to two lines when it needs to.
- **Boot loop fixed when a device domain is set** *(slim.14)* – with a domain in the device name (for example `spoolmanscale.mnet.menrath.net`) and a backend addressed by host name, the scale could restart again and again right after Wi-Fi connected, stuck on the main screen with red *WiFi* and backend badges. Name lookups no longer go through the Arduino core's `hostByName()`, which can clear the DNS cache without the lock the network stack requires.
- **Web flasher redesigned** *(slim.14)* – the [web flasher](https://rockybeachradio.github.io/SpoolmanScale/) uses the graphite and blue look, and a **Firmware version** dropdown lets you pick any Slim version from `v0.9.3-slim.1` on, with the newest selected by default.
- **Own updates** – the scale's update button and update check pull the firmware from this fork.




# Installation

- **First install / switching from the original:** open the dedicated [web flasher](https://rockybeachradio.github.io/SpoolmanScale/) in Chrome/Edge and flash the scale over USB (do *not* erase memory, so your WiFi, backend and scale settings are kept). Alternatively, upload `SpoolmanScale.bin` from the [Releases](https://github.com/rockybeachradio/SpoolmanScale/releases) page in the scale's web interface.
- **Afterwards:** **Settings › System › Firmware Update** opens the GitHub update screen, which looks for the latest Slim version by itself.

[![Latest Slim release](https://img.shields.io/github/v/release/rockybeachradio/SpoolmanScale?style=for-the-badge&color=28d49a&label=Slim%20release)](https://github.com/rockybeachradio/SpoolmanScale/releases/latest)



# Niko's Readme
Can be found in my Fork: https://github.com/rockybeachradio/SpoolmanScale/tree/main
