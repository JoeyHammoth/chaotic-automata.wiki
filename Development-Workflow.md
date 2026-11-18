# Development workflow

## The loop

1. **Issue first.** Work that is not an issue is not queued. Every issue states what to build,
   acceptance criteria, and what blocks it.
2. **Branch from `main`**: `<type>/<issue>-<slug>`, e.g. `feat/15-atlas-sample-sweep`.
3. **Commit in small steps**, imperative subject ≤ 72 characters, issue number when useful.
4. **PR into `main`** with the template: summary, restated acceptance criteria, evidence, merge danger.
5. **Merge when green**, then move the project item to Done.

## Labels

One triage label (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`), one
`area:` label, one `kind:` label, one `priority:` label.

Areas: `area:atlas`, `area:inspector`, `area:hashlife`, `area:stress-lab`, `area:forge`,
`area:verifier`, `area:heritage`, `area:platform`, `area:docs`.

Kinds: `kind:research`, `kind:spike`, `kind:feature`, `kind:docs`, `kind:infra`, `kind:decision`.

Priorities: `priority:p0` (blocks the spine), `priority:p1` (current milestone), `priority:p2`
(queued).

## Milestones

`M0 · Foundations`, `M1 · Atlas`, `M2 · Inspector`, `M3 · HashLife`, `M4 · Stress Lab`,
`M5 · Signature module`, and the stretch milestones `M6 · Compiler` and `M7 · Heritage`.

## Project board

`Computation Atlas v2` mirrors the issue graph. Fields: `Status` (Todo / In Progress / Done),
`Module` and `Priority`. Items are issues and PRs; branches reach the board through the issue they
serve.

## Definition of done

- Acceptance criteria met and ticked in the PR
- CI green
- New behaviour covered by a test that fails without the change
- Constants and seeds documented where a reader will look
- Docs updated when behaviour or scope changes
- Reproduce information emitted by anything that produces a figure

## Guardrails

- No secrets in the repository; `.env` is untracked and must stay that way.
- No GPL engine code. Golly and similar tools are black-box oracles only.
- Undecided is never relabelled.
- A decider and its checker share no code; an engine and its reference share nothing at all.
