## Goal

By the end of this lesson you can trace `flutter run` from the shell script to
the resident runner, and you have a runnable trace of that path.

## Before you start

- [8.1](#/c08-engine/l19-engine) is finished.
- You have used `flutter run` or `flutter build web` at least once
  ([3.1](#/c03-first-app/l08-first-app)).

## Concepts

### flutter_tools

> [!CONCEPT] What it is
> **flutter_tools** is the Dart package that implements the `flutter` command.
> The `bin/flutter` shell script is only a launcher: it finds the bundled Dart
> SDK and executes the tool
> ([bin/flutter, lines 58–64](src:bin/flutter#L58-L64)).

**Why we need it:** every command you type — create, run, test, build, doctor —
is code in this repository. If a command behaves strangely, you can read the
source.

### FlutterCommandRunner

> [!CONCEPT] What it is
> **FlutterCommandRunner** parses the arguments and chooses the right command
> ([flutter_command_runner.dart, line 53](src:packages/flutter_tools/lib/src/runner/flutter_command_runner.dart#L53)). `RunCommand` then validates the flags
> ([run.dart, line 457](src:packages/flutter_tools/lib/src/commands/run.dart#L457)).

**How it works:**

```text
flutter run --release
   │
   ├─ bin/flutter        → start flutter_tools with Dart
   ├─ FlutterCommandRunner → "the command is run, mode is release"
   ├─ RunCommand         → check flags, find a device
   ├─ build              → compile Dart + native code
   └─ resident runner    → install, start, stay connected
```

### Build

> [!CONCEPT] What it is
> **Build** compiles Dart and native code into something a device can install.
> The `RunCommandBase` adds build-mode flags such as debug and release
> ([run.dart, lines 34–44](src:packages/flutter_tools/lib/src/commands/run.dart#L34-L44)).

**Why we need it:** a phone cannot run `.dart` text. Debug builds keep the VM
and hot reload; release builds compile ahead of time for speed.

### Resident runner

> [!CONCEPT] What it is
> The **resident runner** keeps a connection to the running app so the CLI can
> hot reload (`r`), hot restart (`R`) and show logs.

**Why we need it:** it is what makes Flutter development feel instant — the app
keeps running while you change code.

## Steps

### Step 1 — See the command list

From the SDK root:

```bash
flutter --help | head -30
```

```output
Manage and configure Flutter.

Usage: flutter <command> [arguments]
...
Available commands:
  analyze    Analyze the project's Dart code.
  build      Build and compile Flutter applications.
  create     Create a new Flutter project.
  devices    List connected devices.
  doctor     Show information about the installed tooling.
  run        Run your Flutter app on an attached device.
  test       Run Flutter unit tests.
```

Every line comes from a class in `packages/flutter_tools/lib/src/commands`.

### Step 2 — Write a CLI trace

Inside `mini_flutter`, create `bin/cli_trace.dart`:

```dart title="bin/cli_trace.dart" stage="new"
const List<String> commandPath = [
  'you type: flutter run',
  'bin/flutter starts flutter_tools with Dart',
  'FlutterCommandRunner picks RunCommand',
  'RunCommand checks flags and finds a device',
  'build compiles Dart and native code',
  'app is installed and started',
  'resident runner stays connected for hot reload',
];

void main() {
  for (final String step in commandPath) {
    print(step);
  }
}
```

### Step 3 — Run it

```bash
cd mini_flutter
dart run bin/cli_trace.dart
```

```output
you type: flutter run
bin/flutter starts flutter_tools with Dart
FlutterCommandRunner picks RunCommand
RunCommand checks flags and finds a device
build compiles Dart and native code
app is installed and started
resident runner stays connected for hot reload
```

### Step 4 — Find the real classes

From the SDK root:

```bash
grep -n "class FlutterCommandRunner" packages/flutter_tools/lib/src/runner/flutter_command_runner.dart
grep -n "class RunCommand" packages/flutter_tools/lib/src/commands/run.dart
```

```output
53:class FlutterCommandRunner extends CommandRunner<void> {
457:class RunCommand extends RunCommandBase {
```

`RunCommandBase` is shared with `flutter drive`, which is why the common
flags live in a parent class.

## Check your work

```bash
cd mini_flutter
dart run bin/cli_trace.dart
dart analyze
```

```output
you type: flutter run
...
resident runner stays connected for hot reload
Analyzing mini_flutter...
No issues found!
```

- [ ] I can name the shell script, runner and command classes in order.
- [ ] `flutter --help` shows a `run` command.
- [ ] I know what the resident runner adds.

## Common mistakes

| What you see | Why | Fix |
|---|---|---|
| `class RunCommand` appears twice in grep | One is `RunCommandBase`, one is `RunCommand`. | Read both; the base holds shared flags. |
| `flutter --help` is slow the first time | The tool is still downloading artifacts. | Wait once; later runs are quick. |

## Recap

- `bin/flutter` is a launcher; the real tool is Dart code in `flutter_tools`.
- `FlutterCommandRunner` parses commands; `RunCommand` handles `flutter run`.
- Build mode decides how Dart is compiled.
- The resident runner keeps hot reload alive.

Next: [10.1 Widget tests, golden files and DevTools](#/c10-testing/l21-tests).

## Practice

1. Add a step for `flutter test` to the trace and name which class handles it.
2. Run `flutter run --help` and list three flags you recognise.

<details>
<summary>Show answer</summary>

`flutter test` is implemented in `packages/flutter_tools/lib/src/commands/test.dart`.
Common flags include `--release`, `--profile`, `-d/--device` and `--hot`.

</details>
