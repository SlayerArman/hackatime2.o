HACKATIME DESKTOP - PRODUCTIVE-STRUGGLE TRACKER
How it works, how it was built, how to use it, how to modify it
=================================================================

STATUS (read this first)
------------------------
Verified on Linux only: cargo build, 69 Rust tests, 9 frontend tests, frontend
build, and a headless run (app stayed up 45 s with tracking on, no crash).
NOT verified: Windows/macOS, the UI in a real window, a real session from live
OS data, the live heartbeat poller against a real account, "tauri build".

Before building: the ZIP contains Git LFS pointer files instead of real icon
PNGs (the original download had them that way). Run "git lfs pull" or put real
PNGs in src-tauri/icons/, otherwise the Rust build fails.


1. HOW IT WORKS
===============
Every 5 seconds the app takes one SAMPLE of your machine, decides what kind of
time that slice was, and groups slices into sessions. All of this runs in Rust.
The Vue UI only displays results.

    sample -> classify -> session -> save -> summarize -> show

1.1 Sample  (src-tauri/src/tracker/sources.rs)
  Only metadata is read:
  - foreground app NAME (never the window title)
  - seconds since your last keyboard/mouse input (an OS counter, no keystrokes)
  - running process names and CPU use
  - the latest Hackatime heartbeat (project, editor activity, category)
  - modification time of .git/logs/HEAD (to notice commits/checkouts)
  Never collected: keystrokes, screenshots, screen contents, window titles,
  file names/paths, source code. Nothing is uploaded.

1.2 Classify  (engine.rs)
  Each sample gets exactly ONE category, so time is never double counted.
  First matching rule wins.

  If you are active (input within 30 s):
    - debugger running or "debugging" heartbeat ......... Debugging
    - test runner or testing heartbeat .................. Testing
    - AI heartbeat, or terminal with an AI agent running  AI-assisted
    - editor / IDE / terminal / game engine in front .... Active development
    - notes/design app near coding ...................... Research & planning
    - browser near coding ............................... Uncertain
    - anything else ..................................... Idle

  If you are not typing:
    - AI agent busy while you are away .................. AI-assisted (unattended)
    - build/test/debug process running .................. counted, capped at 5 min
    - pause under 2 min in a dev app .................... Active development
    - 2-10 min silence in a dev app ..................... Uncertain
    - longer, or no recent dev context .................. Idle

  Categories:
    Active development  hands-on work in an editor/IDE/terminal/game engine
    AI-assisted         prompting, reviewing or waiting on an AI tool
    Testing             running/writing tests or trying what you built
    Debugging           debugger active or editor reports debugging
    Research & planning docs, notes, design tools near coding
    Idle                away, or using something unrelated
    Uncertain           might be thinking, reading or away - signals can't tell

  Each result stores the rule id, a confidence and the evidence behind it. The
  engine never claims to know what you were thinking. If it cannot tell, the
  time is Uncertain and you can reclassify it.

1.3 Sessions  (manager.rs)
  Consecutive slices merge into segments; segments make up a session.
  - A gap over 30 s (sleep, frozen app) closes the session. No time is credited
    for the gap.
  - Duplicate or out-of-order samples are ignored.
  - A project change splits the session (after 2 consecutive samples agree).
  - 15 min of idle ends a session; the idle tail is trimmed.
  - Planning in a notes app BEFORE any editor activity is attached to the
    session as Uncertain if real development follows within 30 min.

1.4 Save  (store.rs)
  Local SQLite file tracker.db (separate from the existing hackatime.db).
  - Open sessions are flushed every 15 s and on pause/exit.
  - After a crash, the session is closed at the last saved moment on next launch.
    The crash gap is never credited.
  - Your corrections live in their own table. Detected data is never overwritten.

1.5 Summarize  (summary.rs)
  Corrections are laid over detected segments, then each category is weighted:
  - unattended AI generation counts 0 (generation alone is not struggle)
  - your debugging/testing/reviewing afterwards counts fully, because it is
    classified from its own signals
  - Uncertain counts 0.5 by default
  The UI always shows productive time as a RANGE (without / with all Uncertain
  time) so one number never hides the uncertainty. Weights are applied when data
  is read, so changing a setting re-scores your history.

1.6 Why these numbers
  - 120 s short-pause limit: matches the WakaTime/Hackatime plugin heartbeat
    timeout, so both systems agree on "still coding".
  - 120-600 s silence = Uncertain: thinking and leaving look the same from outside.
  - 300 s cap on waiting for builds/tests: stops a hung process counting forever.
  - 0.5 for Uncertain: the maximum-ignorance prior; shown with the range.

1.7 How AI is handled
  - AI is supporting evidence, never the measurement.
  - Terminal agents (Claude Code, Aider, Codex CLI, OpenCode, Gemini CLI) are
    detected by process name and CPU. Editor AI (Cursor, Windsurf, JetBrains AI,
    Copilot) is detected through the heartbeat category "ai coding". An
    AI-capable editor alone does NOT assume AI was used.
  - You hands-on in the editor while an agent runs in the background = Active
    development (your work wins).
  - 2 min of AI generation followed by 40 min of debugging/testing/improving:
    the 40 min are fully counted.


2. HOW IT WAS BUILT
===================
1. Read the code first. The original app is a Tauri 2 + Vue 3 client that polls
   heartbeats from the server; it had NO tracking of its own. So the tracker is
   a new subsystem beside the existing sync path, not an upgrade.
