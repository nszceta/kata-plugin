---
description: Work a Kata ready queue with parallel subagents, a review gate and one integration branch
argument-hint: "[what to work, in your own words]"
metadata:
  type: Command
  status: stable
  generated: { by: omp/claude-opus-5-5, at: "2026-12-07T03:34:42Z" }
---
Before anything else, read the kata skill (`skill://kata`) in full. It holds what this plugin does with a subagent's issue, how to write worker and no-issue briefs, what an issue's state means, how to ask a human and the review standard. This command adds only the run procedure on top of it.

Work through a kata project's ready queue until it has nothing workable left. The user's words after the command, if any, are at the end of this prompt. Read them for:
- **Project.** `kata` resolves the project from the repository's `.kata.toml`, in the main checkout and in its worktrees. Only when the words name another project, add `--project <name>` to every kata command of this run.
- **Plan.** Run `kata labels --agent`. If the words match one label, add `--label <label>` to every `kata ready` below. If they name no plan, work the whole ready queue. If they match several labels, or name a plan no label matches, ask the user once with the `ask` tool, offering the candidate labels with their counts and "whole queue", then go on. Never invent a label.
- **Scope and constraints.** Honour every other limit the words state, such as "only the first wave", "don't merge" or "skip the docs issues", over the defaults below, and name each one in the final report.

Your work queue is every ready issue that is unowned OR owned by your own actor. Past sessions run as the same actor, and their unfinished claims stay owned by it, so an `--unowned`-only queue skips them forever.

## Branch layout

All work of this run goes to one **integration branch**. Every issue is done on its own **task branch** that starts from the integration branch. When task branches are finished, you merge them back in groups until only the integration branch is left. The user decides at the end what happens to the integration branch.

```
<base> ── kata/<run>                         integration branch (destination of all work)
            ├── kata-task/<run>/<task-slug>  one per issue, one per subagent
            ├── kata-task/<run>/<task-slug>
            └── kata-merge/<run>/<group-slug> temporary, one per merge group
```

Rules for every branch of the run:
- **Local only.** Never `git push` these branches, never set an upstream, never open a PR. Create branches with `--no-track`. The branch leaves the machine only if the user says so at the end.
- **Semantic names.** `<run>` is a short kebab-case name for the theme of this run, for example `billing-retry-hardening`. `<task-slug>` describes the issue's change, for example `cap-retry-backoff`. `<group-slug>` describes what a merge group contains. Never put a kata ref in a branch name: branch names end up in merge commit messages.
- **One branch per worker.** Each task branch has its own git worktree at `<repo-root>/.kata-worktrees/<run>/<task-slug>`, so parallel subagents never share a working tree. All edits, builds, tests, and commits for the issue happen in that worktree, on that branch.
- **The main checkout stays on `kata/<run>`.** Use it only for merges and for fixes to failures found after a merge. Issue work always happens in a task worktree.
- **Keep history.** Merge with `git merge --no-ff`. Never rebase, squash, amend, or force-update a task branch or `kata/<run>`: issues record commit SHAs as evidence, and those SHAs must stay reachable from `kata/<run>`.

## Setup

1. Run `kata whoami --agent` once and note `actor=<actor>`. Also note the run start, `date -u +%FT%TZ`, for the audit in the final report.
2. Note the base: `git branch --show-current` (if empty, HEAD is detached; use `git rev-parse HEAD`). Run `git status --porcelain`. If it shows changes, stop and ask the user whether to commit, stash, or abort them. Do not carry uncommitted changes into the run.
3. List the queue (step 1 of the loop) and pick `<run>` from what the queue is about. If `kata/<run>` already exists, pick another name.
4. Create the integration branch and ignore the worktree directory locally (this does not change any tracked file):
   ```
   git switch --no-track -c kata/<run>
   exclude=$(git rev-parse --git-path info/exclude) && mkdir -p "$(dirname "$exclude")" \
     && { grep -qxF '/.kata-worktrees/' "$exclude" 2>/dev/null || echo '/.kata-worktrees/' >> "$exclude"; }
   ```

## Loop

