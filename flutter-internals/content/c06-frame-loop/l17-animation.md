## Goal

By the end of this lesson a tiny `MTicker` will call your code once per frame,
and you will understand how `AnimationController` uses the same idea.

## Before you start

- [6.1](#/c06-frame-loop/l16-frame-loop) is finished; `MFrameBinding` exists.

## Concepts

### Ticker

> [!CONCEPT] What it is
> A **Ticker** is a clock that calls a function once per frame while it is
> running. It stops when the animation ends.

**Why we need it:** an animation is a value that changes over time. Time in
Flutter is measured in frames, not wall-clock loops: the ticker fires during
`handleBeginFrame`, before build
([binding.dart, lines 1479–1485](src:packages/flutter/lib/src/widgets/binding.dart#L1479-L1485)).

**How it works:** start the ticker → each frame calls `tick` → the callback
computes a new value → `setState` marks things dirty → drawFrame paints it.

### AnimationController

> [!CONCEPT] What it is
> An **AnimationController** drives an animation value between 0 and 1 using a
> Ticker. Its real declaration is
> ([animation_controller.dart, lines 230–234](src:packages/flutter/lib/src/animation/animation_controller.dart#L230-L234)):

```dart title="packages/flutter/lib/src/animation/animation_controller.dart" stage="example" from="packages/flutter/lib/src/animation/animation_controller.dart:230-234"
class AnimationController extends Animation<double>
    with
        AnimationEagerListenerMixin,
        AnimationLocalListenersMixin,
        AnimationLocalStatusListenersMixin {
```

It gets its Ticker from a `TickerProvider` (usually a mixin on your `State`
class, [lines 105–113](src:packages/flutter/lib/src/animation/animation_controller.dart#L105-L113)).

**Why we need it:** `AnimationController` adds duration, curves, `forward()`,
`reverse()` and listeners. You rarely write a raw ticker in an app — but now you
know what is underneath.

## Steps

### Step 1 — Add a tiny ticker

Create `lib/ticker.dart`:

```dart title="lib/ticker.dart" stage="new"
class MTicker {
  MTicker(this._onTick);

  final void Function(int frame) _onTick;
  bool _isActive = false;

  void start() => _isActive = true;
  void stop() => _isActive = false;

  void tick(int frame) {
    if (_isActive) _onTick(frame);
  }
}
```

Line by line:

- `_onTick` is the function to call each frame.
- `start()`/`stop()` switch the ticker on and off.
- `tick(frame)` does nothing when inactive — that is how an ended animation
  quietly stops.

### Step 2 — Drive three frames

Replace `bin/main.dart`:

```dart title="bin/main.dart" stage="new"
import '../lib/mini_framework.dart';
import '../lib/ticker.dart';

void main() {
  final binding = MFrameBinding();
  final ticker = MTicker(
    (int frame) => print('  ANIM frame $frame: value ${frame / 3}'),
  );
  ticker.start();

  for (int frame = 1; frame <= 3; frame++) {
    binding.beginFrame(Duration(milliseconds: frame * 16));
    ticker.tick(frame);
    binding.drawFrame();
  }

  ticker.stop();
  ticker.tick(4);
}
```

This stands in for the engine loop: each pass is one vsync interval. A real
animation would call `setState` in the ticker callback; ours prints a value.

### Step 3 — Run it

```bash
dart run bin/main.dart
```

```output
BEGIN frame at 0:00:00.016000
  ANIM frame 1: value 0.3333333333333333
DRAW frame
BUILD  scope finished
SCENE [pushLayer(PictureLayer), popLayer]
BEGIN frame at 0:00:00.032000
  ANIM frame 2: value 0.6666666666666666
DRAW frame
BUILD  scope finished
SCENE [pushLayer(PictureLayer), popLayer]
BEGIN frame at 0:00:00.048000
  ANIM frame 3: value 1.0
DRAW frame
BUILD  scope finished
SCENE [pushLayer(PictureLayer), popLayer]
```

The value rises from 1/3 to 1 over three frames. After `stop()`, the extra
`tick(4)` prints nothing.

> [!NOTE]
> `SCENE []` is empty because our animation only prints — it does not mark any
> render object dirty. In a real app the ticker callback would change state and
> paint would follow.

## Check your work

```bash
cd mini_flutter
dart run bin/main.dart
dart analyze
```

```output
BEGIN frame at 0:00:00.016000
  ANIM frame 1: value 0.3333333333333333
DRAW frame
BUILD  scope finished
SCENE [pushLayer(PictureLayer), popLayer]
... (through frame 3) ...
Analyzing mini_flutter...
No issues found!
```

- [ ] Three animation lines print, with values 1/3, 2/3 and 1.
- [ ] A tick after `stop()` prints nothing.
- [ ] I can say why tickers run before build.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| No animation lines | The ticker was never started. | Call `ticker.start()`. |
| Lines keep coming after stop | `stop()` was not called, or the condition was removed. | Check `if (_isActive)`. |
| Value stays 0 | Integer division, e.g. `frame / 3` written as `frame ~/ 3`. | Use `/` for a `double`. |

## Recap

- A ticker calls a function once per frame while active.
- Tickers tick at begin-frame, before widgets rebuild.
- `AnimationController` wraps a ticker with duration, curves and controls.
- Animation values feed `setState`, which requests a rebuild; drawFrame then
  paints the result.

Next: [7.1 Pointer events, hit testing and the gesture arena](#/c07-input/l18-hit-test).

## Practice

1. Change the value expression to `(frame / 3) * 100` and print a percentage.
2. Add a `bool get isActive => _isActive;` getter and print it after stop.

<details>
<summary>Show answer</summary>

`value ${(frame / 3) * 100}%` prints 33.33%, 66.66%, 100%. The getter returns
`false` after `stop()`, so the last print shows `active? false`.

</details>
