## Goal

By the end of this lesson your program will make decisions, repeat work, and
count how many times each widget name appears — using `if`, `for`, `while`,
lists and maps.

## Before you start

- [1.3](#/c01-basics/l03-dart-first) is finished. `dart run bin/main.dart`
  prints four lines and `dart analyze` is clean.
- You know variables, types and functions.

## Concepts

### Conditional

> [!CONCEPT] What it is
> A **conditional** runs different code depending on a true/false test:
>
> ```dart title="example.dart" stage="example"
> if (isVisible) {
>   print('show it');
> } else {
>   print('hide it');
> }
> ```

**Why we need it:** UI code is full of conditions — "if the user is logged in,
show the profile; otherwise show a sign-in button". Flutter's build methods
return different widget trees based on conditions.

**How it works:** the expression inside `(...)` must be a `bool`. If it is
`true`, the first block runs. Otherwise the `else` block runs. You can chain
more tests with `else if (...)`.

### Loop

> [!CONCEPT] What it is
> A **loop** repeats code. `for (String w in widgets)` visits every item in a
> list; `while (condition)` keeps going while a test stays true.

**Why we need it:** a screen has many children. Flutter walks (loops over) them
during layout, painting and hit testing. You should be comfortable reading a
loop before you read that code.

**How it works:**

```dart title="example.dart" stage="example"
for (int i = 0; i < 3; i++) {
  print(i); // 0, 1, 2
}
```

The three parts are: start at `0`, continue while `i < 3`, add one after each
pass (`i++`).

### List

> [!CONCEPT] What it is
> A **list** is an ordered collection. `List<String>` holds strings. Read an
> item by its index: `widgets[0]` is the first one.

**Why we need it:** Flutter's `Column` has a `children` list. A list is the
natural way to describe "many widgets in order".

**How it works:** `['Text', 'Row']` makes a list; `.length` tells you how many
items are inside.

### Map

> [!CONCEPT] What it is
> A **map** stores values under keys: `{'Text': 2}` says the value for the key
> `'Text'` is `2`. You can also write `Map<String, int> counts = {};`.

**Why we need it:** maps appear in framework data such as
`Map<Type, GestureRecognizerFactory>` inside `GestureDetector`
([gesture_detector.dart, line 223](src:packages/flutter/lib/src/widgets/gesture_detector.dart#L223)).

### Null-aware operator

> [!CONCEPT] What it is
> `a ?? b` means "use `a` if it is not null, otherwise use `b`".

**Why we need it:** a map lookup can return `null` when a key is new. `??`
turns that into a useful starting value in one line.

## Steps

### Step 1 — Replace bin/main.dart

Type this file:

```dart title="bin/main.dart" stage="new"
void main() {
  List<String> widgets = ['Text', 'Row', 'Column', 'Text'];

  for (String widget in widgets) {
    if (widget == 'Text') {
      print('$widget is a label');
    } else {
      print('$widget is a layout helper');
    }
  }

  Map<String, int> counts = {};
  for (String widget in widgets) {
    counts[widget] = (counts[widget] ?? 0) + 1;
  }
  print('Counts: $counts');

  int i = 0;
  while (i < 2) {
    print('while pass $i');
    i++;
  }
}
```

Line by line:

- `List<String> widgets = [...]` — an ordered list of four strings.
- `for (String widget in widgets)` — one pass per item; `widget` is the current
  item.
- `if (widget == 'Text')` — `==` compares values; strings compare by their text.
- `Map<String, int> counts = {}` — an empty map, keys are strings, values are
  ints.
- `counts[widget] ?? 0` — if this key was never seen, start from zero. `+ 1`
  counts the current occurrence.
- `while (i < 2)` — the classic counted loop written by hand.

### Step 2 — Run it

```bash
dart run bin/main.dart
```

```output
Text is a label
Row is a layout helper
Column is a layout helper
Text is a label
Counts: {Text: 2, Row: 1, Column: 1}
while pass 0
while pass 1
```

Notice the map remembers that `Text` appeared twice. The order of keys follows
first appearance in this Dart implementation.

### Step 3 — Try a condition with else if

Add this inside `main()`, after the `while` loop:

```dart title="bin/main.dart" stage="edit"
if (counts['Text'] == 2) {
  print('Two texts');
} else if (counts['Text'] == 1) {
  print('One text');
} else {
  print('No text');
}
```

Run again. `Two texts` appears at the end. Only one branch of an `if` chain ever
runs.

## Check your work

```bash
cd mini_flutter
dart run bin/main.dart
dart analyze
```

```output
Text is a label
Row is a layout helper
Column is a layout helper
Text is a label
Counts: {Text: 2, Row: 1, Column: 1}
while pass 0
while pass 1
Two texts
Analyzing mini_flutter...
No issues found!
```

- [ ] The `for` loop printed four lines.
- [ ] The map counted `Text: 2`.
- [ ] I can explain what `counts[widget] ?? 0` does when the key is new.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `The argument type 'Object' can't be assigned...` | The list was written as `List<dynamic>` by mistake. | Write `List<String>` and use quotes. |
| An infinite loop (program never stops) | You forgot `i++` in a `while` loop. | Make sure the condition eventually becomes false. |
| `Counts: {Text: null}` | `?? 0` was removed. | Restore `counts[widget] = (counts[widget] ?? 0) + 1;`. |

## Recap

- `if`/`else` chooses one path based on a `bool`.
- `for (x in list)` visits every item; `while` repeats while a test is true.
- Lists hold ordered values; maps hold key → value pairs.
- `??` gives a default when a value is `null`.

Next: [2.2 Classes and objects](#/c02-dart-deep/l05-classes).

## Practice

1. Add `'Row'` twice to the list and predict the new counts before running.
2. Change the `while` loop into a `for (int i = 0; i < 2; i++)` loop.

<details>
<summary>Show answer</summary>

With two `Row`s, the map prints `{Text: 2, Row: 2, Column: 1}`. The converted
loop prints the same two `while pass` lines — rename the text if you like.

</details>
