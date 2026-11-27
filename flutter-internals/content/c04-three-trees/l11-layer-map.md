## Goal

By the end of this lesson you can navigate `packages/flutter/lib/src`, name the
five layers from bottom to top, and explain what a binding does. You will also
have a small `bin/layers.dart` file that prints the map.

## Before you start

- [3.3](#/c03-first-app/l10-layout) is finished. You have built and run a real
  Flutter app.
- You are inside `mini_flutter` for the Dart steps. For the exploration steps
  we use the SDK repository root.

## Concepts

### Framework layers

> [!CONCEPT] What it is
> The framework is a stack of Dart libraries. Each layer uses only the layers
> below it:
>
> ```mermaid
> flowchart BT
>     F["foundation<br/>diagnostics, listeners"]
>     P["painting<br/>canvas, text, images"]
>     R["rendering<br/>RenderObject, constraints, PipelineOwner"]
>     W["widgets<br/>Widget, Element, BuildOwner"]
>     S["scheduler + gestures<br/>frames, ticks, taps"]
>     M["material / cupertino<br/>ready-made widgets"]
>     F --> P --> R --> W --> S --> M
> ```
>
> This is what the README means by "layered architecture"
> ([README, lines 59–64](src:README.md#L59-L64)).

**Why we need it:** `packages/flutter/lib/src` has hundreds of files. Knowing
which layer a file belongs to tells you what job it does before you read a
single line.

**Where it appears here:** the public facade `widgets.dart` re-exports many
smaller files ([widgets.dart, lines 5–36](src:packages/flutter/lib/widgets.dart#L5-L36)); `material.dart` re-exports `widgets.dart` plus material widgets.
You import the facade, but the framework's implementation is split by layer.

### Foundation layer

> [!CONCEPT] What it is
> **Foundation** is the bottom layer: diagnostic classes for debugging, and
> change-notification classes such as `ChangeNotifier.addListener`
> ([change_notifier.dart, line 272](src:packages/flutter/lib/src/foundation/change_notifier.dart#L272)).

**Why we need it:** higher layers need a shared way to describe objects in
error messages and to notify listeners when data changes.

### Painting layer

> [!CONCEPT] What it is
> **Painting** wraps the low-level drawing API: colours, text styles, images
> and the `Canvas`. It does not decide sizes — it only draws what it is told.

**How it works:** `Canvas` records drawing commands; the rendering layer calls
them during the paint phase.

### Rendering layer

> [!CONCEPT] What it is
> **Rendering** decides sizes and positions with `RenderObject` trees and
> `BoxConstraints`, then paints them into layers. `PipelineOwner` keeps the
> dirty lists for layout, compositing bits and paint
> ([object.dart, lines 1019–1031](src:packages/flutter/lib/src/rendering/object.dart#L1019-L1031)).

**Why we need it:** this is where the words from chapter 3 become real code:
"constraints go down, sizes go up" is implemented here.

### Binding

> [!CONCEPT] What it is
> A **binding** is a singleton class that connects one part of the framework to
> the engine. Bindings are combined with mixins into
> `WidgetsFlutterBinding`, which is why `runApp` calls
> `WidgetsFlutterBinding.ensureInitialized()`.

**Why we need it:** the framework is pure Dart; the engine is a native program.
Something must carry frames, pointer events and lifecycle messages across that
gap. Each binding owns one piece: scheduling, rendering, widgets, gestures,
platform messages, semantics.

## Steps

### Step 1 — Look at the real folders

From the SDK repository root:

```bash
ls packages/flutter/lib
ls packages/flutter/lib/src
```

```output
animation.dart  cupertino.dart  foundation.dart  gestures.dart  ...
animation  cupertino  foundation  gestures  material  painting  ...
```

The `.dart` files at the top are the public facades; the folders under `src/`
are the implementations. Match them to the diagram above.

### Step 2 — Write your map program

Inside `mini_flutter`, create `bin/layers.dart`:

```dart title="bin/layers.dart" stage="new"
const List<String> layers = [
  'foundation   -> diagnostics, ChangeNotifier',
  'painting     -> colours, text, images, Canvas',
  'rendering    -> RenderObject, BoxConstraints, PipelineOwner',
  'widgets      -> Widget, Element, BuildOwner, binding.dart',
  'scheduler    -> frame callbacks, tickers',
  'gestures     -> pointer events, gesture arena',
  'material     -> ready-made pages and buttons',
];

void main() {
  for (final String layer in layers) {
    print(layer);
  }
}
```

Why write this? Repeating the names in your own code makes the map stick. We
will refer back to it in every internals lesson.

### Step 3 — Run it

```bash
cd mini_flutter
dart run bin/layers.dart
```

```output
foundation   -> diagnostics, ChangeNotifier
painting     -> colours, text, images, Canvas
rendering    -> RenderObject, BoxConstraints, PipelineOwner
widgets      -> Widget, Element, BuildOwner, binding.dart
scheduler    -> frame callbacks, tickers
gestures     -> pointer events, gesture arena
material     -> ready-made pages and buttons
```

### Step 4 — Open one binding

Search for the binding that starts a frame:

```bash
grep -n "mixin SchedulerBinding" packages/flutter/lib/src/scheduler/binding.dart
```

```output
250:mixin SchedulerBinding on BindingBase {
```

`SchedulerBinding` is a mixin because several bindings can share its frame
logic. The full `WidgetsFlutterBinding` mixes it together with the others.

## Check your work

```bash
cd mini_flutter
dart run bin/layers.dart
dart analyze
```

```output
foundation   -> diagnostics, ChangeNotifier
painting     -> colours, text, images, Canvas
rendering    -> RenderObject, BoxConstraints, PipelineOwner
widgets      -> Widget, Element, BuildOwner, binding.dart
scheduler    -> frame callbacks, tickers
gestures     -> pointer events, gesture arena
material     -> ready-made pages and buttons
Analyzing mini_flutter...
No issues found!
```

- [ ] I can name all five layers without looking.
- [ ] `dart run bin/layers.dart` prints the seven lines.
- [ ] I can point to where `SchedulerBinding` is declared.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `No such file or directory: packages/flutter/lib/src` | You are inside `mini_flutter`, not the SDK. | `cd ~/flutter` (or wherever you cloned the SDK). |
| `layers.dart` prints nothing | The `for` loop was left out. | Add the loop from step 2. |

## Recap

- The framework is layered: foundation → painting → rendering → widgets →
  material, with scheduler and gestures alongside the upper layers.
- `src/` folders are implementations; top-level `.dart` files are public
  facades.
- A binding bridges one part of Dart framework code to the native engine.
- `PipelineOwner` owns dirty render objects; `BuildOwner` owns dirty elements.

Next: [4.2 Widget, Element, RenderObject](#/c04-three-trees/l12-three-trees), where
we build the three trees ourselves.

## Practice

1. Add a line to `layers.dart` describing `semantics` (accessibility).
2. Open `packages/flutter/lib/material.dart` and count how many `export`
   lines it has.

<details>
<summary>Show answer</summary>

A reasonable extra line is `semantics -> accessibility tree for screen readers`.
The exact export count changes between releases, so just note that most of the
file is `export` statements.

</details>
