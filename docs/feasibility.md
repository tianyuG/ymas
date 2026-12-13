# ymas: feasibility and approach

*Status: proposal, December 2026. Nothing here is built yet.*

ymas (yaft management and augmentation system) is a handheld controller for
[yaft](https://github.com/tianyuG/yaft), the e-ink flight radar that runs on a Raspberry Pi
Zero W. It runs on a Miyoo Mini Plus on the home Wi-Fi. It **manages** the display (show an
airport that isn't in yaft's config for a while, change the map view) and **augments** it
(right now, ATC audio through the speaker or the 3.5 mm jack).

This document covers:

1. Which hardware this targets, and the one thing to check first.
2. Ship as an app on Onion, or build a trimmed Linux of our own.
3. UI toolkit and language.
4. Sketches of the three screens: airport search, map view, ATC channels.
5. Licences: what constrains ymas and yaft.
6. A phased plan and open questions.

yaft's LAN control API is being designed separately (draft: `docs/control-api.md` in
[yaft PR #7](https://github.com/tianyuG/yaft/pull/7)), so every call to yaft below is a
placeholder (`yaft:` prefix) and the real names will come from that design.

---

## 1. Hardware

### Check first: which Mini Plus is it?

There are now **two different machines** sold as "Miyoo Mini Plus":

| | Mini Plus (original, 2023) | Mini Plus **V2** (announced Oct 2026) |
|---|---|---|
| SoC | SigmaStar SSD202D, 2× Cortex-A7 @ 1.2 GHz | Rockchip RK3562, 4× Cortex-A53 |
| RAM | 128 MB DDR3 (in the SoC package) | reported as 128 MB |
| Onion | supported (4.x) | **not supported, and not planned** |

Everything in sections 2 and 3 assumes the **original SSD202D** model, because the device
runs Onion today and Onion does not run on the V2. If it turns out to be a V2, section 2
changes completely (Rockchip has far better mainline Linux support, so a custom build becomes
the easy path) and section 3 mostly stands.

### Original Mini Plus (SSD202D)

| | |
|---|---|
| CPU | 2× Cortex-A7, ARMv7-A with NEON/VFPv4, hard-float |
| RAM | 128 MB, of which a chunk is reserved for the vendor media blocks |
| Screen | 3.5" IPS, **640×480**, 4:3, no touch |
| Input | D-pad, A/B/X/Y, L1/L2/R1/R2, Start, Select, Menu, Power, Volume ± |
| Audio | one mono speaker, **3.5 mm headphone jack** |
| Network | 2.4 GHz Wi-Fi (Realtek USB module); no Ethernet |
| Other | microSD (the OS lives on it), USB-C, vibration motor, 3000 mAh battery |

What matters for ymas:

- **Plenty of CPU for this job.** Decoding a mono 16–32 kbit/s MP3 ATC stream, drawing a
  640×480 UI at 30–60 fps with SDL, and polling yaft over HTTP are all light loads.
- **RAM is the real limit.** 128 MB rules out heavy runtimes (Electron, a browser, a full
  Python + pygame stack is possible but tight). A small native binary is the right shape.
- **The display and audio go through SigmaStar's own userspace libraries** (`libmi_sys`,
  `libmi_gfx`, `libmi_ao`, …), which are closed-source blobs in the stock firmware, on top of
  SigmaStar's 4.9-series vendor kernel. This is the fact that decides section 2.
- **2.4 GHz only.** Fine for the home router; keep it in mind if the router steers clients to
  5 GHz under a single SSID.

---

## 2. Onion app first, or a trimmed Linux?

### Option A: an app on Onion (recommended to start)

ymas ships as a folder on the SD card (`/mnt/SDCARD/App/ymas/` with a `config.json` and a
`launch.sh`, the same layout as other Onion apps). It appears in Onion's Apps list.

- **For:** Onion already solves Wi-Fi setup, sleep and power, battery readout, volume keys,
  the headphone switch, OTA-friendly SD layout, and the vendor display/audio stack. Nothing to
  maintain below our own binary. Installs and uninstalls by copying a folder.
- **For:** the community toolchain (a Docker image with `arm-linux-gnueabihf-gcc`, the
  vendor headers and libraries, and SDL) builds binaries that run on stock and Onion alike.
- **Against:** boots into Onion's menu, not straight into ymas, and carries the emulators on
  the SD card. Both are cosmetic, and both are fixable (Option B).

### Option B: "kiosk" ymas on top of the stock base (recommended second step)

Keep the stock kernel, the vendor libraries and Onion's system bits (Wi-Fi, power), but boot
**straight into ymas** instead of Onion's menu, and drop the emulators, RetroArch, ROM folders
and game UI from the card. Onion starts everything from shell scripts on the SD card
(`.tmp_update/runtime.sh` and friends), so this is a change to startup scripts plus deleting
folders, not a new OS.

- **For:** gets what you actually want from "a lightweight distro" (instant-on controller,
  no game UI, small card) for a few days of work.
- **Against:** still Onion and SigmaStar underneath, so updates to Onion need re-checking.
  Our startup changes stay in this repo as a small overlay, never as a fork of Onion.

### Option C: our own minimal Linux (Buildroot or mainline kernel) — not recommended

- **Mainline Linux** has early SSD202D support (the linux-chenxing effort, which also added a
  Miyoo Mini device tree), but **there is no sound driver** and display is basic. ATC audio
  is a headline feature, so mainline is out for now.
- **Buildroot on the vendor 4.9 kernel** works in principle, but we would have to (a) find a
  matching kernel source tree for this board, (b) keep the closed `libmi_*` blobs and their
  kernel modules in lock-step with it, and (c) we would not have the right to **redistribute**
  those blobs in a published image (see section 5). Users would have to extract them from
  their own device. That is a lot of work for what Option B already delivers.

**Recommendation:** build ymas as an Onion app (A). Once it is useful day to day, add a kiosk
overlay (B). Revisit C only if Onion is abandoned or the device is the V2.

---

## 3. UI toolkit and language

**Recommendation: C, SDL2 + SDL2_ttf + SDL2_image, with a small widget layer of our own.**

- There is a Miyoo Mini port of SDL2 with a video backend on the vendor 2D blitter
  (`MI_GFX`) and an audio backend on `MI_AO`. Many community apps use it. SDL2 is zlib-licensed.
- SDL gives us a 640×480 surface, key events for every button, and one audio callback, which
  is all three screens need. It also runs unchanged on a Mac or Linux desktop, so we can
  develop and screenshot-test the UI without the device (map the D-pad to the arrow keys).
- The UI is a handful of screens with big text and lists. A general toolkit adds little.
  [LVGL](https://lvgl.io) (MIT) is the fallback if we want richer widgets later; it runs on
  SDL or the framebuffer.
- Fonts: reuse yaft's bundled **Iosevka Term** (OFL) for the mono, ATC-style look, so the
  handheld and the e-ink screen read as one system.

Alternatives considered:

| | Verdict |
|---|---|
| Python + pygame | Possible, but slow to start, ~30–40 MB resident, and audio streaming in Python on an A7 is fragile. |
| Rust + SDL2 bindings | Works (people do ship Rust apps for this device), but the cross toolchain is more work. Fine if you'd rather write Rust. |
| Web UI in a browser | No usable browser on 128 MB. |

### Buttons

| Button | Global meaning |
|---|---|
| D-pad | navigate |
| A | select / confirm |
| B | back / cancel |
| X | (search) jump to airport search from anywhere |
| Y | (view) cycle map view |
| L1 / R1 | previous / next tab (Search · View · Audio) |
| Start | ATC play / pause |
| Select | status overlay (yaft connection, Wi-Fi, battery) |
| Volume ± | hardware volume, also for ATC |
| Menu | back to Onion (until kiosk mode) |

---

## 4. Screen sketches

### 4.1 Airport search (XMB-style)

The user dials an airport code one character at a time:

```
+------------------------------------------------+
|  SHOW AIRPORT                       yaft: ok   |
|                                                |
|               J                                |
|        [K]  [R]  [O]  [ ]                      |
|               P                                |
|                                                |
|   KROA  Roanoke-Blacksburg Rgnl      US-VA     |
|   KRDU  Raleigh-Durham Intl          US-NC     |
|   KRIC  Richmond Intl                US-VA     |
|                                                |
|  ↑↓ letter   ←→ position   A show   B back     |
+------------------------------------------------+
```

- **Up/Down** cycles the focused slot through A–Z, then 0–9, wrapping. The letters above and
  below the focused slot are shown faded, like the XMB's vertical column.
- **Right** moves to the next slot (adding one if needed, up to 4); **Left** moves back.
- **Only reachable characters are offered.** With `K R` dialled, the third slot skips
  letters that start no airport code, so scrolling is short and every stop is valid. Holding
  Up/Down accelerates.
- The list under the dial shows matches for what is dialled so far (ICAO first, then IATA,
  then local idents), best match on top. **A** on the dial shows the top match; Down past the
  dial into the list picks another.
- **A** sends `yaft: show airport <ident> for <duration>`; yaft swaps it in temporarily and
  goes back to its config after the timeout. ymas shows a countdown and "back to config" (B).
- **Where the airport index lives.** yaft already loads the OurAirports list (public domain)
  for its own aerodromes, so the simplest design is for yaft to answer prefix queries
  (`yaft: airports?prefix=KR`). That keeps one copy of the data. If that round-trip feels
  slow while scrolling, ymas can cache a compact index (ident, name, region; about 1–2 MB for
  airports with an ICAO or IATA code) on the SD card, downloaded from yaft once. This choice
  belongs to the API design.

### 4.2 Map view switcher

```
+------------------------------------------------+
|  MAP VIEW                                      |
|                                                |
|   > Radar (top-down)            ● current      |
|     Profile (side view by flight level)        |
|                                                |
|   Range     [ 10 ]  20   40  nm                |
|   Labels    full / short / off                 |
|                                                |
|  ↑↓ choose   ←→ adjust   A apply   B back      |
+------------------------------------------------+
```

- ymas only **chooses** the view; yaft renders it. The list of views (and which options each
  takes, such as range or altitude band) should come from yaft, so a new view in yaft shows up
  here without a ymas release.
- Each change costs an e-ink refresh, so changes are applied on **A**, not live while
  scrolling. **Y** anywhere cycles views directly.

### 4.3 ATC audio

LiveATC has no API, and its terms forbid non-browser access, scraping and direct linking to
its streams without permission. **ymas will not bundle, scrape or link LiveATC streams.**
Instead the user supplies stream URLs they are entitled to use, for example:

- their own receiver: an RTL-SDR with `rtl_airband` (or similar) publishing to Icecast on the
  LAN. This is the best fit for a home setup and has no third-party terms;
- any other stream they have permission to play.

```
+------------------------------------------------+
|  ATC  KROA                        ▶ playing    |
|                                                |
|   > ROA Tower     118.300                      |
|     ROA Approach  126.800                      |
|     ROA Ground    121.900                      |
|     ATIS          132.100                      |
|                                                |
|   vol ▮▮▮▮▮▯▯▯   out: headphones               |
|  ↑↓ channel   A play   B stop   Start pause    |
+------------------------------------------------+
```

- Channels are defined in a config file (name, frequency label, airport, stream URL). The
  list is filtered to the airport yaft is showing, with "all channels" one press away.
  Whether that config lives on ymas or in yaft (served over the API) is open; keeping it in
  yaft means one place to edit.
- Playback: HTTP (Icecast/Shoutcast MP3, optionally AAC) → decoder → SDL audio → `MI_AO`.
  MP3 via **minimp3** (CC0) keeps it tiny. Reconnect with backoff on drop; show buffering.
- Speaker vs headphones: the hardware switches when the jack is plugged in; ymas just shows
  which is active.
- Audio keeps playing on other ymas screens, and should keep going with the screen off
  (saves battery). Wi-Fi power save may need disabling while streaming.

---

## 5. Licences

Tianyu is leaning to **Apache-2.0 for both repos**. Nothing found blocks that. Constraints:

**ymas**

- **Onion is GPL-3.0.** Running as a separate program on Onion is fine for an Apache-2.0 app
  (separate programs, not a derived work). What we must **not** do is copy Onion source into
  ymas. The kiosk overlay (Option B) should be our own scripts, not edited copies of
  Onion's; if we ever do ship modified Onion files, those files stay GPL-3.0 and say so.
- **SigmaStar `libmi_*` libraries are proprietary.** Linking against them at runtime, from the
  copy already on the device, is what every Miyoo app does and is fine. **Redistributing**
  them (in a release zip or a full image) is not something we have a licence for. This is the
  main reason against Option C.
- **The vendor kernel and BusyBox are GPL-2.0.** Only relevant if we ever publish a full
  image, which would oblige us to ship corresponding source.
- **Dependencies we'd use:** SDL2 / SDL2_ttf / SDL2_image (zlib), FreeType (FTL or GPL-2.0,
  pick FTL), minimp3 (CC0), LVGL if used (MIT), Iosevka Term (OFL-1.1, keep the licence file
  alongside, as yaft does). All compatible with Apache-2.0. If we ever need FFmpeg for AAC,
  build it LGPL-only and link dynamically.

**yaft**

- Code: Apache-2.0 works. Pillow (MIT-CMU) and requests (Apache-2.0) are compatible;
  Iosevka Term is already shipped with its OFL file.
- **Data is a separate question from the code licence.** OpenStreetMap data (map outlines,
  Nominatim) is ODbL: yaft's frames should carry "© OpenStreetMap contributors" (a small line
  on the map, or at least in the README). Check the terms of adsb.lol, adsbdb and the weather
  and NOTAM sources and list them in the README's data table. OurAirports is public domain.
