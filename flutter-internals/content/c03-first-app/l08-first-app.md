## Goal

By the end of this lesson you will have a real Flutter app in `~/flutter_lab/mini_counter`, you will have replaced its starter screen with your own text, and you will be able to build and analyse it.

## Before you start

- Flutter is installed ([1.2](#/c01-basics/l02-terminal-tools)).
- You know Dart variables, functions and classes ([chapter 2](#/c02-dart-deep)).

> [!NOTE]
> Keep this app **outside** the Flutter SDK folder. The SDK itself is a Dart
> workspace; a new app inside it would be confusing. We put it in
> `~/flutter_lab` (Windows: `C:\Users\<you>\flutter_lab`).

## Concepts

### Widget

> [!CONCEPT] What it is
> A **widget** is an immutable description of a piece of screen: what it says,
> what colour it is, what children it has. The real definition starts with
> `@immutable abstract class Widget ...` and has a `createElement()` method
> ([framework.dart, lines 312–349](src:packages/flutter/lib/src/widgets/framework.dart#L312-L349)).

**Why we need it:** you never draw pixels directly in Flutter. You describe
what you want, and the framework works out how to draw it. That means you can
change one line of text and the framework handles layout, painting, animation
and input.

**How it works:** a widget is like a recipe card. The kitchen (the framework)
reads many cards and produces a meal (a screen). Two identical cards describe
the same meal.

### Widget tree

> [!CONCEPT] What it is
> A **widget tree** is a family of widgets: a parent holds children, who hold
> more children. `MaterialApp → Scaffold → Center → Text` is a tiny tree.

**Why we need it:** the tree's shape decides layout. A `Center` tells its child
where to sit; a `Column` stacks children vertically.
[1.10](#/c03-first-app/l10-layout) teaches those rules.

### runApp

> [!CONCEPT] What it is
> **runApp** takes your root widget and starts the framework. The real
> implementation is only three lines
> ([binding.dart, lines 1883–1886](src:packages/flutter/lib/src/widgets/binding.dart#L1883-L1886)):

```dart title="packages/flutter/lib/src/widgets/binding.dart" stage="example" from="packages/flutter/lib/src/widgets/binding.dart:1883-1886"
void runApp(Widget app) {
  final WidgetsBinding binding = WidgetsFlutterBinding.ensureInitialized();
  _runWidget(binding.wrapWithDefaultView(app), binding, 'runApp');
}
```

**Why we need it:** something must connect your description to a real screen.
`runApp` initialises the *bindings* (the bridges to the engine), attaches your
widget to the root, and asks for a frame.

**How it works:** `ensureInitialized()` makes sure there is exactly one set of
bindings; `wrapWithDefaultView` picks the screen to draw into; `_runWidget`
mounts the tree. We rebuild this in [4.1](#/c04-three-trees/l11-layer-map) and
[6.1](#/c06-frame-loop/l16-frame-loop).

### MaterialApp

> [!CONCEPT] What it is
> **MaterialApp** is a ready-made root widget providing themes, navigation and
> material design defaults. **Scaffold** gives you the usual page structure
> (`appBar`, `body`, floating button).

**Why we need it:** you could use just `Center` and `Text` — the SDK's
`hello_world` example does exactly that
([main.dart, lines 7–11](src:examples/hello_world/lib/main.dart#L7-L11)). But
real apps want an app bar, a theme and pages, so `MaterialApp` is the normal
starting point.

### Hot reload

> [!CONCEPT] What it is
> **Hot reload** sends changed Dart code into the running app. The screen
> updates; the state (like a counter's value) stays.

**Why we need it:** it makes trying ideas fast, and it proves a key fact about
Flutter: widgets are rebuilt from descriptions, not edited in place.

**How it works:** run the app, change `lib/main.dart`, save, then press `r` in
the terminal (or click the reload button in your IDE).

## Steps

### Step 1 — Create the app

From your **home** folder:

```bash
mkdir -p flutter_lab
cd flutter_lab
flutter create --empty --platforms=web --project-name mini_counter mini_counter
cd mini_counter
```

```output
Creating project mini_counter...
Resolving dependencies in `mini_counter`...
Got dependencies in `mini_counter`.
Wrote 13 files.

All done!
```

`--empty` gives a minimal app with no demo counter, so we build ours from
scratch. Web is the platform we can verify anywhere; you will add phones in
step 4.

> [!TIP]
> We use `--project-name mini_counter` because Dart package names must be
> lowercase with underscores. `mini-counter` would be rejected.

### Step 2 — Write your own root widget

Replace `lib/main.dart` completely with:

```dart title="lib/main.dart" stage="new"
import 'package:flutter/material.dart';

void main() {
  runApp(const MyFirstApp());
}

class MyFirstApp extends StatelessWidget {
  const MyFirstApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: Scaffold(
        body: Center(
          child: Text('Hello from my own app!'),
        ),
      ),
    );
  }
}
```

Line by line:

- `import 'package:flutter/material.dart';` — pulls in Material widgets. This
  file is a library *facade*: it re-exports the smaller libraries, just as
  `widgets.dart` does ([widgets.dart, lines 5–36](src:packages/flutter/lib/widgets.dart#L5-L36)).
- `runApp(const MyFirstApp())` — start the framework with this widget.
- `const MyFirstApp({super.key})` — a const constructor; `super.key` passes the
  key to `Widget`.
- `build(BuildContext context)` — the method the framework calls to get this
  widget's children.
- `MaterialApp(home: Scaffold(...))` — the root page.
- `Center(child: Text(...))` — put the text in the middle.

### Step 3 — Check without a device

```bash
flutter analyze
flutter build web
```

```output
Analyzing mini_counter...
No issues found!
Compiling lib/main.dart for the Web...
✓ Built build/web
```

`analyze` checks the code; `build web` proves the whole framework can compile,
build and bundle your widget tree. This is our runnable check even if you have
no phone connected.

### Step 4 — Run it on a screen (optional but recommended)

If Chrome is installed:

```bash
flutter run -d chrome
```

For a phone: install Android Studio (Android) or Xcode (iOS), start an emulator
or simulator, then:

```bash
flutter create --platforms=android,ios .
flutter devices
flutter run
```

Press `r` while the app runs to hot reload. Change the text to your name, save
and watch the screen change without restarting.

## Check your work

From `~/flutter_lab/mini_counter`:

```bash
flutter analyze
flutter build web
```

```output
Analyzing mini_counter...
No issues found!
✓ Built build/web
```

- [ ] `lib/main.dart` contains `runApp(const MyFirstApp())`.
- [ ] Both check commands succeed.
- [ ] If you ran the app, changing the text and pressing `r` updates it.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `Target of URI doesn't exist: 'package:flutter/material.dart'` | `flutter create` was not run, or you are in the wrong folder. | `cd ~/flutter_lab/mini_counter` and run `flutter pub get`. |
| `Constant variables can't be assigned a value` | You removed `const` from a constructor but left a `const` object creation. | Keep both `const`, or remove both. |
| `No devices found` | No emulator/browser is running. | Use `flutter build web` for the check, or start a device. |

## Recap

- A widget is an immutable description; a tree of widgets describes a screen.
- `runApp()` starts the bindings and mounts the root widget.
- `MaterialApp` + `Scaffold` give you a standard app page.
- `flutter analyze` and `flutter build web` check the app without a device.
- `flutter run` and hot reload let you see changes quickly.

Next: [3.2 StatefulWidget and setState](#/c03-first-app/l09-state).

## Practice

1. Replace `Text('Hello from my own app!')` with text containing your name.
2. Add a second `Text` below the first by changing `Center` to
   `Column(mainAxisSize: MainAxisSize.min, children: [...])`.

<details>
<summary>Show answer</summary>

```dart title="lib/main.dart" stage="edit"
body: Center(
  child: Column(
    mainAxisSize: MainAxisSize.min,
    children: const [
      Text('Hello from my own app!'),
      Text('Second line'),
    ],
  ),
),
```

</details>
