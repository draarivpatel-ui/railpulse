# RailPulse

**A stopped train is a network event. RailPulse makes the consequences inspectable.**

[Open the dispatch workbench](https://aariv.xyz/railpulse/) or [watch the demo video](https://youtu.be/y8kZ_QfIi9U). Choose **Platform incident**, then **Recover spacing**. The same timetable runs through both strategies, and the interface shows the passenger wait benefit alongside the extra train delay.

RailPulse runs directly from `index.html` with no install, build step, external asset, or network request. GitHub Pages serves the same three browser scripts used by the tests.

## See it working

The first screen opens with a one-sentence problem statement, the three scenario presets, and a quick tour strip that shows the live excess passenger wait of each step before any control is touched. Every image below is a capture of this interface; none is a mock-up.

[![RailPulse first screen with the quick tour strip showing live excess wait](docs/screenshot-quick-tour.png)](docs/screenshot-quick-tour.png)

*First screen with **Recover spacing** active: excess wait moves from 0.0 s to 58.1 s after the incident and falls to 46.8 s with station holds, and the strip states the cost beside the benefit.*

[![Marey graphic timetable with the incident delay cascade](docs/screenshot-incident-cascade.png)](docs/screenshot-incident-cascade.png)

*The Marey graphic timetable under the platform incident: the stopped train holds for 15 minutes and the trains behind it queue, each colored by terminal delay.*

[![Dispatch laboratory comparing the fixed-block baseline with headway equalization](docs/screenshot-dispatch-lab.png)](docs/screenshot-dispatch-lab.png)

*The dispatch laboratory: the same incident replayed without control and with dynamic headway equalization, a per-station stability strip, and the measured strategy table beneath.*

**Judge path:** open the live workbench, press **1**, **2**, **3** in turn, then follow the link beneath the tour strip to compare five dispatch strategies in the laboratory.

## The five-second demonstration

| Preset | What to inspect |
| --- | --- |
| **1. Smooth rush** | A regular eight-minute timetable: zero excess wait and a diagnostic score of 100 |
| **2. Platform incident** | A 900-second platform stop on train `RED-CTA-05`, with delay propagating to three trains |
| **3. Recover spacing** | Station holds preserve 75% of planned arrival spacing, remove measured bunching, and show the added delay cost |

The quick tour strip beneath the presets reports the measured excess wait for all three steps (0.0 s, 58.1 s and 46.8 s) on load and highlights the step in view. It resets when you leave the showcase, so it never reports fixture figures against an imported timetable.

The showcase uses 16 trips and 33 station visits on a simplified CTA Red corridor fixture. Its verified measurements are:

| Measurement | Incident | Spacing holds |
| --- | ---: | ---: |
| Excess wait per measured headway distribution | 58.116 s | 46.809 s |
| Bunching rate | 10.101% | 0% |
| Trips with positive terminal delay | 3 | 8 |
| Sum of terminal train delay | 1,755 s | 3,840 s |
| Additional station holds | 0 s | 1,685 s |

The wait penalty falls by 19.5%, while the sum of terminal delays increases. The interface presents this tradeoff directly; the spacing strategy is an illustrative dispatch rule rather than a validated optimum.

## What the workbench does

- Draws a Marey time-distance timetable with horizontal dwell segments, matching scheduled ghost paths, a selectable time window, and a clipped plot boundary.
- Provides exact train and station inspection through pointer hover or keyboard focus. A selected train has an arrival, departure, dwell, and schedule-offset ledger.
- Computes headway distribution, coefficient of variation, bunching, service gaps, finite-distribution excess wait, station dwell overrun, and matched arrival delay.
- Imports a GTFS ZIP or a group of CSV files locally. Supports after-midnight service clocks, weekly calendars and date exceptions, direction and stop-pattern grouping, loop visits, and interpolation of untimed interior stops.
- Verifies timestamps by formatting and parsing them back through the GTFS service-day clock. Both showcase layers pass **2,112 timestamp round trips and 5,313 timetable checks**.
- Downloads a JSON dispatch report containing the measured results, active scenario, validation counts, and modeling assumptions.
- Replays five deterministic dispatch strategies over one perturbation in the dispatch laboratory, computes the headway-control and signaling-capacity metrics for each, and exports a SHA-256 checksummed audit brief in JSON, CSV, and Markdown.
- Shares the full workbench state - corridor, layer, intensity, scenario, time window, lab strategy, and perturbation - through strict `#rp=` URL bookmarks.

Seven bundled examples cover named NEC, Houston METRORail, Caltrain, and CTA corridors. Their station sequences, mileposts, and coordinates are simplified teaching fixtures. They are not agency schedules, surveyed rail geometry, or live observations. Uploaded GTFS supplies the agency's planned stop times. Imported distance axes use cumulative haversine estimates between stops because GTFS `shape_dist_traveled` has no universal unit.

## Dispatch laboratory

The laboratory replays one shared deterministic queue model - a single track, no overtaking, a signaling separation floor at every station - under five operating strategies:

| Strategy | Rule |
| --- | --- |
| Uncontrolled fixed-block baseline | Trains run as soon as the block ahead clears and bank timetable slack; early departures are permitted, so a compressed platoon stays compressed |
| Schedule-based holding | No train departs a station before its booked time; early running becomes platform dwell |
| Dynamic headway-equalization holding | Each train is held until its gap to its leader reaches the planned headway, capped per station |
| Express skip-stop recovery | A train more than 15% of a headway late skips alternating local stations, saving dwell plus the stop penalty |
| CBTC moving-block + dynamic holding | The equalization rule on a moving-block floor: shorter braking margin, less platform clearance |

Three perturbations are bundled: a 90-second door hold, a mid-route passenger surge that lengthens dwell in a time and distance window, and the 15-minute platform incident. Metrics recomputed from the produced stop times include expected wait `E[W] = (H/2)(1 + CV_H^2)` with the population coefficient of variation, excess wait above even spacing, min-headway violations against the design floor `separation + longest dwell`, bunching and gap rates, recovery time to a ±25% headway band, peak line throughput `3600 / H_min`, station holds, skipped stops, and terminal delay. The braking margin is `v^2/(2*a_b) + v*t_r`; fixed-block adds block plus train clearing, moving-block adds train plus safety bubble.

Both stringline panes show the same incident: the uncontrolled baseline beside the selected strategy, colored by terminal delay, with pass-through squares where express trips skip a station. A per-station CV strip compares baseline and selected spacing stability. The audit export carries the strategy metrics, signaling parameters, assumptions, and an unkeyed SHA-256 tamper-detection digest over a canonicalized JSON core; the digest honestly detects edits, it is not an HMAC or a signature. Paste a brief back into the page to verify it.

Under the passenger surge on the CTA Red showcase, the measured outcome is: baseline headway CV 0.247 with 9 min-headway violations and 14.3 s excess wait; headway equalization reaches CV 0.158 with zero violations and 6.0 s excess wait at the cost of 11,857 s of station holds; express skip-stop restores in-band spacing fastest at 35.7 min. Under the 15-minute platform incident, equalization cuts violations from 29 to 2, and skip-stop recovers first at 38.2 min. Every figure is deterministic and recomputed on load.

## Mathematical choices

For the finite set of measured headways `H`, the wait penalty is:

```text
excess_wait = population_variance(H) / (2 * mean(H))
```

This follows from length-weighted waiting with uniformly arriving passengers. The regression case `H = [60, 180]` has mean 120 s, population variance 3,600 s^2, and excess wait 15 s. Descriptive standard deviation and coefficient of variation use sample variance; the wait estimator uses the finite empirical distribution.

The incident simulator uses scheduled interstation running times; followers enter a shared platform only after the leader's departure plus a 45-second clearance. When spacing recovery is enabled, trains hold at the preceding station platform (extending dwell there) until downstream arrival spacing reaches 75% of scheduled headway. This models a queue in one direction, with no overtaking, passenger-demand model, platform allocation, or signaling optimization.

The diagnostic score is an explicit four-grade rubric: headway variation, bunching, matched punctuality, and positive dwell overrun. It is a teaching aid, not an agency-certified performance measure. Scheduled-only views do not represent observed reliability.

## Archive and timetable integrity

The dependency-free ZIP reader supports stored and raw DEFLATE entries, including streaming data descriptors. Its built-in decoder handles stored, fixed-Huffman, and dynamic-Huffman DEFLATE blocks without relying on `DecompressionStream`. It validates central and local header bounds, filenames, output lengths, CRC32, and text decoding. It rejects encrypted entries, unsupported codecs, split archives, ZIP64, duplicate feed basenames, archives above 128 MiB compressed or expanded, and archives above 1,024 entries.

Malformed CSV quotes, duplicate headers, duplicate GTFS entity ids, unknown stops, invalid coordinates, decreasing times, and missing endpoint timestamps are diagnosed. Unusable trips produce warnings. Calendar exclusions remain excluded, even when a date has no usable service.

## Demo and proof assets

- **Live workbench:** <https://aariv.xyz/railpulse/>
- **Demo video:** <https://youtu.be/y8kZ_QfIi9U> (also preserved in `video/VIDEO_URL.txt`)
- **Screenshots and social preview:** `docs/screenshot-*.png` and the 1200x630 `docs/og-preview.png`, captured from the interface in a headless Chromium session
- **Submission copy:** [DEVPOST_SUBMISSION.md](DEVPOST_SUBMISSION.md), with [DEVPOST_UPGRADE.md](DEVPOST_UPGRADE.md) retained as the longer evidence narrative
- **In-product proof:** the verification badge reports 2,112 timestamp round trips, the dispatch laboratory runs 18 deterministic self-tests, and audit exports carry a SHA-256 tamper-detection digest
- **Reproducible proof:** `node --test tests/` exercises the parser, archive hardening, transit math, DOM bindings, dispatch strategies, accessibility regressions, and export digests without a network

## Run and verify

Open `index.html` directly, or publish this directory on GitHub Pages. All application assets use relative paths, so `https://aariv.xyz/railpulse/` needs no routing configuration.

On Node 22 or newer:

```sh
node --test tests/
```

Verified on Node v26.8.1:

```text
 tests 402
 suites 0
 pass 402
 fail 0
 cancelled 0
 skipped 0
 todo 0
```

There are **88 engine and import tests**, **99 adversarial hardening tests**, **20 DOM runtime tests**, **170 dispatch-laboratory tests**, **19 dispatch-lab DOM tests**, and **6 print-accessibility tests**. The hardening suite attacks the GTFS reader with forged ZIP structures (split markers, ZIP64 sentinels, entry-count lies, encrypted members, CRC corruption, non-UTF-8 names), hostile CSV text, overnight service-day times past `25:00:00`, prototype-pollution keys, and stale-upload races. It also asserts the transit math directly: sample-sigma headway CV, population-variance excess wait, monotone stringlines on every corridor, follower separation and dwell invariants under the cascade model, formula-safe CSV export cells, and the exported SHA-256 report digest. The DOM fixture evaluates the actual browser scripts against the actual markup, drives control events, checks startup timing, validates inert imported labels and upload cancellation, and exercises all seven corridors across five time windows at a 320-pixel viewport. It checks finite SVG coordinates and accessibility bindings. It does not replace visual inspection in a browser.

Syntax checks:

```sh
for file in app.js engine.js dispatch-lab.js corridors.js tests/*.js; do node --check "$file" || exit 1; done
```

All eleven JavaScript files passed. Tests generate ZIP bytes and feed fixtures in memory; no downloaded feed, runtime dependency, cache, or temporary artifact is required.

## Engine API

```js
const corridors = require("./corridors.js");
const E = require("./engine.js");
const corridor = corridors.find(c => c.id === "cta-red");
const service = E.buildSyntheticService(corridor, {
  startSec: 7 * 3600,
  endSec: 9 * 3600
});
const run = E.simulateCascade(service, { regulate: true });
const report = E.buildReport(E.withObserved(service, run.observedTrips));
console.log(report.headways.excessWaitSec, run.totalTerminalDelaySec);
```

`parseGtfs({ files, date: "YYYYMMDD" })` returns a promise of directional services and import warnings. `applyRealtime(service, updates)` accepts per-stop absolute times or delay seconds and propagates delay consistently into later stops. This is a structured update API; the page does not fetch a realtime endpoint or decode GTFS-RT protobuf.

## Keyboard and layout

- **1**, **2**, **3** select showcase scenarios when a text field or selector is not focused.
- **Tab** reaches controls, chart inspections, table toggles, and the train ledger.
- **Escape** closes the current tooltip.
- The timetable keeps legible vector coordinates and scrolls horizontally on small screens. Supporting analytics are collected behind a disclosure, with table alternatives and a dark-desk theme.

## AI assistance disclosure

RailPulse was developed with AI coding assistance for implementation, test hardening, documentation, and demo scripting. The entrant reviewed and verified the work. The application itself uses no AI model at runtime: every GTFS parse, cascade simulation, dispatch strategy, measurement, and export is deterministic local JavaScript.

## Files

| File | Purpose |
| --- | --- |
| `engine.js` | GTFS CSV/ZIP parsing, clocks, simulation, reports, and validation |
| `dispatch-lab.js` | Strategy simulator, signaling physics, wait metrics, audit exports, `#rp=` codec, self-tests |
| `corridors.js` | Seven simplified synthetic corridor fixtures |
| `app.js` | SVG rendering, inspections, presets, import handling, lab views, and report downloads |
| `index.html`, `style.css` | Accessible dispatch workspace and responsive palettes |
| `docs/` | 1200x630 social preview and README screenshots captured from the interface |
| `tests/railpulse.test.js` | 88 numerical, parser, archive, and integration tests |
| `tests/hardening.test.js` | 99 adversarial parser, math-invariant, export, and race tests |
| `tests/dispatch.test.js` | 170 physics, strategy, metric, audit, bookmark, and self-test checks |
| `tests/dom-fixture.js` | shared deterministic DOM harness (not a test file) |
| `tests/ui.test.js` | 20 DOM runtime, interaction and shipped-asset tests |
| `tests/lab-ui.test.js` | 19 dispatch-lab DOM tests |
| `tests/print-accessibility.test.js` | 6 print and accessibility regression tests |
| `DEVPOST_SUBMISSION.md` | Concise Devpost-ready submission copy and proof links |
| `DEVPOST_UPGRADE.md` | Submission copy with measured evidence |
| `video/VIDEO_URL.txt` | Canonical demo-video link |

MIT. See [LICENSE](LICENSE).
