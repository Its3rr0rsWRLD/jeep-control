# Jeep Control — test findings

Vehicle: 2023 Wrangler Rubicon 4xe (JL). Reader: vLinker MC-IOS (STN1151) on the SGW bypass, 500 kbps bus (ATTP6).
Panel: https://its3rr0rswrld.github.io/jeep-control/

Status key: ✅ works · ⚠️ works with conditions/side effects · ❌ no effect · 🐞 harmful/remove · ⏳ untested

## Doors / remote (ID 0x1C0)

| Command | Frame | Result | Notes |
|---|---|---|---|
| Lock (silent) | `1C0 210000880000` ×1 | ✅ | Real fob's first-press frame. No horn. |
| Lock + chirp | `1C0 210000880000` ×3 | ⏳ | Repeats make the car honk to confirm an already-locked door. |
| Unlock | `1C0 830000880000` | ✅ | |
| Unlock (alt) | `1C0 230000900000` | ✅ | Fob 1st-press unlock. |
| Old "fob lock" | `1C0 210000800000` | ⚠️ | Locked with horn when burst ×15; same as silent when sent once. Horn comes from repeats, not the byte. |
| Remote start | `1C0 690000800000` ×3 | ⏳ | Captured from the user's own factory fob on 1C0. Replay untested — may just work (like lock/unlock) or be rejected if the BCM expects a rolling counter. Factory remote-start comfort feature through the car's own interlocks (Park/closed); does NOT defeat the immobilizer. |
| Remote stop | `1C0 6A0000800000` ×3 | ⏳ | Captured from the user's fob. |

**1C0 byte0 = command code:** `21` keyfob lock · `23` keyfob unlock · `81` app lock · `83` app unlock · `69` remote start · `6A` remote stop. Rest of frame `0000800000` = idle.

## Horn (UDS to BCM, 0x620 → reply 0x504)

| Command | Sequence | Result | Notes |
|---|---|---|---|
| Horn (old) | `1003`, `2FD0AD0301`, wait 350 ms, `2FD0AD0300` | ⚠️ | ~1 s blast, not a chirp. |
| Horn blip (UDS, waits for reply) | same, wait 60 ms | ⚠️ | Still ~0.5 s — each step waited on a Bluetooth round trip. |
| Chirp / Blip / Honk | raw frames, no waiting: `0210030000000000`, `052FD0AD03010000`, gap 15/60/450 ms, `052FD0AD03000000` | ✅ | Chirp (15 ms) = the wanted lock-style chirp but slightly long. Blip (60 ms) = normal horn tap. |
| Chirp short | ON+OFF frames in one BLE write | ⏳ | Removes the radio gap between ON and OFF — shortest possible. |
| Factory lock chirp | Lock ×3 on `1C0` | ⏳ | The car's own short chirp. |

## Lights

| Command | Frame | Result | Notes |
|---|---|---|---|
| 291 (all variants) | `291 000000F000000000` etc. | 🐞 | **291 triggers the instrument-cluster startup self-test** (gauge/needle sweep — RPM to full, power meter, fuel/temp sweep + bulb check) and resets the on-screen gauges; **NOT lighting control.** The "lights come on" is the bulb-check portion of that self-test, not controllable lighting. Radio/head-unit audio is unaffected — it's the cluster + on-screen gauges. Holding/bursting repeats the reset ~3×. **Buttons removed (disruptive).** Still fireable from the Custom frame box (`291` / `000000F000000000`) as a novelty gauge-sweep. |
| Turn left | `318 0100000000000000` | ✅ | Burst ×15 ≈ holding the stalk ~1 s, then 2 blinks. Now sent ×1 for a normal tap. |
| Turn right | `318 0200000000000000` | ✅ | Same. |
| Real headlight/dimmer **command** frame | — | ⏳ | Still unknown. `128` byte 5 only *reads* light state (F8/F9) — it does not command. Next step: Action-finder on the physical headlight dial to find a non-`128` ID that changes with it. |

## Lights & body (candidates to test)

Unverified community bytes added to the panel for testing. Sources: **SS** = "2018+ JL Wrangler CAN-C and CAN-IHS Message ID" spreadsheet; **PDF** = jlwranglerforums "JEEP HACKING CAN-C/CAN-IHS/UDS" thread 82139, CAN bus reference v2; **repo** = github.com/rstellhorn/jeep-jl-powernet-scripts. 291/318 are CAN-C (same 500k bus as the reader); 328/2D3 are CAN-IHS and may not respond on this reader. The global **Burst** checkbox was removed (it caused the multi-fire the user saw); commands now send once, and the wiper/washer 318 buttons have a **Hold** (~3 s repeat, `data-rep=60`) companion so continuous modes can be observed.

