## Goal

By the end of this lesson your counter app has a passing widget test that pumps
the tree, taps a button and checks the text — and you know what golden tests and
DevTools add.

## Before you start

- [3.3](#/c03-first-app/l10-layout) is finished; `~/flutter_lab/mini_counter`
  has the counter with a floating button.
- If you added mobile platforms in [3.1](#/c03-first-app/l08-first-app), you may
  have a template `test/widget_test.dart`. Delete it in step 1.

## Concepts

### Widget test

> [!CONCEPT] What it is
> A **widget test** runs widgets in a fake Flutter environment inside the Dart
> test runner. `WidgetTester` is the helper class
> ([widget_tester.dart, line 541](src:packages/flutter_test/lib/src/widget_tester.dart#L541)), and `pumpWidget` installs a root widget
> ([line 589](src:packages/flutter_test/lib/src/widget_tester.dart#L589)).

**Why we need it:** you can test the whole app logic — layout, state, rebuilds —
without a phone. It uses the same framework as a real app, just with a fake
engine that produces frames on demand.

**How it works:** `tester.pumpWidget(app)` mounts the tree;
`tester.tap(finder)` sends a pointer event; `tester.pump()` runs one frame;
`expect(...)` checks the result. This is the mini frame loop from
[6.1](#/c06-frame-loop/l16-frame-loop) driven by hand.

### Golden test

> [!CONCEPT] What it is
> A **golden test** renders a widget to an image and compares it with a saved
> reference picture (the "golden").

**Why we need it:** widget tests check *logic*; golden tests catch visual
accidents — a misplaced icon, a wrong colour, a changed font.

**How it works:** if the picture differs, the test fails and writes a new image
so you can inspect and approve it.

### DevTools

> [!CONCEPT] What it is
> **DevTools** is a browser-based suite for inspecting a running app: widget
> tree, performance timeline, memory, network and more.

**Why we need it:** tests tell you *that* something broke; DevTools helps you
see *why* — for example, which widget rebuilt too often.

## Steps

### Step 1 — Prepare the test folder

From `~/flutter_lab/mini_counter`:

```bash
mkdir -p test
rm -f test/widget_test.dart
```

The generated `widget_test.dart` refers to a template `MyApp` class that our
own `main.dart` does not have. Removing it avoids a confusing failure.

### Step 2 — Write a widget test

Create `test/counter_test.dart`:

```dart title="test/counter_test.dart" stage="new"
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mini_counter/main.dart';

void main() {
  testWidgets('counter starts at zero and increments', (WidgetTester tester) async {
    await tester.pumpWidget(const CounterApp());

    expect(find.text('You tapped 0 times'), findsOneWidget);

    await tester.tap(find.byType(FloatingActionButton));
    await tester.pump();

    expect(find.text('You tapped 1 times'), findsOneWidget);
  });
}
```

Line by line:

- `testWidgets(...)` registers a test with Flutter's test binding.
- `await tester.pumpWidget(const CounterApp())` — mounts the app and draws one
  frame, like `runApp` plus a frame.
- `find.text(...)` and `find.byType(...)` are finders that search the test
  widget tree.
- `findsOneWidget` checks that exactly one match exists.
- `tester.tap(...)` sends a pointer down/up through hit testing and the gesture
  arena — the code from [7.1](#/c07-input/l18-hit-test).
- `tester.pump()` lets the dirty element rebuild and paint. Without it, the
  text would still say 0.

### Step 3 — Run it

```bash
flutter test
```

```output
00:00 +0: loading test/counter_test.dart
00:00 +0: counter starts at zero and increments
00:01 +1: All tests passed!
```

If you see `All tests passed!`, the tap travelled through the real framework
and produced a new frame.

### Step 4 — See a failure

Change `findsOneWidget` in the last expectation to `findsNothing` and run
`flutter test` again. You will see the actual text in the error message. Change
it back. This is how tests give you a precise description of a mismatch.

## Check your work

```bash
cd ~/flutter_lab/mini_counter
flutter test
```

```output
00:01 +1: All tests passed!
```

- [ ] `test/counter_test.dart` exists and passes.
- [ ] Removing `tester.pump()` makes the test fail (the screen hasn't rebuilt).
- [ ] I can say what `find.byType(FloatingActionButton)` searches.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `Couldn't find constructor 'MyApp'` | A template test still exists. | Delete `test/widget_test.dart`. |
| Test finds the old text after a tap | `tester.pump()` was omitted. | Add it after `tap`. |
| `WidgetTester` not found | `flutter_test` was not imported. | Add `package:flutter_test/flutter_test.dart`. |

## Recap

- `flutter_test` runs the real framework with a fake engine.
- `pumpWidget` mounts a tree; `pump` advances one frame.
- Finders locate widgets; matchers check how many were found.
- Golden tests compare rendered images; DevTools inspects a live app.
- A widget test drives the same pipeline you built in `mini_flutter`.

Next: [11.1 One tap, end to end](#/c11-wrapup/l22-trace).

## Practice

1. Add a second test that taps twice and expects `2`.
2. Change the app text and watch the test fail, then update the expectation.

<details>
<summary>Show answer</summary>

```dart title="test/counter_test.dart" stage="edit"
testWidgets('two taps give two', (WidgetTester tester) async {
  await tester.pumpWidget(const CounterApp());
  await tester.tap(find.byType(FloatingActionButton));
  await tester.pump();
  await tester.tap(find.byType(FloatingActionButton));
  await tester.pump();
  expect(find.text('You tapped 2 times'), findsOneWidget);
});
```

</details>
