## Goal

By the end of this lesson you can describe the exact boundary between Dart code
and the native engine, and you have a runnable trace of one frame crossing it.

## Before you start

- [7.1](#/c07-input/l18-hit-test) is finished. You know the pipeline from a tap
  to a scene.
- This lesson reads C++ but does not ask you to compile it.

## Concepts

### dart:ui

> [!CONCEPT] What it is
> **dart:ui** is the lowest Dart library. It exposes `PlatformDispatcher`,
> `Scene`, `Canvas`, `Window`/`FlutterView` and frame callbacks — the thin line
> where the framework ends and the engine begins.

**Why we need it:** `widgets.dart` and `rendering.dart` are pure Dart
convenience layers. Eventually something must say "here is the next frame" and
"take these layers and draw them". That something is `dart:ui`.

### Engine

> [!CONCEPT] What it is
> The **Flutter engine** is a C++ runtime that hosts the Dart VM, receives
> platform events, schedules frames and rasterises layer trees. The framework
> and engine versions are pinned together in
> `bin/internal/engine.version`.

**Why we need it:** Dart is portable but needs a host on each platform. The
engine is that host.

### Vsync in the engine

The C++ `Animator` waits for the display and then calls
`OnAnimatorBeginFrame`, which is how `PlatformDispatcher.onBeginFrame` reaches
Dart. The real code starts like this
([animator.cc, lines 61–73](src:engine/src/flutter/shell/common/animator.cc#L61-L73)):

```cpp title="engine/src/flutter/shell/common/animator.cc" stage="example" from="engine/src/flutter/shell/common/animator.cc:61-73"
void Animator::BeginFrame(
    std::unique_ptr<FrameTimingsRecorder> frame_timings_recorder) {
  TRACE_EVENT_ASYNC_END0("flutter", "Frame Request Pending",
                         frame_request_number_);
  // Clear layer trees rendered out of a frame. Only Animator::Render called
  // within a frame is used.
  layer_trees_tasks_.clear();

  frame_request_number_++;

  frame_timings_recorder_ = std::move(frame_timings_recorder);
  frame_timings_recorder_->RecordBuildStart(fml::TimePoint::Now());
```

and the handoff to the delegate is one line
([line 118](src:engine/src/flutter/shell/common/animator.cc#L118)):

```cpp title="engine/src/flutter/shell/common/animator.cc" stage="example" from="engine/src/flutter/shell/common/animator.cc:118-118"
  delegate_.OnAnimatorBeginFrame(frame_target_time, frame_number);
```

### Skia and Impeller

> [!CONCEPT] What it is
> **Skia** is the 2D graphics library that turns painting commands into pixels.
> **Impeller** is Flutter's newer renderer, designed for predictable frame
> times. The README names both
> ([README, lines 70–73](src:README.md#L70-L73)).

**Why we need it:** the framework emits commands, not pixels. A renderer turns
commands into pixels, and it does so with hardware acceleration.

### Embedder

> [!CONCEPT] What it is
> An **embedder** is the platform host — the Android Activity, iOS view
> controller, a desktop window or a web canvas — that creates the engine and
> gives it a surface to draw on.

**Why we need it:** Flutter can run on many platforms because each platform
only has to implement this small host layer.

## Steps

### Step 1 — Check the engine pin

From the SDK repository root:

```bash
cat bin/internal/engine.version
git rev-parse HEAD
```

```output
89c39edfdfae2949f6806e4a315c0c08522238b7
c197ca5199e9ee5661e865596c9c07294dfab51c
```

The first hash is the engine build; the second is this framework revision.
They must match for a release.

### Step 2 — Follow the frame across the boundary

Write `bin/engine_trace.dart` in `mini_flutter`:

```dart title="bin/engine_trace.dart" stage="new"
const List<String> framePath = [
  'display vsync signal',
  'C++ Animator::BeginFrame',
  'PlatformDispatcher.onBeginFrame (dart:ui)',
  'SchedulerBinding.handleBeginFrame -> animations tick',
  'PlatformDispatcher.onDrawFrame (dart:ui)',
  'WidgetsBinding.drawFrame -> build, layout, paint',
  'Layer tree -> Scene sent to the engine',
  'Skia or Impeller rasterises pixels',
  'pixels appear on the screen',
];

void main() {
  for (int i = 0; i < framePath.length; i++) {
    print('${i + 1}. ${framePath[i]}');
  }
}
```

### Step 3 — Run it and compare with the real framework

```bash
cd mini_flutter
dart run bin/engine_trace.dart
```

```output
1. display vsync signal
2. C++ Animator::BeginFrame
3. PlatformDispatcher.onBeginFrame (dart:ui)
4. SchedulerBinding.handleBeginFrame -> animations tick
5. PlatformDispatcher.onDrawFrame (dart:ui)
6. WidgetsBinding.drawFrame -> build, layout, paint
7. Layer tree -> Scene sent to the engine
8. Skia or Impeller rasterises pixels
9. pixels appear on the screen
```

Compare step 4 with `handleBeginFrame`
([scheduler/binding.dart, line 1226](src:packages/flutter/lib/src/scheduler/binding.dart#L1226)) and step 6 with `drawFrame`
([widgets/binding.dart, line 1536](src:packages/flutter/lib/src/widgets/binding.dart#L1536)). You have now read the real code behind each step.

### Step 4 — See where C++ lives

```bash
ls engine/src/flutter/shell/common
ls engine/src/flutter/impeller | head
```

The first folder has `animator.cc`, `engine.cc` and the frame pipeline; the
second is the Impeller renderer. These are native C++ projects with their own
build system (GN/Ninja) — which is why this course reads them instead of
rebuilding them.

## Check your work

```bash
cd mini_flutter
dart run bin/engine_trace.dart
dart analyze
```

```output
1. display vsync signal
...
9. pixels appear on the screen
Analyzing mini_flutter...
No issues found!
```

- [ ] I can name `dart:ui`, the engine and the renderer in order.
- [ ] I can point to `Animator::BeginFrame` in the repository.
- [ ] I can explain why we do not compile the engine here.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `engine/src/flutter` not found | You are in `mini_flutter`. | `cd ~/flutter` to reach the SDK clone. |
| `Target of URI doesn't exist: 'dart:ui'` | You tried to import `dart:ui` in a plain Dart console app. | It only works inside a Flutter app; use our trace instead. |

## Recap

- `dart:ui` is the Dart-to-engine boundary.
- The engine hosts Dart, schedules frames and rasterises output.
- `Animator::BeginFrame` is the C++ start of a frame.
- Skia or Impeller turns painting commands into pixels.
- An embedder adapts Flutter to each platform.

Next: [9.1 Inside flutter run](#/c09-tools/l20-flutter-run).

## Practice

1. Add a step for pointer events travelling back from the engine to Dart.
2. Search for `OnAnimatorBeginFrame` in the engine and count its call sites.

<details>
<summary>Show answer</summary>

A reverse step could be `pointer down -> embedder -> dart:ui -> hit test`.
`grep -rn "OnAnimatorBeginFrame" engine/src/flutter/shell/common` shows the
delegate call in `animator.cc` and its implementations elsewhere.

</details>
