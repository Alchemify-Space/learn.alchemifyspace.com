## Goal

By the end of this lesson you will have Flutter installed, know how the
`flutter` command reaches your terminal, and be able to name the exact Dart,
framework and engine versions this course is based on.

## Before you start

- Finish [1.1](#/c01-basics/l01-tour). Your `mini_flutter/bin/main.dart` should
  print `Hello, pixels!`.
- An internet connection for the download (only needed once).

## Concepts

### flutter command

> [!CONCEPT] What it is
> **flutter** is a program you type in a terminal. It is a tiny launcher script
> (called `bin/flutter` in this repository) whose only job is to start the real
> tool, which is written in Dart.

**Why we need it:** a framework is just a pile of files until something builds
them. The `flutter` command checks your machine, creates projects, compiles
Dart, installs apps on your phone, runs tests and starts hot reload. The code
for all of that lives in `packages/flutter_tools` in this repository.

**How it works:**

```text
you type:  flutter run
              │
              ▼
      bin/flutter  (small shell script)
              │
              ▼
      flutter_tools  (Dart program)
              │
              ├── finds a device
              ├── compiles your app
              └── stays connected for hot reload
```

**Where it appears here:** the script itself is `bin/flutter`; the command
classes are in `packages/flutter_tools/lib/src/commands`, for example
`run.dart` ([run.dart, lines 34–44](src:packages/flutter_tools/lib/src/commands/run.dart#L34-L44)).

### Dart SDK

> [!CONCEPT] What it is
> The **Dart SDK** is the compiler and runtime for the Dart language. It turns
> your `.dart` text file into something a computer can execute.

**Why we need it:** Flutter's tool is written in Dart, and so is every Flutter
app. Installing Flutter installs Dart for you — you do not install it twice.

**How it works:** when you type `dart run bin/main.dart`, the Dart SDK reads the
file, checks it for mistakes and runs `main()`. When you build a release app,
the same SDK compiles ahead of time into fast native machine code; the README
mentions 32/64-bit ARM for phones and JavaScript/WebAssembly for the web
([README, lines 75–78](src:README.md#L75-L78)).

**Where it appears here:** the framework package declares it needs Dart
`^3.11.0-0` ([packages/flutter/pubspec.yaml, lines 1–9](src:packages/flutter/pubspec.yaml#L1-L9)).

## Steps

### Step 1 — Install Flutter

Follow the official guide for your operating system:
<https://docs.flutter.dev/get-started> (linked from the repository README,
[lines 24–29](src:README.md#L24-L29)).

Download a **stable** release. Unzip it somewhere you will remember, for
example `~/flutter` on macOS/Linux or `C:\src\flutter` on Windows.

Then add the `bin` folder inside it to your PATH. On macOS/Linux, add this line
to `~/.zshrc` or `~/.bashrc`:

```bash
export PATH="$HOME/flutter/bin:$PATH"
```

On Windows, add `C:\src\flutter\bin` to the `Path` setting in System
Properties.

**Why:** your terminal finds programs by looking through a list of folders
called PATH. Adding `flutter/bin` lets you type `flutter` from any folder.

### Step 2 — Check the versions

Open a **new** terminal (so it picks up the PATH change) and run:

```bash
flutter --version
dart --version
```

```output
Flutter 3.47.9 • channel stable • https://github.com/flutter/flutter.git
Framework • revision c197ca5199 (4 weeks ago) • 2026-10-29 10:10:20 -0400
Engine • hash 9e025265bef30b838c0c1b68cad19decf97048f2
Tools • Dart 3.13.7 • DevTools 2.60.0
Dart SDK version: 3.13.7 (stable)
```

Your numbers may be newer. That is fine — the ideas in this course are stable.
When a detail depends on a version, we use the numbers from this repository:
Flutter **3.47.9**, Dart **3.13.7**.

### Step 3 — Ask Flutter how healthy your setup is

```bash
flutter doctor
```

It prints a checklist: Flutter, Dart, IDEs, Android toolchain, browser, connected
device. A `[✗]` is not a disaster — you only need the pieces for the platform
you plan to run on. For the console lessons, `dart` alone is enough.

### Step 4 — See what this repository pins

If you have a clone of the SDK (like this course does), open
`bin/internal/engine.version`. It contains one line: a commit hash such as
`89c39edfdfae2949f6806e4a315c0c08522238b7`. That hash tells the `flutter` tool
which prebuilt engine binary to download. The SDK and the engine are developed
in separate repositories but must match exactly.

Compare the framework revision too:

```bash
git rev-parse HEAD
```

```output
c197ca5199e9ee5661e865596c9c07294dfab51c
```

Every source link in this course points at that revision.

## Check your work

```bash
flutter --version
dart --version
cd mini_flutter
dart run bin/main.dart
```

```output
Flutter 3.47.9 • channel stable • ...
Dart SDK version: 3.13.7 (stable)
Hello, pixels!
```

- [ ] Typing `flutter` in a new terminal opens the tool (not "command not found").
- [ ] I can say which Dart version I have.
- [ ] My mini program still prints `Hello, pixels!`.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `flutter: command not found` | PATH was not updated, or the terminal was not restarted. | Check `echo $PATH`, add the `bin` folder, open a new terminal. |
| Download is very slow | First run fetches the Dart SDK and engine. | Wait once; later commands are fast. The README warns about this ([lines 38–46](src:README.md#L38-L46)). |
| `flutter doctor` says no devices | No phone or emulator is connected. | Fine for now. We address it in [3.1](#/c03-first-app/l08-first-app). |

## Recap

- `flutter` is a small launcher that starts the Dart tool in `flutter_tools`.
- The Dart SDK compiles and runs your code; Flutter installs it for you.
- `flutter --version` shows the framework, engine and Dart versions.
- The engine version is pinned in `bin/internal/engine.version`.
- `flutter doctor` checks which parts of the setup work.

Next: [1.3 Your first Dart program](#/c01-basics/l03-dart-first), where you learn
variables and types.

## Practice

1. Run `flutter doctor -v` and find the line that reports your Dart version.
2. In `mini_flutter`, run `dart help` and skim the list of commands.

<details>
<summary>Show answer</summary>

`dart help` lists commands such as `analyze`, `compile`, `format`, `run` and
`test`. We will use `run` now and `test` much later.

</details>