- Apache-2.0 is GPL-3.0 compatible one way, so nothing stops GPL projects using either repo.

---

## 6. Plan

| Phase | What | Depends on |
|---|---|---|
| 0 | Confirm device revision (SSD202D vs V2). Pick licence and add `LICENSE` to both repos. | Tianyu |
| 1 | Toolchain + "hello" SDL2 app on the device as an Onion app: draws the font, reads every button, plays a test tone through the speaker and jack. | — |
| 2 | Desktop build of the same app; screen framework (tabs, lists, dial widget). | 1 |
| 3 | Airport search + map view against a fake yaft (local JSON). | 2 |
| 4 | ATC player with user-supplied URLs (test against a local Icecast). | 1 |
| 5 | Wire to yaft's real LAN API. | yaft API design |
| 6 | Kiosk overlay (Option B): boot straight into ymas, strip game content. | 3–5 |

## Open questions

1. Original Mini Plus or the new V2? (Changes section 2.)
2. Is there an SDR in the picture for ATC, or will the streams come from elsewhere?
3. Should the channel list and airport index live in yaft (one place) or on ymas (works when
   yaft is down)? Recommended: yaft, with a cached copy on ymas.
4. Should "show airport" be temporary with a timer, or stay until cancelled? The sketch
   assumes a timer, with B to go back early.