| Candidate | Frame | Claimed function | Source | Status |
|---|---|---|---|---|
| Headlight flash | `318 0800000000000000` ×1 | ✅ Fast flash on the cluster; works even with the headlight dial off (like flash-to-pass). Single-tap only. | SS, PDF | ✅ |
| Front wiper | `318 1000000000000000` ×1 (+hold) | ✅ One wipe per tap; Hold runs it continuously. | SS, PDF | ✅ |
| Front washer | `318 2000000000000000` ×1 (+hold) | ✅ Sprays 2–3× on its own per tap. | SS | ✅ |
| Rear wiper 1 | `318 0001000000000000` ×1 (+hold) | ✅ One wipe per tap. Rear stalk has two modes (intermittent ~10 s / continuous); a single pulse can't tell 1 vs 2 apart — use Hold. | SS | ✅ |
| Rear wiper 2 | `318 0003000000000000` ×1 (+hold) | ✅ Second rear mode — **kept, NOT a duplicate** of 0001; need Hold to see which is intermittent vs continuous. | SS | ✅ |
| Rear washer | `318 0002000000000000` ×1 (+hold) | ✅ Works. | SS | ✅ |
| Headlight "toggle" | `318 0400000000000000` | ⚠️ Only flashes, not a real toggle — redundant with Headlight flash. Removed. | SS, PDF | ✖️ |
| Dash brightness | `291` byte6 `0x22` / `0xC8` | ✅ Real instrument/ambient brightness. `0x22` dims below the physical minimum so the center screen blanks; `0xC8` restores it. Kept as "Dash dim: low/high". | SS, PDF | ✅ |
| 291 cabin/dome | `291 0000000000010000` | ❌ Not cabin lighting — only blips indicator lamps (handbrake / low-washer-fluid / headlight indicator) for a split second. Removed. | SS, PDF | ✖️ |
| 291 exterior / combined | `291 000000F000000000` etc. | 🐞 Runs the cluster startup self-test (gauge/needle sweep + bulb check) and resets on-screen gauges — not lighting. Removed (still fireable from the Custom frame box as a novelty). | SS, PDF | ✖️ |
| EVIC clear | `328 0000000000000000` ×1 | ⏳ Effect unknown — kept, labeled "unverified". | repo, SS | ⏳ |
| Radio mute / uConnect screen | `2D3 0700010000000000` / `0700200000000000` | ❌ No effect — CAN-IHS, not the CAN-C bus this reader is on. Removed. | repo, SS | ✖️ |

Excluded as out of scope / unsafe: `291`/`2FA` full light-lock-door frames where other bytes are unknown (could hit locks/doors); `overheadflash` UDS `2F D1BE` (repo comments conflict: "overhead courtesy light" vs "third brake light" — brake-signal-adjacent, left out); HVAC vent/fan (`2D3` vent, `273`, `783`) and `314` persistent settings (flash-with-lock, headlight-off delay) — not in the lights/body scope. Nothing touching brakes/airbags/steering/throttle/powertrain/gateway was added.

## AUX switches (ID 0x314)

| Command | Frame | Result |
|---|---|---|
| AUX on / alt / off | `314 5A0304` / `5A0302` / `000000` | ❌ No effect on this truck. Removed. |

## Lockers / sway bar

| Command | Frame | Result | Requirement |
|---|---|---|---|
| Rear locker | `25D 23FC00007F7F7F7F` | ⚠️ | Only works in 4WD (4-Hi/4-Lo per locker rules). |
| Front + rear | `25D 13FC00007F7F7F7F` | ⚠️ | Same — needs 4WD mode. |
| Unlock lockers | `25D 43FC00007F7F7F7F` | ⚠️ | Same. |
| Sway bar toggle | `26F 0040FFFFFF7F7F7F` | ⚠️ | Needs 4WD mode. |

Not needed for the app; kept here for reference.

## UDS reads (0x620 → 0x504)

