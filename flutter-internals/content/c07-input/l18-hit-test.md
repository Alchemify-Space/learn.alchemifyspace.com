## Goal

By the end of this lesson a fake pointer position will hit-test your render
object, a gesture arena will pick one recognizer as the winner, and the win will
mark an element dirty — closing the loop back to `setState`.

## Before you start

- [6.2](#/c06-frame-loop/l17-animation) is finished; `lib/mini_framework.dart`
  has a frame binding.

## Concepts

### Pointer event

> [!CONCEPT] What it is
> A **pointer event** is a message from the screen: a finger, mouse or stylus
> went down, moved, or went up. A `GestureRecognizer` receives them via
> `addPointer(PointerDownEvent event)`
> ([recognizer.dart, line 247](src:packages/flutter/lib/src/gestures/recognizer.dart#L247)).

**Why we need it:** the engine sends raw coordinates; the framework must turn
them into meaningful actions like a tap.

### Hit test

> [!CONCEPT] What it is
> A **hit test** walks the render tree to find which objects contain a touch
> position. `RenderObject` implements `HitTestTarget`
> ([object.dart, line 2003](src:packages/flutter/lib/src/rendering/object.dart#L2003)).

**Why we need it:** a screen has many widgets stacked on top of each other.
Only the ones under the finger may respond.

**How it works:** children are tested from front to back, and the deepest
matching object usually receives the event first.

### GestureRecognizer

> [!CONCEPT] What it is
> A **GestureRecognizer** watches pointer events and decides whether they form
> a gesture: `abstract class GestureRecognizer extends GestureArenaMember`
> ([recognizer.dart, line 129](src:packages/flutter/lib/src/gestures/recognizer.dart#L129)). `GestureDetector` creates these recognizers for you
> ([gesture_detector.dart, line 223](src:packages/flutter/lib/src/widgets/gesture_detector.dart#L223)).

### Gesture arena

> [!CONCEPT] What it is
> The **gesture arena** resolves competition. A tap and a double-tap might both
> match the same pointer down; the arena
> ([arena.dart, lines 117–117](src:packages/flutter/lib/src/gestures/arena.dart#L117)) decides who wins, so exactly one gesture fires.

**Why we need it:** without it, one tap could trigger several callbacks — a
button plus a scroll plus a double-tap. The arena makes behaviour predictable.

## Steps

### Step 1 — Add a hit test and an arena

Create `lib/hit_test.dart`:

```dart title="lib/hit_test.dart" stage="new"
import 'mini_framework.dart';

class MPoint {
  const MPoint(this.x, this.y);

  final double x;
  final double y;

  @override
  String toString() => '($x,$y)';
}

bool hitTestObject(MRenderObject object, MPoint point) {
  return point.x >= 0 &&
      point.x <= object.size.width &&
      point.y >= 0 &&
      point.y <= object.size.height;
}

abstract class MGestureRecognizer {
  const MGestureRecognizer(this.name);

  final String name;

  bool accepts(MPoint point);
}

class MTapRecognizer extends MGestureRecognizer {
  const MTapRecognizer() : super('tap');

  @override
  bool accepts(MPoint point) => true;
}

class MDragRecognizer extends MGestureRecognizer {
  const MDragRecognizer() : super('drag');

  @override
  bool accepts(MPoint point) => false;
}

class MGestureArena {
  final List<MGestureRecognizer> _members = [];

  void add(MGestureRecognizer recognizer) => _members.add(recognizer);

  void resolve(MPoint point) {
    for (final MGestureRecognizer member in _members) {
      if (member.accepts(point)) {
        print('ARENA winner: ${member.name}');
        return;
      }
    }
    print('ARENA no winner');
  }
}
```

Line by line:

- `hitTestObject` uses the size computed by layout. A real hit test follows the
  render tree, including offsets stored in ParentData.
- `MGestureRecognizer` is abstract; each recognizer says whether it accepts the
  event.
- `MGestureArena.resolve` picks the first accepting recognizer. The real arena
  also uses timeouts and member votes.

### Step 2 — Tap the object

Replace `bin/main.dart`:

```dart title="bin/main.dart" stage="new"
import '../lib/mini_framework.dart';
import '../lib/hit_test.dart';

void main() {
  final binding = MFrameBinding();
  final element = MElement(const MText('Button'))..owner = binding.buildOwner;
  element.mount();

  final render = element.renderObject!;
  render.layout(const MConstraints(0, 300, 0, 200));

  const point = MPoint(30, 20);
  print('HIT ${hitTestObject(render, point)} at $point');

  final arena = MGestureArena()
    ..add(const MTapRecognizer())
    ..add(const MDragRecognizer());
  arena.resolve(point);

  element.value++;
  element.markNeedsBuild();
  binding.beginFrame(const Duration(milliseconds: 32));
  binding.drawFrame();
}
```

The cascade `..add(...)` lets us configure the arena in one statement.
`element.markNeedsBuild()` stands in for the `setState` a real `onTap` would
call.

### Step 3 — Run it

```bash
dart run bin/main.dart
```

```output
MOUNT  MText("Button") -> MRenderObject("Button")
LAYOUT Button: w[0.0..300.0] h[0.0..200.0] -> 80.0x40.0
HIT true at (30.0,20.0)
ARENA winner: tap
DIRTY  MText("Button") (1 in list)
BEGIN frame at 0:00:00.032000
DRAW frame
BUILD  render -> MRenderObject("Button #1")
BUILD  scope finished
SCENE [pushLayer(PictureLayer), popLayer]
```

The whole journey is visible: coordinate → hit test → gesture winner → dirty
element → next frame → rebuild → scene.

## Check your work

```bash
cd mini_flutter
dart run bin/main.dart
dart analyze
```

```output
HIT true at (30.0,20.0)
ARENA winner: tap
DIRTY  MText("Button") (1 in list)
BUILD  render -> MRenderObject("Button #1")
BUILD  scope finished
Analyzing mini_flutter...
No issues found!
```

- [ ] A point inside the box returns `HIT true`.
- [ ] A point at `(200, 200)` returns `HIT false`.
- [ ] The arena prints one winner, not two.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `HIT false` for an inside point | Layout was not run, so the size is 0×0. | Call `render.layout(...)` first. |
| Two winners | `resolve` continues after finding one. | `return` after the first accept. |
| No dirty line | `markNeedsBuild()` was not called after the win. | Call it as in step 2. |

## Recap

- Pointer events carry coordinates; hit testing finds objects under them.
- Recognizers decide what a sequence of events means.
- The gesture arena guarantees one winner.
- A winning tap calls `onTap`, which usually calls `setState`, which marks an
  element dirty — and the frame loop starts again.

Next: [8.1 dart:ui, the engine and the renderer](#/c08-engine/l19-engine).

## Practice

1. Add a recognizer that accepts only points with `x > 50`, and test two
   positions.
2. Move the point outside the box and confirm the arena is not asked to
   resolve.

<details>
<summary>Show answer</summary>

`bool accepts(MPoint p) => p.x > 50;` in a new recognizer class. For the
outside point, wrap the arena call in `if (hitTestObject(...))` — that mirrors
how events are only delivered to hit-test targets.

</details>
