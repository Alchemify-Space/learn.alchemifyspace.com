## Goal

By the end of this lesson your mini classes share a common parent, use a mixin
for debug printing, and implement an interface — the three Dart features that
hold the real Flutter framework together.

## Before you start

- [2.2](#/c02-dart-deep/l05-classes) is finished; `lib/mini_widget.dart` exists.
- You can create objects and call methods.

## Concepts

### Inheritance

> [!CONCEPT] What it is
> **Inheritance** lets a class reuse another class with `extends`. The child
> gets the parent's fields and methods, and can add or override its own.

**Why we need it:** in Flutter, `StatelessWidget extends Widget` and
`StatefulWidget extends Widget` ([framework.dart, line 523](src:packages/flutter/lib/src/widgets/framework.dart#L523)). All widgets share the same base behaviour.

**How it works:**

```dart title="example.dart" stage="example"
class Animal {
  String speak() => '...';
}

class Dog extends Animal {
  @override
  String speak() => 'Woof!';
}
```

`@override` is a tag that says "I am intentionally replacing the parent's
version". Dart checks that a matching method really exists.

### Abstract class

> [!CONCEPT] What it is
> An **abstract class** cannot be created directly. It exists to describe what
> its children must offer. A method with no body, like `String describe();`, is
> a requirement.

**Why we need it:** Flutter's `Widget` is abstract — you never create a plain
`Widget`, you create a `Text` or a `Center`. The real declaration is
([framework.dart, lines 523–531](src:packages/flutter/lib/src/widgets/framework.dart#L523-L531)):

```dart title="packages/flutter/lib/src/widgets/framework.dart" stage="example" from="packages/flutter/lib/src/widgets/framework.dart:523-531"
abstract class StatelessWidget extends Widget {
  /// Initializes [key] for subclasses.
  const StatelessWidget({super.key});

  /// Creates a [StatelessElement] to manage this widget's location in the tree.
  ///
  /// It is uncommon for subclasses to override this method.
  @override
  StatelessElement createElement() => StatelessElement(this);
```

### Interface

> [!CONCEPT] What it is
> An **interface** is a promise: "this class has these methods". In Dart, any
> class can be used as an interface with `implements`.

**Why we need it:** `RenderObject` implements `HitTestTarget`
([object.dart, line 2003](src:packages/flutter/lib/src/rendering/object.dart#L2003)), which promises it can answer "does a tap land on you?".

**How it works:** if you write `implements Comparable<MiniRender>`, Dart requires
you to write `compareTo`. The compiler refuses to let you forget.

### Mixin

> [!CONCEPT] What it is
> A **mixin** is a package of methods you can add sideways with `with`. Unlike
> inheritance, it does not say "is a kind of" — it says "also knows how to".

**Why we need it:** Flutter adds debugging, diagnostics and binding behaviour
to unrelated classes with mixins. For example
([scheduler/binding.dart, line 250](src:packages/flutter/lib/src/scheduler/binding.dart#L250)):

```dart title="packages/flutter/lib/src/scheduler/binding.dart" stage="example" from="packages/flutter/lib/src/scheduler/binding.dart:250-250"
mixin SchedulerBinding on BindingBase {
```

The words `on BindingBase` mean "this mixin may only be used on classes that
are (or extend) `BindingBase`". Our `Debuggable` mixin will have `on TreeNode`
for the same reason: it needs to call `describe()`.

## Steps

### Step 1 — Create the shared parent and mixin

Create `lib/tree_node.dart`:

```dart title="lib/tree_node.dart" stage="new"
abstract class TreeNode {
  const TreeNode();

  String describe();
}

mixin Debuggable on TreeNode {
  void debug() {
    print('DEBUG: ${describe()}');
  }
}
```

Line by line:

- `abstract class TreeNode` — a base we cannot create directly.
- `String describe();` — no body: every child **must** implement it.
- `mixin Debuggable on TreeNode` — reusable methods for tree nodes only.
- `describe()` inside the mixin works because `on TreeNode` guarantees the
  method exists.

### Step 2 — Make MiniWidget use them

Replace `lib/mini_widget.dart` with:

```dart title="lib/mini_widget.dart" stage="new"
import 'tree_node.dart';

class MiniWidget extends TreeNode with Debuggable {
  final String name;

  const MiniWidget(this.name);

  @override
  String describe() => 'MiniWidget(name: $name)';
}
```

`extends` gives the requirement; `with` adds `debug()`. The `=> ...` form is a
short way to write `{ return ...; }` for one-line functions.

### Step 3 — Add a render object that implements an interface

Create `lib/mini_render.dart`:

```dart title="lib/mini_render.dart" stage="new"
import 'tree_node.dart';

class MiniRender extends TreeNode
    with Debuggable
    implements Comparable<MiniRender> {
  final int depth;

  const MiniRender(this.depth);

  @override
  String describe() => 'MiniRender(depth: $depth)';

  @override
  int compareTo(MiniRender other) => depth.compareTo(other.depth);
}
```

`Comparable<T>` asks for `compareTo`: a negative number means "this comes
first", positive means "the other comes first", zero means equal.

### Step 4 — Use both objects

Replace `bin/main.dart` with:

```dart title="bin/main.dart" stage="new"
import '../lib/mini_widget.dart';
import '../lib/mini_render.dart';

void main() {
  const MiniWidget title = MiniWidget('Hello');
  const MiniRender render = MiniRender(2);

  title.debug();
  render.debug();
  print('smaller? ${render.compareTo(const MiniRender(3)) < 0}');
}
```

```bash
dart run bin/main.dart
```

```output
DEBUG: MiniWidget(name: Hello)
DEBUG: MiniRender(depth: 2)
smaller? true
```

One mixin method (`debug`) works on two different classes. That is exactly why
Flutter uses mixins for bindings.

## Check your work

```bash
cd mini_flutter
dart run bin/main.dart
dart analyze
```

```output
DEBUG: MiniWidget(name: Hello)
DEBUG: MiniRender(depth: 2)
smaller? true
Analyzing mini_flutter...
No issues found!
```

- [ ] `TreeNode` is abstract and cannot be created directly.
- [ ] Both mini classes use `with Debuggable`.
- [ ] `MiniRender` implements `Comparable<MiniRender>` and defines
      `compareTo`.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `Abstract class can't be instantiated` | You wrote `TreeNode()` somewhere. | Create a child class instead. |
| `Missing concrete implementation of 'compareTo'` | You wrote `implements Comparable<...>` but no `compareTo`. | Add the method. |
| `The mixin 'Debuggable' can't be mixed onto...` | The class does not extend `TreeNode`. | Extend `TreeNode` or loosen the `on` clause. |

## Recap

- `extends` reuses a parent class; children can `@override` methods.
- Abstract classes state requirements; they cannot be created directly.
- `implements` makes a promise the compiler checks.
- `with` adds reusable methods sideways; `on Type` limits where a mixin can be
  used.
- Flutter combines all four in `Widget`, `RenderObject` and the bindings.

Next: [2.4 Generics, null safety and async/await](#/c02-dart-deep/l07-generics-async).

## Practice

1. Add a second mixin called `Summarisable` with a `summary()` method and mix it
   into both mini classes.
2. Try removing `compareTo` and read the compiler error. Put it back.

<details>
<summary>Show answer</summary>

```dart title="lib/tree_node.dart" stage="edit"
mixin Summarisable on TreeNode {
  String summary() => 'summary: ${describe()}';
}
```

Then add `with Debuggable, Summarisable` to each class.

</details>
