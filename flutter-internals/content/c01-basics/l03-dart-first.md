## Goal

By the end of this lesson `bin/main.dart` will use named values, four common
types and a reusable function — and `dart analyze` will say the file has no
problems.

## Before you start

- Flutter and Dart installed ([1.2](#/c01-basics/l02-terminal-tools)).
- You are inside `mini_flutter`, and `dart run bin/main.dart` prints
  `Hello, pixels!`.

## Concepts

### Dart program

> [!CONCEPT] What it is
> A **Dart program** is one or more `.dart` text files. Dart starts running at
> the top of the `main()` function and continues line by line.

**Why we need it:** every Flutter app is a Dart program. The real example in
this SDK starts with `void main() => runApp(...)` ([hello_world, lines 7–11](src:examples/hello_world/lib/main.dart#L7-L11)). Our mini framework will be a
Dart program too, so we can study it without a phone.

### Variable

> [!CONCEPT] What it is
> A **variable** is a named box for a value. `int count = 3;` makes a box named
> `count` holding `3`. Write `count = 4;` and the box holds `4`.

**Why we need it:** a UI is full of changing values — a counter, a text field, a
colour. Flutter needs names for those values so it can compare the old screen
with the new one.

### Data type

> [!CONCEPT] What it is
> A **data type** says what kind of value a box may hold. Dart checks this for
> you. The four you will use most are:

| Type | Holds | Example |
|---|---|---|
| `String` | text | `'Hello'` |
| `int` | whole number | `3` |
| `double` | number with a decimal point | `42.5` |
| `bool` | true or false | `true` |

**Why we need it:** if you try to store text in a number box, Dart stops you
before your app crashes on a phone. This is called *type safety*.

**How it works:** you write the type before the name: `String name = 'Mini';`.
You can also write `var name = 'Mini';` and let Dart guess `String`, but writing
the type makes code easier to read — and the Flutter framework mostly writes
types explicitly.

### final and const

> [!CONCEPT] What it is
> **final** and **const** both mean "set once, never change again". `final` is
> decided when the program runs; `const` must be fully known before it runs.

**Why we need it:** Flutter widgets are immutable descriptions — they use
`final` fields and `const` constructors everywhere, for example
`const Widget({this.key})` in the real `Widget` class
([framework.dart, lines 312–314](src:packages/flutter/lib/src/widgets/framework.dart#L312-L314)).

**How it works:**

```dart title="example.dart" stage="example"
final int today = DateTime.now().day; // decided when the program runs
const int weeksPerYear = 52;           // known ahead of time
```

### Function

> [!CONCEPT] What it is
> A **function** is a named block of code you can call. It can take inputs
> (parameters) and give back a result with `return`.

**Why we need it:** `build()` in Flutter is a function. So is `runApp()`. Once
you understand functions, the whole framework becomes readable.

**How it works, in a tiny example:**

```dart title="example.dart" stage="example"
int add(int a, int b) {
  return a + b;
}

void main() {
  print(add(2, 3)); // 5
}
```

`int add(int a, int b)` says: "a function giving an `int`, named `add`, needing
two `int`s".

### String interpolation

> [!CONCEPT] What it is
> **String interpolation** inserts a variable's value into text with `$name`
> or `${expression}`.

**Why we need it:** Flutter's `Text` widgets almost always show values — a
user's name, a score, a price.

## Steps

### Step 1 — Replace the file with typed values

Open `bin/main.dart` and replace its contents with this:

```dart title="bin/main.dart" stage="new"
void main() {
  String name = 'Mini Flutter';
  int widgets = 3;
  double height = 42.5;
  bool isRunning = true;
  final int version = 1;
  const String framework = 'Flutter';

  print('$framework $version: $name');
  print('Widgets: $widgets, height: $height');
  print('Running? $isRunning');
  print('2 + 3 = ${add(2, 3)}');
}

int add(int a, int b) {
  return a + b;
}
```

Line by line:

- `String name = 'Mini Flutter';` — a box holding text. Single quotes make a
  string in Dart.
- `int widgets = 3;` and `double height = 42.5;` — whole and decimal numbers.
- `bool isRunning = true;` — a yes/no value.
- `final int version = 1;` — we set it once and never touch it again.
- `const String framework = 'Flutter';` — a value fixed even at compile time.
- `'$framework $version: $name'` — interpolation puts each value into the text.
- `${add(2, 3)}` — braces are needed when the thing you insert is a whole
  expression, not just a name.
- `int add(int a, int b)` — a function that takes two ints and returns one.

### Step 2 — Run it

```bash
dart run bin/main.dart
```

```output
Flutter 1: Mini Flutter
Widgets: 3, height: 42.5
Running? true
2 + 3 = 5
```

If you see this, Dart read your types, called `add`, and built the strings.

### Step 3 — Let Dart check your work

```bash
dart analyze
```

```output
Analyzing mini_flutter...
No issues found! (2.6s)
```

`analyze` reads your code without running it and reports likely mistakes. The
Flutter tool has a bigger version of this command: `flutter analyze`.

### Step 4 — Break it on purpose (then fix it)

Change `int widgets = 3;` to `int widgets = 'three';` and run `dart analyze`
again. You will see an error like:

```output
error - A value of type 'String' can't be assigned to a variable of type 'int'.
```

Change it back to `3`. This is type safety doing its job: Dart caught the bug
before the app ran.

## Check your work

```bash
cd mini_flutter
dart run bin/main.dart
dart analyze
```

```output
Flutter 1: Mini Flutter
Widgets: 3, height: 42.5
Running? true
2 + 3 = 5
Analyzing mini_flutter...
No issues found!
```

- [ ] The four lines above print in that order.
- [ ] `dart analyze` reports no issues.
- [ ] I can explain why `${add(2, 3)}` has braces but `$name` does not.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `Undefined name 'add'` | The function is written after `main`, but the call is misspelled or the braces are wrong. | Check the spelling and that `int add(...)` is outside `main()`. |
| `A value of type 'String' can't be assigned...` | You put the wrong kind of value in a typed box. | Match the value to the type, or change the type. |
| `Expected an identifier` | A variable name starts with a number, e.g. `int 2widgets`. | Start names with a letter, e.g. `int widgets2`. |

## Recap

- A Dart program begins at `main()`.
- Variables are named boxes; types say what they may hold.
- `final` and `const` set a value once. Flutter widgets rely on this.
- Functions take inputs and can return a result.
- `$name` and `${expression}` insert values into strings.

Next: [2.1 Decisions, loops, lists and maps](#/c02-dart-deep/l04-control-flow).

## Practice

1. Add a `bool` variable called `isVisible` and print it.
2. Write a function `double area(double width, double height)` that returns
   `width * height`, and print `area(4, 5)`.

<details>
<summary>Show answer</summary>

```dart title="bin/main.dart" stage="edit"
bool isVisible = true;
print('Visible? $isVisible');

double area(double width, double height) {
  return width * height;
}
// prints: 20.0
```

</details>
