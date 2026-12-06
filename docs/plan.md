# signal lab plan

an interactive, synthetic radar-like sensor and tracking sandbox. users watch moving targets, see noisy or missing measurements, and compare raw detections with estimated trajectories. the simulation and the tracking run in C++20, compiled to WebAssembly for the browser and natively for tests and benchmarks, with no server. it is planned for `signal.eigenomar.com`.

nothing is built yet. this plan holds the bootstrap (B3), the MVP (M12–M16) phase 2 (L20–L24 and L32), the adoption of the ecosystem's standards (DOC9, SCM9, MIG9), and the shared decisions they rely on. the signal lab is the second of three C++ labs, after `pathfinding_playground` and before `gravity_engine`, each in its own repository. it reuses the pathfinding playground's bootstrap approach, not its code. work across the three, such as their release order or a library they might later share, is coordinated in the ecosystem, not planned here.

## how this plan works

- **tickets.** every ticket has an id, a lane prefix and a number, never reused or renumbered. a split ticket keeps its number and adds a letter (M2a, M2b). each ticket has a stable anchor, its id in lowercase (`#m1`), above its heading, which doesn't change when the heading does.
- **lanes.**

  | prefix | lane |
  | --- | --- |
  | B | the bootstrap: native, WebAssembly and web builds, CI and the deploy |
  | M | the MVP, released at `signal.eigenomar.com` |
  | L | phase 2: later work, after the MVP's release |
  | DOC | the lab's documents: vision, architecture, design, testing strategy, and verification and validation |
  | SCM | source control and delivery: CI, branching, protection, releases and versioning |
  | MIG | the backlog moves into GitHub issues: the cutover to GitHub as its home |

- **each ticket** says what to do, what it needs, and when it is done. its "done when" is its acceptance criteria. a need is a hard need: the ticket starts once it is done. a ticket in another repository is named with that repository, as `pathfinding_playground` B1.
- **size** is the index's column, on the ecosystem's scale, the same value as the ticket's issue's `Size` in the ecosystem's GitHub Project: xxs takes minutes, xs under an hour, s an hour or two, m about a session, l two or three, xl four to six and xxl more. tbd means an open decision or work not yet planned decides it. a change to one is made to the other in the same session.
- **issues.** every open ticket gets one GitHub issue in this repository. the issue's title starts with the ticket's id, and its body links the ticket's anchor here without copying it. the ticket holds the scope and history, and the issue holds status, priority and blockers.
- **shared decisions** bind this lab and other repositories. this plan states each outcome it relies on in one line and cites the decision by its id. a change to one is made in the decision first.
- **adding work.** new work goes here as a ticket in a lane. this repository is public, so confidential work never goes in this file. the ecosystem's shared rules, which `CLAUDE.md` imports, say where it goes.
- **when work ships,** update the ticket's status in the index, add a result with the commit to the ticket, and add a line to the [log](#log).

## shared decisions

the three C++ labs share their constraints, stack, architecture and definition of done as shared decision SD3, which makes no shared package mandatory. the outcomes this lab relies on:

