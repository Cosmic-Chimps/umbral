# Umbral

A self-hosted OpenID Connect provider for passwordless sign-in. What it is and is not: `README.md` and
`PRODUCT.md`. The rules every change follows: `.specify/memory/constitution.md`. Specs: `specs/`.

## When a task is done: review

After your last commit on the task branch, run the review workflow:

`workflow("review-task", { path: "<this worktree's folder>", task: "<one line: what this task did>" })`

- Fix every `must` finding, commit, and run it again. Stop after 2 re-runs and ask the user.
- Report `nice` findings, `notMine` items and an "incomplete" verdict to the user. Don't fix `notMine` items.
- Don't merge. The user merges.
- When you're done, report to the lead session `umbral` with SendMessage (load it with ToolSearch
  `select:SendMessage` if it is deferred): the task id and branch, the commits, the verdict, the `must` findings
  you fixed, and what is left (`nice`, `notMine`, decisions for the user). Say whether it is ready to merge.
  If SendMessage is missing or the send fails (the lead may be gone), append the same report under `## Report`
  to the task's file in `.alta/tasks/` before ending, and say so in your final answer.
- Every work item ends with that report, also one with nothing to review (an investigation, a go-live, a question)
  and one that stops to wait for the user: then report what is done and what you are waiting for. When the work item
  has its own Report section, it says what goes in the report; the report still goes to the lead.
- If the change alters what a user sees or does, run `workflow("docs-task", { path, task, notes })` after the review
  passes and put its result (the `docs-<task>` branch, pages, screenshots, `notDone`) under **Docs:** in your report.
  Nothing for a user to see: "Docs: none".

## Spec status (Spec Kit)

- Every `spec.md` has one `**Status**:` line: `Draft`, `In progress`, `Held`, `Implemented` or `Completed`. A short note
  may follow after ` — `.
- The session that works a spec's tasks keeps that line current, in the same commit that ticks them: some tasks ticked
  → `In progress`; only `[HELD]` tasks left → `Held`; every task ticked → `Implemented`. It never writes `Completed`.
- `Completed` is the lead's: after the lead has reviewed and accepted the implemented spec (merged, and the live checks
  the spec asks for done), it sets `Completed (YYYY-MM-DD)`.
- `speckit-atlas check` (rule `status-matches-tasks`) lists the specs whose status disagrees with their tasks;
  `speckit-atlas fix-status | git apply` writes the mechanical ones (Atlas itself only prints the diff), never `Completed`.
- The `speckit-atlas` plugin (enabled in `.claude/settings.json`) holds the Atlas rules: before changing code, ask
  `atlas_specs_for_file` which specs cover the file; a reviewer trusts only `link` and `slug-mention` edges from
  `atlas_spec_relationships`. `/atlas-check` and `/atlas-fix-status` run the checks; a hook warns after an edit leaves a
  spec's status wrong.

Review roles and checks are in `.alta/review-roles.json`; the role briefs are in `.claude/agents/umbral-*.md`.

## Work items (the lead)

- Every work item you create gets one epic tag. The epics, each with one line on what it covers, are in `.alta/tags.yaml`.
- Choose the epic yourself when one clearly fits. When none fits, or two do, ask the user before creating the item:
  propose a short lowercase name (e.g. `executor`) and its one-line description. Add a new epic to `.alta/tags.yaml`
  only after the user agrees.
- Status tags such as `later` are not epics; an item can have both.
- The work item's text says what its report must hold, never where it goes: no "report in your final answer".
  The task session sends it to you (see "When a task is done").
- Title: `<number> · <what>`. The epic and number name the Clockify entry: `[epic|number] what`.
- Design rulings before a build (wording, layout, which component): ask the `umbral-designer` subagent (Agent tool,
  `subagent_type: umbral-designer`) with the task file and the question. It answers with numbered rulings and their
  reasons; write them into the task file before the task starts, so the builder follows them and the final-look review
  checks against them. Lasting rules go into the designer brief as lessons at `/checkpoint`.
