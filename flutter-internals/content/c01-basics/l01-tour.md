## Goal

By the end of this lesson you will have a folder called `mini_flutter` with a
tiny Dart program that prints a line, and you will know the full journey a
Flutter app takes from your code to coloured dots on a screen.

## Before you start

- Nothing. No code experience is needed.
- A computer with a text editor (VS Code, any editor will do).
- We will install Flutter properly in [1.2](#/c01-basics/l02-terminal-tools). For
  this lesson, only the `dart` command is used. It comes with Flutter.

## Concepts

### Flutter SDK

> [!CONCEPT] What it is
> The **Flutter SDK** (Software Development Kit) is a box of tools you install
> once. Inside the box are the Dart language, the framework you write apps
> with, the engine that draws them, and the `flutter` command you type.

**Why we need it:** you cannot draw a button just by writing the word "button"
in a text file. Something must read that file, turn it into a program, talk to
the phone, and paint the pixels. That "something" is the SDK. The repository
describes Flutter as a toolkit for mobile, web and desktop from one codebase
([README, lines 19–22](src:README.md#L19-L22)).

**How it works, in one picture:**

```mermaid
flowchart LR
    A["your Dart code"] --> B["flutter tool<br/>builds and starts it"]
    B --> C["framework<br/>decides what to draw"]
    C --> D["engine<br/>draws the pixels"]
    D --> E["your screen"]
```

**Where it appears here:** this whole course is a tour of this repository —
the SDK's own source code. We start at the outside (your app) and move inward.

### Pixel

> [!CONCEPT] What it is
> A **pixel** is one tiny square of colour on a screen. A phone screen has
> millions of them. Change enough pixels and you see a letter, a picture or a
> video.

**Why we need it:** every app, every game, every keyboard is ultimately a big
list of "put this colour at this position". Flutter's job is to decide those
colours and positions for you, fast enough that your eye sees smooth movement.

**How it works:** the screen refreshes itself many times per second. Each
refresh needs a fresh picture. Flutter produces that picture as a tree of
painting instructions, the engine turns them into pixels, and the screen shows
them ([README, lines 70–73](src:README.md#L70-L73)).

### Terminal

> [!CONCEPT] What it is
> A **terminal** (also called a shell or command line) is a text window where
> you type instructions for the computer. You type a line, press Enter, and the
> computer replies with text.

**Why we need it:** an editor is for writing code; a terminal is for *running*
code and tools. Flutter is mainly driven from the terminal: `flutter create`,
`flutter run`, `flutter test`.

**How it works, in one example:**

```bash
pwd      # print where I am
ls       # list the files here
```

The word before `#` is the command. Text after `#` is a comment for you, not
for the computer.

**Where it appears here:** every "Check your work" command in this course is
typed into a terminal.

## Steps

### Step 1 — Open a terminal and look around

On macOS open **Terminal** (or use the terminal inside VS Code). On Windows
open **PowerShell**. On Linux use your usual terminal app.

Type these two commands, pressing Enter after each:

```bash
pwd
ls
```

```output
/Users/your-name
Applications  Desktop  Documents  Downloads  ...
```

`pwd` answers "where am I?". `ls` lists the files in that folder. The `...`
above means the real output is longer; that is normal.

### Step 2 — Create a folder for your mini framework

We will build a small model of Flutter's internals. Keep it in its own folder so
it never interferes with the real SDK.

```bash
mkdir mini_flutter
cd mini_flutter
mkdir bin
```

`mkdir` makes a folder. `cd` moves you into it. From now on, **all commands in
this course run inside `mini_flutter`** unless I say otherwise.

### Step 3 — Write your first Dart file

Create `bin/main.dart` in your editor and type exactly this:

```dart title="bin/main.dart" stage="new"
void main() {
  print('Hello, pixels!');
}
```

Line by line:

- `void main()` — every Dart program starts in a function named `main`. `void`
  means "this function gives nothing back".
- `{` and `}` mark the beginning and end of the function's body.
- `print(...)` asks Dart to show text in the terminal.
- `'Hello, pixels!'` is a piece of text — a **string**. Notice the quotes.

### Step 4 — Run it, then peek at a real Flutter app

```bash
dart run bin/main.dart
```

```output
Hello, pixels!
```

Congratulations — you just wrote and ran a program. Now look at the smallest
real Flutter app in this SDK:

```dart title="examples/hello_world/lib/main.dart" stage="example" from="examples/hello_world/lib/main.dart:7-11"
void main() => runApp(
  const Center(
    child: Text('Hello, world!', key: Key('title'), textDirection: TextDirection.ltr),
  ),
);
```

Do not worry about the strange words. The important part is the shape: a
`main()` calls `runApp(...)`, and inside it is a `Center` holding a `Text`. That
is a *description* of a screen. Later you will learn exactly how Flutter turns
that description into pixels.

## Check your work

From inside `mini_flutter`, run:

```bash
dart run bin/main.dart
```

```output
Hello, pixels!
```

- [ ] I can open a terminal and see my current folder with `pwd`.
- [ ] I have a folder `mini_flutter` with a file `bin/main.dart`.
- [ ] Running the file prints `Hello, pixels!`.
- [ ] I can point to the `main()` in both my file and the real example.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `command not found: dart` | Dart is not on your computer's PATH yet. | Install Flutter (next lesson), then add `<flutter-folder>/bin` to your PATH. |
| `Could not find file bin/main.dart` | You are in the wrong folder. | Run `pwd`; if needed, `cd mini_flutter`. |
| `Expected ';'` | A semicolon is missing after `print(...)`. | Add `;` at the end of the `print` line. |

## Recap

- The Flutter SDK contains the language, framework, engine and command-line
  tools.
- A pixel is one dot of colour; an app is a fast way of choosing millions of
  them.
- A terminal runs commands; `pwd`, `ls`, `mkdir` and `cd` are the basics.
- Every Dart program starts at `main()`; `print()` writes to the terminal.
- A real Flutter app starts the same way, but calls `runApp()` with a
  description of the screen.

Next: [1.2 Your terminal, the SDK and your first command](#/c01-basics/l02-terminal-tools), where you install the real tools.

## Practice

1. Change the printed text to your name and run the file again.
2. Add a second `print()` line below the first one.

<details>
<summary>Show answer</summary>

```dart title="bin/main.dart" stage="edit"
void main() {
  print('Hello, pixels!');
  print('My name is Ayesha.');
}
```

Both lines appear, in the order you wrote them.

</details>
