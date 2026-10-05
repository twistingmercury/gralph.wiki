# Your first loop

This page takes you from nothing installed to a finished gralph run, using a tiny three-task example you can throw away afterwards.

## Contents

- [Before you start](#before-you-start)
- [Install](#install)
- [Install the skill](#install-the-skill)
- [A three-task run folder](#a-three-task-run-folder)
- [Dry run](#dry-run)
- [A real run](#a-real-run)
- [What next](#what-next)

## Before you start
[Back to contents](#contents)

You need the `claude` CLI (Claude Code) on your `PATH`, because gralph calls it directly. Run gralph from a normal terminal, not from inside a Claude session: gralph starts Claude itself. The [HOWTO](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#before-you-start) has the full list of what's needed.

**On Windows?** Running gralph in WSL2, with Claude Code installed inside it too, is the way to go. Follow the rest of this page from a WSL2 terminal, and use `OS=linux` when you install. The [FAQ](FAQ) entry "I'm on Windows. What do I do?" has the details.

## Install
[Back to contents](#contents)

Set `VERSION` to the release you want, `OS` to `linux` or `darwin`, and `ARCH` to `amd64` or `arm64`. This puts `gralph` in `~/.local/bin`:

```bash
VERSION=v0.10.0
OS=linux
ARCH=amd64

curl -fsSLO "https://github.com/twistingmercury/gralph/releases/download/${VERSION}/gralph_${VERSION}_${OS}_${ARCH}.tar.gz"
mkdir -p ~/.local/bin
tar -xzf "gralph_${VERSION}_${OS}_${ARCH}.tar.gz" -C ~/.local/bin gralph
```

Then check what you got:

```bash
gralph --version
```

If the version isn't the one you just installed, another `gralph` earlier on your `PATH` is winning. This shows which one:

```bash
command -v gralph
```

Checking the download, fixing your `PATH`, and upgrading are in the [HOWTO](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#installing-gralph).

## Install the skill
[Back to contents](#contents)

```bash
gralph --install-skill
```

This installs `gralph-docs-writer`, a Claude Code skill that helps you write task files and prompts from a plan. You'll write them by hand on this page, but gralph won't start a run until the skill matches your gralph version, so do this once now. More in the [HOWTO](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#the-gralph-docs-writer-skill).

## A three-task run folder
[Back to contents](#contents)

A run needs two files that sit together in one folder: `tasks.yaml` (what to do) and `prompt.md` (what every task shares). Make a practice folder, go into it, and create the run folder:

```bash
mkdir -p ~/gralph-practice/.local/hello
cd ~/gralph-practice
```

Save this as `.local/hello/tasks.yaml`. Each task is a tiny edit to one file, and tasks run in the order they're listed:

```yaml
tasks:
  - id: 1
    name: "Create hello.txt"
    state: ""
    prompt: |
      Objective:
      Create a small text file that says hello.

      Scope and files:
      - Create `hello.txt` in the working directory. Touch nothing else.

      Steps:
      1. Write the single line `Hello from gralph!` into `hello.txt`.

      Verification:
      - Working directory: the folder gralph was started from
      - Task checks: `cat hello.txt` prints exactly one line, `Hello from gralph!`
      - Expected outcome: `hello.txt` exists with that one line

      Completion criteria:
      - `hello.txt` holds one line and no other file was changed

  - id: 2
    name: "Add a second line"
    state: ""
    prompt: |
      Objective:
      Add a second line to the `hello.txt` that task 1 made.

      Scope and files:
      - Edit `hello.txt` only. Keep the first line as it is.

      Steps:
      1. Append the line `Task two was here.` to `hello.txt`.

      Verification:
      - Working directory: the folder gralph was started from
      - Task checks: `cat hello.txt` prints two lines, in that order
      - Expected outcome: the first line is unchanged and the second is new

      Completion criteria:
      - `hello.txt` holds exactly two lines

  - id: 3
    name: "Check hello.txt"
    state: ""
    prompt: |
      Objective:
      Confirm that `hello.txt` is what the first two tasks should have left.

      Scope and files:
      - Read `hello.txt`. Change nothing.

      Steps:
      1. Check that `hello.txt` has exactly two lines: `Hello from gralph!`
         and `Task two was here.`.
      2. If it doesn't, report the task as failed and say what's wrong.

      Verification:
      - Working directory: the folder gralph was started from
      - Task checks: `cat hello.txt`
      - Expected outcome: the two lines above, nothing else

      Completion criteria:
      - The file matches, or the failure says what is off
```

Leave `state` empty: gralph reads that as pending. Now save this as `.local/hello/prompt.md`. Gralph hands it to every task's fresh Claude session, followed by that task's own instructions:

```markdown
# Hello loop

You are running one task. It follows this prompt, starting with a line
`<id>: <name>`; everything after that line is the task's own instructions. You
have no memory of earlier tasks, so check any claim about prior work against
the repository.

## Project

- Context documents: none
- Build and test: none
- Commits: do not commit

## Rules

- Do only this task, within its stated scope.
- Never edit or commit `tasks.yaml`.
- Preserve unrelated changes in the workspace and Git.
- Clean up anything you created that the task does not keep.
- Before reporting completed, run the project's own checks (tests, linters, the build) and fix what fails.

## Finish

End with a short report of what changed, each verification command and its
result, and anything you committed. The last non-blank line of your output
must be this JSON object, on a single line, with nothing else on that line:

{"state": "completed", "error": ""}

`state` is `completed` only when the work, its verification, cleanup, and any
commit the rules above require all succeeded; otherwise it is `failed`, with a
one-line `error`.
```

The last line of that prompt matters: it's how a session tells gralph whether the task worked. The format of both files is in the [HOWTO](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#the-task-file).

## Dry run
[Back to contents](#contents)

Before spending a run on these files, have gralph check them. From `~/gralph-practice`:

```bash
gralph -d .local/hello --dry-run
```

`-d` points at the run folder and means `tasks.yaml` and `prompt.md` inside it. A dry run never starts Claude or changes anything. You should see a table of the three tasks, all `PENDING`, then a line saying the file is valid. If something's off, you get an error instead, and a non-zero exit. See [Checking a task file first](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#checking-a-task-file-first) for everything it checks.

## A real run
[Back to contents](#contents)

A real run needs a decision about permissions. The safe choice is Claude's sandbox: save a settings file as `sandbox.json` next to where you run gralph.

For this practice run, this minimal file is enough—it needs no toolchain paths and no network. The path must be absolute; replace `/home/you` with your home directory. Save it at `~/gralph-practice/sandbox.json` so the command below finds it:

```json
{
  "sandbox": {
    "filesystem": {
      "denyRead": ["~/"],
      "allowRead": ["/home/you/gralph-practice"]
    },
    "network": {
      "allowedDomains": [],
      "strictAllowlist": true
    }
  }
}
```

For details, see [Writing a settings file](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#writing-a-settings-file) in the HOWTO. [Recipes](Recipes) has a fuller example for a real project. Then:

```bash
gralph -d .local/hello --sandbox-settings sandbox.json
```

The sandbox needs bubblewrap and socat on Linux; macOS has what it needs built in.

The no-sandbox alternative is `--skip-permissions`. The HOWTO's warning is blunt: with it, you are on your own, and sessions can run any command and change or delete anything your user can. Only use it somewhere you wouldn't mind losing, like a container or a throwaway VM. More in [Running without a sandbox](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#running-without-a-sandbox---skip-permissions).

Since this task file has no `gates:` key, running in a terminal opens a short setup wizard first, which asks about gates. You don't need any for this example. It's covered in the [Setup wizard](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#setup-wizard) section.

Then you get a [full-screen view](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#the-full-screen-view) of the run: the current task, the progress of all three, and what Claude is doing. When it finishes, the view stays open with a banner saying how it went. Press `q` to close it. Pressing `q` mid-run asks whether to stop the run. When all three tasks complete, `hello.txt` in `~/gralph-practice` has your two lines, and `tasks.yaml` shows each task as completed.

## What next
[Back to contents](#contents)

- [Recipes](Recipes): committing each task, adding gates, resuming after a failure.
- [Troubleshooting](Troubleshooting): when a run refuses to start or stops partway.
