# Build a Mini Flutter: SDK Internals from Zero

Have you ever wondered what happens between writing `Text('Hello')` and seeing
those words glow on your phone? This course answers that question by starting
with **nothing** — no programming experience, no Dart, no Flutter — and building
the idea of a UI framework one small piece at a time.

## What you will build

You will create a small folder called `mini_flutter` with a runnable Dart console
program. Step by step it grows to include:

- a tiny version of a **widget**, an **element** and a **render object**;
- a **dirty list** that batches rebuilds the way Flutter does;
- **constraints** flowing down and **sizes** flowing up;
- a tiny **paint** step that produces a pretend layer tree;
- a **frame loop** with begin-frame and draw-frame callbacks;
- a **hit test** and a **gesture arena** that turn a tap into `setState`.

Alongside it, you will build and run a **real Flutter app** and trace every idea
back to the exact file in the Flutter SDK this course is based on. The last
chapters read the real `flutter_tools` command, the C++ engine, and the test
bindings.

## Who this is for

Absolute beginners. I explain what a terminal is, what a variable is, what a
class is, and what a pixel is. If you have never written code before, you are in
the right place. If you already know Dart, chapters 1–2 will be quick revision
and the real fun starts in chapter 4.

## What you need

- A computer (macOS, Linux or Windows).
- An internet connection for the first install.
- About 2–4 hours per chapter, at your own pace.

The course pins **Flutter 3.47.9 / Dart 3.13.7** from this repository at commit
`c197ca5199e9ee5661e865596c9c07294dfab51c`. Version numbers in your own install
may differ slightly; the ideas do not.

## How to use the site

- Start at chapter 1 and go in order. Each lesson ends with a **Check your work**
  block you can actually run.
- The sidebar has a **glossary**. Every bold term appears there with a simple
  definition and a link to the lesson that first explains it.
- Code blocks labelled `example` are small teaching examples. Blocks labelled
  `new` or `final` are files you create in your own `mini_flutter` folder.
- Links labelled **In the original project** jump to the real SDK source that
  the lesson is reconstructing.
- Use **Project analysis** in the appendix as a map when you feel lost.

> [!NOTE]
> This is a teaching reconstruction, not a clone of the entire SDK. The engine
> is written in C++ and is huge; we read its entry points rather than rebuild
> it. Everything in Dart you type yourself.

Ready? Start with [1.1 Meet Flutter](#/c01-basics/l01-tour).
