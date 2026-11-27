## Goal

By the end of this lesson you can read signatures like `ValueNotifier<T>` and
`Future<void> pumpWidget(...)`, and you have a generic `Box<T>` that can hold an
int, a string, or nothing at all.

## Before you start

- [2.3](#/c02-dart-deep/l06-oop) is finished; your mini classes compile.
- You know classes, fields, constructors, methods and mixins.

## Concepts

### Generic type

> [!CONCEPT] What it is
> A **generic** is a type written in angle brackets, like `Box<int>`. The `T`
> inside the class is a placeholder that becomes the real type when you create
> an object.

**Why we need it:** Flutter's `ValueNotifier<T>` can wrap a `String`, an `int`
or anything else while staying type-safe. The real declaration is
([change_notifier.dart, line 542](src:packages/flutter/lib/src/foundation/change_notifier.dart#L542)):

```dart title="packages/flutter/lib/src/foundation/change_notifier.dart" stage="example" from="packages/flutter/lib/src/foundation/change_notifier.dart:542-542"
class ValueNotifier<T> extends ChangeNotifier implements ValueListenable<T> {
```

**How it works, in a small example:**

```dart title="example.dart" stage="example"
class Box<T> {
  final T value;
  const Box(this.value);
}

void main() {
  const Box<int> age = Box(30);
  const Box<String> name = Box('Ayesha');
  // Box<int>('Ayesha');  // error: wrong type
}
```

### Null safety

> [!CONCEPT] What it is
> **Null safety** means a variable cannot hold `null` unless its type ends with
> `?`. `String` means "definitely text"; `String?` means "text or nothing".

**Why we need it:** it removes a whole class of crashes ("null check operator
used on a null value"). Flutter's APIs show it everywhere, for example
`Duration? duration` in `pumpWidget` below.

**How it works:** check before using a nullable value:

```dart title="example.dart" stage="example"
String? nickname;
if (nickname != null) {
  print(nickname.length); // safe here
}
```

You can also use `??` (from [2.1](#/c02-dart-deep/l04-control-flow)) to supply a
default.

### Future

> [!CONCEPT] What it is
> A **Future** is a promise of a value that will arrive later. `Future<String>`
> means "a string, eventually".

**Why we need it:** reading a file, waiting for the network or waiting for the
next screen update all take time. Flutter's test helper returns one
([widget_tester.dart, lines 589–592](src:packages/flutter_test/lib/src/widget_tester.dart#L589-L592)):

```dart title="packages/flutter_test/lib/src/widget_tester.dart" stage="example" from="packages/flutter_test/lib/src/widget_tester.dart:589-592"
  Future<void> pumpWidget(
    Widget widget, {
    Duration? duration,
    EnginePhase phase = EnginePhase.sendSemanticsUpdate,
```

`Future<void>` means "when this finishes, there is no result to hand back".

### async and await

> [!CONCEPT] What it is
> Mark a function `async`, then use `await` before a Future to pause *that
> function* until the value is ready. The rest of the program keeps running.

**Why we need it:** writing `await loadLabel()` reads like ordinary step-by-step
code, even though the wait is happening in the background.

**How it works:** an `async` function always returns a Future. A function that
uses `await` must be marked `async` — including `main()` if you await inside it.

## Steps

### Step 1 — Create a generic Box

Create `lib/box.dart`:

```dart title="lib/box.dart" stage="new"
class Box<T> {
  final T? value;

  const Box(this.value);

  bool get isEmpty => value == null;

  String describe() => 'Box<$T>(${value ?? 'empty'})';
}
```

Line by line:

- `class Box<T>` — one class, any type.
- `final T? value;` — the value may be of type `T`, or it may be `null`.
- `bool get isEmpty => ...` — a getter: a property computed by code, called
  like a field (`nothing.isEmpty`).
- `value ?? 'empty'` — fall back to the word `empty` when there is no value.

### Step 2 — Use it with two types, including no value

Replace `bin/main.dart`:

```dart title="bin/main.dart" stage="new"
import '../lib/box.dart';

Future<String> loadLabel() async {
  await Future<void>.delayed(const Duration(milliseconds: 1));
  return 'Loaded label';
}

void main() async {
  const Box<int> number = Box(42);
  const Box<String> nothing = Box(null);

  print(number.describe());
  print(nothing.describe());
  print('empty? ${nothing.isEmpty}');

  String label = await loadLabel();
  print(label);
}
```

Line by line:

- `Box<int>` and `Box<String>` — the same class specialised twice.
- `Box(null)` — allowed because the field is `T?`.
- `Future<String> loadLabel() async` — a function that promises a string later.
- `await Future<void>.delayed(...)` — do nothing for one millisecond, then
  continue. This is a stand-in for a slow operation.
- `String label = await loadLabel();` — unwrap the Future into a plain string.
  `main()` therefore needs `async`.

### Step 3 — Run it

```bash
dart run bin/main.dart
dart analyze
```

```output
Box<int>(42)
Box<String>(empty)
empty? true
Loaded label
Analyzing mini_flutter...
No issues found!
```

### Step 4 — See the type safety

Change `const Box<int> number = Box('oops');` and run `dart analyze`. You get an
error because `Box<int>` cannot hold a string. Change it back to `42`.

## Check your work

```bash
cd mini_flutter
dart run bin/main.dart
dart analyze
```

```output
Box<int>(42)
Box<String>(empty)
empty? true
Loaded label
Analyzing mini_flutter...
No issues found!
```

- [ ] `Box<T>` works with both `int` and `String`.
- [ ] `Box(null)` compiles because the field is nullable.
- [ ] I can explain why `main()` is marked `async`.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `The await expression can only be used in an async function` | `await` was used in a normal function. | Add `async` after the function signature. |
| `A value of type 'String' can't be assigned to...` | You used the wrong type argument on `Box`. | Match the type argument to the value. |
| `The method 'isEmpty' isn't defined` | You forgot the `get` keyword in `Box`. | Write `bool get isEmpty => ...;`. |

## Recap

- Generics (`<T>`) let one class work safely with many types.
- A `?` type can hold `null`; without it, Dart forbids `null`.
- A Future is a value that arrives later.
- `async`/`await` let you wait for a Future in readable code.
- Flutter's `ValueNotifier<T>` and `pumpWidget` use exactly these features.

You have finished the Dart foundation. Next: [3.1 Widgets, runApp and your
first running app](#/c03-first-app/l08-first-app).

## Practice

1. Make a `Box<double>` and print it.
2. Write `Future<int> doubleIt(int n) async => n * 2;` and await it in `main`.

<details>
<summary>Show answer</summary>

```dart title="bin/main.dart" stage="edit"
const Box<double> price = Box(9.99);
print(price.describe()); // Box<double>(9.99)

Future<int> doubleIt(int n) async => n * 2;
print(await doubleIt(4)); // 8
```

</details>