5. C or Rust?

## Sources

- Mini Plus hardware: [HWBusters review](https://hwbusters.com/gadgets/miyoo-mini-plus-retro-handheld-game-console-review/),
  [handhelds.wiki](https://handhelds.wiki/Miyoo_Mini_+),
  [CNX Software on the SSD202D](https://www.cnx-software.com/2021/12/03/portable-game-console-runs-retroarch-on-sigmastar-ssd202d-processor/)
- Mini Plus V2: [Notebookcheck](https://notebookcheck.net/Miyoo-Mini-Plus-gets-refreshed-with-a-more-powerful-processor.1433664.0.html),
  [Retrospecd (Onion not supported on V2)](https://retrospecd.gg/new-miyoo-mini-plus-v2/)
- Onion: [repository (GPL-3.0)](https://github.com/OnionUI/Onion), [docs](https://onionui.github.io/)
- Toolchain: [Compiling for the Miyoo (union-miyoomini-toolchain)](https://xk9274.github.io/library/miyoo/compiling/hello-miyoo)
- Mainline: [linux-chenxing SSD201/SSD202D progress](https://github.com/linux-chenxing/linux-chenxing.org/discussions/10),
  [Miyoo Mini device-tree patches](https://lore.kernel.org/lkml/20211216105246.3548133-1-daniel@0x0f.com/t/)
- LiveATC findings: from the LiveATC research thread in this project.
