## Goal

By the end of this lesson your mini render object will receive min/max
constraints, clamp its chosen size to them, and skip layout when nothing changed.

## Before you start

- [4.3](#/c04-three-trees/l13-dirty-build) is finished; `lib/mini_framework.dart`
  has widgets, elements, a build owner and render objects.

## Concepts

### BoxConstraints

> [!CONCEPT] What it is
> **BoxConstraints** is a range of allowed width and height: `minWidth`,
> `maxWidth`, `minHeight`, `maxHeight`
> ([box.dart, lines 100–107](src:packages/flutter/lib/src/rendering/box.dart#L100-L107)). A child must choose a size inside that range.

**Why we need it:** it is the entire contract between parent and child. Tight
constraints (min == max) mean "be exactly this size". Loose constraints (min 0)
mean "anything up to this".

### Layout

> [!CONCEPT] What it is
> **Layout** is the phase where `RenderObject.layout(constraints)` asks
> `performLayout()` to compute a size
> ([object.dart, lines 2810–2810](src:packages/flutter/lib/src/rendering/object.dart#L2810-L2810), [object.dart, lines 3017–3017](src:packages/flutter/lib/src/rendering/object.dart#L3017-L3017)). `PipelineOwner.flushLayout()` walks the dirty ones
> ([object.dart, line 1137](src:packages/flutter/lib/src/rendering/object.dart#L1137-L1137)).

**How it works:**

```text
parent: here are my constraints -> child.layout(c)
child:  I choose a size inside c -> parent reads child.size
```

### ParentData

> [!CONCEPT] What it is
> **ParentData** is extra information a parent attaches to each child, such as
> the child's offset ([object.dart, line 57](src:packages/flutter/lib/src/rendering/object.dart#L57)).

**Why we need it:** a `Row` needs to remember where each child was placed.
Flutter stores that on the child so the paint phase can use it.

### Relayout boundary

> [!CONCEPT] What it is
> A **relayout boundary** is a render object whose size change cannot affect
> its parent. Layout work can stop there.

**Why we need it:** without boundaries, changing one small label would relayout
the entire screen. Flutter marks boundaries automatically when a child's
constraints are tight.

## Steps

### Step 1 — Add sizes and constraints to the mini framework

Replace `lib/mini_framework.dart` with this version (the earlier widget,
element and build-owner code is unchanged; new classes are at the bottom):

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

  String describe() => 'MRenderObject("$name")';
}
```

Line by line:

- `MSize` — our tiny size class so we do not need `dart:ui`.
- `MConstraints.constrainWidth/Height` — clamp a wanted size into the allowed
  range. This is what Flutter's `BoxConstraints.constrain()` does.
- `layout()` — skip work when the constraints are unchanged and nothing is
  dirty; otherwise call `performLayout()` and remember the result.
- `performLayout()` — our render object *wants* 80×40. The constraints decide
  what it gets.

### Step 2 — Run three layouts

Replace `bin/main.dart`:

```dart title="bin/main.dart" stage="new"
import '../lib/mini_framework.dart';

void main() {
  final element = MElement(const MText('Box'));
  element.mount();

  final render = element.renderObject!;
  render.layout(const MConstraints(0, 300, 0, 200));
  render.layout(const MConstraints(0, 50, 0, 20));
  render.layout(const MConstraints(0, 50, 0, 20));
}
```

### Step 3 — Read the output

```bash
dart run bin/main.dart
```

```output
MOUNT  MText("Box") -> MRenderObject("Box")
LAYOUT Box: w[0.0..300.0] h[0.0..200.0] -> 80.0x40.0
LAYOUT Box: w[0.0..50.0] h[0.0..20.0] -> 50.0x20.0
```

Three calls, two layout lines:

1. With a large maximum, the object gets its wanted 80×40.
2. With a smaller maximum, 80 and 40 are clamped to 50 and 20.
3. The third call has the same constraints and no dirty flag, so layout is
   skipped. Const objects with the same values are the same instance in Dart,
   which makes `_constraints == constraints` true.

That skip is a tiny version of a relayout boundary: unchanged input, no work.

## Check your work

```bash
cd mini_flutter
dart run bin/main.dart
dart analyze
```

```output
MOUNT  MText("Box") -> MRenderObject("Box")
LAYOUT Box: w[0.0..300.0] h[0.0..200.0] -> 80.0x40.0
LAYOUT Box: w[0.0..50.0] h[0.0..20.0] -> 50.0x20.0
Analyzing mini_flutter...
No issues found!
```

- [ ] The second layout clamps the size to 50×20.
- [ ] The third layout prints nothing.
- [ ] I can explain tight vs loose constraints.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| Three `LAYOUT` lines | `_needsLayout` was never set to false. | Set it after `performLayout`. |
| Size larger than the maximum | `constrainWidth`/`constrainHeight` were not used. | Clamp both dimensions. |
| `The getter 'width' isn't defined` | You used `size.width` on a plain string. | Use `MSize`. |

## Recap

- Constraints are the min/max size a parent allows.
- `layout()` calls `performLayout()`; `PipelineOwner.flushLayout()` drives it.
- Children clamp their desired size into the constraints.
- ParentData stores position information on children.
- Relayout boundaries stop unnecessary layout work.

Next: [5.2 Mini painting: canvas, layers and a scene](#/c05-layout-paint/l15-paint-layers).

## Practice

1. Make `performLayout()` want 200×200 and predict the two resulting sizes.
2. Call `markNeedsLayout()` before the third layout and explain why it prints
   again.

<details>
<summary>Show answer</summary>

With a wanted 200×200 the outputs are 200×200 (first constraints) and 50×20
(second). Marking dirty forces the third layout even with identical
constraints, because `_needsLayout` is true.

</details>
