# Gralph

Gralph runs Ralph loops with Claude Code, and this wiki shows you how to use it.

## Contents

- [What gralph is](#what-gralph-is)
- [How gralph differs from a plain Ralph loop](#how-gralph-differs-from-a-plain-ralph-loop)
- [Start here](#start-here)
- [The full reference](#the-full-reference)
- [Questions or ideas](#questions-or-ideas)

## What gralph is
[Back to contents](#contents)

You hand gralph a list of tasks and one shared prompt. It works down the list,
one task at a time, and starts a brand-new Claude Code session for each. Every
task gets a clean slate instead of piling onto one long session that slowly
loses the plot.

## How gralph differs from a plain Ralph loop
[Back to contents](#contents)

A plain Ralph loop is often a shell loop that hands the agent the same prompt
over and over, lets the agent keep its own checklist and progress notes, and
tries again when an item isn't done, up to some limit. It's simple, and it
leaves a lot to the agent: which item comes next, whether it's finished, and
what to do about a failure.

Claude's output varies from run to run, and gralph doesn't pretend otherwise.
What it pins down is everything around the model: what runs, in what order, what
counts as done, and what happens when something fails. Here's how they compare:

| Aspect | A plain Ralph loop | Gralph |
| --- | --- | --- |
| What runs next | the agent decides | the next `pending` task, in file order |
| Who keeps the state | the agent edits a checklist or notes | gralph owns each task's `state` and saves the file atomically after every task |
| What "done" means | the agent says so | the last line of Claude's output is JSON saying `completed`, the session exits zero, and every gate passes |
| Verification | the agent checks its own work | gates: commands you wrote, run by gralph; Claude never sees them |
| When something fails | retry a set number of times, then move on | no retry; gralph stops on the first failure and waits for you |
| What each session sees | whatever has piled up in files and notes | the same shared prompt plus one task, in a fresh session, every time |
| Permissions | whatever the script happens to use | a sandbox you chose, or `--skip-permissions` by name; there is no default |

The trade-off is real: the agent can't reorder work or retry on its own, each
task has to fit in one session, and a failure blocks the run until you fix it
and set the task back to `pending`. What you get is a run you can predict, and a
record you can read afterwards. [Gates](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#gates)
are commands you write, so what counts as passing doesn't depend on what Claude
says about its own work. The [sandbox](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#sandboxing-sessions)
fences each session in, and in the full-screen view, `--log-dir` keeps
[a record of the run](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#logging-a-run).
For the full story, read
[How a run works](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#how-a-run-works).

## Start here
[Back to contents](#contents)

- [Your first loop](Your-first-loop): read this first. It walks you from install to a finished run.
- [Recipes](Recipes): read this when you know the basics and want to do something specific, like committing each task or adding gates.
- [Troubleshooting](Troubleshooting): read this when a run refuses to start or stops partway.
- [FAQ](FAQ): read this for quick answers to common questions.

## The full reference
[Back to contents](#contents)

The [HOWTO](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md)
is the place for every flag and every message gralph prints. This wiki links
to it instead of repeating it. Grab a build from the
[releases page](https://github.com/twistingmercury/gralph/releases).

## Questions or ideas
[Back to contents](#contents)

Stuck, curious, or got an idea? Head over to [Discussions](https://github.com/twistingmercury/gralph/discussions).