- **its own app:** it works on its own at its own URL, with no account, login, payment or database, and needs no backend, external API, uploaded data or real-time third-party service.
- **usable at once:** the default experience starts with sample scenarios and sensible parameters.
- **controls:** play, pause, reset, and step wherever stepping is meaningful.
- **seeds:** anything random takes a reproducible seed, and a preset gives the same outcome for the same configuration.
- **honest models:** educational approximations are clearly told apart from validated models; this lab is a teaching simulation.
- **access:** controls work by keyboard and the layout is responsive; the visualization may favor desktop, with a working mobile fallback.
- **motion:** reduced-motion preferences are honored for nonessential animation, and nothing flashes excessively or animates without a way to pause it.
- **privacy:** no analytics or tracking by default; only optional preferences are kept, locally.
- **identity:** the three labs look consistent, without a shared frontend package before one is needed.
- **footer:** the ecosystem's button to `https://eigenomar.com`, labelled `eigenomar.com`, a plain link in the app's own button style, opening in a new tab here, since leaving would lose a configured scene.
- **C++20:** the engine is C++20; C++23 features wait until the pinned compiler and Emscripten are shown to support them.
- **separation:** the engine is separate from rendering, browser events and framework code; simulation and filter state stay in C++, and TypeScript does the controls, state coordination and drawing.
- **the boundary:** a small, documented interface to JavaScript, through Embind at first, transferring batched state rather than one call per target or detection.
- **two builds:** one engine source compiles to a native build and a WebAssembly build.
- **C++ habits:** RAII, clear ownership, `const` correctness, explicit types, `std::span` and standard containers, without premature templates or allocations in frame-critical paths.
- **steps:** the simulation advances in fixed steps, decoupled from the visual frame rate.
- **limits:** inputs are bounded and invalid parameters handled, so no scenario can freeze the tab.
- **threads:** single-threaded at first, with a standard Web Worker for long computation if needed; C++ pthreads aren't a baseline.
- **metrics:** performance is measurable, here as execution time, simulation steps and estimation error against the synthetic ground truth.
- **portability:** it builds, runs and tests on Windows and Linux.
- **the stack:** CMake, Emscripten and GoogleTest with CTest for the engine; React, TypeScript and Vite with Canvas 2D for the app, WebGL2 only if profiling justifies it, tested with Vitest and Playwright; clang-format, clang-tidy, compiler warnings and sanitizers in native CI; GitHub Actions for CI and deploys; Cloudflare Workers static assets on its own subdomain for hosting.
- **dependencies:** few and pinned, through one dependency-management method chosen when implementation starts, such as CMake's `FetchContent` at pinned revisions. Eigen is used for the tracker's matrix operations if it meaningfully simplifies the tracker, and no heavyweight framework otherwise.
- **the architecture:** a React and TypeScript UI, over a typed Wasm adapter (input validation and conversion, batched snapshots or events, the module's lifecycle and errors), over a WebAssembly module of the C++20 engine, which a native test and benchmark executable also builds.
- **the layout:** the suggested one, with `cpp/` (include, src, bindings, tests), `web/`, `benchmarks/`, `docs/`, `CMakeLists.txt`, `CMakePresets.json`, `wrangler.jsonc` and `.github/workflows/` beside `CLAUDE.md`, `project.yaml`, `README.md`, `LICENSE` and `.gitattributes`.
- **no shared library yet:** common code is extracted only once at least two labs need it.
- **done:** each public release meets SD3's definition of done, which [M16](#m16)'s done-when cites.

every app under eigenomar.com shows the same tab icon, eigenomar.com's lambda with its two colors swapped, a light-blue tile and a near-black lambda: shared decision SD5. [B3](#b3)'s shell takes it, so the lab is never deployed without it.

## index

| ticket | title | size | needs | status |
| --- | --- | --- | --- | --- |
| [B3](#b3) | bootstrap: native, WebAssembly and web, built and deployed from GitHub Actions | l | none | todo |
| [M12](#m12) | simulation clock, target dynamics and seeded sensor model | m | B3 | todo |
| [M13](#m13) | single-target Kalman filter, with tests, uncertainty and diagnostics | m | M12 | todo |
| [M14](#m14) | multi-target extension and simple association | m | M13 | todo |
| [M15](#m15) | scene, tracks and plots UI, presets and parameter explanations | l | M14 | todo |
| [M16](#m16) | release: validation, performance measurements, deployment and README | m | M15 | todo |
| [L20](#l20) | synthetic range-Doppler signals and an FFT visualization | l | M16 | todo |
| [L21](#l21) | detection pipeline with thresholding or CFAR, feeding the tracker | m | L20 | todo |
| [L22](#l22) | extended or unscented Kalman filtering for nonlinear sensors | m | M16 | todo |
| [L23](#l23) | more capable association and multi-object tracking | tbd | M16 | todo |
| [L24](#l24) | controlled benchmarks: accuracy, clutter resilience and computational cost | m | M16 | todo |
| [L32](#l32) | the lessons behind the lab's C++ | s | M16, `modern_cpp_course` S7 | todo |
| [DOC9](#doc9) | the lab's documents | tbd | `meta-eigenomar` ST1 | todo |
| [SCM9](#scm9) | the ecosystem's SCM strategy | tbd | `meta-eigenomar` ST2 | todo |
| [MIG9](#mig9) | the backlog moves into GitHub issues | xs | `meta-eigenomar` ST3 | todo |

## bootstrap

the builds, checks and deploy every later ticket uses, set up once in this repository. the pathfinding playground's bootstrap, `pathfinding_playground` B1, works out the approach for all three labs: this ticket reuses that approach and the lessons in its result, not its code, so nothing here depends on that repository.

<a id="b3"></a>

### B3 · bootstrap: native, WebAssembly and web, built and deployed from GitHub Actions

- **do:** the checklist below, following `pathfinding_playground` B1's approach. this ticket adds the repository's first code, its CI and its deploy.
  - **portability:** `CMakePresets.json` has native presets for Windows (MSVC or clang-cl) and Linux (GCC or Clang), and a WebAssembly preset through Emscripten. Emscripten comes from `emsdk`, which runs on Windows natively. no build step exists only as a `.sh` or `.ps1` script, and nothing needs WSL. CI runs the native tests, with sanitizers, and the WebAssembly build on `ubuntu-latest`.
  - **delivery:** Cloudflare Workers serve the static assets on `signal.eigenomar.com`. GitHub Actions builds the WebAssembly module and deploys the result, since Cloudflare's own build doesn't run Emscripten, on every merge to `main`.
- **needs:** nothing in this repository. it comes after `pathfinding_playground` B1, whose approach it reuses: a planning dependency, so its issue lists that ticket's issue as a `planning:` line under related work, not as a blocker.
- **done when:**
  - [ ] a minimal C++20 library builds with CMake, with native tests and one benchmark target.
  - [ ] that library compiles with Emscripten, and TypeScript calls a simple function it exports.
  - [ ] a stable typed adapter handles Wasm initialization, errors and data transfer.
  - [ ] linting and formatting, native sanitizers and CI checks are configured.
  - [ ] CI runs on every push and on every pull request to `main`, and its jobs are `main`'s required checks, added on 2026-12-06 at the owner's request: `main` accepts outside changes only through a pull request, so its checks must run the tests.
  - [ ] it builds natively on Windows and in CI on Linux, with Emscripten from `emsdk` on both, and the native tests pass on Windows started from `c:\` as well as from `C:\`.
  - [ ] a minimal Vite and React shell has a canvas, basic controls and an about/source panel.
  - [ ] the shell's tab shows the ecosystem's icon (shared decision SD5), served from the app's own assets, in a light and a dark browser theme.
  - [ ] a production static deployment on Cloudflare, built and deployed from GitHub Actions, answers at `signal.eigenomar.com`.
  - [ ] the README lists what to install on each platform: the compiler, CMake, `emsdk` and Node. `CLAUDE.md`'s commands section lists the setup, build, test and run commands, each working on Windows and Linux.
  - [ ] in the same change as the deploy, `project.yaml`'s `delivery` says `ci: github-actions`, `deployment: cloudflare` and `deploys_on: merge`, its `links.deployment` is `https://signal.eigenomar.com`, and `CLAUDE.md`'s delivery section says what CI runs and that every merge to `main` deploys. the ecosystem's validator passes.
  - [ ] the result records where this bootstrap differs from `pathfinding_playground` B1's approach, and why, for the ecosystem's conventions on native builds.

## MVP

stage 2 of the labs' workflow: one polished, bounded release at `signal.eigenomar.com`. the simulation, the filter and their tests come before the interface, so M12–M14 come before M15. the MVP's acceptance criteria are spread over M12–M16's done-whens, each in the ticket that delivers it, and M16 releases the MVP once they all hold.

**scope:**

- 2D scene containing simulated moving targets with configurable position and velocity.
- configurable sensor update rate, detection probability, position noise, and false-alarm/clutter level.
- toggles for ground-truth trajectories, sensor detections, and estimated tracks.
- implement a **constant-velocity linear Kalman filter** for a target with state `[x, y, vx, vy]` and measurements `[x, y]`.
- display covariance as uncertainty ellipses, plus measurement and estimation error plots.
- introduce simple, explicitly documented **nearest-neighbor measurement association** for multiple targets; optionally begin with a single-target tutorial preset to keep behavior understandable.
- simulation presets (clean measurements, heavy noise, missed detections, crossing targets) and deterministic random seeds.
- controls: play, pause, step, reset, update frequency, process noise, and measurement noise.

**model boundaries and constraints:**

- this is a **teaching simulation**, not a validated radar product or implementation of operational tracking software.
- first simulate detections directly from ground-truth positions with noise; do **not** claim that these are detections reconstructed from electromagnetic returns.
- define units explicitly (for example meters and seconds), including sampling time `dt` and noise/covariance units.
- use a well-defined motion model, observation model, process covariance `Q`, and measurement covariance `R`.
- handle missed measurements through prediction-only steps; clearly show track creation/deletion or simplify the MVP to known tracks.
- when using nearest-neighbor association, document identity swaps and ambiguity during crossing. do not imply guaranteed tracking correctness.
- use numerically careful matrix operations (for example the Joseph covariance update form when needed) and test covariance symmetry and stability.
- avoid presenting arbitrary metrics as objective sensor accuracy. expose clearly defined error measures against available synthetic ground truth.
- scope all data generation to the browser; no real-world sensing input or upload is needed for the MVP.

**proposed C++ modules:**

```text
target dynamics / world simulation
sensor measurement generator
seeded stochastic noise + clutter
detection and association model
constant-velocity Kalman filter
track state and uncertainty
error metrics / snapshots
```

<a id="m12"></a>

### M12 · simulation clock, target dynamics and seeded sensor model

- **do:** the simulation clock, advancing in fixed steps of a sampling time `dt` and decoupled from any frame rate; the 2D world of moving targets, each with a configurable position and velocity under the constant-velocity motion model; and the sensor measurement generator, which makes detections directly from the ground-truth positions, with seeded position noise, a detection probability, a false-alarm/clutter level and a configurable update rate. every parameter has an explicit unit, such as meters and seconds.
- **needs:** B3.
- **done when:**
  - with zero noise, a detection probability of 1 and no clutter, a target's measurements follow its straight-line ground truth exactly, and a test checks it.
  - the same seed and configuration produce identical measurements, clutter included, and a test checks it.
  - over a long seeded run, the share of missed detections, the spread of the position noise and the amount of clutter match their configured values within a tolerance the test states.
  - each parameter's unit is documented in the engine's interface, and an invalid value, such as a negative noise, a probability outside 0 to 1, a `dt` that isn't positive, or a target count over its cap, is rejected with an error.

<a id="m13"></a>

### M13 · single-target Kalman filter, with tests, uncertainty and diagnostics

- **do:** the constant-velocity linear Kalman filter for one target, with state `[x, y, vx, vy]` and measurements `[x, y]`, its motion and observation models, and its process covariance `Q` and measurement covariance `R`, all in M12's units. a missed measurement runs a prediction-only step. the covariance update is numerically careful, using the Joseph form where needed. the track's state and uncertainty, with the uncertainty ellipse its covariance gives, and clearly defined error measures against the synthetic ground truth. whether Eigen meaningfully simplifies the matrix operations is decided here, under shared decision SD3.
- **needs:** M12.
- **done when:**
  - prediction and update match independently computed reference cases within a tolerance the test states.
  - over long runs under reasonable parameters, the covariance stays symmetric and positive semi-definite and the state stays finite, and tests check it.
  - a missed measurement makes the covariance grow, and a larger measurement noise gives a larger steady-state uncertainty and error, and tests check both.
  - the uncertainty ellipse of a known covariance has the expected axes and orientation, and a test checks it.
  - each error measure is defined in the engine's documentation and tested on a known case.
  - the result records whether Eigen is used, and why.

<a id="m14"></a>

### M14 · multi-target extension and simple association

- **do:** several targets, each with its track, and the simple, explicitly documented nearest-neighbor association of measurements to tracks. tracks are created and deleted visibly, or the MVP is simplified to known tracks, and the result records which. each step's association records where it was ambiguous and where an identity swapped, so nothing is hidden. each step yields a rendering-neutral snapshot: ground truth, detections, tracks with their covariance, associations with their ambiguities, and the error measures.
- **needs:** M13.
- **done when:**
  - with several targets and clutter, the same seed and configuration produce identical measurements, associations and tracks, and a test checks it.
  - well-separated targets under moderate noise each keep their own track, and a test checks it.
  - on a crossing-targets scenario, the snapshots mark the ambiguous steps and any identity swap, and a test checks it.
  - the rules for creating and deleting tracks are documented and tested, or the known-track simplification is documented.

<a id="m15"></a>

### M15 · scene, tracks and plots UI, presets and parameter explanations

- **do:** the MVP's scope in the app, on B3's shell: the 2D scene, with toggles for the ground-truth trajectories, the sensor detections and the estimated tracks; the covariance as uncertainty ellipses; the measurement and estimation error plots; the presets, clean measurements, heavy noise, missed detections and crossing targets, each with its seed, and optionally a single-target tutorial preset; the controls, play, pause, step, reset, update frequency, process noise and measurement noise, beside the sensor's and targets' parameters; and an explanation of each parameter, with its unit. the engine's Embind interface hands the app M14's snapshots in batches, through B3's typed adapter.
- **needs:** M14.
- **done when:**
  - each preset loads with its seed, play, pause, step and reset work on it, and reset returns it to its starting state.
  - the toggles show and hide the ground truth, the detections and the tracks, each drawn so the three are told apart.
  - raising the measurement noise or lowering the detection probability visibly widens the uncertainty ellipses and raises the error plots.
  - where association is ambiguous, as on the crossing-targets preset, the app marks it at that step and explains it, and identity swaps are shown, not hidden.
  - every parameter's control shows its unit and explanation, and accepts only values within its bounds.
  - snapshots cross the Wasm boundary in batches, never one call per target or detection, the native and WebAssembly builds pass the same correctness fixtures, and invalid input comes back through the adapter as a typed error, not a crash.
  - the footer's `eigenomar.com` button opens `https://eigenomar.com` in a new tab, so a configured scene survives.

<a id="m16"></a>

### M16 · release: validation, performance measurements, deployment and README

- **do:** the MVP's validation on the deployed build, its performance measurements, an accessibility pass, the app's tests, the MVP's deployment at `signal.eigenomar.com` through B3's pipeline, and the README.
- **needs:** M15.
- **done when:**
  - shared decision SD3's definition of done for each public release holds for everything this repository delivers. its items that other repositories deliver once the demo is live, the site's software entry among them, follow this ticket.
  - the deployed demo, the public README and the source link work without a backend.
  - the deployed demo stays interactive at a documented default target count, between 5 and 20 as suggested, with the target count and every other input capped.
  - the engine's step time is measured natively and in WebAssembly, apart from Canvas drawing, and every performance figure the README gives names the hardware, browser and conditions it was measured under.
  - the README, or a document it links, states the units, the motion and observation models, `Q` and `R`, the assumptions and limitations, how ground truth, detections and estimates differ, and that this is a teaching simulation, not a validated radar product or operational tracking software.
  - every control works by keyboard, the layout has a working mobile fallback, and a reduced-motion preference stops nonessential animation.
  - Vitest covers the app's logic and a Playwright smoke test the deployed build, both in CI.
  - M12–M15's done-whens hold on the deployed build.

## phase 2

not MVP. it starts once the MVP is released ([M16](#m16)): the MVP begins with documented synthetic detections and tracking, and signal processing comes here, later. each ticket uses the MVP's simulation, tracker, snapshots and error measures where it can.

<a id="l20"></a>

### L20 · synthetic range-Doppler signals and an FFT visualization

- **do:** synthetic **range-Doppler** or 1D/2D signal generation and an FFT visualization.
- **needs:** M16.
- **done when:** the same seed generates the same signal, a target at a known range and velocity peaks where expected in the spectrum, and tests check both. the app shows the spectrum and says the signal is synthetic.

<a id="l21"></a>

### L21 · detection pipeline with thresholding or CFAR, feeding the tracker

- **do:** a documented detection pipeline with thresholding or **CFAR** on L20's signals, and its detections connected to the tracking stage.
- **needs:** L20.
- **done when:** tests check that the detector finds a target at its known cell and that its false-alarm rate on noise alone is within a tolerance the test states. its detections feed the MVP's tracker, and the app documents the pipeline and its parameters.

<a id="l22"></a>

### L22 · extended or unscented Kalman filtering for nonlinear sensors

- **do:** extended or unscented Kalman filtering for nonlinear sensors.
- **needs:** M16.
- **done when:** on a nonlinear sensor model, the filter matches reference cases within a stated tolerance and its covariance stays symmetric and positive semi-definite, and tests check both. the app runs it beside the linear filter on the same seed and explains the difference.

<a id="l23"></a>

### L23 · more capable association and multi-object tracking

- **do:** more capable track association and multi-object tracking methods than nearest-neighbor.
- **needs:** M16.
- **done when:** each method runs beside nearest-neighbor on the crossing-targets scenario with the same seed, tests compare their identity swaps and errors against the ground truth, and the app shows the comparison and states each method's assumptions and limits.

<a id="l24"></a>

### L24 · controlled benchmarks: accuracy, clutter resilience and computational cost

- **do:** controlled benchmarks of accuracy, clutter resilience, and computational cost.
- **needs:** M16.
- **done when:** the benchmarks run from the repository with fixed seeds and documented conditions, measure the error against the ground truth across clutter levels and the engine's step time natively and in WebAssembly, and their published results name the hardware, browser and conditions, without presenting them as objective sensor accuracy.

<a id="l32"></a>

### L32 · the lessons behind the lab's C++

- **do:** link the lessons of the modern C++ course at `cpp.eigenomar.com` that explain the C++ this lab's engine is built with, such as RAII and ownership, `const` correctness and `std::span`, from the README and the app's about panel. pick a short list from the engine as released, each lesson with a line on where the lab uses it, and link each by its stable address, `https://cpp.eigenomar.com/lesson/<id>/`, which `modern_cpp_course` S7 adds. the course links back to the lab from those lessons in its own ticket, `modern_cpp_course` S8, which reads this ticket's result for the list.
- **needs:** M16, and the course's stable lesson addresses, `modern_cpp_course` S7.
- **done when:** the README and the about panel list the same lessons, each with its line, and each link opens its lesson at `cpp.eigenomar.com`. the result lists the lessons' ids. the app's checks pass, and CI passes on `main`.
- **out of scope:** teaching C++ in the lab beyond its one-line notes.

## ecosystem standards

the ecosystem's contract, in `meta-eigenomar`, is adding two standards that every repository adopts: the documents each one keeps, and how each one manages its source and delivers it. DOC9 and SCM9 adopt them here, each once its standard is designed. until then, their issues stay in the backlog. neither needs B3, and B3 needs neither.

a third standard, `meta-eigenomar` ST3, makes GitHub's issues the home of every repository's backlog, and its decisions were made on 2026-11-27. MIG9 moves this plan's tickets there, once ST3 is built.

<a id="doc9"></a>

### DOC9 · the lab's documents

- **do:** write this lab's product vision, architecture, design, testing strategy, and verification and validation (V&V) documents, in the shape the ecosystem's document standard sets. where a file or section already covers one, name it rather than copy it. today the vision is this plan's opening, the architecture and the stack are shared decision SD3's outcomes under [shared decisions](#shared-decisions), the MVP's scope and constraints are under [MVP](#mvp), and [M16](#m16)'s done-when holds the release's checks. `CLAUDE.md` asks B3 to record the layout in `docs/architecture.md` or `CLAUDE.md`, so whichever lands second gives that document its place among the five. written before B3, the documents describe the planned lab, and B3 and the MVP keep them true.
- **needs:** the ecosystem's document standard (`meta-eigenomar` ST1).
- **done when:** each of the five documents exists, or names the file or section that holds it, and follows the standard's outline. `project.yaml` names them under the standard's keys, and the ecosystem's validator passes. nothing in them is confidential, since this repository is public.

<a id="scm9"></a>

### SCM9 · the ecosystem's SCM strategy

- **do:** adopt the ecosystem's SCM strategy through its adoption checklist: CI, branching, protection of `main`, versioning and releases, the health report and dependency updates. [B3](#b3) plans CI on GitHub Actions and a deploy on every merge to `main`. if the strategy is ready before B3 starts, B3 follows it and this ticket checks the rest. otherwise this ticket brings B3's workflows in line.
- **needs:** the ecosystem's SCM strategy (`meta-eigenomar` ST2).
- **done when:** every item on the checklist is applied here, or recorded here as an exception the strategy allows, with its reason. `project.yaml`'s `delivery` and `CLAUDE.md` say what runs, any workflow passes on `main`, and the ecosystem's validator passes.

<a id="mig9"></a>

### MIG9 · the backlog moves into GitHub issues

- **do:** move this plan's planning to GitHub all at once, following the cutover steps of the ecosystem's standard `meta-eigenomar` ST3. each open ticket's content moves into its issue's body, keeping its id and its issue's `<id>: <title>`. ideas not yet tickets become draft items in the Project with status `idea`, hard needs are blocked-by links, and size, status and priority live only in the Project. done, dropped and moved tickets stay here as a frozen archive, and each open ticket's anchor stays, linking its issue. the [shared decisions](#shared-decisions) and the MVP's constraints stay as files, or move into the documents DOC9 writes.
- **needs:** GitHub as the home of the backlog (`meta-eigenomar` ST3), which includes the ecosystem's own cutover first and the backlog's backup. DOC9 is a planning need: the plan's direction moves into the vision before this plan retires.
- **done when:** every open ticket's content is in its issue, and this file holds only the archive and the anchors. `project.yaml`'s `documents.plan` is `null` and `planning.source` names GitHub, the ecosystem's validator passes, nothing confidential is in any issue, since this repository is public, and the owner approved the cutover. bringing tickets up to the ecosystem's ticket standard (`meta-eigenomar` ST4) isn't part of it: each ticket follows it when it is picked up.

## log

- 2026-12-06 · B3 · added a done-when line, at the owner's request: CI runs on every push and on every pull request to `main`, and its jobs are `main`'s required checks, since `main` accepts outside changes only through a pull request. B3's size is unchanged.
- 2026-12-06 · plan · added L32, from the owner's idea: "links between the modern C++ labs (`pathfinding_playground`, `signal_lab`, `gravity_engine`) and `modern_cpp_course`: a lesson can point to a lab that applies it, and a lab's documentation to the lessons behind its C++." it links the lessons behind the engine's C++ once the MVP is released, by the course's stable lesson addresses (`modern_cpp_course` S7), and the course links back from them (`modern_cpp_course` S8). it needs M16 and S7, so its issue, #15, waits as `blocked`.
- 2026-11-27 · plan · added MIG9, in a new lane, at the owner's request: this repository's cutover to GitHub as the home of its backlog, the ecosystem's standard `meta-eigenomar` ST3, whose decisions were made that day. it needs ST3, so its issue waits as `blocked`.
- 2026-11-26 · plan · renamed, since the ecosystem's lanes are numbered across its repositories: B3 from `B1`, M12–M16 from `M1`–`M5`, L20–L24 from `L1`–`L5`, DOC9 from `DOC1` and SCM9 from `SCM1`. their anchors, headings, index rows and issues changed with them, and the log keeps the ids it was written with.
- 2026-11-20 · B1 · added the ecosystem's tab icon (shared decision SD5) to B1's checklist, at the owner's request, rather than a ticket of its own: the shell B1 builds is the first page the lab deploys. B1's size is unchanged.
- 2026-11-18 · plan · added DOC1 and SCM1, in two new lanes, at the owner's request: this repository's adoption of the ecosystem's document standard and SCM strategy, which are designed in `meta-eigenomar`. each needs its standard, so its issue waits in the backlog.
- 2026-11-14 · plan · created by the ecosystem setup session, from the three C++ labs' shared plan, where this lab's part is now a link here. the bootstrap that the labs' plan has this lab reuse from the pathfinding playground became B1, after `pathfinding_playground` B1 as a planning dependency. its section became the MVP's scope and constraints, with stage 2's five steps as M1–M5, and its phase 2 L1–L5, in the same order. the MVP's seven acceptance criteria are in M1–M5's done-whens. the shared constraints and the definition of done are shared decision SD3, cited by its id. `project.yaml` validates, with no CI, releases or deployment until B1, `CLAUDE.md` imports the ecosystem's shared rules, and `.gitattributes` holds `* text=auto eol=lf`. nothing else in the repository changed.
