---
name: kata
description: Working with Kata issues in omp - what the plugin does with a subagent's issue, writing worker and no-issue briefs, reading an issue's hand-back state, asking a human, reviewing before close, and planning issues a run can execute (cutting, bodies, --blocked-by, parents, labels, file overlap). Use when planning, delegating or reviewing a Kata issue, or when working a ready queue with /kata-run.
metadata:
  type: Skill
  status: stable
  generated: { by: omp/claude-opus-5-5, at: "2026-12-09T04:22:41Z" }
---

# Kata issues in omp

This is how a lead works with Kata issues in omp through this plugin. The Kata contract in your system prompt
already covers search-before-create, claiming and closing; this guide does not restate it.

## What the plugin does

- **The contract is only in your prompt.** Subagents get a binding, not the contract, so each brief carries the
  rules its subagent must follow.
- **One ref binds.** A brief that names one qualified ref `<project>#<short_id>` of a registered project binds its
  subagent to that issue: the plugin gives it the issue, a teammate of your actor, and its comment and close
  commands. A second issue's ref refuses the spawn unless the brief marks the one to work as `task: <ref>`; the
  other refs are then context only, which the subagent is told to read and not claim, edit or close. An unmarked
  ref Kata has no issue for is read as text.
- **"leave the Kata issue open" is a quiet hand back.** A bound subagent whose brief contains that sentence leaves
  its issue open. When it completes, its teammate goes back to you, its report is posted only if it left no comment
  of its own, and the plugin adds no label and writes no attention.
- **A failure or abort is a loud hand back.** The plugin posts the report and an exit note, labels the issue
  `needs-review`, notifies your inbox, and sets `work.attention` to `needs-human` with the hand-back sentence
  `Subagent <name> <outcome> without closing its issue; review its report and verification.` as
  `work.attention_msg`. A question the worker set there itself is kept. On a Kata whose CLI and daemon have
  `kata notify --no-replace` (after 0.24.0), the inbox notice is skipped when you already hold someone else's
  request on that issue; the label and attention still mark the hand back.
- **`Work no Kata issue.` on a line of its own makes a subagent untracked**, whatever refs its brief pastes: no
  binding, no refusal, nothing recorded on any issue, and the subagent may not create, claim, close, comment on or
  edit Kata issues. Inside a sentence, a `>` quote or a code fence it does not count. Never put that line in the
  shared `context` of a `task` call that also spawns workers.

## Delegating an issue

A worker brief works exactly one issue, named by its own ref. To cite another issue (a sibling, the parent, a
blocker) by ref, write the worked one as `task: <ref>`; otherwise describe it in words. Repeating the one ref in
commands is fine. Do not claim the issue first and do not tell the worker to claim it. Keep a delegated issue out
of omp's `todo`. The brief contains the sentence "leave the Kata issue open" and tells the worker to:
- follow the issue's body AND comments;
- never edit the body or its Acceptance, but comment instead, because the review checks against the brief you wrote;
- when the work is done and verified, comment what it changed and how it verified it, then as its last command run
  `kata meta set <ref> work.review_sha <full SHA of its branch tip> --agent`;
- or, if a human must decide, ask (Asking a human), commit any partial work, and stop.

A brief for a subagent that works no issue (reviewer, merge, scout, investigation) starts with this line of its own:

    Work no Kata issue.

It may then paste issue bodies, comments and `kata show` output verbatim, refs included.

Never cite issue refs in deliverables (code, tests, docs, file or directory names, branch names, commit and merge
messages), and tell subagents not to: describe the change in words, and record commit SHAs and doc paths on the
issue instead.

## Reading an issue's state

- `work.branch`: the branch that holds the issue's work.
- `work.review_sha`: the branch tip the worker asks to have reviewed. Finished work only while it is still that
  branch's tip.
- `work.attention` `needs-human` or `stuck` with a question in `work.attention_msg`: a hand-off to a human. Leave
  it until the human answers.
- `needs-review` with the hand-back sentence in `work.attention_msg`: a worker failed or was aborted. To resume,
  set `work.attention` to `ok` and remove the label (`kata label rm <ref> needs-review --agent`), each as a bash call
  of its own, read its comments, and continue on its branch.
- `work.branch` set, no `work.review_sha` and no attention: unfinished work handed back quietly, or an ended
  session. Continue on that branch.
- An issue the worker closed itself broke its brief: reopen it (`kata reopen <ref> --comment "<why>" --agent`) and
  review it.

## Asking a human

Set `work.attention` to `needs-human` (or `stuck`) and `work.attention_msg` to one concrete question a human can
answer without the transcript. Name the options when there are any, for example: "Keep the 5 s FIFO grace or make
it configurable? The tests pass with both." Comment the context and what you tried. A bare status such as
"blocked" or "needs review" is not a question. If a worker's report shows a human must decide but it left no
question, set `work.attention_msg` to that question yourself.

## Reviewing before close