1. List the queue: `kata ready --unowned --no-label kata-plan --agent` and `kata ready --owner <actor> --agent`. Use `ready`, not `next`: `next` returns only the top issue, so skipping it would return the same issue forever.
2. For each issue, run `kata show <ref>` and classify it (the skill's "Reading an issue's state" says what each signal means). The first case that matches decides:
   - **Parent with open children**: skip until its children are closed, then work it last.
   - **Labeled `omp-session`, `pi-session`, `opencode-session` or `claude-session`**: a session's automatic parent. Never work it as a task. If it is still open after its children closed, list it in the final report.
   - **Owned by your actor under a teammate of another live session**: skip it.
   - **A hand-off to a human**: skip it and list it in the final report.
   - **`work.review_sha` is the tip of the branch that `work.branch` names**: take it through the review gate.
   - **A failed or aborted worker** (`needs-review` with the hand-back sentence): clear it as the skill says, then resume it.
   - **`work.branch` set, no `work.review_sha` and no attention**: resume it.
   - **Otherwise**: work it.
   To resume an issue: if its `work.branch` names a branch that still exists, continue on that branch (`git worktree add <path> <branch>` if it has no worktree) instead of creating a new one. That branch may start from an older base: check `git log kata/<run>..<branch>` and ask the user before merging if it contains commits that are not part of this issue.
   Stop when no issue is left to work.
3. Create the issue's task branch and worktree from the current tip of `kata/<run>`:
   ```
   git worktree add --no-track -b kata-task/<run>/<task-slug> \
     <repo-root>/.kata-worktrees/<run>/<task-slug> kata/<run>
   ```
   Do this for issues you work yourself too, not only for subagents. A new worktree has no untracked files: install dependencies or other local prerequisites in it before you build or test.
4. For an issue you work yourself: `kata claim <ref> --agent` as a bash call of its own, then `kata meta set <ref> work.branch kata-task/<run>/<task-slug> --agent`. Follow the issue's body AND comments.
5. Do the work in the worktree and commit it to the task branch. Verify it there. Then run `kata meta set <ref> work.review_sha <full SHA of the branch tip> --agent` and take the issue through the review gate (below).
6. If you are blocked and a human must decide, ask (the skill's "Asking a human"), commit any partial work to the task branch so the next session can resume it, then move on.
7. Collapse finished task branches into `kata/<run>` (see below) before you start any issue that depends on them. An issue that depends on another issue's change must branch from a `kata/<run>` that already contains that change.

## Parallel subagents

Independent ready issues: fan out to parallel subagents, one issue and one task branch each, in one `task` call. Create every subagent's task branch and worktree (loop step 3) before you spawn it.

Each worker gets the skill's worker brief, plus the task branch name and the absolute worktree path, and is told to:
- run `kata meta set <ref> work.branch kata-task/<run>/<task-slug> --agent` first;
- edit, build, test, and commit only inside its worktree, on its own task branch;
- never switch branches, merge, rebase, push, or touch another branch or worktree (reading a sibling's diff with `git diff kata/<run>...<sibling-branch>` is allowed).

After every wave, run `kata show` on each issue of the wave and classify it as in loop step 2. An issue the worker closed itself broke its brief: reopen it and take it through the review gate.

The `agent` field picks the subagent's model; omp rejects `model` on task items (only `seance` takes it). Choose from the issue body:
- `task` (omit `agent`, task role): the general-purpose subagent and the default for issue work.
- `sonic` (smol role): only when the body names the exact change (files, symbols, values) and it needs no design or investigation.
- `reviewer` (slow role, read-only, cannot edit or run builds): review only. Every issue of the run, and every change the collapse makes, gets one (see the review gate).
- `scout` (smol role, read-only): investigation only; never assign it an issue.

When unsure between `sonic` and `task`, use `task`.
If a `sonic` subagent hands its issue back without `work.review_sha` because the work needed design or investigation (not because it needs human input), re-spawn it as `task` on the same task branch and worktree, with the issue's comments as context.

Parallel subagents must coordinate file edits together over IRC (`write agent://<id>`), whether or not you expect their files to overlap. Give every sibling the omp agent ids of all the others, and describe each sibling's work in words. Separate worktrees keep siblings from overwriting each other's files, but every overlap becomes a merge conflict later, so coordinate to keep their branches compatible. Before editing a file, a subagent tells its siblings what it will change there. Siblings working in the same file agree on how their changes fit together: who adds a shared helper or interface, its name and signature, and where each change goes. A subagent never duplicates, reverts, or works against a sibling's change; if a sibling's change looks wrong, it raises it with that sibling. If a subagent needs a change that a sibling is making, it tells you: that is a dependency, and the dependent work waits until the sibling's branch is in `kata/<run>`.

## Review gate

Only you, the lead, close the issues of this run, and only through this gate, which applies the skill's review standard. There are no exceptions: not for small changes, not for `sonic` work, not for issues you worked yourself, not for resumed hand-backs.

1. **Review the diff.** Spawn one `reviewer` per issue, and the reviewers of a wave in one `task` call. Nobody reviews their own work: not the worker, and not you for an issue you worked. Its no-issue brief adds the absolute worktree path, with the instruction to read files only there (the main checkout is on `kata/<run>` and does not have the change), and the patch `git -C <worktree> diff kata/<run>...<review_sha>`.
2. **Run the acceptance yourself** in the task worktree at `review_sha`, and on `kata/<run>` when the command runs there.
3. **Decide.** Accept only when all of these hold: the verdict is `correct` (a missing or unparsed verdict is not a pass); there is no P0 or P1 finding, whatever the verdict or its confidence; the verdict's confidence is 0.7 or higher; step 2 passed; and the tip of the branch that `work.branch` names is still `review_sha` (`git -C <worktree> rev-parse <branch>`).
   - A P2 finding: fix it on the branch, or create a follow-up issue with `--related <ref>` and name it in the close message. A P3 finding: fix it or leave it.
   - Confidence below 0.7: review once more, with the doubt from the explanation named in the brief. Still below 0.7: ask the human (loop step 6).
4. **Fix and review again.** On a rejection, fix the findings on the same task branch yourself, or re-spawn `task` on it: first set `work.attention` to `ok`, then give it the worker brief (Parallel subagents) with the findings pasted. The fix ends with a new `work.review_sha`. The next review gets the earlier findings and `git diff <old review_sha>..<new review_sha>`, and says for each earlier finding whether it is fixed. A rejection with no finding: treat its explanation as the finding; if the explanation names nothing either, ask the human (loop step 6). After two rejected rounds, stop and ask the human a concrete question (loop step 6).
5. **Record and close.** Comment the review on the issue: the full reviewed SHA, the verdict and its confidence, each finding with what happened to it, and the commands of step 2 with their results. Then close with the reviewed SHA in the message and as evidence: `kata close <ref> --done -m "reviewed <review_sha>: <scope, verdict, verification>" --commit <review_sha> --test "<acceptance command>" --reviewed <path> --agent`, with one `--reviewed` per changed file. The message names the SHA because `kata show` lists no close-evidence values: `kata audit closes` reports only their types, so the final audit compares the SHA it records with the review comment.

A parent goes through the gate after all its children are closed and merged into `kata/<run>`. The SHA under review is the tip of `kata/<run>`. Run the parent's acceptance command there. Give `reviewer` the parent's body, the text of each child, and `git diff <base>...kata/<run> -- <files the children changed>`. Its question: do the children together meet the parent's goal, and is every value that one child produces handled where another child consumes it?

## Collapsing task branches into the integration branch

Collapse when a batch of task branches is finished: after a wave of parallel subagents ends, before work that depends on them starts, and always before the final report. A task branch is finished when its issue is closed. Leave the branch of an issue that is still open (waiting on a human's answer, or a hand-back you did not finish) out of the collapse and keep it, so a later session can resume it; list it in the final report.

Collapse in a fixed shape: one merge branch per group of two or more, then one combine branch, then exactly one merge into `kata/<run>`. Do not invent levels or wrap a single branch.

1. **Group** the branches to merge. Put branches together that are likely to interact, so each conflict is resolved once, by someone who sees both sides: branches that change the same files (`git diff --name-only kata/<run>...<branch>`), siblings under the same parent issue, and branches in the same subsystem. Use groups of 2 to 4 branches. Branches with disjoint files can go in larger groups, because they merge cleanly. A branch with no natural partner is a group of one: it gets no merge branch, and it waits for step 3.
2. **One merge branch per group of two or more.** Create each from the current `kata/<run>`:
   ```
   git worktree add --no-track -b kata-merge/<run>/<group-slug> \
     <repo-root>/.kata-worktrees/<run>/<group-slug> kata/<run>
   ```
   In that worktree, `git merge --no-ff -m "<what this branch adds>" <branch>` for each member, one at a time, so every conflict belongs to one known pair of changes. Run the builds and tests that cover the group. Fix any breakage with a new commit on the merge branch.
   **When there are two or more groups, delegate the whole level in one `task` call**, one subagent per group, before you merge anything yourself. A level with several groups is the fan-out this run exists for; merging them yourself in sequence is the slowest part of a run and defeats it. Each merge subagent gets a no-issue brief with the merge branch, the absolute worktree path, the member branches in order, and for each member what its change does, with the issue's text pasted where that is needed. It reports in its reply.
3. **One combine branch for the batch.** From the current `kata/<run>`, create `kata-merge/<run>/combine` and merge into it every branch the batch produced, in group order, one at a time: the step-2 merge branches and the pass-through task branches of groups of one. Never merge one group's branch into another group's branch, and never create a second branch at this step. Run the batch's builds and tests there. If the batch produced a single branch (one group, or one task branch), skip this step.
4. **One merge into the integration branch.** In the main checkout (on `kata/<run>`): `git merge --no-ff -m "<what this batch adds>" <combine-branch>`, or the single branch from step 3, or the only task branch when the batch had one. Exactly one merge commit per batch. Run the full test suite on `kata/<run>`; fix failures with a new commit on `kata/<run>`.

The shape tells you whether the collapse went right: a task branch never has a merge commit of its own, each step-2 branch has the group's task branches as its members, and the integration branch has one merge commit per batch.

**Review what the collapse changes, before step 5 removes the branches.** A clean merge of reviewed branches adds no new code. Everything else does, and gets a `reviewer` before the next merge uses it: before the combine branch (step 3), before the merge into `kata/<run>` (step 4), and before the next batch.
- a merge with conflicts: `git show --remerge-diff <merge-commit>` shows how each conflict was resolved; the brief has the text of both issues;
- a fix commit on a merge branch, on the combine branch or on `kata/<run>`: `git show <sha>`, with the failure it fixes;
- a group whose members change the same files: `git diff kata/<run>...<merge-branch>`, with the text of each member's issue, to check how the changes interact.

A merge subagent never reviews its own resolution: spawn the reviewers after its level ends. On `incorrect`, fix on the same branch and review the fix; keep the branch until this review passes. Comment the result on every issue whose change it touches.

5. **Clean up.** For every merged task and merge branch: `git worktree remove <path>`, then `git branch -d <branch>`. Use `-d`, never `-D`: `-d` refuses to delete a branch that is not merged into `kata/<run>`, which tells you that something was not collapsed.

Resolving conflicts: keep the intent of both sides. Read both issues (`kata show`) and both diffs first. Never take one side wholesale (`-X ours`, `-X theirs`, `git checkout --ours/--theirs`) unless the other side's change is fully contained in it. If you cannot tell how the two changes combine, give the conflict to a `task` subagent with both issues' text pasted and both diffs as context, or ask the user. Never edit or rewrite the task branches themselves to avoid a conflict.

## Final report

When nothing workable is left and every finished task branch is in `kata/<run>`:
1. Audit the closes of this run. List them with `kata audit closes --actor <actor> --reason done --since <run start> --json`, and skip the automatic session parents (loop step 2). For each other close, the row's `evidence_types` must include `commit` and `test`, and its `message` must name the reviewed SHA that the review comment on that issue records; that SHA must be reachable from `kata/<run>` (`git merge-base --is-ancestor <sha> kata/<run>`). Evidence values are not readable from `kata show`, so compare the close message from the audit rows. Reopen each close that fails (`kata reopen <ref> --comment "<why>" --agent`), take it through the review gate, and collapse again.
2. Report what you closed, with a review ledger: for each issue, the reviewed SHA, the verdict and its confidence, and each finding as fixed, deferred (with its follow-up issue) or refuted.
3. List every issue still open in the queue with its ref, its title, its task branch if it has one, and the exact question a human must answer to unblock it. For a parent, the question is the child it is waiting on. Every open issue must have an actionable question in this list.
4. Show the integration branch: its name, the base it started from, `git log --oneline --first-parent <base>..kata/<run>`, `git diff --stat <base>...kata/<run>`, and the test result on `kata/<run>`.
5. Ask the user what to do with `kata/<run>` (use the `ask` tool) and wait for the answer. Offer at least: merge it into `<base>`; squash it into one commit on `<base>` (the SHAs recorded on issues then exist only on `kata/<run>`, so keep that branch or the evidence is lost); push it and open a PR; keep it as is; delete it (`git branch -D`; the work and the recorded SHAs are lost unless merged elsewhere). Do nothing to `kata/<run>` or `<base>` until the user answers, then do exactly what they chose.
