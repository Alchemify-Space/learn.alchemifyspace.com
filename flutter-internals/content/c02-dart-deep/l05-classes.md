## Goal

By the end of this lesson you will have a `MiniWidget` class in its own file,
created two objects from it, and seen how a class describes data and behaviour —
the exact pattern Flutter uses for widgets.

## Before you start

- [2.1](#/c02-dart-deep/l04-control-flow) is finished and `dart analyze` is
  clean.
- You know variables, types, functions, `if`, loops, lists and maps.

## Concepts

### Class

> [!CONCEPT] What it is
> A **class** is a blueprint. It says what data an object has (fields) and what
> it can do (methods).

**Why we need it:** Flutter is built from classes: `Widget`, `Element`,
`RenderObject`, `State`. When you read `class Widget extends DiagnosticableTree`
([framework.dart, line 312](src:packages/flutter/lib/src/widgets/framework.dart#L312)), you need to know what a class is.

**How it works, in a tiny example:**

```dart title="example.dart" stage="example"
class Button {
  final String label;          // field
  const Button(this.label);    // constructor

  String describe() => 'Button: $label';  // method
}
```

### Object

> [!CONCEPT] What it is
> An **object** is one real thing made from a class. `const Button('Save')`
> creates an object. Two objects from the same class can hold different data.

**Why we need it:** your screen has many `Text` widgets. Each is a separate
object with its own string, but all follow the same class.

### Field

> [!CONCEPT] What it is
> A **field** is a variable inside a class. `final String name;` says every
> `MiniWidget` has a name that never changes after creation.

**How it works:** fields are declared in the class body and usually set by the
constructor.

### Method

> [!CONCEPT] What it is
> A **method** is a function inside a class. You call it on an object:
> `title.describe()`.

**Why we need it:** `build()`, `layout()` and `paint()` are methods. They are
the actions the framework performs on its objects.

### Constructor

> [!CONCEPT] What it is
> A **constructor** runs when you create an object. In Dart, `const
> MiniWidget(this.name);` is a shortcut: take the argument and store it in the
> field called `name`.

**Why we need it:** constructors guarantee a new object starts in a valid
state.

### Immutability

> [!CONCEPT] What it is
> **Immutable** means "cannot change after creation". In Dart, `final` fields
> plus a `const` constructor make an immutable class.

**Why we need it:** this is the single most important design rule in Flutter's
widget layer. The real `Widget` class is marked `@immutable` and its `key` field
is `final` ([framework.dart, lines 311–314](src:packages/flutter/lib/src/widgets/framework.dart#L311-L314)).

**How it works:** when you want a different screen, you *create a new widget*
rather than editing the old one. Flutter compares new and old objects and
updates only what changed. Cheap object creation is fine; surprising mutations
are not.

## Steps

### Step 1 — Create lib/mini_widget.dart

Make a `lib` folder inside `mini_flutter`, then create this file:

```bash
mkdir -p lib
```

```dart title="lib/mini_widget.dart" stage="new"
class MiniWidget {
  final String name;

  const MiniWidget(this.name);

  String describe() {
    return 'MiniWidget(name: $name)';
  }
}
```

Line by line:

- `class MiniWidget {` — the blueprint starts here.
- `final String name;` — data that belongs to every instance.
- `const MiniWidget(this.name);` — a `const` constructor that stores the
  argument in `name`.
- `String describe() { ... }` — a method returning a description.

### Step 2 — Use the class from main.dart

Replace `bin/main.dart` with:

```dart title="bin/main.dart" stage="new"
import '../lib/mini_widget.dart';

void main() {
  const MiniWidget title = MiniWidget('Hello');
  MiniWidget counter = const MiniWidget('Counter');

  print(title.describe());
  print(counter.describe());
  print(title.name);
}
```

Line by line:

- `import '../lib/mini_widget.dart';` — brings the class in from another file.
  `../` means "go up one folder from `bin`".
- `const MiniWidget title = MiniWidget('Hello');` — the whole object is a
  compile-time constant.
- `MiniWidget counter = const MiniWidget('Counter');` — only the right side is
  constant; the variable itself is a normal object. Both forms are valid.
- `title.describe()` — calling a method on an object.

> [!TIP]
> We use a **relative** import (`../lib/...`) so no package setup is needed.
> Flutter apps normally use `package:my_app/...` imports.

### Step 3 — Run and check

```bash
dart run bin/main.dart
dart analyze
```

```output
MiniWidget(name: Hello)
MiniWidget(name: Counter)
Hello
Analyzing mini_flutter...
No issues found!
```

### Step 4 — Compare with the real Widget class

Open the real source in this repository:

```dart title="packages/flutter/lib/src/widgets/framework.dart" stage="example" from="packages/flutter/lib/src/widgets/framework.dart:311-314"
@immutable
abstract class Widget extends DiagnosticableTree {
  /// Initializes [key] for subclasses.
  const Widget({this.key});
```

Our `MiniWidget` is the same idea in three lines: immutable fields, a const
constructor, and a method for describing itself.

## Check your work

```bash
cd mini_flutter
dart run bin/main.dart
dart analyze
```

```output
MiniWidget(name: Hello)
MiniWidget(name: Counter)
Hello
Analyzing mini_flutter...
No issues found!
```

- [ ] `lib/mini_widget.dart` exists with a `final` field and a `const`
      constructor.
- [ ] `bin/main.dart` imports it with a relative path.
- [ ] Calling `describe()` on two objects prints two different names.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `Target of URI doesn't exist: '../lib/mini_widget.dart'` | The file is in the wrong place or the path is wrong. | Run `ls lib` from `mini_flutter`; use `../lib/...` from `bin`. |
| `Can't assign to the final variable 'name'` | You tried to change a `final` field. | Create a new object instead — that is the Flutter way. |
| `The class 'MiniWidget' is abstract...` | `abstract` was copied from the real `Widget` example. | Remove `abstract` from your own class. |

## Recap

- A class is a blueprint; an object is one instance of it.
- Fields hold data, methods are functions belonging to the object.
- A constructor sets starting values.
- Immutable widgets use `final` fields and `const` constructors.
- Flutter compares new immutable descriptions with old ones to decide what to
  update.

Next: [2.3 Inheritance, abstract classes, mixins and interfaces](#/c02-dart-deep/l06-oop).

## Practice

1. Add a `bool visible` field to `MiniWidget` and print it in `describe()`.
2. Create three objects in a `List<MiniWidget>` and loop over them, printing
   each description.

<details>
<summary>Show answer</summary>

```dart title="bin/main.dart" stage="edit"
List<MiniWidget> widgets = [
  const MiniWidget('A', true),
  const MiniWidget('B', false),
];
for (MiniWidget widget in widgets) {
  print(widget.describe());
}
```

You will need to add `final bool visible;` and change the constructor to
`const MiniWidget(this.name, this.visible);`.

</details>
