# Troubleshooting

What to do when a run refuses to start or stops partway. Find the symptom, then follow the fix.

## Contents

- [A task failed and the next run won't start](#a-task-failed-and-the-next-run-wont-start)
- [Commit refuses: the task file isn't ignored](#commit-refuses-the-task-file-isnt-ignored)
- [Commit refuses: the work tree isn't clean](#commit-refuses-the-work-tree-isnt-clean)
- [Gralph says the skill is missing or out of date](#gralph-says-the-skill-is-missing-or-out-of-date)
- [A gate failed or timed out](#a-gate-failed-or-timed-out)
- [The sandbox won't start](#the-sandbox-wont-start)
- [Every task seems to forget the last one](#every-task-seems-to-forget-the-last-one)
- [I hit Ctrl-C partway through](#i-hit-ctrl-c-partway-through)

## A task failed and the next run won't start
[Back to contents](#contents)

Gralph has no retry. While any task is `failed`, it won't start: it prints the same table a dry run does (with `← Needs review!` next to the failed rows), exits 1, and leaves your file alone.

Work out what went wrong, then open `tasks.yaml`, set that task's `state` to `pending` (or to `completed` if you finished the work yourself), and run again. Tasks that are already `completed` get skipped. If you use `--commit`, read the next two entries first.

More in the HOWTO: [When things go wrong](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#when-things-go-wrong).

## Commit refuses: the task file isn't ignored
[Back to contents](#contents)

You ran with `--commit` and got:

```text
error: --commit needs the task file ignored by git or outside the repository: <path>
```

The path is your task file. Gralph commits everything a task changed, and it won't risk committing its own run files. Either add `tasks.yaml` and `prompt.md` to your `.gitignore`, or keep them outside the repository. A `sandbox.json` kept in the project needs the same treatment.

More in the HOWTO: [Committing tasks](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#committing-tasks).

## Commit refuses: the work tree isn't clean
[Back to contents](#contents)

You ran with `--commit` and got:

```text
error: --commit needs a clean work tree; commit, stash, or remove:
```

followed by the files in the way. Commit, stash, or remove those files, then run again.

The most common cause is a run that just failed. A failed task is never committed, so its leftovers are still in the tree, and the next `--commit` run is refused until you deal with them. Pick one:

- Throw the leftovers away, then set the task back to `pending`.
- Finish the work yourself, commit it, then set the task to `completed`.

If the commit itself was what failed, the leftovers are staged too. The HOWTO has the exact commands for both routes, so use those instead of guessing.

More in the HOWTO: [Committing tasks](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#committing-tasks).

## Gralph says the skill is missing or out of date
[Back to contents](#contents)

A run or a dry run won't start, and exits 1, while the installed `gralph-docs-writer` skill is missing or came from a different version of gralph. The usual cause is an upgrade. Run this once and try again:

```bash
gralph --install-skill
```

If `gralph --version` still prints the old version after you upgrade, an older copy earlier on your `PATH` is the one running. `command -v gralph` shows which.

More in the HOWTO: [The gralph-docs-writer skill](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#the-gralph-docs-writer-skill).

## A gate failed or timed out
[Back to contents](#contents)

A task whose gates fail is marked `failed`, and the run stops. The error says which gate and why:

```text
gate "<cmd>" failed: <exit status>
gate "<cmd>" timed out after <timeout>
```

For the first, run that command yourself and fix what it complains about. For the second, the gate is probably slow, not broken: give it a longer `timeout` in `tasks.yaml`, or pass `--gate-timeout` to change the limit for the whole run.

Once it's fixed, set the task back to `pending`. That reruns the whole session, not just the gates. Setting it to `completed` instead skips the gates.

More in the HOWTO: [Gates](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#gates).

## The sandbox won't start
[Back to contents](#contents)

If the sandbox can't start, the session exits non-zero and the task fails like any other. Gralph never falls back to running without a sandbox.

On Linux the usual fix is installing the two tools the sandbox uses: bubblewrap and socat. macOS has what it needs built in. The BSDs have no working sandbox, so only `--skip-permissions` runs there.

More in the HOWTO: [What the sandbox needs](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#what-the-sandbox-needs).

## Every task seems to forget the last one
[Back to contents](#contents)

It does. Each task runs in a brand-new Claude session that sees only the shared prompt and its own task. If a task depends on earlier work, say so in the prompt, or make sure the repository shows it.

More in the HOWTO: [When things go wrong](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#when-things-go-wrong).

## I hit Ctrl-C partway through
[Back to contents](#contents)

In plain mode, Ctrl-C stops the current session, gate, or commit step, and then the run. The interrupted task and your file stay as they were, so the next run picks that task up again. In the full-screen view Ctrl-C is just a key, so use `q` to stop a run.

More in the HOWTO: [When things go wrong](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#when-things-go-wrong).
