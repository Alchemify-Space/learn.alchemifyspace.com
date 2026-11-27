## Goal

By the end of this lesson your counter page uses `Column`, `Row`, `Container`
and `SizedBox`, and you can say the one rule that explains almost every Flutter
layout result.

## Before you start

- [3.2](#/c03-first-app/l09-state) is finished; the counter works.

## Concepts

### Constraints

> [!CONCEPT] What it is
> **Constraints** are the min and max size a parent gives a child. The real
> `BoxConstraints` holds four numbers
> ([box.dart, lines 100–107](src:packages/flutter/lib/src/rendering/box.dart#L100-L107)):

```dart title="packages/flutter/lib/src/rendering/box.dart" stage="example" from="packages/flutter/lib/src/rendering/box.dart:100-107"
class BoxConstraints extends Constraints {
  /// Creates box constraints with the given constraints.
  const BoxConstraints({
    this.minWidth = 0.0,
    this.maxWidth = double.infinity,
    this.minHeight = 0.0,
    this.maxHeight = double.infinity,
  });
```

**Why we need it:** without constraints, a child could be any size and the
parent could not lay out anything. Constraints make layout a conversation
instead of a guess.

**How it works — the golden rule:**

```text
1. Constraints go DOWN:   parent tells child "you may be between X and Y"
2. Sizes go UP:           child picks a size inside those limits and tells parent
3. Parent POSITIONS:      parent decides where the child sits
```

A child cannot choose a size outside its constraints. A parent cannot ignore
the size the child chose. This is why a `Row` inside a `Column` sometimes needs
`mainAxisSize: MainAxisSize.min` — otherwise the `Row` takes all the width it is
offered.

Layout is a named phase of every frame: "All the dirty `RenderObject`s in the
system are laid out" ([binding.dart, lines 1501–1503](src:packages/flutter/lib/src/widgets/binding.dart#L1501-L1503)). We build a mini version in
[5.1](#/c05-layout-paint/l14-constraints).

### Row and Column

> [!CONCEPT] What it is
> **Row** places children horizontally; **Column** places them vertically.
> `mainAxisAlignment` controls how spare space is shared along that direction;
> `mainAxisSize.min` means "only as big as my children need".

**Why we need it:** nearly every screen is a tree of rows and columns. Once you
know how they give constraints to children, you can predict layouts.

### Scaffold

> [!CONCEPT] What it is
> **Scaffold** is the standard material page: `appBar` at top, `body` in the
> middle, `floatingActionButton` floating above it.

**Why we need it:** it supplies common structure so you can concentrate on the
body. In the tree, `Scaffold` is the parent of your layout widgets.

## Steps

### Step 1 — Add a Column and a Row

Replace `lib/main.dart` with this version (the state code is unchanged; only
the `body` grows):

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
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('You tapped $_count times'),
            const SizedBox(height: 16),
            Container(
              color: Colors.deepPurple.shade100,
              padding: const EdgeInsets.all(16),
              child: const Row(
                mainAxisSize: MainAxisSize.min,
                children: [
                  Icon(Icons.star),
                  SizedBox(width: 8),
                  Text('Constraints go down'),
                ],
              ),
            ),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _increase,
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

Line by line:

- `Column(mainAxisAlignment: center, ...)` — stacks its children vertically
  and centres them in the spare vertical space.
- `SizedBox(height: 16)` — an empty box that adds 16 pixels of gap.
- `Container(color: ..., padding: ...)` — a box with a background and space
  around its child.
- `Row(mainAxisSize: min, ...)` — only as wide as the star, gap and text need.
  Without `min`, it would expand to the full screen width.

### Step 2 — Check it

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

### Step 3 — Watch the golden rule

Try these small edits and run the app after each:

1. Remove `mainAxisSize: MainAxisSize.min` from the `Row`. It now expands —
   the parent gave it a big maximum width and it took it.
2. Change `SizedBox(width: 8)` to `SizedBox(width: 80)`. The gap grows because
   that child chose a larger size inside its constraints.
3. Put the `Column` directly as `body` instead of inside `Center`. Without a
   centred parent, the column starts at the top.

Each change is a new widget description; the framework rebuilds and lays out
the tree again.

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

- [ ] The page shows the counter, a gap, and a purple box with a star.
- [ ] I can state the three steps: constraints down, sizes up, parent
      positions.
- [ ] Removing `mainAxisSize: min` makes the `Row` expand.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `RenderFlex overflowed by N pixels` | Children are bigger than the space the parent allowed. | Wrap with `Flexible`, reduce the child, or allow scrolling. |
| `Vertical viewport was given unbounded height` | A scrolling widget was given infinite height, often inside a `Column`. | Give it a bounded height or use `Expanded`. |
| Everything is at the top-left | The parent does not centre its children. | Wrap with `Center` or set `mainAxisAlignment`. |

## Recap

- A parent gives constraints down; a child reports its size up; the parent
  positions the child.
- `BoxConstraints` is min/max width and height.
- `Row` is horizontal, `Column` vertical; `mainAxisSize.min` prevents expansion.
- `Scaffold` supplies the standard page structure.
- Layout is one phase of the per-frame pipeline.

You now have the beginner's view of Flutter. Next: [4.1 Map of the framework
layers](#/c04-three-trees/l11-layer-map), where we go inside the SDK.

## Practice

1. Add a second `Row` with two `Icon`s and `mainAxisAlignment:
   MainAxisAlignment.spaceBetween`.
2. Wrap the `Column` in `SingleChildScrollView` and make 20 text rows to see
   scrolling.

<details>
<summary>Show answer</summary>

```dart title="lib/main.dart" stage="edit"
Row(
  mainAxisAlignment: MainAxisAlignment.spaceBetween,
  children: const [Icon(Icons.star), Icon(Icons.favorite)],
)
```

For scrolling, replace `body: Center(...)` with
`body: SingleChildScrollView(child: Column(children: [...many Text widgets...]))`.

</details>
