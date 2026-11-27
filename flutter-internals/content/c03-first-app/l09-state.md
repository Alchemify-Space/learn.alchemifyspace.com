## Goal

By the end of this lesson your app has a button that increments a counter, and
you can explain exactly why `setState()` is needed and what happens without it.

## Before you start

- [3.1](#/c03-first-app/l08-first-app) is finished; `flutter analyze` and
  `flutter build web` pass in `~/flutter_lab/mini_counter`.

## Concepts

### StatelessWidget

> [!CONCEPT] What it is
> A **StatelessWidget** describes a screen from its fields alone. It has one
> `build()` method and never changes after creation:
> `abstract class StatelessWidget extends Widget`
> ([framework.dart, line 523](src:packages/flutter/lib/src/widgets/framework.dart#L523)).

**Why we need it:** static things — an icon, a label, a colour swatch — do not
need memory. Stateless widgets are cheap.

### StatefulWidget

> [!CONCEPT] What it is
> A **StatefulWidget** pairs itself with a separate `State` object using
> `createState()` ([framework.dart, line 771](src:packages/flutter/lib/src/widgets/framework.dart#L771)). The widget itself is still immutable; the
> `State` holds the changeable data.

**Why we need it:** a counter must remember a number between frames. That
memory lives in `State`, not in the widget.

### State

> [!CONCEPT] What it is
> **State** is a long-lived object attached to a place in the tree. Flutter
> keeps it when the widget configuration is rebuilt, so `_count` survives.

**How it works:** on the first build the framework creates the State; on later
rebuilds it reuses the same object and calls `build()` again with the updated
fields. Hot reload keeps State, hot restart throws it away.

### setState

> [!CONCEPT] What it is
> **setState** runs your change and marks the element dirty so Flutter rebuilds
> on the next frame: `void setState(VoidCallback fn)`
> ([framework.dart, line 1160](src:packages/flutter/lib/src/widgets/framework.dart#L1160)).

**Why we need it:** Flutter does not watch your variables. If you change
`_count` silently, `build()` is not called again and the screen stays the same.
`setState` is how you say "something changed, please rebuild".

**How it works:**

```text
tap → _increase() → setState(() { _count++; })
    → element marked dirty → next frame → build() runs again
    → new Text('You tapped 1 times') → new pixels
```

Notice we do **not** edit the old `Text`. We build a new description. This is
the immutable-widget idea from [2.2](#/c02-dart-deep/l05-classes) in action.

### BuildContext

> [!CONCEPT] What it is
> **BuildContext** is passed into `build()`. It is the location of this widget
> in the tree and gives access to inherited data (like the theme) and the
> available space.

**Why we need it:** `Theme.of(context)` walks up the tree to find the nearest
`MaterialApp` theme. You will see this in nearly every Flutter build method.

### Key

> [!CONCEPT] What it is
> A **Key** is an optional identity for a widget. Flutter compares `runtimeType`
> and `key` to decide whether to reuse an element
> ([framework.dart, lines 316–338](src:packages/flutter/lib/src/widgets/framework.dart#L316-L338)).

**Why we need it:** when children are reordered, keys help Flutter keep the
right State with the right child. For a single child, you do not need one. The
generated `super.key` in constructors covers the common case.

## Steps

### Step 1 — Replace lib/main.dart with a counter

```dart title="lib/main.dart" stage="new"
import 'package:flutter/material.dart';

void main() => runApp(const CounterApp());

class CounterApp extends StatelessWidget {
  const CounterApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: CounterPage());
  }
}

class CounterPage extends StatefulWidget {
  const CounterPage({super.key});

  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  int _count = 0;

  void _increase() {
    setState(() {
      _count++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Counter')),
      body: Center(child: Text('You tapped $_count times')),
      floatingActionButton: FloatingActionButton(
        onPressed: _increase,
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

Line by line:

- `CounterApp` stays stateless — only the page needs memory.
- `createState() => _CounterPageState();` — the framework calls this once and
  keeps the State object.
- `int _count = 0;` — a field of State, not of the widget. The leading `_`
  makes it private to this file.
- `setState(() { _count++; })` — change the value and request a rebuild.
- `Text('You tapped $_count times')` — interpolation inserts the current
  value; a fresh `Text` widget is created each build.
- `onPressed: _increase` — pass a *function reference* (no parentheses). The
  button calls it when tapped.

### Step 2 — Check the app

```bash
cd ~/flutter_lab/mini_counter
flutter analyze
flutter build web
```

```output
Analyzing mini_counter...
No issues found!
✓ Built build/web
```

### Step 3 — See the rebuild happen

Run the app (`flutter run -d chrome`, or on a device) and tap the `+` button.
The number changes. Now change the text in `build()` to `Taps: $_count`, save
and hot reload: the count stays at its current value because the **State**
survives a hot reload.

### Step 4 — Prove that setState matters

Temporarily change `_increase` to:

```dart title="lib/main.dart" stage="edit"
void _increase() {
  _count++; // no setState!
}
```

Hot reload, tap the button: nothing changes on screen. The variable changed but
no element was marked dirty, so no rebuild happened. Put `setState` back.

## Check your work

```bash
flutter analyze
flutter build web
```

```output
Analyzing mini_counter...
No issues found!
✓ Built build/web
```

- [ ] The app has a `StatefulWidget` and a `State` class.
- [ ] `_count` is a field of the State, not of the widget.
- [ ] Tapping `+` updates the number, and removing `setState` stops that.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `The method '_increase' isn't defined` | A parenthesis was added: `onPressed: _increase()`. | Pass the function without calling it. |
| The screen never updates | `setState` was removed or the change is outside its callback. | Put the mutation inside `setState(() { ... })`. |
| `setState() called after dispose()` | An async result arrived after the page was removed. | Check `mounted` before calling `setState`. |

## Recap

- Stateless widgets describe fixed screens; Stateful widgets own a State.
- State holds changeable values and survives rebuilds and hot reload.
- `setState` marks the element dirty so the framework rebuilds.
- Rebuilding creates new widget descriptions; it does not edit old ones.
- `BuildContext` is the widget's location; `Key` is its optional identity.

Next: [3.3 Layout: constraints go down, sizes go up](#/c03-first-app/l10-layout).

## Practice

1. Add a second button that calls `setState` to reset the count to zero.
2. Change the title in `AppBar` to include the counter value.

<details>
<summary>Show answer</summary>

```dart title="lib/main.dart" stage="edit"
floatingActionButton: Row(
  mainAxisSize: MainAxisSize.min,
  children: [
    FloatingActionButton(onPressed: _increase, child: const Icon(Icons.add)),
    FloatingActionButton(
      onPressed: () => setState(() => _count = 0),
      child: const Icon(Icons.refresh),
    ),
  ],
),
```

</details>