2. Confirmed the unmodified project compiles (needed real icons), so later
   errors would be mine.
3. Built in layers. Everything except the OS calls and Tauri commands is plain
   Rust with no GUI, so it is testable directly:
     sources -> engine -> manager -> store -> summary -> commands -> Vue
4. Wrote tests with each layer, plus an end-to-end test of the 60-minute game
   example (10 planning, 15 AI, 20 debugging, 10 testing, 5 improving).
5. Tests and a live run caught real problems:
   - The OS crates SEGFAULT (not panic) when no X server exists, which would
     crash the whole app. Now guarded: they are only called in a real X11 session.
   - Planning before any editor activity would have been lost. Fixed with the
     look-back described in 1.3.
6. Added the Vue pages, docs, and ran the build and a headless smoke test.

Files added/changed:
  src-tauri/src/tracker/        model, config, registry, engine, manager, store,
                                summary, sources, sync, settings, runner,
                                commands, mod (all new)
  src-tauri/resources/app_registry.json   built-in app/AI-tool list (new)
  src/tracker/, src/views/Tracker.vue, src/components/tracker/   UI (new)
  src-tauri/src/lib.rs          module + command registration + exit hook
  src-tauri/src/session.rs      shares the heartbeat it already fetches
  src/App.vue                   "sessions" nav button and page
  src-tauri/Cargo.toml          + sysinfo, active-win-pos-rs, user-idle
  package.json                  + vitest (dev only), "test" script
  docs/PRODUCTIVE_STRUGGLE.md   fuller design notes


3. HOW TO USE IT
================
Setup:
  Prerequisites: Node 20+, pnpm 10, Rust 1.85+ (tested 1.89). On Linux also:
    libwebkit2gtk-4.1-dev libgtk-3-dev librsvg2-dev libssl-dev libxdo-dev
    libayatana-appindicator3-dev libx11-dev libxss-dev
  Then:
    git lfs pull            (real icons)
    pnpm install
    pnpm tauri dev          (run)         or   pnpm tauri build   (package)

In the app:
  1. Open the "sessions" page. Read what is collected. Tracking is OFF until
     you click "Turn on tracking".
  2. Work normally. Sessions start and stop automatically. You can Pause any time.
  3. Overview: today's totals, activity breakdown, last 7 days, time per project,
     recent sessions. Productive time is shown as an estimate with a range.
  4. Review: open a session, click a timeline block to see WHY it was classified
     that way (rule + evidence). You can:
       - mark part or all of a block as another category
       - bulk-mark all Uncertain blocks
       - undo any correction
  5. Privacy & settings: thresholds and weights, detected apps, pause/turn off,
     and "Delete all" for your data.

Data location (Linux): ~/.local/share/.hackatime/
  tracker.db, tracker_settings.json, tracker_config.json,
  app_registry.user.json (optional, yours)


4. HOW TO MODIFY IT
===================
4.1 Add an app, AI tool or build/test process (no code change)
  Create app_registry.user.json in the same folder as tracker.db. It is merged
  on top of the built-in list at launch:

  {
    "apps": [
      {"id":"helix","name":"Helix","kind":"editor","process":["hx"]}
    ],
    "ai_tools": [
      {"id":"myagent","name":"My Agent","kind":"agent_cli",
       "process":["myagent"],"min_cpu_percent":3.0}
    ],
    "tool_processes": { "test": ["mytestrunner"] }
  }

  App kinds: editor, ide, terminal, game_engine, research, browser, other.
  A broken file is ignored (the built-in list is used and a warning is shown).

4.2 Change how time is judged
  - Defaults and their rationale:     src-tauri/src/tracker/config.rs
  - Classification rules:             src-tauri/src/tracker/engine.rs
    (add a rule, then add a test for it in the same file)
  - How much each category counts:    weight() in engine.rs
  - Users can also change thresholds/weights in Privacy & settings.

4.3 Add a new category
  Touch: Category in model.rs, engine.rs, summarize() in summary.rs, and the
  types and colors in src/tracker/types.ts and format.ts.

4.4 Change the UI
  Pages are in src/components/tracker/. Chart/timeline logic is in
  src/tracker/format.ts (unit-tested).

4.5 Check your changes
  After Rust changes:      cd src-tauri && cargo test --lib && cargo check
  After frontend changes:  pnpm test && pnpm build


5. KNOWN LIMITATIONS
====================
- Windows and macOS code paths were never compiled or run.
- Linux Wayland: foreground app and idle time are unavailable. The tracker falls
  back to heartbeats/processes and shows more Uncertain time (the UI warns).
- No window titles, so a browser can't be told apart (docs vs video) -> Uncertain.
- Build/test/debug detection is by process name ("cargo test" appears as "cargo").
- No file-modification watching; editor heartbeats and git mtime stand in.
- Project attribution depends on heartbeats; otherwise "Unassigned".
- Estimates stay local: the Hackatime server cannot store classifications today.
  Syncing them would need a new server endpoint (a proposal is in
  docs/PRODUCTIVE_STRUGGLE.md; it is not an existing API).
- Existing app behaviors worth reviewing (unchanged by me): the raw heartbeat
  response (including file paths) is written to the in-app log; Sentry session
  replay and PostHog are enabled.
