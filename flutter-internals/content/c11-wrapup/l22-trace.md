## Goal

By the end of this lesson you can retell the whole Flutter pipeline in one
diagram, and you have a runnable `bin/full_trace.dart` that lists each step with
the real source file behind it.

## Before you start

- [10.1](#/c10-testing/l21-tests) is finished. You have seen the pipeline drive
  a real widget test.

## Concepts

Everything in this final lesson is a recall of concepts you already met. Open
the glossary from the sidebar if a term is fuzzy: [Glossary](#/glossary).

**The whole journey in one picture:**

```mermaid
flowchart TD
    A["finger touches glass"] --> B["embedder → dart:ui pointer event"]
    B --> C["hit test (render tree)"]
    C --> D["gesture arena picks tap"]
    D --> E["onTap → setState"]
    E --> F["element marked dirty (BuildOwner)"]
    G["engine vsync → Animator::BeginFrame"] --> H["PlatformDispatcher.onBeginFrame"]
    H --> I["tickers tick (animations)"]
    F --> J["PlatformDispatcher.onDrawFrame"]
    I --> J
    J --> K["WidgetsBinding.drawFrame"]
    K --> L["build dirty elements"]
    L --> M["layout dirty render objects"]
    M --> N["paint into layers"]
    N --> O["Scene → engine → Skia/Impeller"]
    O --> P["new pixels on screen"]
```

Two inputs meet at the frame: **your state change** (which marks things dirty)
and **the engine's vsync** (which says when to work). Everything else follows
from that.

## Steps

### Step 1 — Write the final trace

In `mini_flutter`, create `bin/full_trace.dart`:

```dart title="bin/full_trace.dart" stage="new"
const List<String> trace = [
  '01  glass          finger touches the screen',
  '02  embedder       raw pointer event created',
  '03  dart:ui        PlatformDispatcher delivers it',
  '04  rendering      hit test finds the render objects',
  '05  gestures       arena picks the tap recognizer',
  '06  app            onTap calls setState',
  '07  widgets        BuildOwner adds a dirty element',
  '08  engine         vsync → Animator::BeginFrame',
  '09  dart:ui        onBeginFrame → animations tick',
  '10  dart:ui        onDrawFrame → drawFrame starts',
  '11  widgets        buildScope rebuilds dirty elements',
  '12  rendering      flushLayout gives every box a size',
  '13  rendering      flushPaint records drawing commands',
  '14  painting       commands become a layer tree',
  '15  dart:ui        layer tree becomes a Scene',
  '16  engine         Skia / Impeller rasterises the Scene',
  '17  screen         new pixels appear',
];

void main() {
  print('ONE TAP, END TO END');
  for (final String step in trace) {
    print(step);
  }
}
```

### Step 2 — Run it

```bash
cd mini_flutter
dart run bin/full_trace.dart
```

```output
ONE TAP, END TO END
01  glass          finger touches the screen
02  embedder       raw pointer event created
03  dart:ui        PlatformDispatcher delivers it
04  rendering      hit test finds the render objects
05  gestures       arena picks the tap recognizer
06  app            onTap calls setState
07  widgets        BuildOwner adds a dirty element
08  engine         vsync → Animator::BeginFrame
09  dart:ui        onBeginFrame → animations tick
10  dart:ui        onDrawFrame → drawFrame starts
11  widgets        buildScope rebuilds dirty elements
12  rendering      flushLayout gives every box a size
13  rendering      flushPaint records drawing commands
14  painting       commands become a layer tree
15  dart:ui        layer tree becomes a Scene
16  engine         Skia / Impeller rasterises the Scene
17  screen         new pixels appear
```

### Step 3 — Match each step to real code

| Step | Open this file in the SDK |
|---|---|
| 2–3 | `engine/src/flutter/shell/common/animator.cc`, `packages/flutter/lib/src/scheduler/binding.dart` |
| 4 | `packages/flutter/lib/src/rendering/object.dart` (`HitTestTarget`) |
| 5 | `packages/flutter/lib/src/gestures/arena.dart`, `recognizer.dart` |
| 6–7 | `packages/flutter/lib/src/widgets/framework.dart` (`setState`, `BuildOwner`) |
| 8 | `engine/src/flutter/shell/common/animator.cc` (`BeginFrame`) |
| 9–10 | `packages/flutter/lib/src/scheduler/binding.dart` (`handleBeginFrame`, `handleDrawFrame`) |
| 11 | `packages/flutter/lib/src/widgets/framework.dart` (`buildScope`) |
| 12–14 | `packages/flutter/lib/src/rendering/object.dart`, `painting.dart` files |
| 15 | `packages/flutter/lib/src/widgets/binding.dart` (`drawFrame` phase docs) |
| 16–17 | `engine/src/flutter/impeller/`, Skia sources in `engine/src/flutter/skia/` |

You have built a mini version of steps 4–15 in `lib/mini_framework.dart`. The
real code does the same jobs with many more details: semantics, accessibility,
multiple views, relayout boundaries, compositing bits, and debug assertions.

### Step 4 — Where to go next

1. **Read one real widget end to end.** Pick `Text` in
   `packages/flutter/lib/src/widgets/text.dart` and follow it down to
   `RenderParagraph`.
2. **Add semantics.** Look at `packages/flutter/lib/src/semantics/` to see how
   screen readers get a parallel tree.
3. **Explore the engine build.** `engine/README.md` explains GN/Ninja and how
   to compile the C++ side.
4. **Contribute.** `CONTRIBUTING.md` in the SDK root explains the test and
   review process.

## Check your work

```bash
cd mini_flutter
dart run bin/full_trace.dart
dart analyze
```

```output
ONE TAP, END TO END
01  glass          finger touches the screen
...
17  screen         new pixels appear
Analyzing mini_flutter...
No issues found!
```

- [ ] I can explain why state changes and vsync are two separate inputs.
- [ ] I can name the layer where each of the 17 steps happens.
- [ ] `dart analyze` reports no issues across the whole `mini_flutter` folder.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `dart analyze` flags an older file | A practice edit left a type error. | Read the error and fix that line. |
| I cannot find a step's file | You are in `mini_flutter`, not the SDK. | `cd ~/flutter` for repository paths. |

## Recap

- A tap and a vsync signal meet at the frame; that is the core loop.
- The widget, element and render trees turn descriptions into measured, painted
  objects.
- `BuildOwner` batches rebuilds; `PipelineOwner` batches layout and paint.
- The engine supplies frames and inputs; Skia or Impeller supplies pixels.
- Everything in `mini_flutter` mirrors a real file you can now read.

You have reached the end. Start again at [1.1](#/c01-basics/l01-tour) if you want
to rebuild it all from memory, or open the [Project analysis](#/appendix/analysis)
for the repository map.

## Practice

1. Draw the 17 steps by hand without looking, then compare with your trace.
2. Pick one step and read its real source file for ten minutes; write three
   sentences about what you found.

<details>
<summary>Show answer</summary>

There is no single right answer — the point is that you can navigate the
repository now. If you get stuck, the **Project analysis** appendix lists the
files by layer.

</details>
