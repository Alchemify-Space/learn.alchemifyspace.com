# Project analysis

## What the project does

This repository is the **Flutter SDK** itself, not one single app. It contains the
Dart framework (`packages/flutter`), the C++ engine (`engine/src/flutter`), the
`flutter` command-line tool (`packages/flutter_tools`), a set of supporting
packages (`packages/flutter_test`, `flutter_localizations`, …) and sample apps
under `examples/`. An app written with Flutter draws by describing *widgets*;
the framework turns those widgets into *elements* and *render objects*, asks the
render objects to measure and paint, and hands the result to the engine, which
puts pixels on the screen with Skia or Impeller ([README, lines 19–22](src:README.md#L19-L22), [README, lines 59–78](src:README.md#L59-L78)).

The main user journey we study is: a person types `flutter run`, the tool builds
and starts the app, the engine asks Dart for a frame, the framework builds and
lays out the widget tree, paints a layer tree, and the engine rasterises it. A
tap then travels the opposite way: pointer event → hit test → gesture arena →
`onTap` → `setState` → another frame.

> [!NOTE]
> This is a **guided reconstruction of the SDK's core ideas**, not a byte-for-byte
> clone of a multi-million-line SDK. The learner builds a small `mini_flutter`
> console program that mirrors the real pipeline, runs a real Flutter app, and
> traces every piece back to the exact file and line in this repository.
> The scope is the framework core, app bootstrap, the frame loop, input,
> the engine boundary and `flutter_tools`; platform-specific embedder code is
> described but not rebuilt.

## Stack

| Layer | Technology & version | Evidence |
|---|---|---|
| Language | Dart 3.13.7 (SDK constraint `^3.11.0-0`) | `packages/flutter/pubspec.yaml` lines 1–9 |
| Framework | Flutter 3.47.9, stable channel, framework revision `c197ca5199e9ee5661e865596c9c07294dfab51c` | `bin/flutter --version`; `git rev-parse HEAD` |
| Engine | Engine hash `9e025265bef30…`, C++ with Skia / Impeller | `bin/internal/engine.version`; [README, lines 70–73](src:README.md#L70-L73) |
| UI libraries | `package:flutter/widgets.dart`, `material.dart`, `cupertino.dart`, `rendering.dart`, `painting.dart`, `foundation.dart`, `scheduler.dart`, `gestures.dart` | [widgets.dart, lines 5–36](src:packages/flutter/lib/widgets.dart#L5-L36) |
| Tooling | `flutter_tools` (CLI), `flutter_test`, DevTools | [run.dart, lines 34–44](src:packages/flutter_tools/lib/src/commands/run.dart#L34-L44) |
| Sample app used for orientation | `examples/hello_world` (Dart `^3.11.0-0`, `flutter` SDK dependency) | [hello_world main.dart, lines 5–11](src:examples/hello_world/lib/main.dart#L5-L11) |

## Architecture

```mermaid
flowchart TD
    A["Your Dart app<br/>main() → runApp()"] --> B["Widgets layer<br/>Widget, Element, BuildOwner"]
    B --> C["Rendering layer<br/>RenderObject, BoxConstraints, PipelineOwner"]
    C --> D["Painting layer<br/>Canvas, Layer, PaintingContext"]
    D --> E["dart:ui / PlatformDispatcher<br/>Scene, onBeginFrame, onDrawFrame"]
    E --> F["Engine (C++)<br/>Animator, Shell, Skia/Impeller"]
    F --> G["GPU → screen"]
    F -- "pointer events / vsync" --> E
    H["flutter_tools CLI<br/>flutter run"] --> A
```

- The SDK is layered so each level only talks to the one below it
  ([README, lines 59–64](src:README.md#L59-L64)).
- `runApp()` is the usual front door: it initialises `WidgetsFlutterBinding`,
  wraps the root widget in a view, then attaches the root widget
  ([binding.dart, lines 1883–1886](src:packages/flutter/lib/src/widgets/binding.dart#L1883-L1886)).
- Each widget is an *immutable description*; an element is its live position in
  the tree, and a render object does measuring and painting
  ([framework.dart, lines 312–349](src:packages/flutter/lib/src/widgets/framework.dart#L312-L349)).
- A frame has a documented 10-phase pipeline: animations, build, layout,
  compositing bits, paint, compositing, semantics, widget finalisation, scheduler
  finalisation ([binding.dart, lines 1471–1532](src:packages/flutter/lib/src/widgets/binding.dart#L1471-L1532)).
- `PipelineOwner` owns the dirty render objects and flushes layout and paint
  ([object.dart, lines 1019–1031](src:packages/flutter/lib/src/rendering/object.dart#L1019-L1031), [object.dart, lines 1137–1137](src:packages/flutter/lib/src/rendering/object.dart#L1137-L1137), [object.dart, lines 1293–1293](src:packages/flutter/lib/src/rendering/object.dart#L1293-L1293)).
- The engine's `Animator` receives vsync, calls `BeginFrame`, and asks the
  delegate to build a frame ([animator.cc, lines 61–73](src:engine/src/flutter/shell/common/animator.cc#L61-L73), [animator.cc, lines 118–118](src:engine/src/flutter/shell/common/animator.cc#L118-L118)).

## Repository layout

```text
bin/flutter                     → the command you type
bin/internal/engine.version     → pinned engine commit
packages/flutter/lib/           → the Dart framework (foundation → … → material)
  src/foundation/               → diagnostics, ChangeNotifier, listeners
  src/painting/                 → colors, text styles, BoxConstraints helpers
  src/rendering/                → RenderObject, RenderBox, PipelineOwner
  src/widgets/                  → Widget, Element, BuildOwner, binding.dart
  src/scheduler/                → SchedulerBinding, frame callbacks, ticks
  src/gestures/                 → GestureRecognizer, gesture arena
  src/material/, src/cupertino/ → ready-made widget libraries
packages/flutter_tools/lib/     → CLI commands, build, devices, hot reload
packages/flutter_test/lib/      → WidgetTester and test bindings
engine/src/flutter/shell/       → C++ shell, Animator, platform views
engine/src/flutter/impeller/    → the newer rendering backend
examples/hello_world/           → the smallest real Flutter app
dev/                            → integration tests, devicelab, benchmarks
```

## Data model

There is no database. The "data" that flows through the system is a set of trees
and dirty lists:

```mermaid
erDiagram
    WIDGET ||--|| ELEMENT : "inflated into"
    ELEMENT ||--o| RENDER_OBJECT : "creates and updates"
    ELEMENT ||--o| ELEMENT : "parent / child"
    RENDER_OBJECT ||--o| RENDER_OBJECT : "parent / child"
    RENDER_OBJECT ||--o| LAYER : "paints into"
    ELEMENT }o--|| BUILD_OWNER : "dirty list"
    RENDER_OBJECT }o--|| PIPELINE_OWNER : "dirty lists"
```

- Widget: immutable configuration with a `key`, and `createElement()`
  ([framework.dart, lines 312–349](src:packages/flutter/lib/src/widgets/framework.dart#L312-L349)).
- Element: live instance; `ComponentElement.performRebuild()` calls `build()`
  and reconciles the result ([framework.dart, lines 5823–5835](src:packages/flutter/lib/src/widgets/framework.dart#L5823-L5835)).
- `State.setState()` marks the element dirty instead of rebuilding immediately
  ([framework.dart, lines 1160–1160](src:packages/flutter/lib/src/widgets/framework.dart#L1160-L1160)); `BuildOwner.buildScope()` rebuilds dirty elements in one batch
  ([framework.dart, lines 3069–3073](src:packages/flutter/lib/src/widgets/framework.dart#L3069-L3073)).
- `RenderObject.layout(Constraints)` and `performLayout()` compute sizes;
  `BoxConstraints` carries min/max width and height
  ([object.dart, lines 2810–2810](src:packages/flutter/lib/src/rendering/object.dart#L2810-L2810), [object.dart, lines 3017–3017](src:packages/flutter/lib/src/rendering/object.dart#L3017-L3017), [box.dart, lines 100–107](src:packages/flutter/lib/src/rendering/box.dart#L100-L107)).

## Features traced

| Feature | Entry | Path through the code | Effect |
|---|---|---|---|
| Start an app | `main()` in [hello_world/lib/main.dart, lines 7–11](src:examples/hello_world/lib/main.dart#L7-L11) | `runApp()` → `WidgetsFlutterBinding.ensureInitialized()` → `attachRootWidget()` → `attachToBuildOwner()` ([binding.dart, lines 1883–1886](src:packages/flutter/lib/src/widgets/binding.dart#L1883-L1886), [binding.dart, lines 1672–1691](src:packages/flutter/lib/src/widgets/binding.dart#L1672-L1691)) | A root element is mounted and a visual update is scheduled |
| Produce one frame | engine vsync | `Animator::BeginFrame` → `onBeginFrame` → `SchedulerBinding.handleBeginFrame` → `onDrawFrame` → `WidgetsBinding.drawFrame` ([animator.cc, lines 61–118](src:engine/src/flutter/shell/common/animator.cc#L61-L118), [scheduler/binding.dart, lines 1226–1226](src:packages/flutter/lib/src/scheduler/binding.dart#L1226-L1226), [scheduler/binding.dart, lines 1338–1338](src:packages/flutter/lib/src/scheduler/binding.dart#L1338-L1338), [widgets/binding.dart, lines 1536–1536](src:packages/flutter/lib/src/widgets/binding.dart#L1536-L1536)) | Build, layout, paint and compositing run; a `Scene` is sent to the engine |
| Rebuild after state change | `State.setState` | mark element dirty → `BuildOwner.buildScope` → `ComponentElement.performRebuild` → `State.build` → element update ([framework.dart, lines 1160–1160](src:packages/flutter/lib/src/widgets/framework.dart#L1160-L1160), [framework.dart, lines 3069–3069](src:packages/flutter/lib/src/widgets/framework.dart#L3069-L3069), [framework.dart, lines 5823–5835](src:packages/flutter/lib/src/widgets/framework.dart#L5823-L5835)) | New widget configuration is applied to the same elements where possible |
| Measure and place a box | parent calls `child.layout(constraints)` | `RenderObject.layout` → `performLayout` → child sizes → parent data ([object.dart, lines 2810–3017](src:packages/flutter/lib/src/rendering/object.dart#L2810-L3017)) | Each render object gets a size within its constraints |
| Handle a tap | pointer down from the embedder | `GestureDetector` creates recognizers ([gesture_detector.dart, lines 223–223](src:packages/flutter/lib/src/widgets/gesture_detector.dart#L223-L223)) → recognizer `addPointer` ([recognizer.dart, lines 247–247](src:packages/flutter/lib/src/gestures/recognizer.dart#L247-L247)) → gesture arena → `onTap` → `setState` | App state changes and a new frame is scheduled |
| Run `flutter run` | `bin/flutter` script | `FlutterCommandRunner` ([flutter_command_runner.dart, lines 53–53](src:packages/flutter_tools/lib/src/runner/flutter_command_runner.dart#L53-L53)) → `RunCommand` ([run.dart, lines 457–457](src:packages/flutter_tools/lib/src/commands/run.dart#L457-L457)) → device discovery, build, resident runner | App is compiled and installed; hot reload stays connected |

## Configuration

| Variable / file | Used by | Purpose |
|---|---|---|
| `bin/internal/engine.version` | `flutter` tool | Pins the engine build used by this framework revision |
| `bin/internal/*.version` | `flutter` tool | Pins Dart SDK, material fonts, Gradle wrapper and other downloaded artifacts |
| `packages/flutter/pubspec.yaml` | Dart/Flutter package manager | Declares SDK constraint `^3.11.0-0` and framework dependencies |
| `examples/hello_world/pubspec.yaml` | Dart/Flutter package manager | Declares app name and the `flutter` SDK dependency |

No secrets or `.env` values appear in the traced code.

## Build order

1. **Terminal and toolchain** — learn what a command is, install Flutter/Dart,
   check versions. Without this nothing else runs.
2. **Dart from zero** — variables, types, functions, lists, loops, classes,
   null safety, async. Every framework file is Dart; reading it requires these.
3. **First real Flutter app** — `main()`, `runApp()`, widgets, Material,
   layout and state. Gives a runnable reference before studying internals.
4. **Layer map** — foundation → painting → rendering → widgets → material, plus
   bindings. A map prevents getting lost in `src/`.
5. **Three trees** — build a mini `Widget`/`Element`/`RenderObject` trio in a
   console program. This is the core mental model.
6. **Frame loop** — add a mini binding with begin-frame/draw-frame callbacks and
   dirty lists; connect it to a real app's lifecycle.
7. **Constraints and painting** — add min/max constraints, layout and a tiny
   painting trace; explain layers and the scene.
8. **Input** — pointer events, hit testing and the gesture arena; a tap closes
   the loop back to `setState`.
9. **Engine boundary** — `dart:ui`, vsync, Skia/Impeller, C++ Animator. Reads the
   code, cannot be rebuilt from zero in a beginner course.
10. **Tooling and tests** — `flutter run`, hot reload, `flutter_test`, golden
    tests and DevTools; shows how a developer works with the machine.
11. **End-to-end trace** — follow one tap from glass to GPU and back, and point
    to the next things to study.

## Out of scope

- Rebuilding the C++ engine, Skia or Impeller: they are large native projects
  with their own build systems; the course reads the visible entry points only.
- Platform-specific embedders (Android Activity, iOS view controller, Windows,
  macOS, Linux, web) beyond a conceptual outline.
- The full widget catalogue (Material/Cupertino). The course teaches the *model*
  behind widgets, then shows where the catalogue lives.
- The full `flutter_tools` command set: only the `run` path is traced.
- Contributing-process and CI details, except where they explain how tests run.
