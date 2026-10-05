# FAQ

Quick answers to the questions people ask first.

## Contents

- [Why is there no retry?](#why-is-there-no-retry)
- [Why can't I run gralph from inside a Claude session?](#why-cant-i-run-gralph-from-inside-a-claude-session)
- [Do I need a sandbox?](#do-i-need-a-sandbox)
- [Why did my comments disappear from tasks.yaml?](#why-did-my-comments-disappear-from-tasksyaml)
- [Which systems does gralph run on?](#which-systems-does-gralph-run-on)
- [I'm on Windows. What do I do?](#im-on-windows-what-do-i-do)
- [Where do I ask a question?](#where-do-i-ask-a-question)

## Why is there no retry?
[Back to contents](#contents)

A failed task stops everything until you deal with it. Gralph doesn't run any later tasks and won't start again while a task is `failed`. You look at what went wrong, set the task's `state` back to `pending` (or `completed`), and run again. [Troubleshooting](Troubleshooting) walks through it.

## Why can't I run gralph from inside a Claude session?
[Back to contents](#contents)

Gralph starts Claude itself, as a subprocess, for every task. Run it from a normal terminal.

## Do I need a sandbox?
[Back to contents](#contents)

You need to choose one thing: `--sandbox-settings <path>` or `--skip-permissions`. There's no default. A `sandbox.json` in the run folder you name with `-d` counts as the first one. If none of these is given, the full-screen view asks you in a terminal. In plain mode gralph stops with:

```text
error: pass --sandbox-settings <path>, or --skip-permissions to run without a sandbox
```

The sandbox is the safer pick. [Recipes](Recipes) has a settings file to start from. More in the HOWTO: [Sandboxing sessions](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#sandboxing-sessions).

## Why did my comments disappear from tasks.yaml?
[Back to contents](#contents)

Gralph saves the file after every task, and the saved copy doesn't keep comments or your formatting. It also writes every task's `state` out explicitly. If you want notes, put them somewhere other than the task file.

More in the HOWTO: [How a run works](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#how-a-run-works).

## Which systems does gralph run on?
[Back to contents](#contents)

Linux, macOS, and the BSDs. Sandboxed runs need Linux or macOS; on the BSDs only `--skip-permissions` works. Windows gets its own entry below.

More in the HOWTO: [Before you start](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#before-you-start).

## I'm on Windows. What do I do?
[Back to contents](#contents)

Run gralph inside WSL2, with Claude Code installed inside WSL2 too. That's the way to go. There's no Windows release of gralph, and WSL2 is a real Linux, so you use the Linux build and Claude Code's sandbox works there. WSL1 won't do for sandboxed runs.

One honest caveat: gralph hasn't been tried on WSL2 yet. It should work, but nobody has confirmed it.

Do these in order, all from a WSL2 terminal:

1. Install WSL2 with a Linux distribution of your choice.
2. Install Claude Code inside WSL2, not on the Windows side.
3. Install bubblewrap and socat inside WSL2, since the sandbox needs them, as on any Linux.
4. Install the Linux build of gralph inside WSL2: follow the steps in [Your first loop](Your-first-loop#install) with `OS=linux` (and `ARCH` set to `amd64` or `arm64`, whichever your machine is).
5. Carry on with the rest of [Your first loop](Your-first-loop).

The HOWTO's [Before you start](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#before-you-start) has the full background.

## Where do I ask a question?
[Back to contents](#contents)

In [Discussions](https://github.com/twistingmercury/gralph/discussions). Questions, problems, and ideas are all welcome there.
