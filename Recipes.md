# Recipes

Short answers to things you'll want to do once your first loop works. Each one ends with a link to the part of the HOWTO that has the full story.

## Contents

- [Run sandboxed](#run-sandboxed)
- [Make gralph check the work](#make-gralph-check-the-work)
- [Commit each task](#commit-each-task)
- [Pick up after a failed task](#pick-up-after-a-failed-task)
- [Keep a record of a run](#keep-a-record-of-a-run)

## Run sandboxed
[Back to contents](#contents)

Gralph won't start a run until you pick a sandbox or turn it off, and a sandbox is the safer pick. Sandboxed runs need Linux or macOS (on Linux, install bubblewrap and socat first). On the BSDs the sandbox doesn't work, so only `--skip-permissions` is an option there, and it means sessions run with no fence at all.

Save this as `sandbox.json` in the run folder, next to your task file, and `-d` finds it by name, like `tasks.yaml`. It's set up for a Go project, so swap in your own paths. `go env GOROOT GOPATH GOCACHE` prints the three Go ones.

```json
{
  "sandbox": {
    "filesystem": {
      "denyRead": ["~/"],
      "allowRead": ["/home/you/dev/your-project", "/usr/local/go", "/home/you/go", "/home/you/.cache/go-build"],
      "allowWrite": ["/home/you/.cache/go-build"]
    },
    "network": {
      "allowedDomains": ["proxy.golang.org", "sum.golang.org"],
      "strictAllowlist": true
    }
  }
}
```

Then start the run:

```bash
gralph -d .local/widgets
```

`--sandbox-settings <path>` still works for a settings file kept somewhere else.

If a session hits a wall, the HOWTO's settings-file steps match the error you see to what to allow; add the narrowest path or host that fixes it.

More in the HOWTO: [Sandboxing sessions](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#sandboxing-sessions), [Writing a settings file](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#writing-a-settings-file), and [What the sandbox needs](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#what-the-sandbox-needs).

## Make gralph check the work
[Back to contents](#contents)

Claude saying "done" isn't proof. Put a `gates:` list under `shared:` in `tasks.yaml`, and gralph runs those commands itself after each task and only counts the task as done if they all pass:

```yaml
shared:
  prompt: |
    Your shared prompt here.
  gates:
    - cmd: golangci-lint run ./...
      timeout: 5m
    - cmd: go test ./...
      timeout: 20m
tasks:
  - id: 1
    name: Add the widget repository
    state: ""
    prompt: |
      Add a Postgres-backed WidgetRepository with Create and GetByID.
```

Gates check, they don't fix. Use a command that fails when something's off, like `test -z "$(gofmt -l .)"`, not one that rewrites files. A gate that runs too long is killed and fails the task, so give slow ones a `timeout`.

Claude never sees your gates. Add a line to `shared.prompt` telling it to run the same checks before it finishes, so most problems get fixed inside the session.

More in the HOWTO: [Gates](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#gates).

## Commit each task
[Back to contents](#contents)

Add `--commit` and gralph commits each task for you, using the task's name as the commit message. The order is session, then gates, then commit, so a task is only committed once its gates pass. Gralph never pushes.

Two things have to be true before the run starts:

- The run files must be ignored by git, or live outside the repository. If `tasks.yaml` is tracked or not ignored, gralph refuses with `--commit needs the task file ignored by git or outside the repository`. A line in your `.gitignore` does it:

  ```text
  tasks.yaml
  ```

  A `sandbox.json` kept in the project needs the same treatment.
- The work tree must be clean. Commit, stash, or remove whatever's in the way first.

Because gralph does the committing, tell Claude not to commit in `shared.prompt`. Otherwise it would commit before the gates ran.

```bash
gralph -d .local/widgets --commit
```

More in the HOWTO: [Committing tasks](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#committing-tasks).

## Pick up after a failed task
[Back to contents](#contents)

A failed task stops the run, and gralph won't start again while any task is `failed`. There's no retry. Work out what went wrong, then open `tasks.yaml` and set that task's `state` back to `pending` (or to `completed` if you finished the work yourself). Run the same command again; tasks that are already `completed` are skipped.

If you use `--commit`, there's one more step. The failed task left its changes in the work tree, so the next `--commit` run is refused for a dirty tree until you clean it up. Either throw the leftovers away or commit them yourself before you set the state. The HOWTO has the exact commands, so check them there before you run anything.

More in the HOWTO: [Committing tasks](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#committing-tasks) and [When things go wrong](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#when-things-go-wrong).

## Keep a record of a run
[Back to contents](#contents)

Once you close the full-screen view, what Claude did is gone. Pass `--log-dir` and gralph writes each run to its own timestamped folder, with a `run.jsonl` ledger and a `task-<id>.log` per task. It only works in the full-screen view, not with `--no-tui`.

```bash
gralph -d .local/widgets --log-dir logs
```

If you also use `--commit` and the log folder is inside your repository, it has to be ignored by git (add `logs/` to `.gitignore`) or kept outside the repository. Otherwise gralph refuses to start with `error: --commit needs the log directory ignored by git or outside the repository: <path>`.

More in the HOWTO: [Logging a run](https://github.com/twistingmercury/gralph/blob/develop/docs/howto.md#logging-a-run).
