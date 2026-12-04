# RailPulse Devpost Submission

## Links

- Live demo: <https://aariv.xyz/railpulse/>
- Source code: <https://github.com/draarivpatel-ui/railpulse>
- Demo video: <https://youtu.be/y8kZ_QfIi9U>

## Inspiration

A timetable can look regular while one platform incident turns evenly spaced trains into a queue. RailPulse makes that chain reaction visible. It lets a judge stop one train, watch delay propagate down the line, and compare a spacing-recovery rule without installing software or trusting a remote service.

## What it does

RailPulse is an offline dispatch workbench for GTFS static timetables and reproducible corridor scenarios. Three presets establish a smooth baseline, introduce a 900-second platform incident, and apply station holds to restore spacing. A quick tour strip beneath the presets shows the measured excess passenger wait of each step (0.0 s, 58.1 s and 46.8 s) on load, so the cost and benefit of spacing holds are visible before any control is touched. The centerpiece is a Marey time-distance diagram with scheduled ghost paths, observed or simulated train paths, platform dwell segments, keyboard inspection, and exact station ledgers.

The workbench computes headway distribution, coefficient of variation, bunching, service gaps, finite-distribution excess passenger wait, dwell overrun, and matched arrival delay. Judges can upload a GTFS ZIP or loose CSV files; parsing, ZIP decompression, validation, simulation, rendering, and export all run locally in the browser.

A dispatch laboratory replays five deterministic operating strategies over three perturbations. It compares expected wait, excess wait, minimum-headway violations, recovery time, peak throughput, station holds, skipped stops, and terminal delay under explicit fixed-block and moving-block signaling assumptions. Audit briefs export as JSON, CSV, or Markdown with a SHA-256 tamper-detection digest, and strict `#rp=` bookmarks reproduce the full workbench state.

## How we built it

The project is plain HTML, CSS, and JavaScript with zero runtime dependencies. Shared engine modules run unchanged in the browser and in Node tests. The importer reads quoted CSV, validates ZIP structure and CRC32, decodes stored and raw DEFLATE entries, resolves service calendars, handles after-midnight GTFS times, and reports unusable trips instead of silently correcting them.

The cascade model preserves scheduled running time and shared-platform separation. The spacing-recovery rule holds trains at stations until downstream arrival spacing reaches 75% of planned headway. The wait estimator is explicit: population variance divided by twice mean headway. SVG rendering keeps the diagram vector based, keyboard reachable, and resolution independent.

## Challenges

Static GTFS describes planned service rather than observed reliability, so the interface keeps scheduled, imported, and simulated layers distinct. Correctness required careful handling of service days past midnight, calendar exceptions, duplicate identifiers, loop visits, untimed interior stops, corrupt archives, formula-safe CSV export, and uploads that finish after a reset.

The dispatch laboratory also needed honest signaling tradeoffs rather than a single declared winner. A rule can reduce passenger wait and bunching while adding terminal train delay or station holds; RailPulse shows both sides of that tradeoff.

## Accomplishments

- The showcase incident produces a measured 58.116-second excess-wait penalty. Spacing holds reduce it to 46.809 seconds and remove measured bunching, while terminal train delay rises from 1,755 to 3,840 seconds. The cost is displayed beside the benefit.
- Under the passenger surge, headway equalization cuts minimum-headway violations from 9 to 0 and excess wait from 14.3 to 6.0 seconds at the cost of 11,857 seconds of station holds.
- Under the 15-minute incident, equalization cuts violations from 29 to 2; express skip-stop restores in-band spacing first at 38.2 minutes while skipping 9 station calls.
- The verification badge reports 2,112 timestamp round trips and 5,313 timetable checks across the scheduled and simulated showcase layers.
- The repository documents 402 passing Node tests across parser, hardening, transit-math, DOM, dispatch-laboratory, accessibility, and export-digest coverage.
- The application makes no network request and has no runtime dependency, build step, backend, or external asset.

## Verification

Run `node --test tests/` on Node 22 or newer. The README records the reproduced result: 402 tests passed, 0 failed, and 0 skipped on Node v26.8.1. The dispatch laboratory also exposes 18 in-page deterministic self-tests, including SHA-256 known answers, wait-formula regression cases, no-overtake invariants, CSV escaping, and tamper detection.

## AI assistance disclosure

RailPulse was developed with AI coding assistance for implementation, test hardening, documentation, and demo scripting. The entrant reviewed and verified the work. The application itself uses no AI model at runtime: every GTFS parse, cascade simulation, dispatch strategy, measurement, and export is deterministic local JavaScript.

## What's next

Add explicit platform assignments, multiple directions, overtaking constraints, and passenger-demand weights. Extend the structured per-stop update API with a user-configured GTFS-RT adapter, and compare real agency feed revisions without a backend.
