## Goal

By the end of this lesson your mini framework will collect paint commands in a
painting context, wrap them in a layer, and print the scene that would be sent
to the engine.

## Before you start

- [5.1](#/c05-layout-paint/l14-constraints) is finished; render objects have
  constraints and sizes.

## Concepts

### Canvas

> [!CONCEPT] What it is
> A **Canvas** is a drawing surface that records commands like "draw this
> rectangle" or "draw this text". The real Flutter canvas lives in the painting
> layer and ultimately talks to Skia or Impeller.

**Why we need it:** the rest of the framework should not need to know about
GPUs. It emits drawing commands; a lower layer turns them into pixels.

### PaintingContext

> [!CONCEPT] What it is
> A **PaintingContext** is passed to `RenderObject.paint()`. It records
> commands and can create child layers.

**How it works:** the real `RenderObject.paint(PaintingContext context, Offset
offset)` is the hook where drawing happens ([object.dart, line 3624](src:packages/flutter/lib/src/rendering/object.dart#L3624)).

### Layer

> [!CONCEPT] What it is
> A **Layer** is a piece of painted output that can be composited separately.
> Moving a layer on the GPU is cheap; repainting its contents is not.

**Why we need it:** animations often just move or fade a layer instead of
redrawing everything.

### Scene

> [!CONCEPT] What it is
> A **Scene** is the final collection of layers sent to the engine. The frame
> docs say: "The layer tree is turned into a `Scene` and sent to the GPU"
> ([binding.dart, lines 1509–1516](src:packages/flutter/lib/src/widgets/binding.dart#L1509-L1516)).

### Compositing

> [!CONCEPT] What it is
> **Compositing** combines layers into the final picture. In the frame pipeline
> it is its own phase, just after paint.

### PipelineOwner

> [!CONCEPT] What it is
> **PipelineOwner** is the counterpart of `BuildOwner`: it holds dirty *render*
> objects and flushes layout, compositing bits and paint in order
> ([object.dart, lines 1019–1031](src:packages/flutter/lib/src/rendering/object.dart#L1019-L1031)).

**Why we need it:** `BuildOwner` handles widget rebuilds; `PipelineOwner`
handles everything after them. Our mini version collects objects that need
paint and flushes them into one scene.

## Steps

### Step 1 — Add painting to the mini framework

Replace `lib/mini_framework.dart` with this version (only `MPaintingContext`,
`MPipelineOwner` and `MRenderObject.paint` are new):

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
  final List<MRenderObject> _needsPaint = [];

  void markNeedsPaint(MRenderObject object) {
    if (!_needsPaint.contains(object)) _needsPaint.add(object);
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

Line by line:

- `MPaintingContext.commands` — our stand-in for a `Canvas`: just a list of
  strings describing what to draw.
- `pushLayer(name, painter)` — start a layer, let a callback paint into a child
  context, then close it. Real layers can be moved cheaply later.
- `MPipelineOwner.markNeedsPaint` — queue a render object.
- `flushPaint()` — paint all queued objects into one context and print the
  resulting scene.
- `MRenderObject.paint(context)` — record a rectangle using the size chosen in
  layout. Painting can only use information layout already decided.

### Step 2 — Produce a scene

Replace `bin/main.dart`:

```dart title="bin/main.dart" stage="new"
import '../lib/mini_framework.dart';

void main() {
  final element = MElement(const MText('Picture'));
  element.mount();

  final render = element.renderObject!;
  render.layout(const MConstraints(0, 300, 0, 200));

  final owner = MPipelineOwner();
  owner.markNeedsPaint(render);
  owner.flushPaint();
}
```

### Step 3 — Run it

```bash
dart run bin/main.dart
```

```output
MOUNT  MText("Picture") -> MRenderObject("Picture")
LAYOUT Picture: w[0.0..300.0] h[0.0..200.0] -> 80.0x40.0
PAINT Picture -> drawRect(Picture, 80.0x40.0)
SCENE [pushLayer(PictureLayer),   drawRect(Picture, 80.0x40.0), popLayer]
```

The last line is our toy `Scene`: a layer with one drawing command inside. The
real framework sends a real `Scene` to the engine, which rasterises it with
Skia or Impeller.

### Step 4 — Mark dirty twice

Add a second `owner.markNeedsPaint(render);` before `flushPaint()`. The paint
still happens once, because `markNeedsPaint` refuses duplicates — the same
batching idea as `BuildOwner`.

## Check your work

```bash
cd mini_flutter
dart run bin/main.dart
dart analyze
```

```output
MOUNT  MText("Picture") -> MRenderObject("Picture")
LAYOUT Picture: w[0.0..300.0] h[0.0..200.0] -> 80.0x40.0
PAINT Picture -> drawRect(Picture, 80.0x40.0)
SCENE [pushLayer(PictureLayer),   drawRect(Picture, 80.0x40.0), popLayer]
Analyzing mini_flutter...
No issues found!
```

- [ ] Paint uses the size computed by layout.
- [ ] The output contains `pushLayer`, a draw command and `popLayer`.
- [ ] Marking the same object dirty twice paints it once.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `SCENE []` | Nothing was marked for paint. | Call `markNeedsPaint(render)` before `flushPaint()`. |
| `PAINT` shows `0x0` | Layout was skipped. | Call `layout(...)` before painting. |
| Two `PAINT` lines | The duplicate guard was removed. | Restore `_needsPaint.contains(object)`. |

## Recap

- `Canvas` records drawing commands; `PaintingContext` passes them along.
- `RenderObject.paint()` emits commands using sizes from layout.
- Layers group painted output so compositing can be cheap.
- `PipelineOwner` collects dirty render objects and flushes paint.
- The final layer tree becomes a `Scene` sent to the GPU.

Next: [6.1 Begin frame, draw frame, repeat](#/c06-frame-loop/l16-frame-loop).

## Practice

1. Add a second render object and paint both into the same scene.
2. Add `MPaintingContext.drawText(String text)` and use it in `paint()`.

<details>
<summary>Show answer</summary>

Mount and lay out a second `MElement`, mark both objects for paint, then call
`flushPaint()` once — the scene will contain two draw commands inside the layer.
A `drawText` method simply adds another string to `commands`.

</details>
