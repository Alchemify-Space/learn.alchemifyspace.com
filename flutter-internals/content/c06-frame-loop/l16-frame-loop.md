## Goal

By the end of this lesson your mini framework has a binding that receives a
begin-frame callback and a draw-frame callback, then runs build → layout → paint
in the right order.

## Before you start

- [5.2](#/c05-layout-paint/l15-paint-layers) is finished; the mini framework can
  lay out and paint.

## Concepts

### PlatformDispatcher

> [!CONCEPT] What it is
> **PlatformDispatcher** is the engine object that delivers engine events to
> Dart: frames, pointer events, lifecycle changes. The frame docs name
> `PlatformDispatcher.onBeginFrame` and `onDrawFrame`
> ([binding.dart, lines 1479–1494](src:packages/flutter/lib/src/widgets/binding.dart#L1479-L1494)).

**Why we need it:** Dart code does not decide by itself when to draw. The
display has a rhythm, and the engine tells Dart when the next frame is due.

### Vsync

> [!CONCEPT] What it is
> **Vsync** ("vertical synchronisation") is the display's refresh signal. The
> engine waits for it so a new picture starts exactly when the screen is ready
> for one.

**Why we need it:** starting a frame at the wrong time causes tearing or
jank. A 60 Hz display offers about 16.7 ms per frame — that is why our examples
use 16 ms timestamps.

### Frame callback

> [!CONCEPT] What it is
> A **frame callback** is a function registered to run during a frame. A
> *transient* callback runs once, at the next begin-frame; a *persistent*
> callback runs on every draw-frame.

**Why we need it:** animations need to tick before build; post-frame work must
wait until painting is finished. Callbacks give each kind of work its place.

### SchedulerBinding

> [!CONCEPT] What it is
> **SchedulerBinding** turns engine callbacks into scheduled frames. Its real
> methods are `scheduleFrame()`
> ([scheduler/binding.dart, line 946](src:packages/flutter/lib/src/scheduler/binding.dart#L946)), `handleBeginFrame()`
> ([line 1226](src:packages/flutter/lib/src/scheduler/binding.dart#L1226)) and
> `handleDrawFrame()` ([line 1338](src:packages/flutter/lib/src/scheduler/binding.dart#L1338)).

### drawFrame

> [!CONCEPT] What it is
> **drawFrame** is the method that pumps build, layout and paint for one frame.
> The SDK documents ten phases, from animations through post-frame callbacks
> ([binding.dart, lines 1477–1532](src:packages/flutter/lib/src/widgets/binding.dart#L1477-L1532)).

```dart title="packages/flutter/lib/src/widgets/binding.dart" stage="example" from="packages/flutter/lib/src/widgets/binding.dart:1479-1484"
  /// 1. The animation phase: The [handleBeginFrame] method, which is registered
  /// with [PlatformDispatcher.onBeginFrame], invokes all the transient frame
  /// callbacks registered with [scheduleFrameCallback], in registration order.
  /// This includes all the [Ticker] instances that are driving
  /// [AnimationController] objects, which means all of the active [Animation]
  /// objects tick at this point.
```

## Steps

### Step 1 — Add a frame binding to the mini framework

Replace `lib/mini_framework.dart` with this version. It adds `flushLayout()` to
`MPipelineOwner` and a new `MFrameBinding` at the end:

```dart title="lib/mini_framework.dart" stage="new"
abstract class MWidget {
  const MWidget(this.name);

  final String name;

  MElement createElement();

  String describe();
}

class MText extends MWidget {
  const MText(super.name);

  @override
  MElement createElement() => MElement(this);

  @override
  String describe() => 'MText("$name")';
}

class MElement {
  MElement(this.widget);

  MWidget widget;
  MRenderObject? renderObject;
  MBuildOwner? owner;
  int value = 0;

  void mount() {
    renderObject = MRenderObject(widget.name);
    print('MOUNT  ${widget.describe()} -> ${renderObject!.describe()}');
  }

  void update(MWidget newWidget) {
    widget = newWidget;
    renderObject!.name = newWidget.name;
    print('UPDATE ${newWidget.describe()} -> ${renderObject!.describe()}');
  }

  void markNeedsBuild() => owner?.scheduleBuildFor(this);

  void rebuild() {
    renderObject!.name = '${widget.name} #$value';
    print('BUILD  render -> ${renderObject!.describe()}');
  }
}

class MBuildOwner {
  final List<MElement> _dirty = [];

  void scheduleBuildFor(MElement element) {
    if (!_dirty.contains(element)) _dirty.add(element);
    print('DIRTY  ${element.widget.describe()} (${_dirty.length} in list)');
  }

  void buildScope() {
    for (final element in _dirty.toList()) {
      element.rebuild();
    }
    _dirty.clear();
    print('BUILD  scope finished');
  }
}

class MSize {
  const MSize(this.width, this.height);

  final double width;
  final double height;

  @override
  String toString() => '${width}x$height';
}

class MConstraints {
  const MConstraints(
    this.minWidth,
    this.maxWidth,
    this.minHeight,
    this.maxHeight,
  );

  final double minWidth;
  final double maxWidth;
  final double minHeight;
  final double maxHeight;

  double constrainWidth(double width) {
    if (width < minWidth) return minWidth;
    if (width > maxWidth) return maxWidth;
    return width;
  }

  double constrainHeight(double height) {
    if (height < minHeight) return minHeight;
    if (height > maxHeight) return maxHeight;
    return height;
  }

  @override
  String toString() => 'w[$minWidth..$maxWidth] h[$minHeight..$maxHeight]';
}

class MPaintingContext {
  final List<String> commands = [];

  void drawRect(String name, MSize size) {
    commands.add('drawRect($name, $size)');
  }

  void pushLayer(String name, void Function(MPaintingContext child) painter) {
    commands.add('pushLayer($name)');
    final child = MPaintingContext();
    painter(child);
    commands.addAll(child.commands.map((String c) => '  $c'));
    commands.add('popLayer');
  }
}

class MPipelineOwner {
  final List<MRenderObject> _needsLayout = [];
  final List<MRenderObject> _needsPaint = [];

  void markNeedsLayout(MRenderObject object) {
    if (!_needsLayout.contains(object)) _needsLayout.add(object);
  }

  void markNeedsPaint(MRenderObject object) {
    if (!_needsPaint.contains(object)) _needsPaint.add(object);
  }

  void flushLayout() {
    for (final object in _needsLayout) {
      object.layout(const MConstraints(0, 300, 0, 200));
    }
    _needsLayout.clear();
  }

  void flushPaint() {
    final context = MPaintingContext();
    context.pushLayer('PictureLayer', (MPaintingContext child) {
      for (final object in _needsPaint) {
        object.paint(child);
      }
    });
    _needsPaint.clear();
    print('SCENE ${context.commands}');
  }
}

class MFrameBinding {
  final MBuildOwner buildOwner = MBuildOwner();
  final MPipelineOwner pipelineOwner = MPipelineOwner();
  final List<void Function(Duration)> _beginCallbacks = [];
  final List<void Function()> _drawCallbacks = [];

  void scheduleFrame() => print('SCHEDULE frame requested');

  void addTransientFrameCallback(void Function(Duration time) callback) =>
      _beginCallbacks.add(callback);

  void addPersistentFrameCallback(void Function() callback) =>
      _drawCallbacks.add(callback);

  void beginFrame(Duration timeStamp) {
    print('BEGIN frame at $timeStamp');
    for (final callback in _beginCallbacks.toList()) {
      callback(timeStamp);
    }
  }

  void drawFrame() {
    print('DRAW frame');
    buildOwner.buildScope();
    pipelineOwner.flushLayout();
    pipelineOwner.flushPaint();
    for (final callback in _drawCallbacks.toList()) {
      callback();
    }
  }
}

class MRenderObject {
  MRenderObject(this.name);

  String name;
  MSize size = const MSize(0, 0);
  MConstraints? _constraints;
  bool _needsLayout = true;

  void markNeedsLayout() => _needsLayout = true;

  void layout(MConstraints constraints) {
    if (!_needsLayout && _constraints == constraints) return;
    _constraints = constraints;
    performLayout(constraints);
    _needsLayout = false;
    print('LAYOUT $name: $constraints -> $size');
  }

  void performLayout(MConstraints constraints) {
    size = MSize(
      constraints.constrainWidth(80),
      constraints.constrainHeight(40),
    );
  }

  void paint(MPaintingContext context) {
    context.drawRect(name, size);
    print('PAINT $name -> ${context.commands.last}');
  }

  String describe() => 'MRenderObject("$name")';
}
```

New parts:

- `MFrameBinding` owns one `MBuildOwner` and one `MPipelineOwner`, just as
  `WidgetsBinding` combines the real ones.
- `beginFrame()` runs transient callbacks (animations) first.
- `drawFrame()` runs build scope, then layout, then paint, then post-frame
  callbacks. The order is the important part.

### Step 2 — Drive one frame by hand

Replace `bin/main.dart`:

```dart title="bin/main.dart" stage="new"
import '../lib/mini_framework.dart';

void main() {
  final binding = MFrameBinding();
  final element = MElement(const MText('Frame'))..owner = binding.buildOwner;
  element.mount();

  final render = element.renderObject!;
  binding.pipelineOwner.markNeedsLayout(render);
  binding.pipelineOwner.markNeedsPaint(render);

  binding.addTransientFrameCallback(
    (Duration time) => print('  TICK animation at $time'),
  );
  binding.addPersistentFrameCallback(() => print('  post-frame callback'));

  binding.beginFrame(const Duration(milliseconds: 16));
  binding.drawFrame();
  binding.scheduleFrame();
}
```

### Step 3 — Run it

```bash
dart run bin/main.dart
```

```output
MOUNT  MText("Frame") -> MRenderObject("Frame")
BEGIN frame at 0:00:00.016000
  TICK animation at 0:00:00.016000
DRAW frame
BUILD  scope finished
LAYOUT Frame: w[0.0..300.0] h[0.0..200.0] -> 80.0x40.0
PAINT Frame -> drawRect(Frame, 80.0x40.0)
SCENE [pushLayer(PictureLayer),   drawRect(Frame, 80.0x40.0), popLayer]
  post-frame callback
SCHEDULE frame requested
```

Read the order: animation callback → build → layout → paint → scene → post-frame
callback. That is the SDK's phase list in miniature. Nothing on screen changes
until `drawFrame()` runs — marking dirty only requests future work.

## Check your work

```bash
cd mini_flutter
dart run bin/main.dart
dart analyze
```

```output
BEGIN frame at 0:00:00.016000
  TICK animation at 0:00:00.016000
DRAW frame
BUILD  scope finished
LAYOUT Frame: w[0.0..300.0] h[0.0..200.0] -> 80.0x40.0
PAINT Frame -> drawRect(Frame, 80.0x40.0)
SCENE [pushLayer(PictureLayer),   drawRect(Frame, 80.0x40.0), popLayer]
  post-frame callback
SCHEDULE frame requested
Analyzing mini_flutter...
No issues found!
```

- [ ] Begin-frame callbacks run before build.
- [ ] Build, layout and paint appear in that order.
- [ ] Post-frame callbacks run last.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `BUILD` before `BEGIN` | You called `drawFrame()` before `beginFrame()`. | Begin the frame first. |
| `SCENE []` | Nothing was marked dirty before the frame. | Mark layout and paint as in step 2. |
| No post-frame line | The callback was registered as transient. | Use `addPersistentFrameCallback`. |

## Recap

- The engine signals frames through `PlatformDispatcher` callbacks.
- Vsync keeps frames aligned with the display's refresh.
- Transient callbacks tick animations; persistent callbacks run each draw.
- `drawFrame()` orders work: build → layout → paint → scene → finalisation.
- Dirty lists only *request* work; the frame performs it.

Next: [6.2 Tickers and animationControllers](#/c06-frame-loop/l17-animation).

## Practice

1. Add a second draw-frame callback and note that both run in registration
   order.
2. Call `drawFrame()` twice and see that layout and paint are skipped when
   nothing is dirty.

<details>
<summary>Show answer</summary>

Persistent callbacks run in the order they were added, matching Flutter's
persistent frame callback list. A second frame with empty dirty lists prints
`BUILD scope finished` and `SCENE []` but no `LAYOUT` or `PAINT`.

</details>
