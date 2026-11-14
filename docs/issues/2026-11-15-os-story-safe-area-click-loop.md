# Issue: Alas loops on CLICK_SAFE_AREA in Operation Siren story dialogue, then restarts the game

**Status:** open · **Priority:** high (breaks unattended auto farm) · **Created:** 2026-11-15

## Summary

During Operation Siren auto-search (`os_auto_search_daemon` → `handle_map_event`), Alas
repeatedly clicks `CLICK_SAFE_AREA` on a story/dialogue overlay that it does not recognise.
The screen never changes, so `GameTooManyClickError` fires, Alas logs "Game stuck" and
restarts Azur Lane, and the same state appears again after the restart. After repeated
failures `OpsiArchive` is marked failed 3+ times and Alas requests human takeover.

The game itself does not crash. Most "crashes" the user sees are these stuck → restart cycles.

## Evidence

- Stuck screenshot: `AzurLaneAutoScript/log/error/1794691577717/2026-11-15_04-26-17-657886.png`
  - Map: "Southeast Ocean Ridge D - Safe Zone"
  - Overlay text: "Leave for now." and "There's not much else we can do here..."
  - Fleet is on the map and the game is responsive; nothing is frozen.
- Stuck event log: `AzurLaneAutoScript/log/error/1794691577717/log.txt`
  - Repeating sequence: `[Story_options] 0` → `STORY_SKIP_3 -> CLICK_SAFE_AREA` → `Click (1150, 274) @ CLICK_SAFE_AREA`
  - Ends in `GameTooManyClickError: Too many click for a button: CLICK_SAFE_AREA`
  - Call stack: `map.py os_init → run_auto_search → os_auto_search_run → os_auto_search_daemon → map_event.py handle_map_event`
- Daily counts from `AzurLaneAutoScript/log/*_alas.txt`:
  - `CLICK_SAFE_AREA` lines: 64 to 284 per day, every day from 11/01 to 11/15
  - `STORY_SKIP` lines: up to 70 per day
  - 24 error folders under `log/error/` contain the `CLICK_SAFE_AREA` loop
  - 11/15: `Task OpsiArchive failed 3 or more times` → `Request human takeover`

## Root cause (hypothesis, not yet confirmed)

The story-option handler in `map_event` / `STORY_SKIP_*` does not match the "Leave for now."
dialogue on the Safe Zone map. It falls through to `CLICK_SAFE_AREA`, which does nothing on
this screen. The retry guard then escalates to a game restart, not to an exit from the dialogue.

Not the cause (already checked):
- The `NameError: GameStuckError is not defined` from 11/01 to 11/11 is fixed (absent from 11/12 onward).
- The `AdbError: device not found` around 04:01 on 11/15 happened while Waydroid restarted. It is a
  side effect and is not what loops.

## Steps to reproduce

1. Run Operation Siren auto-search on "Southeast Ocean Ridge D" with the Safe Zone story overlay.
2. Watch `log/*_alas.txt` for `STORY_SKIP_3 -> CLICK_SAFE_AREA` repeated 5+ times.
3. Expect `GameTooManyClickError` and "Game stuck" within about 1 to 2 minutes.

## Proposed fix

1. Identify the button/text on the "Leave for now." overlay. Save a template under
   `assets/<server>/` and add it to the story-option handler so Alas taps the correct exit.
2. Add a regression test that feeds the saved screenshot into `handle_map_event` and asserts
   that the exit template is chosen, not `CLICK_SAFE_AREA`. Follow the repo's test layout.
3. Make the stuck path distinguish "unknown overlay" from "game stuck": after N unknown
   overlays, stop with a clear message instead of restarting the game in a loop.

## Acceptance criteria

- Replaying the saved screenshot results in the correct exit action, not `CLICK_SAFE_AREA`.
- `OpsiArchive` completes on the Safe Zone map without "Game stuck" during an unattended run.
- No `GameTooManyClickError` for `CLICK_SAFE_AREA` in a 2-hour auto-search run.

## Related local state (not part of this issue)

- `AzurLaneAutoScript` has uncommitted changes in `alas.py` (adds `Alas.Error.AutoRestart`).
  Keep them separate when fixing this issue.
