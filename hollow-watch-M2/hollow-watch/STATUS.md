# STATUS — Hollow Watch

Milestone: **M2 — house, doors, interaction system, items, inventory** (v0.2.0)

Legend: ✅ tested here · 🟡 implemented, NOT tested here · ❌ not implemented

## Test results (this environment, last run)
| Suite | Command | Result |
|---|---|---|
| Unit tests (Node 22) | `npm test` | **68 / 68 passed** |
| M1 browser e2e (regression, test level) | `python3 tools/e2e.py` | **13 / 13 passed** |
| M2 browser e2e (full playthrough) | `python3 tools/e2e_m2.py` | **29 / 29 passed** |

Raw output: `docs/test-results-M2.txt`. Browser tests run in headless Chromium with *software* WebGL2 and emulated touch (Chrome DevTools protocol), so they prove logic, UI wiring and rendering correctness, **not** phone speed or feel.

**Not run / not runnable here:** Android shell compile, GitHub Actions build, anything on a real phone (frame rate, touch ergonomics, WebView quirks, audio).

## M2 features
| Feature | Status | Evidence |
|---|---|---|
| House: living room, kitchen, bedroom, bathroom, hallway (+ storage closet), doorways, wall thickness/lintels/frames | ✅ | level validator, reachability (BFS) test, screenshots |
| Doors: open/close with smooth animation | ✅ | unit + e2e |
| Door collision (closed leaf, open leaf, thin leaf OBB); player can't pass walls/closed/locked doors; door never closes onto a player | ✅ | unit (incl. 20×120-tick random-walk fuzz) + e2e |
| Locked doors + keys (wrong key rejected, right key unlocks and opens, key marked used) | ✅ | unit + e2e |
| Permanent front door (never opens, explains why) | ✅ | unit + e2e |
| Universal `Interactable` system: focus (reach, aim, line of sight incl. walls/doors), prompt, Use | ✅ | unit + e2e |
| Interaction distance / aim-angle / occlusion rules | ✅ | unit |
| Use via **E** key (PC) and **Use button** (touch) | ✅ unit (shims) + e2e (real touch events) | 🟡 on a real phone |
| Items: 2 keys, 4 notes, 3 drawers/crates, 5 light switches, each with unique id and state | ✅ | unit + e2e |
| Drawer contents only takeable when open; pickup; inventory per player | ✅ | unit + e2e |
| Inventory panel, keys row, note reader, interaction prompt, toasts for failures | ✅ | e2e (+ screenshots) |
| Light switches control room lights (room-masked lights) | ✅ | unit + e2e (brightness check) |
| Object state in snapshots; JSON round-trip; `restore()`; hash covers all state; deterministic | ✅ | unit |
| Multitouch (stick + look + buttons simultaneously) | ✅ emulated | 🟡 real hardware |
| Rendering for mobile: per-chunk frustum culling, nearest-4 light selection, room light masks, flashlight shadow pass culled to the light frustum, quality presets (`?q=low/med/high`) | ✅ culling (stats asserted) · 🟡 presets & real-device cost | |
| M1 features (controller, stamina, crouch, flashlight beam + shadows, touch UI) | ✅ | M1 suites still green |

## Not implemented (later milestones)
- ❌ Ghost, ghost AI, hunting, events, ghost types (M3)
- ❌ Equipment: EMF, thermometer, UV, spirit box, video camera, ghost book; flashlight as a real item (M4)
- ❌ Evidence, journal, objectives, ghost identification, sanity, death/mission failure, rewards, save-to-disk (M5–M6)
- ❌ **Audio of any kind** (doors, footsteps, ambience)
- ❌ LOD, occlusion culling, post-processing, graphics settings menu (M7). Only frustum culling and 3 URL presets exist.
- ❌ Basement/stairs; player–player collision; networking (M9–M10)

## Known limitations
- Door leaves block when a player stands in their swing (door waits). Doors are not pushed, not physics objects.
- After a door is opened you must aim at the **leaf** to close it.
- Drawers have no collision when pulled out; ceiling/crouch-under checks absent.
- Room lights do not spill through open doorways (deliberate room masks to stop light leaking through walls).
- Visuals are low-poly with procedural textures; interiors are dark by design and unlit rooms are very dark without the flashlight.
- Reach is measured in 3D from the eye, so low objects (drawers) need you to stand about 1–1.5 m away.
- All UI text is Russian only (`web/src/game/strings.js` keeps ids and text separate for later translation).
- Android shell/Gradle/AGP versions were never compiled by the author's environment; first CI run may need a fix.
- Headless FPS (≈7–20) comes from a software renderer and says nothing about phones.
