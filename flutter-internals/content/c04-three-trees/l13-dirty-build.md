## Goal

By the end of this lesson your mini framework marks elements dirty and rebuilds
each one only once per build scope — the same batching trick behind
`setState()`.

## Before you start

- [4.2](#/c04-three-trees/l12-three-trees) is finished; `lib/mini_framework.dart`
  has `MWidget`, `MElement` and `MRenderObject`.

## Concepts

### Dirty

> [!CONCEPT] What it is
> **Dirty** means "marked as needing work on the next frame". Nothing is rebuilt
> at the moment you mark it; the work is deferred.

**Why we need it:** `setState()` can be called many times in one tap. If each
call rebuilt the tree immediately, we would do the same work over and over.
Deferring lets Flutter do one rebuild per frame.

### BuildOwner

> [!CONCEPT] What it is
> **BuildOwner** keeps the dirty element list. The real method is
> ([framework.dart, line 2949](src:packages/flutter/lib/src/widgets/framework.dart#L2949)):

```dart title="packages/flutter/lib/src/widgets/framework.dart" stage="example" from="packages/flutter/lib/src/widgets/framework.dart:2949-2949"
  void scheduleBuildFor(Element element) {
```

and the batch runs inside
([framework.dart, line 3069](src:packages/flutter/lib/src/widgets/framework.dart#L3069)):

```dart title="packages/flutter/lib/src/widgets/framework.dart" stage="example" from="packages/flutter/lib/src/widgets/framework.dart:3069-3069"
  void buildScope(Element context, [VoidCallback? callback]) {
```

**Why we need it:** a single owner for the whole tree can sort dirty elements
by depth and rebuild parents before children, avoiding duplicate work.

### Rebuild

> [!CONCEPT] What it is
> A **rebuild** calls `build()` again to get a new widget description, then
> updates the existing element. The real `ComponentElement.performRebuild()`
> does exactly that
> ([framework.dart, lines 5823–5835](src:packages/flutter/lib/src/widgets/framework.dart#L5823-L5835)):

```dart title="packages/flutter/lib/src/widgets/framework.dart" stage="example" from="packages/flutter/lib/src/widgets/framework.dart:5823-5835"
  void performRebuild() {
    Widget built;
    try {
      assert(() {
        _debugDoingBuild = true;
        return true;
      }());
      built = build();
```

**How it works:** `setState` → `markNeedsBuild` → `scheduleBuildFor` → (later)
`buildScope` → `rebuild` → new description → update render object.

## Steps

### Step 1 — Add a build owner to the mini framework

Replace `lib/mini_framework.dart` with this complete version:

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

class MRenderObject {
  MRenderObject(this.name);

  String name;

  String describe() => 'MRenderObject("$name")';
}
```

New parts:

- `MBuildOwner._dirty` — the waiting list. `_dirty.contains(element)` prevents
  adding the same element twice.
- `markNeedsBuild()` — our stand-in for `setState`; it only puts the element on
  the list.
- `buildScope()` — the batch: rebuild each dirty element, then clear the list.
- `rebuild()` — uses `value` to produce a new render-object name, like `build()`
  producing a new description.

### Step 2 — Mark twice, rebuild once

Replace `bin/main.dart`:

```dart title="bin/main.dart" stage="new"
import '../lib/mini_framework.dart';

void main() {
  final owner = MBuildOwner();
  final element = MElement(const MText('Counter'))..owner = owner;
  element.mount();

  element.value = 1;
  element.markNeedsBuild();
  element.value = 2;
  element.markNeedsBuild();

  owner.buildScope();
  print('FINAL ${element.renderObject!.describe()}');
}
```

`..owner = owner` is Dart's **cascade**: it sets the field and still returns the
element for `final element = ...`.

### Step 3 — Run it

```bash
dart run bin/main.dart
```

```output
MOUNT  MText("Counter") -> MRenderObject("Counter")
DIRTY  MText("Counter") (1 in list)
DIRTY  MText("Counter") (1 in list)
BUILD  render -> MRenderObject("Counter #2")
BUILD  scope finished
FINAL MRenderObject("Counter #2")
```

Two marks, one rebuild, using the newest value. That is the whole point of the
dirty list.

### Step 4 — Connect it to the app you built

In `mini_counter`, tapping `+` calls `setState`, which marks its element dirty
with the real `BuildOwner`. You cannot see that list, but you can feel its
effect: two rapid taps still produce one new screen with the final count. Our
mini program makes the invisible list visible.

## Check your work

```bash
cd mini_flutter
dart run bin/main.dart
dart analyze
```

```output
MOUNT  MText("Counter") -> MRenderObject("Counter")
DIRTY  MText("Counter") (1 in list)
DIRTY  MText("Counter") (1 in list)
BUILD  render -> MRenderObject("Counter #2")
BUILD  scope finished
FINAL MRenderObject("Counter #2")
Analyzing mini_flutter...
No issues found!
```

- [ ] `markNeedsBuild()` prints `DIRTY` but does not rebuild.
- [ ] Calling it twice adds one entry to the list.
- [ ] `buildScope()` produces exactly one `BUILD` line.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `Cannot use '...' without an assignment` | The cascade syntax was misplaced. | Write `final x = MElement(...)..owner = owner;`. |
| Two `BUILD` lines | The dirty list allowed duplicates. | Restore the `_dirty.contains(element)` check. |
| `FINAL` shows `#1` | `value` was changed after the scope. | Change values before calling `buildScope()`. |

## Recap

- Marking dirty defers work; it does not do the work immediately.
- `BuildOwner` holds the dirty list and runs a build scope.
- One element in the list means one rebuild, even after many marks.
- `setState()` in a real app is this mechanism, called from `State`.

Next: [5.1 Mini layout: constraints in, sizes out](#/c05-layout-paint/l14-constraints).

## Practice

1. Add a second element, mark both dirty, and predict the number of `BUILD`
   lines.
2. Add an `unmount()` method that removes an element from the dirty list.

<details>
<summary>Show answer</summary>

Two dirty elements produce two `BUILD` lines — one per element, not one per
mark. Removing an element before `buildScope()` should also remove it from
`_dirty`, otherwise you may rebuild something no longer in the tree.

</details>
