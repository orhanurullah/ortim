# CLI reference

Every command discovers the workspace from `cwd` (project mode, 0.9+). Run them inside the
project directory, or pass the workspace id from anywhere — positionally for most commands
(`ortim status <id>`), as `--project / -p <id>` for `advance`, `refine`, `extend` and
`execute`. For the full,
always-current surface run `ortim --help`; every subcommand supports `--help` too.

> Every `run`, `show`, `status`, and `advance` ends with a **`Next: ortim <command>`**
> hint — the CLI always tells you the next legal step.

## Health & setup

```bash
ortim doctor                       # environment + asset health check (keys, runtimes, prompts)
ortim config init                  # one-time provider / model / key wizard
ortim config show                  # what's active, and where each value came from
ortim config set-role architect --provider anthropic   # per-role override
ortim config setup-local           # wire up a local Ollama, no API key
ortim config path                  # where the resolved config file lives
```

Provider routing and cost are covered in [providers.md](./providers.md).

## Project flow

```bash
mkdir ~/dev/cool && cd ~/dev/cool
ortim init "<brief>"               # create the .ortim/ workspace (auto greenfield/brownfield)
ortim run                          # Babel + Analyst → MVP_SCOPE_LOCKING
ortim scope --lock                 # accept default phase split + advance to G1
ortim show --artifact prd          # review the PRD
ortim advance prd_approved         # gate G1
ortim run                          # Architect → RFC_AWAITING_APPROVAL
                                   # review the RFC: open .ortim/RFC.md
ortim advance rfc_approved         # gate G2
ortim run                          # Orchestrator → tasks_ready
ortim run-all --phase 1            # Worker × N execute the MVP tasks
```

In dialog states, two more verbs matter:

```bash
ortim refine "<feedback>"          # re-invoke the active dialog agent with your feedback
ortim lock                         # lock the active dialog artifact (shows a diff, confirms,
                                   # drafts the next state's first artifact)
```

The gates and states behind this flow are explained in [concepts.md](./concepts.md).

## Brownfield projects

`ortim init` in a directory with a recognized manifest (`package.json`, `pyproject.toml`,
`Cargo.toml`, `go.mod`, `pubspec.yaml`) enters brownfield mode automatically. Three
commands manage the codebase scan:

```bash
ortim inspect                      # show the codebase scan summary (import graph, modules)
ortim rescan                       # re-scan after the codebase changes outside Ortim
ortim baseline                     # show the pre-Ortim test baseline
ortim baseline --recapture         # re-run the test suite and store a new baseline
```

## Execution

```bash
ortim run-all --phase 1            # run the DAG in topological batches
ortim run-all --parallel           # parallel within a batch (git worktrees; requires git)
ortim run-all --continue-on-fail   # keep going past a FAILED / AWAITING_HITL task
ortim execute T-001                # run a single task through Worker → tests → Reviewer
ortim execute T-001 --human-reviewed   # signal human approval for a sensitive-category task
ortim mutation-test                # reviewer mutation testing (does the reviewer catch bugs?)
```

`mutation-test` only lists its cases unless you pass `--live`; see
[mutation-testing.md](./mutation-testing.md).

## Observability & audit

```bash
ortim status                       # current state + history
ortim tasks                        # task DAG and per-task status
ortim gates                        # open HITL gates (G1–G7) for the project
ortim states                       # all pipeline states and legal transitions
ortim budget                       # token usage + cost report (project or total)
ortim budget --by-provider         # per-provider token + USD breakdown
ortim retro                        # retrospective rollup over the audit log
ortim drift-check                  # RFC ↔ DAG ↔ status ↔ audit integrity
ortim audit-verify                 # confirm the hash-chained audit log is untampered
ortim show --artifact prd          # print a dialog artifact: intent | stack | prd | scope
```

## Iteration on a DONE project

```bash
ortim extend "<new feature>"       # add a feature delta cycle to a DONE project
ortim extensions                   # list the project's extend-cycle history
```

## Architecture scoring (standalone)

The deterministic tier scorer is also exposed directly — no API key, no workspace.
Compliance requirements are first-class inputs:

```bash
ortim score-tier --state --auth --scale large --team small --compliance KVKK,GDPR --audit-heavy
```

Inputs: `--state/--no-state`, `--auth/--no-auth`, `--scale small|medium|large`,
`--team solo|small|large`, `--ops low|medium|high`, `--compliance <comma-separated>`,
`--audit-heavy`, `--realtime`, `--bursty`.

## Skills

```bash
ortim skill list                   # available Worker/Reviewer skills
ortim skill show <name>            # print one skill
```

Writing your own: [skills/authoring-guide.md](./skills/authoring-guide.md).

## Workspace management

These work from anywhere — the registry tracks every known workspace.

```bash
ortim ls                           # all known workspaces; '*' marks the active one
ortim use <id|name>                # set the active pointer
ortim status <id>                  # target a specific workspace
ortim workspace show <id>          # workspace metadata
ortim workspace archive <id>       # hide + freeze (files untouched)
ortim workspace unarchive <id>
ortim workspace migrate <pool-id> --to <path>   # move a legacy pool workspace into project mode
ortim workspace doctor             # diagnose registry / layout issues
ortim workspace cleanup --older-than 30 --archived-only          # dry run: lists what would go
ortim workspace cleanup --older-than 30 --archived-only --yes    # actually delete
```

## Demo

```bash
ortim demo                         # end-to-end walkthrough — keyless: replays a recorded
                                   # real run when no API key is configured
ortim demo --provider ollama       # fully local live run, zero API cost
ortim demo --execute               # also execute the first task (adds ~$0.05 live)
```