| Read | Request | Result | Notes |
|---|---|---|---|
| Extended session | `1003` | ✅ | Reply `50 03 00 14 00 C8` (P2 20 ms, P2* 200). |
| Cabin temp | `22A010` | ✅ | Reply `62 A0 10 6B 90 E5…` → `0x6B` − 54 ≈ 53 °F. Confirm against real cabin temp. |
| BCM config 1 (CSM1) | `220146` | ⚠️ partial — retest | `62 01 46 10 30 76…` — first frame only (`504 10 0B…` = 11 bytes, no consecutive frames). ATFCSM1 alone didn't help: the STN only sends flow control for first frames matching a flow-control filter (default 7E8/7F8). Now adds `STFFCA 504,7FF` + `STCFCPA 620,504` before the read, clears with `STCFCPC` / `STFFCC` / `ATAR` after (old names STFAFC / STCAFCP tried if the chip answers `?`). |
| BCM config 2 (CSM2) | `220147` | ⚠️ partial — retest | `62 01 47 B4 80 00…` — same; same STN flow-control change. Log now shows `[partial: X of N bytes; raw …]` if it's still cut short. |
| AUX config | `22A051` | ✅ | `62 A0 51 00 30 83` (complete, single frame). |

Routing that made reads work: pass only reply ID `504` (STFAP 504,7FF); for multi-frame replies send flow control `30 00 00` to `620` (STN: STFFCA 504,7FF + STCFCPA 620,504; ELM fallback ATFCSH 620 / ATFCSD 300000 / ATFCSM1). Source: OBDLink FRPM rev F, sections 11.2 / 12.0.

## Live status reads (listen-only)

| Value | ID / byte | Result |
|---|---|---|
| Battery % | `1F9` byte 4 | ⚠️ Two calibration points: raw 46 → dash 18, raw 34 → dash 13. 2-point fit **dash ≈ 0.4167·raw − 1.17** (slope 5/12) now shown on the tile as est% with raw in parens. BUT that line implies only ~3% reserve (raw 0 → ~−1%), which conflicts with the user's ~15% reserve impression — so the raw byte may not be linear, or dash 0 ≠ raw 0. Need a 3rd point near empty to confirm the low end / refit. Example frame `1F9 7D 80 7D 03 2C 7D 00 00`. |
| Lock state | `1C8` byte 0 | ❌ Community map wrong here: read `00` once while unlocked, later `02` ("engine on" per map) while just parked. Now shown raw with `060`. Find the real lock bit with the Action finder (fob lock/unlock N×). |
| Powertrain state | `141` byte 2 | ⚠️ Bit `0x08` = electric drive active (`0x48` in Hybrid/Electric). `0x40` = not electric — seen in eSave with engine running AND with the vehicle fully off, so it can't mean "engine on" alone. Panel now adds `15B` (engine run-time counter): ticking during the read = engine running, still = engine off. 15B did not change with the engine running in eSave over 3 s — not usable as engine-on signal (or too slow). Panel now says "Not electric (engine on or off — unknown)". |
| Tire PSI | `296` **bytes 3–6** | ✅ Frame `296 40 00 83 21 21 21 22 FF` → 33/33/33/34 FL/FR/RL/RR, matches the dash. (Bytes 0–3 were wrong.) |
| Speed | `08B` bytes 0–1 ÷ 20 | ✅ 0 mph parked (all zeros). Needs a moving check. |
| Lights on/off | `128` byte 5 | ✅ `0xF9` (bit 0x01 set) = on, `0xF8` = off. Confirmed: byte 5 flips F8↔F9 with the headlights, tracked across two Action-finder runs matching the user's on/off count. Now shown as the **Lights** tile. |

### Engine-on detection — `0A7` byte 2 (likely engine-running flag)
Resolved with an isolating Compare: **both eSave, in Drive, foot on brake, only the engine differed** — engine off (A) vs engine on (B). `0A7` byte 2 flipped **`00` (off) → `01` (on)** as a clean binary flag, so it's wired to the new **Engine** tile (`0x01`=Running, `0x00`=Off, else raw). Other engine-correlated bytes in that run: `13D` byte 7 `00→04`, `0B5` byte 2 `00→03`, and `141` byte 2 `08` (electric) → `40` (confirming 141 b2 tracks drive mode, not the engine — the Powertrain tile keeps using it). **Still to confirm:** that `0A7` b2 reads `00` when the vehicle is *fully off* (not just engine-off-in-Drive); tile labeled a likely flag until then.

(Earlier non-isolating Compare of electric-drive vs eSave-engine-running changed 26 bytes because mode AND engine both changed — superseded by the controlled run above. The old guesses 081 b2 / 2A4 b1 did not survive the isolating test.)