Never close an issue on your own verification or on a worker's report.
- **An independent reviewer.** Spawn a `reviewer` that did not do the work. Its brief has the exact patch and the
  SHA under review; the issue's body and the comments that add requirements (planning notes, a human's answers),
  marked as the author's stated intent; and not the worker's report. Read the issue again first: if its body or
  Acceptance changed during the work, restore it or brief against the copy you pasted.
- **Findings beyond bugs.** The reviewer also reports: an Acceptance item the diff does not meet; an edit the body
  does not ask for, or one in what "Not in scope" gives to another change; a name, signature or value that differs
  from the body; a test deleted, skipped or loosened, or an expected value changed without the body asking for it;
  a test that cannot fail, or that mocks the code it claims to test; an error caught and dropped.
- **You run the acceptance.** The reviewer only reads. Run the Acceptance command and the tests of the changed code
  at the reviewed SHA yourself. For a change in behavior, run it on the base too: it must fail there. A check that
  passes before and after proves nothing; treat that as a finding.
- **Refute, never drop.** A finding you think is wrong is refuted in the review comment with evidence (a file and
  line, or a command and its output).

# Planning kata issues for a run

`/kata-run` executes a plan: it gives every ready issue its own task branch, worktree and subagent, then merges the
finished branches back in groups. The user's words after it name the plan (`/kata-run the billing-hardening plan`)
or nothing, for the whole ready queue. This part is about writing the plan so that run goes well.

## What the run does with each issue

- One issue becomes one task branch, one worktree, and one subagent.
- The subagent sees the issue's body and comments, and a short brief. It does not see your conversation, the
  plan, or its siblings' issues.
- Issues that are ready at the same time run in parallel. Their branches are merged afterwards; every file two
  of them changed is a possible conflict.
- An issue becomes ready when nothing open blocks it. A parent does not block its children, and children do not
  block their parent: the run works a parent last, after its children are closed.

## Cut the work

- **One issue, one change that can be verified alone.** If it cannot be built and tested on its own branch from
  the integration branch, it is not one issue: merge it with what it needs, or order it (below).
- **Size for one subagent.** Split an issue that needs several unrelated designs. Do not split one change into
  issues that edit the same lines.
- **Decide before you create.** A choice only the user can make is a question for the user now, not an issue.
  An issue that starts with an open decision ends as a hand-off to a human, and everything it blocks waits.
- **Title the change, not the area.** "Cap retry backoff at 30 s", not "Retry work". The run names the task
  branch from it.

## Write the body

The body is the subagent's whole specification. Write, in this order:

1. **Goal**: what must be true afterwards, in one or two sentences, and why.
2. **Where**: files, symbols and commands you already know. Leave out what you did not check.
3. **Change**: the steps or the interface, as exact as you know them. Names, signatures and values that another
   issue depends on are fixed here, word for word the same in both bodies.
4. **Not in scope**: what a neighbouring issue does, described in words, so the subagent leaves it alone.
5. **Acceptance**: the command to run and what it must show. One the subagent can run in its worktree. Write it as
   separate items: the reviewer reports each item the diff does not meet. For a change in behavior, name a check
   that fails on the integration branch today and passes afterwards, and list the behavior that must not change.

A body that names the exact change (files, symbols, values) and needs no design can go to the cheap `sonic`
subagent. Anything else goes to `task`. Say in the body when investigation is expected.

## Order and group

- **`--blocked-by <ref>` orders.** Use it whenever an issue needs another issue's change in its tree: the run
  starts the blocked issue only after the first one is merged into the integration branch.
- **`--parent <ref>` groups, and nothing more.** Put issues of one goal under one parent. The run merges
  siblings of a parent together, so their conflicts are resolved by one agent that sees all of them.
- **The parent's body is the integration check**: the goal as a whole, and the acceptance command that proves
  the children work together. No implementation work that a child should have had.
- **Label the plan** (`--label <plan-label>` on every issue) so `/kata-run the <plan-label> plan` runs this plan
  and nothing else in the project.
- Use `--idempotency-key` on every `kata create`, so a retried planning step does not create duplicates.
- Do not set `work.branch`: the run names the branches.

## File overlap

For every pair of issues that can be ready at the same time, ask whether they change the same file. If so,
pick one:

- **Same lines or the same function**: make them one issue.
- **One builds on the other**: `--blocked-by`.
- **Different parts of the file**: keep them parallel under the same parent, and in each body state which part
  it owns and what the other one adds (in words). If both need a new shared helper or type, one body owns it,
  with its name and signature written in both.

## Check the plan

- `kata ready --label <plan-label> --agent` lists the first wave. Every issue in it must be workable now, alone,
  from the current tree. If one is not, it is missing a `--blocked-by`.
- No issue in the plan is unreachable: each one is in the first wave or blocked only by issues in the plan.
- Read each body as if it were all you had. If you would have to ask something, the answer belongs in the body.
