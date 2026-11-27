## Goal

By the end of this lesson your own Dart code will mount a widget, create an
element for it, and make a render object — then update the same element with a
new widget instead of throwing it away.

## Before you start

- [4.1](#/c04-three-trees/l11-layer-map) is finished; `bin/layers.dart` prints
  the layer map.
- You know classes, inheritance and immutable fields.

## Concepts

### Element

> [!CONCEPT] What it is
> An **element** is a live instance of a widget at one place in the tree. The
> real declaration is `abstract class Element extends DiagnosticableTree
> implements BuildContext` ([framework.dart, line 3570](src:packages/flutter/lib/src/widgets/framework.dart#L3570)).

**Why we need it:** widgets are cheap, immutable descriptions that get created
again and again. Something must remember "this is the same spot in the tree as
before". That something is the element. It also holds the `BuildContext` your
`build()` methods receive.

**How it works:** `Widget.createElement()` is a factory: every time a widget is
placed in the tree, a *new element* is made
([framework.dart, lines 340–349](src:packages/flutter/lib/src/widgets/framework.dart#L340-L349)). One widget can be in the tree many times, with many elements.

### RenderObject

> [!CONCEPT] What it is
> A **render object** is a node that knows how to measure, lay out, hit test and
> paint. The real one is `abstract class RenderObject with
> DiagnosticableTreeMixin implements HitTestTarget`
> ([object.dart, line 2003](src:packages/flutter/lib/src/rendering/object.dart#L2003)).

**Why we need it:** a widget only says *what* to show. The render object does
the work: it asks for constraints, picks a size, and paints pixels. Most widgets
do not create render objects themselves — a `RenderObjectWidget` does.

**How it works:** an element creates and holds a render object; when the
widget changes, the element updates the *same* render object.

### Reconciliation

> [!CONCEPT] What it is
> **Reconciliation** is comparing the new widget with the old one and reusing
> the existing element when possible. Flutter reuses an element when the old
> and new widgets have the same `runtimeType` and `key`
> ([framework.dart, lines 316–323](src:packages/flutter/lib/src/widgets/framework.dart#L316-L323)).

**Why we need it:** rebuilding a whole tree every frame would waste work and
throw away State objects. Reusing elements keeps state and makes updates cheap.

**How it works:**

```text
old: MText("Hello")   → element #1 → render object #1
new: MText("Hi")      → same type? yes → update element #1, change its render object
new: MImage(...)      → different type? yes → remove element #1, mount a new one
```

## Steps

### Step 1 — Create the mini framework file

Inside `mini_flutter`, create `lib/mini_framework.dart`:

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

  void mount() {
    renderObject = MRenderObject(widget.name);
    print('MOUNT  ${widget.describe()} -> ${renderObject!.describe()}');
  }

  void update(MWidget newWidget) {
    widget = newWidget;
    renderObject!.name = newWidget.name;
    print('UPDATE ${newWidget.describe()} -> ${renderObject!.describe()}');
  }
}

class MRenderObject {
  MRenderObject(this.name);

  String name;

  String describe() => 'MRenderObject("$name")';
}
```

Line by line:

- `MWidget` is abstract and immutable: a `final` name, a `const` constructor,
  and an abstract `createElement()`.
- `MText` is a concrete description; `createElement()` returns a fresh element.
- `MElement` holds the current widget and its render object. `mount()` is the
  first-time setup; `update()` keeps the *same* element and render object.
- `MRenderObject` is the part that will later get sizes and paint.

> [!NOTE]
> Our mini names start with `M` so they cannot clash with the real Flutter
> classes. The structure mirrors the real three trees; it is not a copy of the
> SDK source.

### Step 2 — Mount, then update

Replace `bin/main.dart`:

```dart title="bin/main.dart" stage="new"
import '../lib/mini_framework.dart';

void main() {
  final element = MElement(const MText('Hello'));
  element.mount();
  element.update(const MText('Hello again'));
}
```

### Step 3 — Run it

```bash
dart run bin/main.dart
```

```output
MOUNT  MText("Hello") -> MRenderObject("Hello")
UPDATE MText("Hello again") -> MRenderObject("Hello again")
```

The element was created once. The second `MText` did not create a second
element — it updated the first one. That is reconciliation.

### Step 4 — Compare with the real names

| Our mini name | Real Flutter name | Job |
|---|---|---|
| `MWidget` | `Widget` | immutable description |
| `MText` | `Text`, `Container`, … | concrete description |
| `MElement` | `Element` | live place in the tree, `BuildContext` |
| `MRenderObject` | `RenderObject` | measure, layout, hit test, paint |
| `mount()` / `update()` | `Element.mount` / `Element.update` | first attach / reuse |

Open the real `createElement` declaration again at
[framework.dart, lines 340–349](src:packages/flutter/lib/src/widgets/framework.dart#L340-L349) and you will recognise the shape.

## Check your work

```bash
cd mini_flutter
dart run bin/main.dart
dart analyze
```

```output
MOUNT  MText("Hello") -> MRenderObject("Hello")
UPDATE MText("Hello again") -> MRenderObject("Hello again")
Analyzing mini_flutter...
No issues found!
```

- [ ] Creating an element calls `mount()` once.
- [ ] Calling `update()` does not print `MOUNT` again.
- [ ] I can say why widgets are immutable and elements are not.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `Target of URI doesn't exist: '../lib/mini_framework.dart'` | Wrong folder or filename. | Run `ls lib` from `mini_flutter`. |
| `Null check operator used on a null value` at `renderObject!` | `mount()` was not called before `update()`. | Call `element.mount()` first. |
| A second `MOUNT` line appears | You created a new element instead of updating. | Call `element.update(...)` on the existing one. |

## Recap

- Three trees work together: widget (description), element (identity), render
  object (work).
- `Widget.createElement()` makes a live element for each place in the tree.
- An element creates and updates its render object.
- Reconciliation reuses an element when type and key match.
- This is why hot reload can keep state: the element survives.

Next: [4.3 Dirty elements and the build owner](#/c04-three-trees/l13-dirty-build).

## Practice

1. Add `MBlock extends MWidget` whose `createElement()` also returns `MElement`,
   and print what should happen when an `MText` is replaced by an `MBlock`.
2. Add a `Key` string to `MWidget` and use it in your reuse rule.

<details>
<summary>Show answer</summary>

Different `runtimeType` means Flutter removes the old element and mounts a new
one — state would be lost. With a key, you also require the keys to match;
global keys can even move an element between parents.

</details>
