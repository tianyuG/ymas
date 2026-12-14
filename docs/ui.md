# ymas: menus and screens

Status: **draft**, from Tianyu's notes of 13 Dec 2026. This replaces the button table in
[feasibility.md §3](feasibility.md#buttons) and builds on its screen sketches (§4).

Screen: 640×480. Font: Iosevka Term, as on yaft. All data about what yaft shows comes from
yaft's control API ([yaft `docs/control-api.md`](https://github.com/tianyuG/yaft/blob/main/docs/control-api.md));
the "needs from yaft" notes below list what that spec doesn't have yet.

## 1. Buttons

| Button | Anywhere |
|---|---|
| **Select** (press) | open the main menu (§2); press again to close it |
| **Select** (hold ~0.6 s) | jump to **Current aerodrome** (§3) |
| **Start** | jump to **Current ATC channel** (§4); press again to play or pause |
| D-pad | move |
| A | select / confirm |
| B | back; from a top-level screen, close it |
| L1 / R1 | context action (zoom out / in on Current aerodrome) |
| Volume ± | hardware volume, also for ATC |
| Menu | left to Onion (back to Onion's menu) until kiosk mode |

The main menu's header carries the status line (yaft connection, Wi-Fi, battery), which
feasibility.md had on Select.

Holding Select means a short press can only be recognised on release, so the main menu opens
when Select is let go, not when it is pressed. That costs a fraction of a second.

## 2. Main menu

```
+------------------------------------------------+
|  ymas                         yaft ok   ▶ ATC  |
|                                                |
|   > KROA  Roanoke-Blacksburg       6 aircraft  |
|     ATC   KROA Tower               ▶ playing   |
|     Search airport (ICAO)                      |
|     Search flight number                       |
|     Search tail number                         |
|     Settings                                   |
|                                                |
|  ↑↓ choose   A open   B close                  |
+------------------------------------------------+
```

| Item | Opens | Shown when |
|---|---|---|
| Current aerodrome: ident, name, aircraft count | §3 | always (reads "Home airspace" or "Flight AAL123" for those stops) |
| Current ATC channel: title, state | §4 | a channel is playing or paused |
| Search airport (ICAO) | §5.1 | always |
| Search flight number | §5.2 | always |
| Search tail number | §5.3 | always |
| Settings | §6 | always |
| **Wake yaft** | wakes yaft (§2.1) | only while yaft sleeps through quiet hours; then it is the first item |

### 2.1 Quiet hours

During yaft's quiet hours (`[config.quiet_hours]`) yaft shows "Quiet hour: press a key to
wake up" on the Inkplate and stops fetching and drawing. ymas sees it in the status
(`quiet.asleep`) and changes two things:

```
+------------------------------------------------+
|  ymas                yaft asleep until 07:00   |
|                                                |
|   > Wake yaft                                  |
|     KROA  asleep (quiet hours)                 |
|     ATC   KROA Tower               ▶ playing   |
|     Search airport (ICAO)                      |
|     ...                                        |
+------------------------------------------------+
```

- **Wake yaft** sits at the top of the main menu. **A** sends the `wake` command; yaft is
  then awake for `wake_minutes` (15 by default) and the item disappears. The header shows
  "yaft awake until 23:45" meanwhile.
- **Current aerodrome** reads "asleep (quiet hours)" with no aircraft count. Opening it shows
  "yaft is asleep until 07:00. A: wake yaft" instead of the aircraft list, since yaft
  isn't fetching any. After waking, the list appears once yaft has polled.
- Searches and showing an airport also wake yaft first (yaft does this itself).
- ATC audio is unaffected: it comes straight from the stream, not through yaft.

## 3. Current aerodrome

What yaft is showing now, with the aircraft in its radius.

```
+------------------------------------------------+
|  KROA  Roanoke-Blacksburg     r 20 nm   [ATC]  |
|                                                |
|   > AAL3241  A321  CLT→ROA   4200↓  12 nm  SW  |
|     N512TA   C172  local     2500   3 nm  N    |
|     EDV5130  CRJ9  ROA→LGA  11000↑  18 nm  NE  |
|     N88QT    PA28  —         3500   9 nm  E    |
|                                                |
|  ↑↓ aircraft  A details  X ATC  L/R zoom  B    |
+------------------------------------------------+
```

- The list is every aircraft yaft has in range, nearest first, with callsign (or tail
  number when there's no callsign), type, route, altitude and trend, distance and bearing
  from the airport. It refreshes every yaft poll (30 s) without moving the cursor.
- **A** opens aircraft details (§3.1).
- **X** opens the airport's ATC channel list (§4.1). The `[ATC]` tag and the hint only show
  when the airport has channels in yaft's config (`stop.atc`).
- **L1 / R1** zoom yaft's map out / in by the step set in Settings (default 5 NM). The new
  radius shows at once on ymas; ymas waits until no L/R press for 1.5 s before sending it,
  because each change costs an e-ink refresh. The radius lasts until the stop changes.

### 3.1 Aircraft details

```
+------------------------------------------------+
|  AAL3241                     American Airlines |
|  +------------------+   N162AN                 |
|  |                  |   Airbus A321-231 (A321) |
|  |   photo          |   Owner  American Airl.  |
|  |                  |   Route  KCLT → KROA     |
|  +------------------+   Alt    4,200 ft  ↓ 900 |
|  © J. Smith / airport-data.com                 |
|                         Spd 180 kt  Hdg 047°   |
|                         Squawk 4521  hex A1B2C3|
|  A follow on yaft   B back                     |
+------------------------------------------------+
```

- Fields: callsign, airline, registration, type and ICAO type code, owner, route, altitude
  and vertical rate, speed, heading, squawk, ICAO hex. Live fields update on each poll.
- Photo: the thumbnail URL from adsbdb (photos come from airport-data.com), fetched by ymas
  directly and shown with the photographer's credit. No photo → a type silhouette or blank.
  Don't cache photos beyond the session or show them without the credit.
- **A** switches yaft to the flight view for this aircraft (§5.2).

## 4. Current ATC channel

The §4.3 player sketch in feasibility.md, with the channel list from yaft's config.

- Shows the playing channel's title, airport, state (playing / buffering / paused / error)
  and volume, and which output is active (speaker or headphones).
- **Start** play / pause. **↑↓** switch to another channel of the same airport. **B** back.
- Audio keeps playing while you use other screens.

### 4.1 Channel list

From `stop.atc` (title and URL per channel, set in `[[aerodromes.watch.atc]]`). **A** plays
one and goes to §4. When yaft moves on to another airport, the channel keeps playing; ymas
shows "KROA Tower (yaft now on KLYH)" and offers that airport's list. Auto-follow can be
turned on in Settings.

## 5. Search

All three searches use the XMB-style dial from feasibility.md §4.1: **↑↓** cycle a
character, **←→** move between slots, **A** go. Results appear under the dial as you type.

### 5.1 Airport (ICAO)

As specced: prefix search on yaft, only reachable characters offered, **A** shows the airport
on yaft for the temporary-stop time set in Settings.

### 5.2 Flight number

- Accepts the ICAO callsign (`AAL3241`) or the airline's IATA flight number (`AA3241`). An
  IATA prefix is turned into the ICAO one with adsbdb's airline lookup.
- Finds the flight only while it's airborne and broadcasting ADS-B (adsb.lol `callsign`
  lookup). No match → "not in the air now".
- **A** puts yaft into **flight view**: the map centres on the aircraft and follows it, the
  panel shows the flight instead of the airport. It ends after the temporary-stop time, when
  the aircraft is lost for a few minutes, or with **B** on ymas's "following" banner.

### 5.3 Tail number

Same as 5.2, but by registration (`N162AN`, adsb.lol `reg` lookup). The dial allows A–Z,
0–9 and `-`. **A** opens aircraft details (§3.1) with "follow on yaft".

## 6. Settings

| Setting | Default | Where it lives |
|---|---|---|
| Screen brightness | Onion's level | ymas (backlight) |
| Zoom step | 5 NM | ymas (sent as a radius) |
| Temporary stop time (airport, flight) | 15 min | ymas (sent with each request) |
| ATC follows yaft's airport | off | ymas |
| Screen off after | 60 s (audio keeps playing) | ymas |
| yaft address | found on the LAN, or typed | ymas |
| Control token | none | ymas (matches yaft's `control_token`) |

Settings are saved to a small file on the SD card.

## 7. Needs from yaft

yaft's control API draft covers status, airport search, temporary stops, views and ATC
sources. These screens need more:

| Need | For | Sketch |
|---|---|---|
| Wake from quiet hours | §2.1 | `wake` command and `quiet` in the status. **Done in yaft:** `POST /command` with body `wake` works today. |
| Aircraft list for the current stop | §3 | `GET /api/v1/aircraft`: what yaft already holds from its last poll (hex, callsign, reg, type, route, alt, vrate, gs, track, distance, bearing). No extra upstream calls. |
| Aircraft details | §3.1, §5.3 | `GET /api/v1/aircraft/<hex or reg>`: the live fields plus adsbdb's aircraft record (owner, photo URLs). yaft already calls adsbdb for routes, so it can cache this. |
| Change the radius | §3 zoom | `PUT /api/v1/radius {"radius_nm": 25}`: overrides the stop's zoom logic until the stop changes. |
| Flight view | §5.2, §5.3 | new stop kind `flight` in the override slot, keyed by hex, re-centred on each poll. `PUT /api/v1/flight {"callsign": …}` or `{"reg": …}` or `{"hex": …}`, with `duration_s`. |
| Flight / tail lookup | §5.2, §5.3 | `GET /api/v1/flights?callsign=…` / `?reg=…`: one adsb.lol `callsign` / `reg` call. |

**adsb.lol quota.** Without an API key adsb.lol allows 500 requests a day per IP, and over
quota it answers 429 with `Retry-After`. yaft already polls `/v2/point` every 30 s (2,880 a
day), so it likely needs a key (the free "adhoc" key allows 1,000 a day; feeding the network
gives 7,200) or a longer poll interval. Searches should go through yaft so that one place
watches the budget. Sources: [adsb.lol OpenAPI](https://api.adsb.lol/api/openapi.json),
[adsbdb](https://github.com/mrjackwills/adsbdb).

## Open questions

1. Zoom step: 5 NM, or doubling/halving as yaft's own zoom does (10 → 20 → 40)?
2. Should the flight view keep the right-hand panel on the departure or arrival airport
   (weather, NOTAMs), or show the flight's details?
3. ATC auto-follow: on or off by default?
