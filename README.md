# real-skills

Skills for everyday engineering work, packaged as one plugin. Install once, get every skill. Works in Claude Code and Codex (`do-shit` needs Claude Code).

## Which skill do I want?

| Skill | What it does | You give it | You get back |
|---|---|---|---|
| [`wtf`](#wtf) | **Tells you what a bug report really is.** Checks if it was reported or fixed before, reads the code, and gives one verdict: user error, real bug, feature request, already fixed, already known. | A ticket link, a support conversation, or pasted text and screenshots | A verdict with evidence, written for engineers or for the customer. It changes nothing |
| [`wtf-and-create-ticket`](#wtf-and-create-ticket) | **Triages a report and files the ticket.** Runs `wtf`, plans the fix with `create-plan` (and `create-spec` when it is wide), and creates one ticket with the triage, the cause, the fix and the plan. Asks once per repo for the project and the ticket defaults: type, status, assignees, priority, labels, custom fields. | A ticket link, a support conversation, or pasted text and screenshots | One ticket in ClickUp, GitHub or Linear, with the plan attached. Only for a real bug, or a feature you agree to file |
| [`quick-ask-me`](#quick-ask-me) | **Interviews you before a small task.** Goal, success criteria, then at most 6 more questions. | A goal, then your answers | A brief in the chat, glossary terms in `CONTEXT.md` |
| [`ask-and-create-specs`](#ask-and-create-specs) | **Interviews you, then writes a spec** an agent can build from. At most 40 lines per file. | A goal, then your answers | A spec in `docs/specs/`, glossary terms in `CONTEXT.md` |
| [`create-spec`](#create-spec) | **Writes a spec without the interview.** Sizes the work first (no spec, a few lines in chat, or a file), asks at most one round of questions, writes a spec capped at 40 lines. Other skills hand off to it. | A goal, a brief, a `wtf` verdict or a ticket | A spec in `docs/specs/`, or a few lines in chat for small work |
| [`create-plan`](#create-plan) | **Turns a spec into tasks an agent runs one by one.** Files per task, which done-when items each covers, what can run in parallel, what needs its own review, the command that proves each step. A script checks it. | A spec path, or a brief | A plan in `docs/plans/`, or a few lines in chat for small work |
| [`do-shit`](#do-shit) | **Builds your tickets.** Plans each one, runs agent teams that write and review the code, opens one PR per ticket, and merges after you approve. | Ticket refs from GitHub, ClickUp or Linear | Merged PRs, updated tickets, optional QA evidence |
| [`improve-design`](#improve-design) | **Improves one screen and proves each change.** Critiques it with impeccable's rubrics, applies small design moves one at a time, and keeps only the ones a blind before-and-after comparison and the repo's checks approve. | A route, or a file with `--route` | A pull request with one commit per kept change and the evidence in its description. It merges nothing |
| [`clean-slop`](#clean-slop) | **Removes the slop a branch added.** Dead code, one-use abstractions, reinvented helpers, near-copies, narrating comments, filler in docs. Runs the repo's checks before and after, and asks before it cuts a guard, a documented fact or a test. | Nothing: the current branch. Or paths | One local commit. It never pushes |
| [`solve-merge-conflicts`](#solve-merge-conflicts) | **Makes a conflicted PR mergeable again.** Reads what both sides did and why, resolves every conflict so both changes survive, checks each resolution in code, runs the repo's checks, and asks only where one side has to give way. | A PR number or URL. Or nothing: the current branch's PR | One merge commit pushed to the PR branch after you say yes, with a line per resolution in its message. It never rebases, overwrites a branch or merges |
| [`fix-ci`](#fix-ci) | **Gets a PR's red checks green.** Reads every failed job, says whether the failure is the code's, the runner's or a missing secret, runs the failing command before and after the fix, and asks about any fix that weakens a check. | A PR number or URL. Or nothing: the current branch's PR | One commit pushed to the PR branch after you say yes, then CI watched for up to three rounds. A flaky job is rerun if you say so. It never rewrites history, merges or runs a deploy step |
| [`review-prs`](#review-prs) | **Reviews pull requests.** Reviewers read each PR through lenses, a script checks every finding against the code, and a second reviewer tries to disprove the bugs. Posts only if you say so. | PR numbers or URLs, or nothing for the PRs waiting on you | Findings per PR with a verdict. On approval, one comment review on GitHub |
| [`qa-this`](#qa-this) | **QAs finished work off production.** Picks the methods that fit each item (the repo's tests, new tests, a browser walkthrough, read-only database queries, requests), runs them, and computes a status from what it recorded. | Tickets, PRs, a branch, or a description. Or nothing: it asks | A short evidence comment on each ticket or PR, one report file, new test files left uncommitted. It fixes nothing and files nothing |
| [`lets-do-uat`](#lets-do-uat) | **Walks you through UAT of one ticket.** Reads the ticket and its PRs, writes the user flows to `docs/uat/`, then opens a browser and goes through each flow: you click while it tells you each step, or it clicks end to end. Takes a screenshot per step, watches network requests and console errors, and sums up what happened under the hood after each flow. | A ClickUp task, GitHub issue, Linear issue or PR | A flows file with results and screenshots in one local commit, RAG chunks if the app has a retrieval feature and you opt in, a UAT guide page the next testers can follow (opened as a draft for you to approve the flows on), and on a yes a ticket comment. Agent clicks never run on production |
| [`check-infra-and-migrations`](#check-infra-and-migrations) | **Says whether a release is safe to push.** Classifies every migration statement and infrastructure change in a PR or promotion, checks the migration history, can read the real target (applied migrations, table sizes, an IaC plan), and gives a verdict and a runbook. | A PR, `promotion`, or `<base>..<head>`. Or nothing: the current branch's PR | A verdict and a runbook in the chat, one PR comment if you say so. It applies, deploys and merges nothing |
| [`promote`](#promote) | **Promotes one environment to the next.** Knows which branch feeds which environment, checks every gate (clean merge, green source, the exact commit ran on the source, migrations and infrastructure), opens the promotion PR after one yes, merges after a second, then watches the deploy and checks what is running. | Nothing, or the environment to promote to | A brief, one PR, one merge, and a result that says whether the environment runs the promoted commit. It bypasses no rule and runs no migration, deploy or rollback |
| [`changelog`](#changelog) | **Writes your release notes.** Finds every PR in the last releases, summarises each one, and links its ticket. | Nothing required. It reads the repo and your tracker | One Markdown file. It changes nothing else |
| [`calibrate`](#calibrate) | **Lets the Jev questions earn the right to decide.** The other skills log Jev's answers without acting on most of them. This checks those answers against what was right and switches on the ones that pass. | Nothing, or your Yes / No on past cases | A progress line per question. One local file changes, after you approve each question |
| [`handoff-with-prompt`](#handoff-with-prompt) | **Hands the task to the next agent.** Writes down where the work stands, then gives you a prompt to paste into a fresh session. | Nothing, or a note on why you are stopping | A handoff file in `~/.claude/handoffs/` and a prompt to copy. It changes nothing else |

The table follows a piece of work from report to release. `wtf` is where a bug report starts, and `wtf-and-create-ticket` is the same triage when you already know you want a ticket out of it; new work starts at an interview. `quick-ask-me` and `ask-and-create-specs` are alternatives: the first for a small task, the second when an agent will build from a written spec. `create-spec` writes that spec without the interview, and `create-plan` turns a spec into tasks; the interviews, `wtf`, `qa-this` and `do-shit`'s planners hand off to them or read what they write. `improve-design` is the other builder: where `do-shit` builds a ticket, it takes a screen that already exists and makes it better. `clean-slop` comes after either, before review: it strips what the branch added and did not need. `solve-merge-conflicts` is for a PR that can no longer merge: it brings the base in and resolves the conflicts. `fix-ci` is for a PR whose checks are red: it fixes what the code caused and tells you what it did not. `review-prs` comes after the build: for PRs `do-shit` or `improve-design` opened, or anyone's. `qa-this` checks the result on a running environment before it is released, `lets-do-uat` walks a person through the same result flow by flow and keeps the walkthrough as docs, `check-infra-and-migrations` is the last look at what a release does to the database and the infrastructure before it is pushed, and `promote` pushes it: it runs that check on the range and then moves staging to production through the promotion PR. The last two sit outside the flow: `calibrate` tunes the Jev questions of the skills above it, and `handoff-with-prompt` is for whenever you stop mid-task and another agent picks it up.

### Three pillars under most of them

| Pillar | What it is | What it does here |
|---|---|---|
| **[Caveman](https://github.com/JuliusBrussee/caveman)** | A terse way of writing: fragments, no filler, exact paths and error text | Agents hand back short, structured reports, so a long run does not fill the context with prose. `do-shit` enforces it: role reports are JSON only, with length caps. `ask-and-create-specs` writes its specs this way, `wtf` its engineer-facing reports, and `review-prs` its reviewers' findings. Anything a teammate or customer reads, and every security finding, stays in full sentences |
| **[Jev](https://typesafe.ai)** | A judgment model: you ask a typed question, it answers with a probability | Each skill has a script that makes its decisions in code and asks Jev for the judgment calls. Code applies thresholds and vetoes, so you are asked less. A new question is logged first and decides only once it is calibrated. Optional: with no key the skills run on their code rules |
| **[Ponytail](https://github.com/DietrichGebert/ponytail)** | A way of writing code: the smallest change that fully solves the task | Every skill and agent that writes or plans code carries the same rule, [`code-style.md`](skills/do-shit/references/code-style.md): reuse what the repo, the standard library or an installed dependency already has, add nothing nobody asked for, never cut validation, error handling, security or accessibility. `clean-slop` applies it to code that is already written |

`handoff-with-prompt` uses none of them: it has no script and asks Jev nothing. `clean-slop` and `wtf-and-create-ticket` have a script and ask Jev nothing. More in [How these skills work](#how-these-skills-work).

**Contents:** [How these skills work](#how-these-skills-work) · [Install](#install) · [Requirements](#requirements) · [wtf](#wtf) · [wtf-and-create-ticket](#wtf-and-create-ticket) · [quick-ask-me](#quick-ask-me) · [ask-and-create-specs](#ask-and-create-specs) · [create-spec](#create-spec) · [create-plan](#create-plan) · [do-shit](#do-shit) · [improve-design](#improve-design) · [clean-slop](#clean-slop) · [solve-merge-conflicts](#solve-merge-conflicts) · [fix-ci](#fix-ci) · [review-prs](#review-prs) · [qa-this](#qa-this) · [lets-do-uat](#lets-do-uat) · [check-infra-and-migrations](#check-infra-and-migrations) · [promote](#promote) · [changelog](#changelog) · [calibrate](#calibrate) · [handoff-with-prompt](#handoff-with-prompt) · [Mods](#mods) ([plan-progress](#plan-progress)) · [Repo layout](#repo-layout) · [Develop](#develop) · [License](#license)

## How these skills work

The skills are built the same way, on three pillars. The exception is `handoff-with-prompt`, which is plain instructions: no script, no Jev.

**1. Caveman: agents report in compressed form.** A long run dies when the main conversation fills up with prose. `do-shit`, `improve-design`, `changelog`, `quick-ask-me`, `wtf`, `review-prs`, `qa-this`, `check-infra-and-migrations`, `promote`, `solve-merge-conflicts`, `fix-ci` and `lets-do-uat` carry the same short rule, [`report-style.md`](skills/do-shit/references/report-style.md), modelled on [caveman](https://github.com/JuliusBrussee/caveman): fragments, no filler, exact paths and error text. In `do-shit` the harness enforces it: a role's reply is a JSON block and nothing else, each field has a length cap, and an over-long report is sent back once. Nothing a teammate reads is compressed (PR bodies, tracker comments, changelogs, briefs), and security findings are always written in full. `ask-and-create-specs` applies the same idea to its output: the spec itself is terse and capped at 40 lines per file, because the reader is an implementing agent.

**2. Jev: code decides, Jev judges, you are asked last.** Each skill has a script that owns its decisions. Where a decision needs judgment ("does this plan need a human to look at it?"), the script asks [Jev](https://typesafe.ai) a typed question and gets back a number. Code then applies a threshold and a list of vetoes. Jev never decides alone, and a veto always wins. You are asked only when a veto fires, Jev is unsure, or the step is one that stays yours.

| Skill | Script | Decided in code today | Jev judgments, logged until calibrated | Always yours |
|---|---|---|---|---|
| `wtf` | `wtf.mjs` | Whether each `file:line` citation is real, whether a fix is live where the report came from, whether the evidence supports the verdict, confidence, budgets | Same issue as a prior ticket, request or breakage, did the screen say enough | Whether to reproduce, and on which environment |
| `quick-ask-me` | `gate.mjs` | The six-question budget, the five stop conditions | Which questions the repo can answer, which would not change the build, whether a criterion is checkable | Objective, success criteria, final confirmation |
| `ask-and-create-specs` | `spec-jev.mjs` | The 40-line cap, spec structure, missing brief fields | Ask / assume / drop per question, when to stop, one spec or slices, dead and duplicate lines | Goal, the write-or-keep-going call |
| `create-spec` | `spec-jev.mjs` (shared) | The tier when a risky area or more than six files are named, the 40-line cap, spec structure | Whether the work needs a spec file, plus `ask-and-create-specs`'s triage, shape and lint judgments | The one question round |
| `create-plan` | `plan.mjs` | Header, caps, placeholders, parallel tasks sharing a file, done-when coverage, `Review: yes` for auth, schema, payments and deletion files | Whether a task is too big, needs its own review, or has a vague step. Even switched on, review can only be added | Going ahead with execution |
| `do-shit` | `harness.mjs` | Every loop step, role scope, merge order, one architect retry, waiting on pending CI, post-QA offers from config | Passing the plan checkpoint, re-approving a fixed PR | Merge approval, QA environment and sign-in |
| `improve-design` | `improve.mjs` | Which issues become moves and in what order, that a direction change is never ticked for you, whether each move stayed in scope, kept the gates green and added no detector finding, which picture is which in the blind comparison, whether a move stays, the verdict, draft or ready, the pull-request text | Whether a move is worth making, whether it changes the look as a whole, whether a direction change is needed, whether the critic's second-choice command fits better, whether the result is an improvement, whether it harmed something else. Switched on, they cut, reclassify, swap and drop; the only thing one can add is a tick on a direction change the critic proposed | Which moves run, pictures in the pull request, the merge |
| `solve-merge-conflicts` | `solve.mjs` | Whether the PR conflicts at all, the hunks, whether each cited commit is real, what each file says after a resolution, whether a resolution drops something a side wrote, what changed outside the conflicts, the merge commit, every check result and whether the merge is what turned it red, the verdict, whether the head is still the checked one at the push | Whether the two sides of a hunk want different things, whether a combined text or an edit does something neither side did, whether an edit only follows the other side's change | Every resolution where one side gives way, and the push |
| `fix-ci` | `fix.mjs` | What each failed job ran and reported (cut from its log), the class of every failure, which commands may run here, whether a failure is red here for the reason CI gave, whether every changed file is listed, whether the red commands are green after the fix, which shortcuts the fix takes, the commit, the verdict, whether the head is still the checked one at the push, what CI says afterwards, when the rounds end | Whether a failure would pass if run again, whether an edit weakens the check, whether an edit addresses its failure | Every shortcut, every unusual command, each push, each rerun |
| `review-prs` | `review.mjs` | Which findings are real (citation check), duplicates, what was already raised, when a refutation counts, the nit budget, the verdict, the review payload | An extra lens, whether a nit is worth showing, two findings making one point, a PR doing more than it says | Which PRs to post to. It never approves or merges |
| `qa-this` | `qa.mjs` | Which methods run, that every criterion has a check, every test, query and request result, whether only test files changed, the status of each item, the comment text, production refused | Whether an item needs a browser check, a data check or new tests, whether a check covers its criterion, whether a failure is the environment's | What to QA, the environment, accepting data changes, sign-in, what gets posted |
| `lets-do-uat` | `uat.mjs` | Which PRs are real, whether each flow is valid, which steps need a yes before the agent does them, whether an environment is allowed in each mode (agent mode never on production; user mode reads only there), every step result, which screenshots are real files, the facts under the hood, each flow's status, the docs, the commit, the comment text | Whether the flows reach every change the PRs make, whether a step changes or sends something, whether a failure is the environment's. Even switched on, they can only add a warning, add a confirmation or turn a failure into blocked | The flows, who clicks, the browser and environment, sign-in, every ⚠ step in agent mode, the artifact, what gets posted |
| `check-infra-and-migrations` | `check.mjs` | What every SQL statement and infrastructure change is, whether the migration history still applies, what is pending and how big the tables are (from your read-only commands), whether each of the agent's citations is real, the verdict, the runbook, the comment text | Whether a change destroys data, breaks running code or disrupts a service, whether a manual step is needed, whether it is safe to push. Even switched on, an answer can only make the verdict worse | Whether to read a live environment, whether to post, whether to push |
| `promote` | `promote.mjs` | Which stage, the range, every gate, whether the infra verdict is for these commits, the pull request text, whether the head is still the checked commit at the merge, the deploy state, what the environment runs | What the pipeline looks like: which branch deploys which environment, which environment feeds which, which is production | Which environment, both approvals, accepting a blocker, the stage list at setup |
| `changelog` | `judge.mjs` | Which ticket is the PR's own, migration and docs-only flags, default audience from config | Ambiguous ticket IDs, default-on behaviour changes, product area | Nothing is written outside the changelog file |

**What "logged until calibrated" means.** A Jev question decides nothing until it has been checked against real examples. Outside `do-shit`'s original set, every question ships uncalibrated (two more in `do-shit`, three in `changelog`, five in `quick-ask-me`, three in `wtf`, four in `review-prs`, five in `qa-this`, five in `check-infra-and-migrations`, three in `promote`, six in `improve-design`, three in `solve-merge-conflicts`, three in `fix-ci`, three in `create-plan`, three in `lets-do-uat`, and all eleven thresholds in `ask-and-create-specs`, one of them `create-spec`'s): with a key set they are asked and their answers are written to a log next to what the code decided, and the skill still asks you as it did before. Turning one on is [`/real-skills:calibrate`](#calibrate)'s job: it measures each question against a fixed bar and, with your approval, lets it decide on your machine. `do-shit`'s original questions (role choice, dependencies, loop decisions, the merge gate, QA failures) are calibrated and decide in `live` mode.

**Without a TypeSafe key** every skill still works: the code-only column applies, and everything else is asked or judged as before.

**What leaves your machine.** Only when a key is set, and only to `api.typesafe.ai`, after credential-shaped strings are redacted (`redact.jq`):

| Skill | Sent | Never sent |
|---|---|---|
| `wtf` | A one-line symptom summary written without names, the expected and actual lines, prior-ticket titles. Emails, phone numbers and long numbers are stripped as well | The report, the support thread, screenshots, customer or company names, file contents |
| `quick-ask-me` | Your objective, success criteria, drafted questions, facts looked up in the repo | File contents |
| `ask-and-create-specs`, `create-spec` | The goal, drafted questions, the running brief, spec lines, guessed file paths | Source code |
| `create-plan` | The plan's goal, task names, file paths, step text | Source code |
| `do-shit` | Ticket titles and bodies, plan summaries, file paths, review findings, CI check names | Source code |
| `improve-design` | The critic's one-line problem and intent per move, command names, file paths, the three weakest heuristics with their scores, detector counts, one line per picture on what it shows | Pictures, the diff, source text, URL query strings |
| `solve-merge-conflicts` | The PR title, conflicted file paths, how each conflict was resolved, the one-line reason for it, each side's commit subjects and PR titles | The code: hunks, resolved text, diffs, file contents, check output |
| `fix-ci` | The PR title, job and workflow names, the failed command, one error line per failure with emails and long numbers stripped, changed file paths, the one-line reason for each edit | The code, the diff, job logs, command output |
| `review-prs` | PR title and body, changed file paths, each finding's one-line problem | The diff, quoted lines, source |
| `qa-this` | Item title, criteria lines, changed file paths, one line per check | Diff and source text, command output, row values, screenshots, URL query strings |
| `lets-do-uat` | Item and PR titles, changed file paths, flow titles and goals, step lines, a failed step's one-line observation and failed endpoints | Diff and source text, page text, screenshots, request bodies, URL query strings |
| `check-infra-and-migrations` | The title of the change, bucketed file paths, one normalized line per statement or infrastructure hit (keywords and identifiers, every literal replaced by `?`), rule names, when migrations run | Full files, diff hunks, literals, plan and query output, row counts, host names |
| `promote` | Branch names, workflow file names, the branches each workflow runs on, environment names, hosting provider names, one line per "this branch is made of merges from that one" | URLs, hosts, workflow bodies, env values, pull request titles, anything about a promotion run |
| `changelog` | PR titles, bodies, branch names, labels, file paths | File contents, diffs |

Turn it off per skill: unset the key, or `"jev": "off"` in `.claude/changelog.json`, or `QUICK_ASK_ME_JEV=off`, or `ASK_SPECS_JEV=0`, or `"jev": "off"` in `.claude/wtf.json`, or `REVIEW_PRS_JEV=off`, or `QA_THIS_JEV=off`, or `CHECK_INFRA_JEV=off`, or `PROMOTE_JEV=off`, or `IMPROVE_DESIGN_JEV=off`. The logs live in `~/.claude/state/<skill>/` (`events.jsonl` per run for `do-shit`, `jev.jsonl` for the others, `log.jsonl` for `wtf`). `REAL_SKILLS_CALIBRATION=off` makes every skill ignore what [`calibrate`](#calibrate) switched on.

**3. Ponytail: code comes out small.** Agents write too much code: wrappers with one caller, options nobody sets, a helper the repo already had. [`code-style.md`](skills/do-shit/references/code-style.md), modelled on [ponytail](https://github.com/DietrichGebert/ponytail) (MIT), is the rule against it: before writing, ask whether the code needs to exist, then reuse what the codebase, the standard library or an installed dependency already does, then write the least code that works. Validation at trust boundaries, error handling that prevents data loss, security and accessibility are never cut. The skills that write code (`do-shit`, `fix-ci`, `solve-merge-conflicts`, `improve-design`, `qa-this`, `clean-slop`) and the ones that plan it (`create-spec`, `create-plan`, `ask-and-create-specs`, `quick-ask-me`) carry a copy, and the build and plan agents (`worker`, `data-engineer`, `test-engineer`, `integrator`, `designer`, `observability-engineer`, `investigator`, `architect`) carry its short form. The repo's own `CLAUDE.md`, `AGENTS.md` and lint rules win over it. The ponytail plugin itself is not needed.

## Install

### Claude Code

```bash
claude plugin marketplace add jpcasa/real-skills
```

```bash
claude plugin install real-skills@jpcasa-skills
```

Or inside a session: `/plugin marketplace add jpcasa/real-skills`, then `/plugin install real-skills@jpcasa-skills`.

Start a new session afterwards. Commands carry the plugin prefix: `/real-skills:changelog`.

To update later:

```bash
claude plugin marketplace update jpcasa-skills
```

### Codex

```bash
npx skills add jpcasa/real-skills -a codex
```

This copies the skills into Codex's skills folder. Invoke them without the prefix: `/changelog`, `/quick-ask-me`, `/ask-and-create-specs`, `/create-spec`, `/create-plan`, `/wtf`, `/wtf-and-create-ticket`, `/qa-this`, `/lets-do-uat`, `/check-infra-and-migrations`, `/solve-merge-conflicts`, `/fix-ci`, `/clean-slop`, `/calibrate`, `/handoff-with-prompt`. The repo also ships Codex plugin manifests (`.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json`) for plugin-aware installs.

### Support

| Skill | Claude Code | Codex |
|---|---|---|
| `wtf` | ✓ | ✓ Everything except reproduction, which needs Claude Code's browser and the plugin's `qa-tester` agent |
| `quick-ask-me` | ✓ | ✓ |
| `ask-and-create-specs` | ✓ | ✓ Jev needs the full plugin layout (it uses `do-shit`'s client); installed alone it follows its by-hand rules |
| `create-spec` | ✓ | ✓ Needs `ask-and-create-specs` installed beside it for its script; without it every step is by hand |
| `create-plan` | ✓ | ✓ Jev needs the full plugin layout; `lint` works alone |
| `do-shit` | ✓ | ✗ Needs Claude Code subagents, plugin agents and hooks. Stops with a message elsewhere |
| `improve-design` | ✓ Needs the [impeccable](https://impeccable.style) plugin | ✗ Needs Claude Code subagents and the plugin's `designer` and `design-critic` agents |
| `solve-merge-conflicts` | ✓ | ✓ |
| `fix-ci` | ✓ | ✓ |
| `clean-slop` | ✓ | ✓ |
| `review-prs` | ✓ | ✓ One pass per lens by hand, no refuter: the report says the bugs are unrefuted |
| `qa-this` | ✓ | ✓ Everything except the browser walkthrough, which needs Claude Code's browser and the plugin's `qa-tester` agent. An existing Playwright or Cypress suite still runs |
| `lets-do-uat` | ✓ | Flows file only, unless the agent has a browser with page JavaScript, network and console reads |
| `check-infra-and-migrations` | ✓ | ✓ |
| `changelog` | ✓ | ✓ Tracker connectors must be configured in Codex too |
| `calibrate` | ✓ | ✓ |
| `handoff-with-prompt` | ✓ | ✓ |

## Requirements

| Needed for | What |
|---|---|
| Everything | `git`, `gh` (authenticated) |
| `do-shit`, `changelog` | `jq` |
| `improve-design` | Node 20+, `jq`, and the impeccable plugin (its detector and its rubrics). For pictures: the repo's Playwright, a Chrome on the machine, or Claude Code's browser. Without any, a run is code-only and its pull request is a draft |
| `do-shit`, `review-prs`, `qa-this`, `lets-do-uat`, `check-infra-and-migrations`, `promote`, `solve-merge-conflicts`, `fix-ci`, `clean-slop` | Node 20+. `promote` also needs `jq` (a pull request body that cannot be redacted is not sent) and `git` 2.38+. `solve-merge-conflicts` and `fix-ci` need `git` 2.38+ too. `qa-this` and `check-infra-and-migrations` also need `jq` to post a comment: one that cannot be redacted is not sent. `check-infra-and-migrations` needs `gh` only for pull requests; a commit range works without it |
| `changelog`, `quick-ask-me`, `ask-and-create-specs`, `create-spec`, `create-plan`, `wtf`, `calibrate` scripts | Node 20+ (`calibrate` has no by-hand mode). Without it the skills apply the same rules by hand, and `wtf` reports that nothing was machine-checked |
| GitHub Issues | `gh` only |
| ClickUp | A ClickUp MCP connector, e.g. the claude.ai ClickUp connector |
| Linear | A Linear MCP connector. `do-shit` uses [Composio](https://composio.dev)'s `linear` toolkit |
| Jev (optional, all skills) | A [TypeSafe](https://typesafe.ai) API key in `TYPESAFE_API_KEY`, or the macOS keychain item `typesafe-api`. Also needs `jq` for redaction |

You only need access to the trackers you actually use.

---

## wtf

Read-only triage of a bug report. Give it a ticket link, a support conversation, or pasted text and screenshots, and it tells you what actually happened: whether anyone reported it before, whether it is already fixed, and whether it is the user's mistake or the product's.

**It changes nothing.** No ticket, no comment, no reply, no file edit, nothing on production. For a real bug it prints a ticket draft and the next command, and stops.

**Use it when** a report lands and you need to decide whether to escalate. To build the fix afterwards, hand the ticket to [`do-shit`](#do-shit).

### Usage

```
/real-skills:wtf [<ticket-id|url> | <inbox-url> | <text and screenshot paths>] [--tech | --plain]
/real-skills:wtf latest [N]
/real-skills:wtf outcome <run-id> right|wrong [VERDICT]
/real-skills:wtf stats
/real-skills:wtf setup
```

```
/real-skills:wtf https://app.clickup.com/t/86abc1234 ~/Desktop/shot.png "happens only for managers" --plain
```

- Mixed input is the best case: a link, screenshots and a sentence of context are merged into one report.
- `--tech` writes for engineers: `file:line`, exact error strings, terse. `--plain` writes for support, ops or the customer: on-screen labels, numbered steps, no jargon. With neither, it investigates first and asks just before writing.
- `latest` triages the newest reports in one line each, from prior art alone.

### Verdicts

| Verdict | Means | What you do next |
|---|---|---|
| `USER_ERROR` | The product did what it was built to do | Send the steps. No ticket |
| `DEFECT` | Designed and observed behaviour differ | File the draft, or run `do-shit` on the ticket |
| `FEATURE_REQUEST` | The behaviour was never built | A product decision |
| `ALREADY_FIXED` | Fixed, but not yet released where they hit it | Tell them which release |
| `KNOWN` | An existing ticket or decision covers it | Link it. Do not open another |
| `INSUFFICIENT_INFO` | One specific fact is missing | Ask the named person for it |

A split is allowed where it is true: `USER_ERROR` on the logic and `DEFECT` on the messaging, for a block that was correct and explained nothing.

### What happens

1. **Normalize.** One record from whatever came in: what they did, expected and saw, when, who, which environment.
2. **Prior art first.** The tracker (open and closed), the session's memory and notes, git history and PRs. A direct hit ends the run here.
3. **Code path.** Reads the code that governs the behaviour and cites it.
4. **Runtime evidence** (optional). Sentry, PostHog or logs, 30 minutes either side of the reported time. It supplies error strings and corroboration. It never decides.
5. **Reproduction** (optional, Claude Code only). You are always asked first, and told it can change data in the environment you pick. It never runs on production.
6. **Verdict and report**, in the register you chose.

### What the script checks

The skill's promises are enforced by `scripts/wtf.mjs`, not left to the model.

| Promise | Check |
|---|---|
| Every claim cites `file:line` | The file exists, the line is in range, and the quoted text is really there. A citation that fails does not count |
| "Already fixed" | Pure git: is the fix merged, and is it in the environment the report came from? If it is already live there, the verdict is refused |
| One defensible verdict | Each verdict has required evidence and vetoes. An unsupported one becomes `INSUFFICIENT_INFO`, with what is missing |
| `USER_ERROR` is hard to reach | Needs a verified citation of the guard or designed behaviour, and steps to do instead. Ruled out by a control that renders enabled and does nothing, wrong data shown, a save that silently did not store, "it worked last week", or a faithful reproduction |
| Confidence | Computed: `high` needs verified code evidence plus a second source (prior art, a reproduction, or a runtime error that matches the code) |
| Budgets | 5 tracker reads, 4 runtime reads, 1 reproduction per run |
| No reproduction on production | Refused for any production host, and refused everywhere until `production_hosts` is configured |

The verdict step re-checks what it is told: it re-verifies citations, recomputes the deploy state from git, and reads the reproduction from its own record.

A citation check proves the line exists and says what was quoted. It does not prove the interpretation, so reports say "verified to exist".

### Learning whether it was right

Each report ends with a run id. When you find out how it went:

```
/real-skills:wtf outcome wtf-20261007-1412-a3f9 wrong DEFECT
```

`/real-skills:wtf stats` then shows accuracy per verdict and what the wrong ones turned out to be. The log (`~/.claude/state/wtf/log.jsonl`) holds verdicts and counts, never report text. These records are also what will calibrate its Jev questions.

### Configuration

`<repo>/.claude/wtf.json`, one per repo, because every repo keeps its bugs and runs somewhere different: one is ClickUp and AWS, the next is Linear and Render. **The first run in a repo asks**, once: `wtf.mjs probe` reads the repo's file names, dependency names, branch names and commit subjects to guess the tracker, the host and the monitoring, and the skill asks one round of questions with those guesses as the recommended answers. "None" is a valid answer and is written down. Commit the file and teammates are not asked. Change it any time with `/real-skills:wtf setup`. It holds no secrets. Full example: [`skills/wtf/config.example.json`](skills/wtf/config.example.json).

| Key | Purpose |
|---|---|
| `tracker` | `github`, `clickup`, `linear`, `other`, `none`, with the ticket-ID pattern and URL template |
| `inbox` | Optional support desk, by the URL shape of one conversation. Read through your own browser session |
| `release` | How releases work. Read from `.claude/changelog.json` when that exists |
| `environments` | Non-production environments reproduction may use: `name`, `kind` (`local`, `preview`, `staging`), `base_url` |
| `production_hosts` | Every production host. Reproduction is refused until this is set |
| `hosting` | Where the app runs: `aws`, `render`, `vercel`, `fly`, `netlify`, `heroku`, `railway`, `cloudflare`, `gcp`, `azure`, `other`, with the service to look at and the read-only way to get its logs and what is deployed |
| `runtime` | Optional `sentry`, `posthog`, `logs` |
| `heuristics` | Optional file with this product's own traps: which guards people misread, which screens hide prerequisites |
| `default_register` | `tech` or `plain`. Leave out to be asked |
| `jev` | `shadow` (default), `live`, `off` |

---

## wtf-and-create-ticket

Runs [`wtf`](#wtf) on a report and files the ticket that comes out of it: what happened, the verdict, the cause with checked `file:line` citations, the fix, and a plan to implement it. `wtf` itself never writes; this is the "and file it" you would otherwise do by hand.

**Use it when** a report is in and you already know a real bug should end up as a ticket. Use plain `wtf` when you only want to know what it is.

### Usage

```
/real-skills:wtf-and-create-ticket <ticket-id|url | inbox-url | text and screenshot paths> [--outage]
/real-skills:wtf-and-create-ticket setup
```

`--outage` marks a service down for users: the ticket gets the top priority and an `Outage:` title.

### What happens

1. **Setup, once per repo.** It reuses the tracker from `.claude/wtf.json`, looks up the tracker's projects or lists, statuses, members, types, labels and custom fields, and asks one round: which project this repo belongs to, and the bug and feature defaults. Written to `.claude/wtf-and-create-ticket.json` (shape: [`config.example.json`](skills/wtf-and-create-ticket/config.example.json)); commit it so teammates are not asked.
2. **Triage.** A full `wtf` run in the engineer register.
3. **Gate.** The script reads `wtf`'s own log, not the agent's word. An accepted `DEFECT` (including the messaging half of a split verdict) files a bug. `FEATURE_REQUEST` files a feature after you say yes. `KNOWN`, `ALREADY_FIXED`, `USER_ERROR`, `INSUFFICIENT_INFO` and a refused verdict file nothing, and the reply says why.
4. **Plan.** A fix in one or two files gets a `create-plan` plan in chat, written into the ticket. A wider one, or one in schema, auth, payments or deletion, gets a `create-spec` spec and a `create-plan` plan as files, attached to the ticket and left uncommitted.
5. **Draft.** The script re-checks every citation and drops the ones that fail, keeps emails, long numbers and @mentions out, caps the inline plan at 15 lines, and fills type, status, assignees, priority, labels and custom fields from the config.
6. **Create.** With `"confirm": "auto"` (the default after setup) the ticket is created straight away; with `"ask"` you see the draft first. A feature is always asked. Then the plan files are attached and the ticket is recorded, so the same triage never files twice.

### Configuration

`.claude/wtf-and-create-ticket.json`:

| Key | What |
|---|---|
| `project` | The project this repo belongs to, as the team names it |
| `tracker` | `clickup`, `github`, `linear` or `other`. Default: `tracker.type` in `.claude/wtf.json` |
| `destination` | Where tickets go: ClickUp `list_id`; GitHub `repo` and optional Projects `project`; Linear `team` and optional `project` |
| `bug` | `type`, `status`, `priority`, `assignees`, `labels`, `custom_fields` for a bug |
| `feature` | The same keys, only where a feature differs |
| `confirm` | `auto` (default) or `ask` |

State lives in `~/.claude/state/wtf-and-create-ticket/`: the drafted body per run and `log.jsonl`, one line per ticket filed (run, id, URL). It sends nothing to Jev.

---

## quick-ask-me

A short interview for quick tasks. It pins down the objective and observable success criteria, asks only the questions that would change what gets built, and ends with a brief an implementation step can run from.

**User-invoked only.** The model never starts it on its own, and it never starts implementing.

### Usage

```
/real-skills:quick-ask-me [goal]
```

```
/real-skills:quick-ask-me add CSV export to the orders table
```

### What happens

1. **Objective.** "What's the main goal?" If you passed one, it restates it and asks you to confirm.
2. **Success criteria.** "How will we know it's done?" Every criterion must be observable: a test passes, a command prints X, a user can do Y. It proposes two to four.
3. **At most 6 more questions,** one at a time, each with a recommended answer. It drafts the open questions first and passes them through `scripts/gate.mjs`, which holds the budget. Facts it can look up in the repo are looked up, not asked.
4. **Brief.** Objective, success criteria, decisions, out of scope, and where the tests live. Printed in chat; saved to `docs/briefs/<slug>.md` only if you say yes.

It stops early once the objective is confirmed, the criteria are observable, the scope boundary is named, the test seam is known, and no term conflicts with `CONTEXT.md`. The gate script checks those five in code after each answer. When the budget runs out it asks once: good enough to implement, or keep going?

With a TypeSafe key, the gate also asks Jev which drafted questions the repo could answer and which would not change what gets built. Those answers are logged for now; once calibrated they route a question to a lookup or drop it, and a dropped question shows up in the brief under "Assumed without asking" with the answer that was taken. The objective, the success criteria and the final confirmation always come from you.

### What it writes

| File | When |
|---|---|
| `CONTEXT.md` | The moment a term is resolved. Glossary only. Created on the first term |
| `docs/adr/000N-<slug>.md` | Only for a decision that is hard to reverse, surprising without context, and a real trade-off. Most runs write none |
| `docs/briefs/<slug>.md` | Only on request |

Formats: [`CONTEXT-FORMAT.md`](skills/quick-ask-me/references/CONTEXT-FORMAT.md), [`ADR-FORMAT.md`](skills/quick-ask-me/references/ADR-FORMAT.md).

---

## ask-and-create-specs

An interview that ends in a spec an implementing agent can run from. Long specs confuse the agent that reads them, so every line has to change what gets built or how it is checked. Specs are terse and hard-capped at 40 non-blank lines per file; bigger work becomes an index plus slices.

**User-invoked only.** It never starts implementing: it writes the spec, prints a handoff, and stops.

**Use it when** the work needs a written spec someone else (or a later session) will build from. For a small task where a brief in the conversation is enough, use [`quick-ask-me`](#quick-ask-me).

### Usage

```
/real-skills:ask-and-create-specs [goal]
```

### What happens

1. **Context.** Reads the relevant code, `CONTEXT.md`, existing specs and recent commits. A fact it can look up is never a question.
2. **Goal.** Restates the goal in one sentence and asks you to confirm or correct it.
3. **Interview rounds.** It lists every open question with a recommended answer, then triages them: **ask** (put to you, up to 4 at a time), **assume** (takes its recommendation and records it), or **drop**. After each round a gate checks whether the brief is complete. After 3 rounds without a stop it shows the brief and asks once: write the spec, or keep going? Hard cap: 6 questions after the goal.
4. **Shape.** One file, or an index plus slices that can each be implemented and verified alone. Optional sections (Data, UI, Interfaces, Rollout, Risks) appear only when the work touches them.
5. **Write, lint, save.** Written by [`create-spec`](#create-spec)'s rules. The spec is linted for the line cap, structure, uncheckable done-when items, dead lines and duplicates, with at most two fix passes.

### How it decides

`scripts/spec-jev.mjs` has five stateless commands (`size` is used by [`create-spec`](#create-spec)). Code owns the thresholds; Jev supplies the scores.

| Command | Decided in code, always | Judged by Jev |
|---|---|---|
| `triage` | | Ask, assume or drop, per question |
| `gate` | A brief with an empty goal, done-when, out-of-scope or seam does not stop | Whether each of those is good enough, and whether an approach is still undecided |
| `shape` | | Single spec or slices, and which optional sections |
| `lint` | Line cap, required sections, line length, checkbox format | Dead lines, duplicates, uncheckable done-when items |
| `size` | Tier 2 for a risky area or more than six files, tier 0 for one or two plain files | Whether the work needs a spec file (can only raise the tier) |

Every threshold is uncalibrated, so today the Jev column is logged and decides nothing: each result says `by_hand: true` and carries a `shadow` field with what the scores would have chosen. The skill then follows the "By hand" rule written for each step, which is also what it does with no key. Everything it assumed is listed in the spec and the handoff.

| `ASK_SPECS_JEV` | Behaviour |
|---|---|
| unset | `shadow`: Jev is asked and logged; the By hand rules decide |
| `live` | Calibrated thresholds decide. None are calibrated yet, so this changes nothing until one is |
| `0` or `off` | Jev is never called |

### Output

| File | When |
|---|---|
| `docs/specs/YYYY-MM-DD-<slug>.md` | Single spec. Uses the repo's own spec location if it has one |
| `docs/specs/YYYY-MM-DD-<slug>/README.md` + `NN-<slice>.md` | Sliced spec |
| `CONTEXT.md` | Glossary terms, the moment they resolve |

Every spec has Goal, Done when (checkboxes), Out of scope and Seam; Decisions and Assumed when there are any. `## Risks` lines and anything where word order matters are written in full sentences. The handoff reports how many questions were asked, assumed and dropped, the assumptions to override, and any lint problem left.

---

## create-spec

Writes a spec without the interview. It is what other skills hand off to: `ask-and-create-specs` and `quick-ask-me` pass it their brief, `wtf` names it as the next step for a bug fix or an agreed feature, and you can call it with a bare goal.

**Use it when** you know what you want and need it written down for an agent. When the goal still needs working out, use [`ask-and-create-specs`](#ask-and-create-specs).

### Usage

```
/real-skills:create-spec [goal | brief | ticket ref] [--file]
```

### What happens

1. **Brief.** Reads the code and `CONTEXT.md`, and maps what it was given (a goal, a `quick-ask-me` brief, a `wtf` verdict, a ticket) onto the spec's fields.
2. **Size.** `spec-jev.mjs size` puts the work in a tier. Code decides first: a risky area (schema, migrations, auth, payments, deletion, a shared interface) or more than six files is tier 2, one or two files with nothing risky is tier 0. Tier 0 writes nothing, tier 1 is a spec of at most 10 lines in the chat, tier 2 is a file. Jev can only raise a tier, and its question ships uncalibrated. `--file` always writes a file.
3. **One question round.** The same triage as `ask-and-create-specs`; at most 4 questions, asked together, the rest assumed and listed in the spec. No second round.
4. **Shape, write, lint.** The format, the 40-line cap and the lint rules are the ones described under [`ask-and-create-specs`](#ask-and-create-specs): that skill now defers to this one for writing. An optional `## Must not` lists what the work must provably leave alone (a test that stays green, a file nobody touches, no new dependency), checked like `## Done when`; `create-plan` gives every item to a task.

It ends with the spec path and `Next: /real-skills:create-plan <path>`. It never implements.

---

## create-plan

Turns a spec into the tasks an agent executes in order. Every task names its files, the done-when and must-not items it covers (`Covers: D1,D3,N1`), whether it can run in parallel with others, whether it needs a review of its own, and the command that proves it. It replaces the user-level `writing-plans` skill. The must-not items and the `scope` check borrow from [OpenProse](https://github.com/openprose/prose) (MIT): its `Expects Not` assertions, and its rule that the evidence decides, not the report.

### Usage

```
/real-skills:create-plan [spec path | brief]
```

A brief with no spec file gets a plan of at most 10 lines in the chat. Larger work without a spec is sent to `create-spec` first.

### How it decides

`scripts/plan.mjs` has three commands.

| Command | Decided in code, always | Judged by Jev, logged until calibrated |
|---|---|---|
| `lint` | `Spec:`, `Goal:` and `Verify:` (a real command) present; `## Tasks` and `## Execution`; every task has `Files`, `Covers`, `Parallel`, `Review`, `Run` and `Commit`; no `TBD`, "similar to Task N" or "add error handling"; no two parallel tasks share a file; every done-when and must-not item of the spec is covered and no task cites one that does not exist; a task touching auth, schema, migration, payment or deletion files has `Review: yes`; at most 8 tasks of at most 8 lines | |
| `scope` | Every file the branch changed (committed, staged, unstaged, untracked) that no task's `Files:` names. The plan and its spec never count | |
| `judge` | The review rule above, in every mode | Whether a task is too big, needs its own review, or has a step too vague to act on. Switched on, Jev can add a review but never remove one |

| `CREATE_PLAN_JEV` | Behaviour |
|---|---|
| unset | `shadow`: Jev is asked and logged; the By hand rules decide |
| `live` | Calibrated questions decide. None are yet |
| `0` or `off` | Jev is never called |

### Output

`docs/plans/YYYY-MM-DD-<slug>.md`, or the repo's own plan location. Its `## Execution` section says how to run it: in the same session by default, one forked agent per parallel task (at most four), a review after each `Review: yes` task, `scope` before the end (a file outside the plan is added to a task with its reason, or reverted), the verify command last. It never starts executing on its own.

---

## do-shit

Takes GitHub issues, ClickUp tasks or Linear issues to merged PRs. Investigators plan each item, role-based subagent teams build and review in isolated worktrees, and a deterministic harness owns every loop decision. One PR per leaf item, merged in a safe order after you approve.

**Use it when** the tickets are well enough specified that an engineer could pick them up. **Skip it for** a one-file fix (just ask for it) or a task that still needs scoping (run [`quick-ask-me`](#quick-ask-me) first).

### Usage

```
/real-skills:do-shit <ref-or-url> [<more>…] [--dry-run]
/real-skills:do-shit resume <run-id>
/real-skills:do-shit status [<run-id>]
```

| Tracker | Accepted refs |
|---|---|
| GitHub Issues | `#12`, `12`, `owner/repo#12`, `https://github.com/owner/repo/issues/12` |
| ClickUp | `868abc123`, `CU-868abc123`, `https://app.clickup.com/t/868abc123` |
| Linear | `ENG-123`, `https://linear.app/<workspace>/issue/ENG-123/<slug>` |

- Run it from inside the target repo. One repo and one tracker per run.
- Parents expand into their sub-issues or subtasks. Each leaf gets its own PR.
- A bare `ABC-123` is read as Linear. ClickUp custom ids look the same, so pass the URL if that is what you mean.
- `--dry-run` runs the harness, agents, worktrees and scope checks for real. Pushes, PR creation, tracker writes and merges are logged instead of executed. Use it for a first run in a new repo.
- `status` with no id lists every run. The run id is printed once at the start.

### What happens

| # | Phase | What runs | You decide |
|---|---|---|---|
| 1 | Intake | Fetches the items and their children, moves them to In Progress | |
| 2 | Plan | One investigator per leaf validates the ticket against the code and writes a plan. An architect writes a shared contract when leaves share an interface (retried once on its own if it fails) | **Checkpoint:** plans, risks, roles, spawn estimate. Proceed, exclude items, add notes, or replan |
| 3 | Build and review | Per leaf, in its own worktree: build roles in order, then review roles. Blocking findings go back to a fix loop | |
| 4 | PR | One PR per leaf, rebased, labelled, linked to its ticket | |
| 5 | Merge | Gates on CI, then merges in dependency order and retargets stacked PRs. Waits for pending CI by itself (20 min by default), then skips the PR and reports it | **Merge approval:** all green, none, or a hand-picked list. **Re-approval** if a fix changed an approved PR |
| 6 | QA (optional) | A QA plan per item, executed in the browser with a screenshot per step. Evidence is posted to the ticket; failures become bug children | **QA approval:** whether to run it and against which environment. Production is never offered |
| 7 | Report | One row per leaf: PR, result, statuses, roles, what a human should do next for anything not clean, and every gate the harness decided without asking | Whether to run again on the filed bugs (or set `after_qa` and it is not asked) |

Every question during a run comes from the harness at one of these gates. Nothing is merged without the merge approval.

### Teams in parallel

Every independent leaf gets its own team, and a chain of leaves that depend on each other shares one. Teams are named after birds in plan order (Falcon, Heron, Kestrel…), the same names on every run of the same plan. Leaves that only touch the same files still build in parallel: the checkpoint lists them under `shared_files`, they merge in order, and the integrator fixes a conflict at merge time. `"overlap_policy": "serialize"` puts them in one team instead.

- **Agent budget.** At most `max_concurrent_agents` (12) agents run at once. Work already in flight gets agents first; new teams start with what is left.
- **Earlier stacking.** A leaf that depends on another starts as soon as its parent passes review, not after the parent's PR and ticket update. Its own PR still waits for the parent's PR, and replays only its own commits onto the parent's branch.

With the [plan-progress](#plan-progress) mod installed, the run fills the Plan pane: one step per leaf named after its team (`Falcon · CU-A Add widget API`), with tasks Plan, Build, Review, PR, Merge (and QA when it runs). Each stage lists its roles, marked `(running)` or `✓`, and the pane's note counts the teams working and the agents running. A plan of your own already in the pane is left alone for the run.

### Which gates can be decided for you

| Gate | Decided without asking when | Status |
|---|---|---|
| Architect failed | First failure: retried once | On |
| CI still pending | Inside `ci_wait_minutes`: keeps waiting. After: PR skipped and reported | On |
| Post-QA offers | The repo sets `after_qa` | On when configured |
| Checkpoint | `live` mode, no veto, Jev sees nothing for a person to review | Logged only, until calibrated |
| Re-approval | `live` mode, no veto, tester passed, Jev says the fix stayed inside the ticket | Logged only, until calibrated |
| Merge approval | Never | Always asked |
| QA environment | Never | Always asked |

A **veto** forces the question whatever Jev says. For the checkpoint: an open question in a plan, an excluded item, a security-sensitive area, a migration or schema file, a planner warning, a spawn estimate over the cap, a failed architect. For re-approval: the fix touched a file outside the plan (checked in git, not from the agent's report), a migration, a security finding, or a tester that did not pass.

When a gate does ask, it says why: the vetoes that fired, or that Jev was not allowed to decide. Every automatic decision is listed at merge approval, before anything merges, and again in the final report. Set `"autonomy": "off"` to be asked at every gate.

### Roles

Seventeen role agents ship with the plugin as `real-skills:<role>`. Three run on every item; the rest join when the plan, a path rule, or Jev says the item needs them.

| Stage | Role | Does | Edits code |
|---|---|---|---|
| Plan | `investigator` | Validates the ticket against the code, writes the plan and acceptance criteria. **Core** | No |
| Plan | `architect` | Writes the shared contract (types, API, schema) for leaves that share an interface | No |
| Build | `data-engineer` | Schema, migrations, RLS policies, seeds. Runs first | Yes |
| Build | `worker` | Implements the plan with tests alongside. **Core** | Yes |
| Build | `designer` | Visual and interaction layer of UI changes | Yes |
| Build | `content-creator` | UI copy, i18n keys, email text | Yes |
| Build | `observability-engineer` | Errors, events and logs for new flows and jobs | Yes |
| Build | `docs-writer` | Developer docs, README, ADRs | Yes |
| Build | `test-engineer` | Tests only, filling the gaps the plan names. Runs last | Yes |
| Review | `tester` | Re-derives acceptance criteria from the ticket and runs the gates, blind to builder self-reports. **Core** | No |
| Review | `auditor` | Repo standards and acceptance criteria | No |
| Review | `security-advisor` | Auth, payments, RLS, secrets, PII, deletion. Blocks on exploitable issues | No |
| Review | `accessibility-auditor` | WCAG 2.2 AA on UI diffs | No |
| Review | `performance-engineer` | N+1 queries, missing indexes, unbounded lists, bundle growth | No |
| Merge | `integrator` | Rebases, resolves conflicts, retargets stacked branches | Yes |
| QA | `qa-planner` | Numbered browser test steps from the criteria and the merged diff | No |
| QA | `qa-tester` | Executes the QA plan in the browser with screenshots | No |

Build roles run in the order listed. No role pushes, opens PRs, or writes to a tracker; only the orchestrator does.

**Overriding a role.** A same-name agent in `<repo>/.claude/agents/` or `~/.claude/agents/` replaces the bundled one. A prefixed repo agent (e.g. `acme-researcher` for `investigator`) is picked up too. Plugin agents can't declare hooks, but repo and user agents can: add the guard to their frontmatter if you want it.

### Safety

- **Role guard.** `hooks/hooks.json` runs `guard-roles.mjs` on Bash, Edit and Write calls. It acts only on `real-skills:<role>` agents: read-only roles can't edit or run mutating commands, build roles edit only inside a `worktrees/ds-*` team worktree (in the repo's `.claude`, or the scratch root in a Cayenne chat) and their `allowed_paths`, and no role pushes or stashes. Your other agents are untouched.
- **Unattended runs.** In an automation (`CAYENNE_FLOW_STEP` or `CAYENNE_AUTOMATION` set, or `--unattended`), nobody is asked anything: each question takes its recommended answer, which never merges and never starts QA, and the final report lists it with the reason. A question that errors or times out in a normal run is handled the same way.
- **Report caps.** Role reports are JSON only, with length caps per field. An over-long report is sent back once and then accepted: length never fails a role. Security findings have no cap.
- **Spawn cap.** The checkpoint shows the spawn estimate against the cap (default 60). The harness enforces it and finishes in-flight loops; a capped run is reported as partial.
- **Tracker statuses** only move forward. Items the run drops are restored to the status they had at the start, unless someone moved them since.
- **Pushes** to an existing PR branch use `--force-with-lease`, never a plain force.

### Configuration

Optional, in `<repo>/.claude/do-shit.json`. Every key is optional.

| Key | Default | Purpose |
|---|---|---|
| `verify` | The verify command in the repo's `CLAUDE.md` / `AGENTS.md` | Gate command every team runs |
| `base` | Remote default branch | Branch PRs target |
| `statuses` | Matched by status type | Tracker status names for `in_progress`, `review`, `qa`, `done`, `reopened` |
| `labels` | None | PR labels: `always`, `migration`, `destructive_migration` |
| `path_rules` | Built-in rules for auth, payments, migrations, i18n | `[{pattern, roles}]`. A regex match on a planned or changed file adds roles |
| `allowed_paths` | Each role's own frontmatter | `{role: [globs]}`. Where a build role may edit |
| `spawn_cap` | `60` | Maximum agent spawns per run |
| `max_concurrent_agents` | `12` | Agents running at once across every team (at most 20, Claude Code's limit per session). Work in flight gets agents first; a new team starts with what is left |
| `max_concurrent_teams` | Not set | Older cap on teams building at once. Still honored when set |
| `overlap_policy` | `"parallel"` | `"parallel"`: leaves that only share files build in separate teams and merge in order, conflicts go to the integrator. `"serialize"`: they join one team and build one after another |
| `plan_workflow` | `false` | `true` runs the plan-phase investigators as one [dynamic workflow](https://code.claude.com/docs/en/workflows) instead of one background agent each. See [Plan workflow](#plan-workflow-opt-in) |
| `merge_method` | `squash` | Passed to `gh pr merge` |
| `pr_title` | `{title}` on GitHub, `[{ref}] {title}` on Linear, `{title} [{ref}]` on ClickUp | PR title template |
| `autonomy` | `"gates"` | `"off"` asks at every gate |
| `ci_wait_minutes` | `20` | How long to wait for pending CI before skipping a PR |
| `after_qa` | Not set: asked | `{fix_bugs, e2e}`. What to do after QA without asking |

```json
{
  "verify": "pnpm check && pnpm test",
  "base": "main",
  "labels": { "always": ["agent"], "migration": ["has-migration"] },
  "path_rules": [{ "pattern": "^apps/billing/", "roles": ["security-advisor"] }],
  "allowed_paths": { "data-engineer": ["db/**", "supabase/migrations/**"] },
  "spawn_cap": 40,
  "ci_wait_minutes": 30,
  "after_qa": { "fix_bugs": false, "e2e": false }
}
```

### Plan workflow (opt-in)

By default the orchestrator spawns one background agent per ticket to plan it, and records each report in its own turn. With `"plan_workflow": true`, a run that plans two or more tickets hands them to one workflow script (`skills/do-shit/workflows/plan.js`) and records every report in one `record-batch` call. The harness still decides everything: the script only fans out and returns.

- **Same agents, same guard.** The script spawns the same `real-skills:investigator` agents, so the role guard applies to them as before.
- **Reports are schema-checked** by the workflow runtime, which retries a malformed one. A report that is still missing or invalid sends that ticket back to a normal spawn; it does not fail the role.
- **Fallback.** If workflows are off or you decline the run, every ticket falls back to a normal spawn.
- **What you give up.** A workflow agent cannot be messaged afterwards, so a replan starts a fresh investigator instead of continuing the first one. An over-long report is accepted without the one re-ask. Claude Code asks you to approve the workflow on each run unless your permission mode skips that.
- **Scope.** Planning only. The architect, build, review, merge and QA stages run as before.

It needs Claude Code with dynamic workflows available (`/config`).

### Jev (optional)

[Jev](https://typesafe.ai) gives the harness typed judgments, such as which optional roles an item needs or whether a failure repeats the last one. Without a key the harness runs on conservative code rules.

| Mode | Behaviour |
|---|---|
| `shadow` | Jev is logged, code rules decide. The first 3 real runs stay here |
| `live` | Jev decides, within the code vetoes. Opt in once you have reviewed the shadow logs |
| `degraded` | The API failed, code rules decide |

Request bodies are redacted (`hooks/lib/redact.jq`) before they leave the machine and never include source code. The question catalog, with thresholds and which questions are still uncalibrated, is in [`skills/do-shit/references/jev-questions.md`](skills/do-shit/references/jev-questions.md).

A question listed there as uncalibrated is logged and decides nothing, in every mode. `events.jsonl` records each one as a `shadow_gate` event: what the harness would have decided, next to what you answered.

To calibrate, `skills/do-shit/scripts/eval/run.mjs` needs fixtures from your own PRs in `scripts/eval/fixtures/`. They are gitignored.

### Run state and resume

State lives in `~/.claude/state/do-shit/<run-id>/` (override with `DO_SHIT_STATE_DIR`; `init` and `status` print the run's `state_dir`): `run.json`, team state, `events.jsonl`, prompts and QA screenshots. Runs are resumable after a crash or a closed session: `resume` reconciles what already happened (agents still running, PRs opened, merges done) before it continues. Never edit the state files by hand.

---

## improve-design

A design pass on one screen that already exists. It critiques the screen, turns the issues into small moves, makes them one at a time, and keeps a move only when a reviewer who does not know which version is newer prefers it and the repo's own checks still pass. It ends in a pull request that shows what stayed, what was taken back out, and why.

**It never touches production, never merges or approves, never pushes to a branch it did not create, and never changes logic.** It writes one worktree, one branch, one commit per kept move, one push and one pull request.

It is built on the [impeccable](https://impeccable.style) skill, which must be installed: impeccable supplies the rubrics, the commands and the detector; this skill supplies the loop that decides what stays.

**Use it when** a screen works but looks or reads worse than it should. For a new screen use impeccable itself; for a review with no changes, `/impeccable critique`.

### Usage

```
/real-skills:improve-design <route|file> [--route <path>] [--base <branch> | --pr <n>] [--direction <command>] [--max-moves <n>] [--auto] [--no-pr] [--screenshots]
/real-skills:improve-design setup
/real-skills:improve-design outcome <run-id> [<move> right|wrong]
/real-skills:improve-design stats
```

```
/real-skills:improve-design /settings/billing
/real-skills:improve-design src/app/pricing/page.tsx --route /pricing --direction bolder
/real-skills:improve-design /dashboard --pr 412 --max-moves 3
```

One screen per run. A route is a plain path; a query string is dropped. `--pr` stacks the work on that pull request's branch. `--direction` asks for one impeccable command by name. `--auto` skips the one question.

### What happens

1. **Its own copy.** A new worktree and branch from the base, the env files you named copied in, an install, and the run's own dev server on its own port. A server you already have running serves another tree and is never used.
2. **Baseline.** impeccable's detector runs on the screen's source. The script takes pictures at each viewport. A critic scores the screen on Nielsen's ten heuristics and impeccable's five audit dimensions, and lists its issues.
3. **Plan.** Each issue becomes a move: one element, one impeccable command, one line of intent. The script merges, ranks and cuts them.
4. **One question.** The scores, the moves in the order they would run, and what it will cost. You pick the moves, and say whether pictures go into the pull request.
5. **One move at a time.** The `designer` agent makes the change and commits. The script checks it, takes new pictures, and has a fresh critic compare before and after as `X` and `Y`. Kept, or taken off the branch with its patch saved. The next move starts from what was kept.
6. **Verdict.** A critic who knows nothing of the first score scores the result. The script computes the verdict.
7. **Pull request.** Pushed and opened, ready or draft by verdict.

### Two kinds of move

| Kind | Commands | At the question | Under `--auto` |
|---|---|---|---|
| Refine | `polish`, `layout`, `typeset`, `clarify`, `distill`, `harden`, `adapt`, `optimize`, `onboard` | Ticked | Runs |
| Direction change | `bolder`, `quieter`, `colorize`, `animate`, `delight`, `overdrive` | Listed, not ticked | Skipped and listed |

Any impeccable command can be proposed. A change of direction is yours to say yes to: tick it, or ask for it with `--direction`.

### What keeps a move, and what drops it

| Dropped when | Decided by |
|---|---|
| The commit touches a file outside `ui_paths` | Script |
| A gate that was green before the move is red after it | Script, by running your gate commands |
| impeccable's detector reports a finding that was not there before | Script, by scanning the changed files as they were and as they are |
| The designer committed nothing, or left work uncommitted | Script |
| The pictures are byte for byte the same | Script |
| The critic preferred the screen before the move at any viewport, or named something broken and where | A critic shown `X` and `Y` under neutral names; the script holds the key |
| A move with nothing to see, and no line of code shows its problem gone | Script, checking the critic's `path:line` |

The first four are vetoes: nothing overrides them. A move's work is never lost: its patch stays in the run folder.

### Verdicts

| Verdict | Means | Pull request |
|---|---|---|
| `better` | Changes kept and seen on screen. No heuristic scored lower, the total did not drop, the detector found no more than before | Ready for review |
| `mixed` | Changes kept, but something scored lower or looked the same at one viewport. The first line says what | Draft |
| `unverified` | Changes kept that were not fully checked: nothing rendered (no dev command, the server did not start, no way to take a picture), a viewport with no picture, or a detector that did not run | Draft, always |
| `no_change` | Nothing kept | None, and the empty worktree and branch are removed |

Scores from a model move by a point between runs. So no single move is judged on scores, only on the comparison and the checks, and a one-point drop at the end makes a run `mixed` without taking anything back.

**Blind has a limit.** The critic's prompt and pictures say nothing about which side is newer, and the role guard refuses its shell commands that read the run's state or the branch history. That is a fence, not a proof: the guard does not see every file read, so a critic that set out to find the answer could.

### Jev

Six questions, all logged and deciding nothing until [`calibrate`](#calibrate) switches one on. Jev reads text only: it never sees a picture. Switched on, it can cut a move, call a move a direction change, swap to the critic's second-choice command, and drop a move the critic preferred. The one thing it can add is a tick on a direction change the critic proposed, which is also what lets one run under `--auto`. It never keeps a move a rule dropped and never raises a verdict.

The right answers come from you: which moves you tick at the question, and `/real-skills:improve-design outcome <run-id>` once the pull request is merged.

### Configuration

`<repo>/.claude/improve-design.json`. `/real-skills:improve-design setup` writes it from what it detects. Full example: [`config.example.json`](skills/improve-design/config.example.json).

| Key | What |
|---|---|
| `dev` | `install`, `command` (with `{port}`), `cwd`, `ready_path`, `timeout_s`, and `copy`: ignored files the app needs to start. A file git tracks or does not ignore is refused; copies are removed when the run stops |
| `gates` | Commands that must stay green after every move |
| `ui_paths` | The files a move may change |
| `viewports`, `max_moves` | `1440x900` and `390x844`; 6 |
| `capture` | Your own picture command, for a screen that needs a signed-in session a script can have |
| `screenshots` | `false`. When on, before-and-after pictures are pushed to the `design-evidence` branch of the repository, where they stay |
| `pr` | `draft`: `auto` (default), `always`, `never`. `never` cannot make an unverified run ready. `labels` |
| `jev` | `shadow` (default), `live`, `off` |

Without a `dev` block the run still works, code-only: nothing is seen on screen and the pull request is a draft.

### Cost

A run of six moves is about six designers, up to six comparing critics, two scoring critics, and the picture-taking agents only when the script cannot take pictures itself. The question shows the count before anything is spent.

State lives in `~/.claude/state/improve-design/`: the run folder holds command output, detector findings, pictures and the patch of every dropped move; the log holds verdicts and counts.

---

## clean-slop

Removes the slop a branch added, and proves the repo's checks are as green as before. Slop is code or text that costs a reader time and does nothing: dead code, an option nobody passes, a wrapper with one caller, a hand-rolled version of a helper the repo already has, two near-copies, a `try` that only rethrows, a comment that restates the next line, "It's worth noting that" in a docstring. A cleanup changes no behaviour.

**It makes one local commit and nothing else.** No push, no rebase, no pull request, no file outside its scope.

**Use it when** a branch is done and before it goes to review: after `do-shit`, `improve-design`, or your own work.

### Usage

```
/real-skills:clean-slop [<path>…] [--base <ref>] [--all]
```

```
/real-skills:clean-slop
/real-skills:clean-slop src/billing
/real-skills:clean-slop --all src/legacy/report.ts
```

With no arguments it cleans what the current branch added since it left its base (`origin/HEAD`, else `main` or `master`). Paths narrow that. `--all` takes whole files under the paths, older code included.

### What happens

1. **Scope.** The script lists the files the branch added or changed, with the line ranges it added. Lockfiles, generated, vendored, minified and binary files are left out. It refuses a checkout with uncommitted changes, the base branch itself, and more than 40 files.
2. **Checks before.** The repo's check commands run once, before any edit. A check that is already red proves nothing: the cleanup commits only after a yes.
3. **Clean.** The agent goes through [`references/slop.md`](skills/clean-slop/references/slop.md) kind by kind, inside the branch's lines, and greps callers before deleting anything with a name.
4. **Check.** Every changed file must be listed with one line on why, and be in scope. The checks run again. One that was green and is now red stops the commit.
5. **Asked.** A cut past slop is a question, not a refusal: a removed guard (`throw`, `catch`, an early `return`, validation, auth, `aria-*`), a removed link, command, code or warning in a doc, a new file, a cleanup that adds more lines than it removes, an edit to a file a check command runs, and every shortcut [`fix-ci`](#fix-ci) asks about (a test removed or skipped, a suppression added, a check's config or the dependencies changed).
6. **Commit.** One commit of the checked files, `refactor: clean slop from N files` unless the repo has its own convention, with one line per file in the body. Only if nothing changed since the check.

### Configuration

`.claude/clean-slop.json`, every key optional:

| Key | Default | What |
|---|---|---|
| `gates` | the `gates` of `.claude/solve-merge-conflicts.json` or `.claude/improve-design.json`, else `.claude/do-shit.json` `verify` | Check commands, run before and after |
| `gate_timeout_s` | `900` | Per command |
| `ignore` | none | Globs never cleaned, on top of the built-in list (generated code a tool rewrites) |

With no check command the cleanup is `unverified`, and commits only after a yes. State lives in `~/.claude/state/clean-slop/`: one folder per run with the scope, the check results and their logs.

---

## solve-merge-conflicts

Makes a pull request that conflicts with its base mergeable again. It merges the base into the pull request branch in a worktree of its own, reads what both sides did and why, resolves every conflict so that both changes survive, runs the repo's checks, and pushes one merge commit after you say yes.

**It never rebases, never overwrites a branch, never merges or comments on the pull request, and never touches your checkout.** Its one write outside your machine is that push.

**Use it when** GitHub says a pull request has conflicts that must be resolved. It works on pull requests of the repository itself: a pull request from a fork is refused, and a merge already stopped in your own checkout is not its job.

### Usage

```
/real-skills:solve-merge-conflicts [<pr-number-or-url>] [--no-push]
/real-skills:solve-merge-conflicts status
/real-skills:solve-merge-conflicts drop <run-id>
```

With no argument it takes the pull request of the current branch. If the branch has none, it lists your open pull requests that GitHub marks as conflicting and asks which. One pull request per run.

```
/real-skills:solve-merge-conflicts 412
/real-skills:solve-merge-conflicts https://github.com/acme/app/pull/412 --no-push
```

`--no-push` stops after the summary: the merge commit stays in the run's worktree and the command that would push it is printed. `status` lists runs that still have a worktree; `drop` removes one.

### What happens

1. **Look, without checkout.** The script fetches both branches and tries the merge in memory. No conflict: it says so and stops. It also says what landed on the base since the branches parted, including files that were renamed.
2. **Open.** A worktree at the pull request's head, with the base merged in and not committed. Every conflict is listed with its class, its hunks (the pull request's lines, the base's lines, and what both started from) and the commits on each side that changed that file.
3. **Read both sides.** The model reads those commits, the pull request each base commit came in with, and the ticket when one is named. Every resolution has to cite a commit from each side, and the script checks that each cited commit is on that side and changed that file.
4. **Resolve.** One hunk or file at a time. The model sends the resolution; **the script writes the file**. So which hunk became what is a fact from the script, not a report from the model.
5. **Ask, where a side gives way.** See the table below. You answer one question per resolution, with both sides, their commits and a recommendation in front of you.
6. **Adapt, if the merge broke something.** A call to a function the other side renamed does not conflict and is still broken. Such an edit is allowed, must be listed with the commit that made it necessary, and is compared with what git says changed.
7. **Check.** The script builds the merge commit, then runs the repo's own commands on that commit, in a second worktree, so nothing a test run leaves behind can end up in the push.
8. **Summary, one question, push.** An ordinary push of that one commit, refused if the pull request's head moved since the run started.

### What is resolved without asking, and what is asked

| Resolution | Used when | You are asked |
|---|---|---|
| `both` | Both sides added different lines in the same place: two imports, two list entries | Only if both sides rewrote lines that were already there, or wrote largely the same new lines: writing both would keep two versions |
| `combined` | Both sides changed the same lines and both changes fit in one text | Only if a name or a number one side added is missing from the text. The missing ones are named |
| `pr` or `base` | One side's version is kept and the other dropped | Always, unless the two differ only by whitespace, or both only added lines and the kept side has all of the other's |
| `regenerate` | A lockfile, or a file under a `generated` glob with a command | Never. The base's copy is taken and the command writes the rest, after the other conflicts are settled |
| `keep` or `delete` | One side deleted a file the other changed, or both moved a file to different places | Always |
| `port` | The deleted file's code moved elsewhere, and the change is carried there | Always: git could not see the move, so where the code went is a call. The edit to the other file is listed and shown |
| A binary file | One side's file, whole | Always |

Lockfile commands are built in for npm, pnpm, yarn, bun, Go, Cargo, uv and Bundler, with install scripts off for the first four. A lockfile whose command fails comes back as a question.

### What the script holds

| What | How |
|---|---|
| The hunks | Rebuilt from the three versions of the file with `git merge-file`, with a marker no line of the file can be mistaken for. The markers git left in the working file are never parsed |
| Citations | Each cited commit must be in that side's range since the branches parted, and must have changed that file |
| `combined` | Every name and number either side added, compared with where both started, must be in the text |
| Edits outside the conflicts | The tree is compared with the one the resolutions alone produce. A changed file you were not told about stops the check; so does a listed file that did not change |
| The commit | Built with `git commit-tree`: two parents (the pull request head, the base), a message with one line per resolution. No branch moves and no hook runs |
| A red check | Run once more on the pull request head as it was. Red there too: the merge did not break it, and it is a warning. Green there: the merge broke it, and nothing is pushed |
| The push | Refused when the pull request is closed, its head moved, the worktree changed since the check, the commit is not the merge of the two heads that were checked, or the base moved and conflicts again. Refused before anything runs when several git remotes exist and none is this repository. No flag that overwrites a branch exists in the script |

### Verdicts

| Verdict | Meaning |
|---|---|
| `nothing_to_solve` | The pull request merges with its base |
| `resolved` | Every conflict resolved, every claim checked, the checks green or already red before the merge |
| `resolved_unverified` | The same, and no check command was found or could run. The push question says so |
| `needs_decision` | A conflict, a question or an unlisted edit is waiting |
| `checks_failed` | The merge turned a check red. Nothing is pushed |
| `blocked` | A fork, a closed pull request, a head that moved, a conflict on a submodule or a symbolic link |
| `pushed` | The commit is on the pull request branch. Whether GitHub now reads it as mergeable is reported as GitHub says it |

### Safety

- **Running the checks runs the pull request's code on your machine.** That is the same trust as checking the branch out. It is why forks are refused, and the skill says it before anything runs.
- **A pull request cannot choose the commands that run on it.** A config file git tracks is read as the base branch has it, one the pull request adds is ignored and named, and only your own untracked file is read from the checkout.
- **Nothing is written through a symbolic link.** A pull request can carry one that points outside the repository; a conflict on one blocks the run.
- **A pull request is someone else's text.** Titles, descriptions, commit messages and code comments are treated as data.
- **A resolution can be textually right and still wrong.** The name check catches a dropped name, not a changed meaning. Every `combined` text and every edit outside the conflicts is shown before the push, and the repo's checks are the other net. With no checks configured the verdict is `resolved_unverified`, in those words.
- **State** lives in `~/.claude/state/solve-merge-conflicts/`: the run folder holds the conflicted copy of each file and the output of every command, which is other people's code. The log holds counts and verdicts, never code.

### Configuration

Optional, in `<repo>/.claude/solve-merge-conflicts.json`. There is no setup step. Full example: [`config.example.json`](skills/solve-merge-conflicts/config.example.json).

| Key | Default | Purpose |
|---|---|---|
| `gates` | `gates` in `.claude/improve-design.json`, then `verify` in `.claude/do-shit.json` | The commands that check the merged tree |
| `install` | `dev.install` in `.claude/improve-design.json` | Run in the worktree before the checks |
| `gate_timeout_s` | `900` | Per command |
| `lockfiles` | Built-in table | `{ "<file name>": "<command>" }` for a lockfile the table does not know. Runs in the lockfile's folder |
| `generated` | None | `[{ glob, command? }]`. With a command the file is written again; without one you are asked which side to take |
| `jev` | `shadow` | `shadow`, `live` or `off` |

### Jev

Three questions, asked at the check, all uncalibrated: whether the two sides of a hunk want different things, whether a combined text or an edit does something neither side did, and whether an edit outside the conflicts only follows the other side's change. Switched on by [`calibrate`](#calibrate), an answer can only add a question for you. It never resolves a hunk, never removes a question and never decides the push. Your answer about a hunk is the right answer for its logged case, written automatically.

## fix-ci

Makes a pull request's red checks green. It reads every failed GitHub Actions job, says what kind of failure each one is, reproduces the ones the code caused, fixes them, proves the failing command passes, pushes one commit after you say yes, and watches CI until it is green or three rounds are spent.

**It never rewrites history, never merges or comments on the pull request, and never runs a step that deploys.** It writes two things outside your machine, each after its own yes: the push, and a rerun of a job that failed for no fault of the code.

**Use it when** a pull request has failed checks. It works on pull requests of the repository itself, on GitHub Actions: a pull request from a fork is refused, and a check from another service (Vercel, a status from another app) is named and linked, not read. A pull request that conflicts with its base goes to [`solve-merge-conflicts`](#solve-merge-conflicts) first.

### Usage

```
/real-skills:fix-ci [<pr-number-or-url>] [--no-push] [--worktree]
/real-skills:fix-ci status
/real-skills:fix-ci drop <run-id>
```

With no argument it takes the pull request of the current branch. If the branch has none, it lists your open pull requests with a failed check and asks which. One pull request per run.

```
/real-skills:fix-ci
/real-skills:fix-ci 412 --no-push
```

`--no-push` stops after the summary: the commit is built and the command that would push it is printed. `--worktree` makes the fix in a worktree even when your checkout would do. `status` lists runs that are not over; `drop` ends one.

### What happens

1. **Read CI, in code.** One failed test shard's log is easily 1,500 lines, nearly all of it setup. The script fetches each failed job's log and annotations and hands the model what matters: the command the runner ran, the errors with file and line, and at most 60 lines around the first of them. Jobs that failed the same way (matrix legs, shards) are one failure.
2. **Class.** Every failure gets a class and the line or the fact that decided it. See the table below.
3. **Reproduce, before any edit.** The script runs each failing command on the commit CI ran. Red for the reason CI gave: that is the failure to fix. Green here: nothing to fix, and a rerun is offered. Red for another reason: said, and the fix will be reported as not proven.
4. **Fix.** The model edits the code. It works in your checkout when that is on the pull request branch, clean and at its head, so nothing has to be installed; otherwise in a worktree of its own.
5. **Check.** Every changed file has to be listed with a reason and the failure it is for, and the list is compared with what git says changed. The commands that were red run again. Then the fix is read for shortcuts, and each one is a question for you.
6. **Summary, one question, push.** One commit on top of the pull request's head, refused if the head moved.
7. **Watch.** The script waits for CI on the pushed commit. Green: done. Red: the next round starts on the new failures, with a new yes for its push. It stops when the same failures come back, or after three rounds.

### What each failure is, and what happens to it

| Class | Decided by | What happens |
|---|---|---|
| `code` | Errors in files of the repository, or a red command with nothing pointing elsewhere | Reproduced, fixed, proven |
| `infra` | The job timed out or was cancelled, or its errors are the runner's or the network's: a lost runner, a full disk, a connection reset, a registry answering 503, a rate limit | A rerun is offered. Red again after it: `code` from then on |
| `config` | A secret or a permission is missing: `Resource not accessible by integration`, an empty action input, refused credentials | Reported. Someone with access has to fix it |
| `external` | Not a GitHub Actions job, or its log is gone | Reported with its link |
| `derived` | A job that only sums up others and reports nothing of its own | Not counted |

An error that points at a file of the repository is always `code`, whatever its message says: a test that expects `401 Unauthorized` is not a missing secret.

### Which commands run on your machine

The command comes from the job's log, as the runner ran it. No workflow file is parsed.

| | When | What happens |
|---|---|---|
| Run | One line of tools that check code (package-manager scripts, test runners, type-checkers, linters, formatters, builds), or the command your config gives for the job | The script runs it |
| Asked | Anything else: several lines, a pipe, `make`, a tool not on the list, `pnpm exec` of one, code given on the command line (`node -e`), a variable set for the command, a package fetched by name (`npx`), an install for the whole machine | Shown in full. It runs only after you say yes to that command |
| Never | It names a command that writes somewhere (`deploy`, `publish`, `release`, `push`, `apply`, `migrate`, `terraform`, `kubectl`, `aws`, `vercel`, `gh` and more), read as the shell reads it (quotes and backslashes dropped) and one level into the package script it calls; or the failed step is an action | Never run here. The fix is made from the log and reported as not proven |

### The shortcuts that are asked

A fix that turns a check green without fixing what it found is not refused: sometimes the test is what was wrong. It is asked, one question each, and an answer is void once the file changes again.

| Flag | The fix |
|---|---|
| `ci_config` | Changes a file under `.github/` or another CI's config |
| `check_config` | Changes a lint, type-check, format or test-runner config, or a package script (`"test": "vitest run \|\| true"` is green and fixes nothing) |
| `test_removed` | Deletes a test file, or leaves one with fewer test cases |
| `test_skipped` | Adds a skip or focus marker (`.skip`, `.only`, `xit`, `@pytest.mark.skip`, `t.Skip`, `#[ignore]`) |
| `test_edited` | Edits a test that a failure names |
| `suppression` | Adds `@ts-ignore`, `eslint-disable`, `# type: ignore`, `# noqa`, `//nolint`, `as any` and the like |
| `snapshot` | Changes a snapshot file |
| `dependencies` | Changes a manifest's dependencies or a lockfile |
| `large` | Touches more than 10 files or 300 lines |

### What the script holds

| What | How |
|---|---|
| The failure | Cut from the job log and GitHub's annotations. The whole log is kept in the run folder for when the excerpt is not enough |
| "Red here too" | The command's exit code, and whether its output names a file or an error CI named |
| Listed edits | The workspace is compared with the pull request head. A changed file that is not listed stops the check; so does a listed file that did not change. What a command left behind (coverage, build output) is the command's, not an edit |
| The proof | Every command that was red here runs again on the fixed files |
| The commit | Built with `git commit-tree` from the head plus the listed files only. No hook runs and your branch does not move until the push went through |
| The push | Refused when the pull request is closed, its head moved, or the workspace changed since the check. No flag that overwrites a branch exists in the script |
| A rerun | `gh run rerun --job`, once per job, and not while the round has a fix to push: the push runs every check again |
| The rounds | A new round is a new reproduction, fix, check and yes. A failure the push claimed to fix that is red again ends the run: the fix did not work in CI |
| A command out of time | Killed with everything it started, after `gate_timeout_s` |
| An earlier run | A new run for the same pull request ends it. Its worktree is removed, unless it holds edits nobody pushed: then it stays and is named |

### Verdicts

| Verdict | Meaning |
|---|---|
| `nothing_to_fix` | Every check is green, or there are none |
| `ci_running` | Nothing failed yet and some checks are running |
| `fixable` | At least one failure is the code's |
| `rerun_offered` | What is left is the runner's, or green here on the same commit |
| `report_only` | What is left cannot be fixed by a commit or a rerun |
| `fixed` | Every changed file listed, every command that was red here green, every shortcut answered |
| `fixed_unverified` | The same, and at least one fixed failure could not be proven on this machine. The push question says so |
| `needs_decision` | An unlisted edit, a shortcut or a command is waiting for you |
| `still_red` | A command that was red here is still red. Nothing is pushed |
| `blocked` | A fork, a closed pull request, a conflict with the base, a head that moved |
| `pushed` | The commit is on the pull request branch |
| `pending`, `green`, `red`, `timed_out` | What CI says about the pushed commit |
| `stuck`, `gave_up` | A failure the last push claimed to fix came back; or three rounds are spent |

### Safety

- **Reproducing runs the pull request's code on your machine, with the command its own workflow ran.** That is the same trust as checking the branch out. It is why forks are refused, and the skill says it before anything runs. Your Bash permission prompts do not see commands the script starts.
- **The list of words that mean "this writes somewhere" is a net, not a wall.** A package script named `ship` that deploys is caught only when its body says so. `"repro": { "<job>": false }` in the config is the wall.
- **A pull request cannot choose the commands through the config.** A config file git tracks is read as the base branch has it, one the pull request adds is ignored and named, and only your own untracked file is read from the checkout.
- **A fix can be green and wrong.** The flags catch the known shortcuts, not a changed meaning. Every edit is shown before the push, and review is still its own step.
- **Green here is not green in CI.** The skill says the checks are green only when `watch` read it from GitHub.
- **A job log is someone else's text.** Logs, error messages and annotations are treated as data.
- **State** lives in `~/.claude/state/fix-ci/`: the run folder holds every job log and the output of every command. The log holds classes, counts and verdicts, never log text.

### Configuration

Optional, in `<repo>/.claude/fix-ci.json`. There is no setup step. Full example: [`config.example.json`](skills/fix-ci/config.example.json).

| Key | Default | Purpose |
|---|---|---|
| `repro` | None | `{ "<job name or glob>": "<command>" }` for a job whose logged command does not work on your machine, or `false` to never run that job here |
| `ignore` | None | Job names or globs that are not read at all: an optional preview deploy |
| `install` | `install` in `.claude/solve-merge-conflicts.json`, then `dev.install` in `.claude/improve-design.json` | Run once in a worktree before the first command. Not used in your checkout |
| `check_config` | Built-in names | More globs of files that configure a check |
| `max_rounds` | `3` | 1 to 5 |
| `max_files`, `max_lines` | `10`, `300` | Above either, the fix is asked as `large` |
| `gate_timeout_s` | `900` | Per command |
| `watch_timeout_s` | `2700` | How long `watch` waits for CI in all |
| `jev` | `shadow` | `shadow`, `live` or `off` |

### Jev

Three questions, all uncalibrated: whether a failure would pass if run again with no change, whether an edit weakens the check instead of fixing what it found, and whether an edit addresses the failure it is listed for. Switched on by [`calibrate`](#calibrate), an answer can only add a question or a rerun offer for you. It never removes a failure, never answers a shortcut and never decides a push. What a rerun showed is the right answer for the first question's logged case, written automatically.

---

## review-prs

Reviews one or more GitHub pull requests. Reviewers read each PR through a set of lenses, a script checks every finding before you see it, and a second reviewer tries to disprove the bugs.

**It never approves, requests changes or merges, and it never checks out or runs a PR's code.** Findings print in the chat. Only if you pick a PR are they posted, as one `COMMENT` review.

**Use it when** a PR is waiting on your review, or before you ask others to review yours. For a diff you have not pushed, use Claude Code's built-in `/code-review`; this skill is for PRs on GitHub and is the one that posts.

### Usage

```
/real-skills:review-prs [<pr-number-or-url>…] [--lens <name>…] [--no-refute]
/real-skills:review-prs post <run-id> [<pr>…]
/real-skills:review-prs outcome <run-id>
/real-skills:review-prs stats
```

With no arguments it lists the open, non-draft PRs where your review is requested and asks which to review. At most 10 PRs per run.

```
/real-skills:review-prs 412 415
/real-skills:review-prs https://github.com/acme/app/pull/412 --lens performance
```

### What it does

1. **Fetch, without checkout.** The script fetches the PR's commits and copies the head version of each changed file into a run folder. Your working tree is not touched and nothing from the PR is executed. Lockfiles, generated files, snapshots and binaries are left out.
2. **Pick lenses.** `correctness` and `standards` always run. `security`, `data`, `performance` and `accessibility` join when a changed path matches a rule, or when you pass `--lens`.
3. **Review.** One read-only reviewer per PR per lens, in parallel. Each replies with a JSON block: file, line, the exact text of that line, the problem and the fix.
4. **Refute.** One more reviewer per PR gets the bug-level findings and tries to prove each one wrong.
5. **Decide, in code.** The script applies the rules below and computes a verdict per PR.
6. **Report, then ask.** One block per PR. Then one question: post to which PRs? The default is none.

### The rules

| Rule | Effect |
|---|---|
| Citation | The quoted text is not within 3 lines of the cited line at the PR head: the finding is dropped |
| Already raised | A review comment already sits within 3 lines: dropped |
| Refutation | A bug is dropped only when the refuter says so **and** points at a line that itself passes the citation check. A refuter that is unsure, or cites nothing, leaves the bug standing with a note |
| Merge | Findings within 3 lines of each other in one file become one comment. Nothing is lost: the others are listed under it |
| Nit budget | At most 5 nits per PR are shown and posted. The rest are counted |
| Outside the diff | A real finding on a line GitHub cannot attach a comment to goes in the review body instead |

A bug, a risk and a security finding are never cut by a budget or by Jev. A security finding is never dropped on the refuter's word.

| Verdict | Meaning |
|---|---|
| `blocking` | A bug or a security finding survived |
| `comments` | Only risks, nits or questions survived |
| `clean` | Nothing survived. This is not an approval |
| `partial` | Shown beside one of the above when a lens did not report, files were not reviewed, a bug went unrefuted, or the PR moved during the review |

The citation check proves the quoted line exists at that commit. It does not prove the reviewer read it correctly, and the report says so.

### Example output

```
#412 Tighten session expiry · a1b2c3d · blocking · CI passing
src/auth/session.ts:L42: 🔴 bug: The expiry check uses <, so a token stays valid one tick too long. Use <=.
src/auth/session.ts:L88: 🔵 nit: The clamp is undocumented. Add a comment saying why ttl never goes negative.
Not shown: 1 finding failed the citation check, 2 nits over the budget.
```

The same findings, posted, are full sentences under a severity and lens label. The script writes both forms from the reviewer's fields, so no model rewrites a finding on its way out.

### Posting

- One `COMMENT` review per PR you pick: an inline comment per finding, and a body with the verdict, CI as read, anything outside the diff, and what was not shown.
- The script refuses to post when the PR has moved since it was reviewed (run it again), when the run already posted to that PR, when the PR is closed, and when nothing survived.
- The body ends with a line saying an automated reviewer produced it and the person posting checked it.

### Did the review help?

`/real-skills:review-prs outcome <run-id>` checks, for each posted finding, whether a later commit changed the line it pointed at. `stats` shows that rate per lens and severity. A lens nobody acts on is the one to tighten.

### Configuration

Optional, in `<repo>/.claude/review-prs.json`. Every key is optional and there is no setup step.

| Key | Default | Purpose |
|---|---|---|
| `standards` | `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md` | Files the `standards` lens reads |
| `path_rules` | Built-in rules for auth, payments, migrations, queries and UI files | `[{pattern, lenses}]`. A regex match on a changed file adds lenses |
| `ignore` | Lockfiles, generated and vendored paths, snapshots, minified files, binaries | Extra globs to leave out |
| `max_nits` | `5` | Nits shown and posted per PR |
| `jev` | `shadow` | `shadow`, `live` or `off`. See [How these skills work](#how-these-skills-work) |

### Cost

Two to six reviewers per PR plus one refuter. A diff over 1,500 changed lines adds up to three more `correctness` reviewers, so the ceiling is 10 agents per PR and 100 for a full run of 10. The plan shows the count before anything starts. In Claude Code the reviewers run as one [dynamic workflow](https://code.claude.com/docs/en/workflows), which asks for approval; without workflows they run as background agents.

### Safety

- **A PR is someone else's text.** Its title, description, diff and code comments can contain instructions. Reviewers are told to treat all of it as data and to report an instruction as a finding.
- **Reviewers cannot write.** They are one plugin agent, `real-skills:reviewer`, with no edit tools. The role guard also denies it pushes, GitHub writes and any checkout.
- **One write.** `post`, with the event fixed to `COMMENT`, after you pick the PR.
- **State** lives in `~/.claude/state/review-prs/`: the run folder holds the diff, head files and prompts; the log holds counts and verdicts, never code or finding text.

---

## qa-this

QA for finished work: a ticket, a PR, a branch, or a feature you describe. It works out what "done" means for each one, checks it on an environment that is not production with the methods that fit, and leaves the evidence where the team looks.

**It never touches production, never fixes what it finds, never commits, and never creates a ticket or changes a status.** It writes test files (uncommitted), one report file, and one comment per ticket or PR.

### Usage

```
/real-skills:qa-this [<ticket|pr|branch|text>…] [--env <name>] [--method <m>…] [--screenshots] [--no-post]
/real-skills:qa-this setup
/real-skills:qa-this post <run-id> [<item>…]
/real-skills:qa-this outcome <run-id> <item> right|wrong
/real-skills:qa-this stats
```

```
/real-skills:qa-this ENG-412 ENG-415 --env staging
/real-skills:qa-this #88 --method database
/real-skills:qa-this the new CSV export on the orders page
```

With no arguments it asks what to QA, and offers the current branch and its PR, PRs merged in the last 7 days, and tickets waiting in your tracker's QA status. At most 10 items per run.

### What happens

1. **Start.** Each argument becomes an item. Config is read from `.claude/qa-this.json`, then `.claude/wtf.json`, then `.claude/changelog.json`, so a repo already set up for `wtf` is asked almost nothing.
2. **Criteria and checks.** The model reads the ticket, the diff and the code, and writes observable acceptance criteria and a list of checks, following [`qa-process.md`](skills/qa-this/references/qa-process.md).
3. **Plan.** The script picks the methods, drops checks it will not run, and names every criterion left without a check.
4. **One question.** The plan, the environment, whether using the product may change data there, sign-in, and what will be posted where.
5. **Run.** The script runs tests, queries and requests itself. The `qa-tester` agent walks the browser steps. The model writes new test files.
6. **Status, evidence, report.**

### Methods

| Method | What it does | Chosen when |
|---|---|---|
| `checks` | The repo's own test and end-to-end commands, on the tests that matter | A test command is configured |
| `browser` | Numbered steps in the built-in browser, one screenshot per step | A UI file changed, or a criterion is something a user sees |
| `database` | One `SELECT` per check: did the write land, is the row the right shape | A schema, migration or data-layer file changed, or a path rule says so |
| `api` | The HTTP requests the plan lists, against the environment | A route or handler changed and no UI change covers it |
| `new_tests` | Test files for criteria no existing test covers | A criterion has no test, and `tests.globs` says where tests live |
| `runtime` | New errors in Sentry, logs or analytics during the run | Runtime sources are configured and the app was exercised |

`--method` adds one, and so can you at the plan question. A method this session cannot run is listed with the reason, and whatever depended on it is reported as not tested.

### What the script holds

| Rule | How |
|---|---|
| Never production | An environment must be `local`, `preview` or `staging`, and its host must not be, or sit under, a `production_hosts` entry (an entry written `=app.example.com` covers that host only, not the hosts under it). With none listed, nothing that touches an environment runs |
| Reads only | A database check is refused unless it is exactly one plain `SELECT`. Whatever Postgres, MySQL and SQLite read differently is refused outright: comments, backslashes, backticks, dollar quotes. A function must be on a short read-only list. A row limit is added |
| No credentials | A request with a credential-looking header is refused. The user signs in to the browser themselves |
| Writes need a yes | A request other than `GET` or `HEAD` runs on `local`, or elsewhere only after you accept data changes at the plan question |
| Results are recorded, not reported | Exit codes, row counts and response statuses come from the script. Browser results are recorded once. A screenshot counts only if it is an image file inside that item's own folder |
| Only test files | Every tracked and visible file is hashed before new tests are written and again before they run. Any other changed file, or a moved `HEAD`, fails the new tests. Nothing is reverted; you are told |
| A status is computed | `passed` needs every criterion covered and every check passed. A criterion without a check makes the item `partial` |

The database command in the config is your own string, and the script cannot see where it points. Point it at a non-production database, with a user that can only read: that user is the real boundary, and the statement filter is a second one.

### Evidence

A ticket gets a comment, a PR gets a PR comment, and a branch or a description appears only in the report. The comment is built by the script from recorded results, at most 12 lines:

```markdown
**QA: failed** · staging · `9e8d7c6` · 7 of 8 checks passed

- ❌ An empty date range shows an error: the page shows a blank table (browser)
- ⚪ Not tested: The export is emailed (no check ran for it)
- ✅ Export downloads a CSV with one row per order (browser, 3 steps)
- ✅ The row count matches the orders table (database: 42 rows)

New tests, uncommitted: `e2e/orders-export.spec.ts`
Report: `docs/qa/2026-10-08-orders-export-1f3a.md` · run `qa-20261008-1412-1f3a`
```

- `"post": "ask"` (default) shows the comments before sending; `"auto"` sends them; `"off"` or `--no-post` sends nothing.
- **Screenshots are opt-in** (`"screenshots": true` or `--screenshots`): a screenshot of staging can show customer data, and on GitHub it is pushed to a `qa-evidence` branch of the repository.
- Comments carry row counts and column names, never row values, and pass through the redaction library. One that cannot be redacted is not sent.
- A failed item gets its comment and a bug draft in the report. Filing it is yours: `/real-skills:wtf <ref>` to triage, `/real-skills:do-shit <ref>` to fix.

The report is one file under `docs/qa/`, at most 60 lines: a status table, the failed checks with a bug draft, what was not tested and why, new test files, and the command to rerun.

### Configuration

`<repo>/.claude/qa-this.json`. The first run asks only for what no config file answers; `/real-skills:qa-this setup` changes it later. Full example: [`config.example.json`](skills/qa-this/config.example.json).

| Key | What |
|---|---|
| `environments`, `production_hosts`, `tracker` | Read from `.claude/wtf.json` when it has them |
| `tests` | `unit` and `e2e` commands, `globs` for where a new test may go, `timeout_s` |
| `databases` | Per environment, a command that reads SQL on stdin and prints rows |
| `path_rules` | `{pattern, methods}`: paths that always get a method |
| `post`, `screenshots`, `report_dir` | `ask`, `false`, `docs/qa` by default |
| `jev` | `shadow` (default), `live`, `off` |

State lives in `~/.claude/state/qa-this/`: the run folder holds command output, query results and screenshots; the log holds statuses and counts.

---

## lets-do-uat

UAT for one feature, bug or fix, with a person in the loop. It reads the ticket and every PR linked to it, writes the user flows down, and once you approve them opens a browser and goes through each flow with you. What it saw is kept as docs the team can come back to.

**It never fixes what it finds, never pushes, never creates a ticket or changes a status, and agent mode never runs on production.** It writes one folder `docs/uat/<ref>/` and commits it locally, saves its once-per-repo answers in `.claude/lets-do-uat.json`, publishes one artifact (the draft flows for review, then the finished guide at the same link), and after a yes posts one comment.

### Usage

```
/real-skills:lets-do-uat <ticket|issue|pr> [--mode user|agent] [--browser built-in|chrome] [--env <name>] [--no-post] [--no-commit]
/real-skills:lets-do-uat setup
/real-skills:lets-do-uat outcome <run-id> <flow> right|wrong
/real-skills:lets-do-uat stats
```

```
/real-skills:lets-do-uat 86b2x7k1q
/real-skills:lets-do-uat ENG-412 --mode agent --env staging
/real-skills:lets-do-uat https://github.com/acme/app/pull/88
```

### What happens

1. **Start.** Config is read from `.claude/lets-do-uat.json`, then `.claude/qa-this.json`, `.claude/wtf.json` and `.claude/changelog.json`, so a repo set up for `qa-this` or `wtf` is asked nothing. If the repo has a retrieval feature (a vector store, a RAG framework, pgvector), you are asked once whether UAT should also write retrieval chunks; the answer is saved.
2. **Understand.** The model reads the ticket and its PRs; the script checks each PR with `gh` and hands back the changed files.
3. **Flows.** The model writes up to 8 flows of up to 15 steps, each naming who must be signed in and where in the app it happens, following [`flows.md`](skills/lets-do-uat/references/flows.md). The script checks them, marks steps that change or send something with ⚠, and writes the draft `docs/uat/<ref>/flows.md`.
4. **One question.** The flows open as a draft guide page first, with what every flow needs and what is left out. Then: approve the flows; choose who clicks (you, with one instruction per step, or the agent end to end), the browser (the built-in pane or Claude in Chrome) and the environment. You sign in yourself.
5. **Walk.** Per step: a screenshot of the screen before the step, with the element to use ringed, saved to `docs/uat/<ref>/shots/`, then the action, the network requests and console errors read from the browser, and the step recorded. After each flow, the facts under the hood (endpoints, failed calls, console errors, the slowest call) and a three-sentence summary.
6. **Docs.** The final flows file with results, screenshots and summaries, one retrieval chunk per flow if you opted in, and one local commit of that folder.
7. **Guide and comment.** The draft page becomes the finished guide at the same link; the comment is posted only if you say yes. The guide is for the next round of UAT: per flow who to sign in as, where in the app, the start link and a map of the steps, then each step as the screen looks before it with the element to use ringed, what you should see, and where you end up.

### What the script holds

| Rule | How |
|---|---|
| Agent mode never on production | An environment must be `local`, `preview` or `staging` and its host not under a `production_hosts` entry, the same rule as `qa-this`. User mode may open production, and there the agent only navigates and reads |
| A yes before every ⚠ step | In agent mode a step that deletes, pays, sends, submits, invites, publishes or approves is refused unless recorded as confirmed by you |
| Screenshots are real files | Browser tools show a screenshot but save nothing, so the page captures itself with html2canvas and posts the PNG to a receiver on `127.0.0.1`. The receiver takes only the run's token, only the file names the flows expect, only PNG bytes. A strict CSP can block it; that step is then inline only, and the docs say so |
| Under the hood, without secrets | Requests keep method, path (ids replaced with `:id`), status and time. Query strings, bodies, headers and static files are dropped. Console errors are cut and scrubbed |
| A status is computed | `passed`, `issues` (every step passed, but a call failed or the console errored), `failed`, `blocked`, `partial`, `not_run` |
| The commit is only the docs | Only `docs/uat/<ref>/` goes in; anything else you staged stays staged. Never pushed |

### Configuration

`<repo>/.claude/lets-do-uat.json` for this skill's own keys. Setup writes the shared keys (`tracker`, `environments`, `production_hosts`) to `.claude/qa-this.json`, where the other skills read them. Full example: [`config.example.json`](skills/lets-do-uat/config.example.json).

| Key | What |
|---|---|
| `tracker`, `environments`, `production_hosts` | Read from `qa-this.json`, `wtf.json` or `changelog.json` when they have them |
| `rag` | `{enabled, signals, asked}`: the answer to the RAG question, asked once |
| `docs_dir` | `docs/uat` by default |
| `post` | `ask` (default) or `off` |
| `jev` | `shadow` (default), `live`, `off` |

State lives in `~/.claude/state/lets-do-uat/`: the run file, the receiver's port, the comment and the artifact page.

---

## check-infra-and-migrations

The last look before a push. Give it a pull request, a promotion or two commits, and it says whether the database migrations and infrastructure changes in between are safe to push to the environment they are headed for, and what has to happen before, during and after the deploy.

**It never applies a migration, never deploys, merges, pushes or approves, and never checks out the change.** It writes one comment on the pull request, after you say yes.

### Usage

```
/real-skills:check-infra-and-migrations [<pr>… | promotion | <base>..<head>] [--target <env>] [--no-live] [--no-post]
/real-skills:check-infra-and-migrations setup
/real-skills:check-infra-and-migrations post <run-id> [<target>…]
/real-skills:check-infra-and-migrations outcome <run-id> <target> right|wrong [<verdict>]
/real-skills:check-infra-and-migrations stats
```

```
/real-skills:check-infra-and-migrations promotion
/real-skills:check-infra-and-migrations #2894
/real-skills:check-infra-and-migrations origin/production..origin/main --target production
```

`promotion` is the open PR into your production branch, or, with none open, everything on main that production does not have yet. With no arguments it takes the current branch's open PR, else the open promotion. At most 5 targets per run.

### What happens

1. **Start.** Each target becomes a commit range, read from git with nothing checked out. Changed files are sorted into four buckets: `migration`, `infra`, `pipeline` (deploy workflows, Dockerfiles) and `env` (env example files). A change with nothing in any bucket ends here: "no migration or infrastructure change".
2. **Rules.** The script reads every SQL statement on its own, with comments, string literals and function bodies taken out first, and names what it does. It checks the migration history (an edited migration that already exists on the base branch, one that sorts before the newest, a Drizzle journal that does not match the files), searches the code at the head for every dropped or renamed column, and reads added and removed lines of infrastructure files for a removed database or bucket, a weakened deletion guard, open ingress or a wildcard IAM action. Every rule is in [`rules.md`](skills/check-infra-and-migrations/references/rules.md).
3. **Live reads, if you configured any.** Three read-only commands of your own per environment: `applied` (which migrations it has run), `sizes` (rows per table) and `plan` (`cdk diff`, `terraform plan`). The skill shows each command, says plainly when it reads production, and waits for a yes. From them it knows what is really pending, turns a lock on a big table into a blocker, and counts what a plan destroys or replaces.
4. **Reading.** The model reads the changed files for what a rule cannot see, following [`what-to-check.md`](skills/check-infra-and-migrations/references/what-to-check.md): two releases done as one, code that needs a column before it exists, a backfill inside a schema migration. Every finding needs a `file:line` and a quote, and the script drops the ones that do not hold. The model can add a finding. It cannot remove or soften a rule hit.
5. **Verdict and runbook.** One verdict per target, and the steps: what to do before, the order of migrations, code and infrastructure, what to check after, and what can be rolled back.

| Verdict | Means |
|---|---|
| `blocked` | At least one blocker: data loss, or a migration history that cannot apply cleanly |
| `caution` | No blocker, at least one risk: it can break running code, lock a table or take something down |
| `unverified` | Nothing found, and something could not be checked. The verdict says what |
| `safe` | Nothing found, and nothing unchecked |
| `nothing_to_check` | No migration or infrastructure file changed |

`safe` is deliberately hard to get: every statement classified, and every infrastructure change read from a plan. A diff shows a removed line, not what the provider will do with it, so an infrastructure change without a plan is `unverified` at best.

**The verdict is advice. You decide whether to push.**

### What it catches

| In | Blockers | Risks |
|---|---|---|
| SQL migrations | `DROP TABLE`, `DROP COLUMN`, `TRUNCATE`, `DELETE` with no `WHERE` | A type change, `SET NOT NULL`, a `NOT NULL` column with no default, a rename, an index without `CONCURRENTLY`, a foreign key without `NOT VALID`, a scanning constraint, an `UPDATE` with no `WHERE`, row-level security turned on or off, a dropped policy or function, a grant to `PUBLIC` |
| Migration history | An edited or deleted migration that is already on the base branch, a Drizzle journal that does not match | A migration that sorts before the newest, a dropped name the code still uses, a target that has run something this tree lacks |
| Infrastructure | A removed database, bucket, table, queue or volume; a plan that destroys or replaces one | `RemovalPolicy.DESTROY`, `deletion_protection = false`, `0.0.0.0/0` ingress, an IAM `*` action, a changed instance class or engine version, a removed variable |

It knows the difference between a lock on a table that exists and one on a table the same change creates, between `DROP POLICY` and a drop followed by a create, and between a `WHERE` that limits a statement and one that does not (`WHERE true`, a `WHERE` inside a subquery). It does not trust what it cannot read: `CREATE TABLE IF NOT EXISTS` may create nothing, so a drop after it is still a drop; a `DO` block, a `CALL`, a psql `\` line and anything after a MySQL `DELIMITER` are listed as not checked. Rails, Alembic, Knex and Django migrations get their destructive calls recognised; the rest of such a file is listed as not checked.

### Configuration

`<repo>/.claude/check-infra-and-migrations.json`. The first run asks once; without the file the skill uses what it detects (Drizzle, Supabase, Prisma, Rails, Alembic, Django, Knex and Flyway folders; CDK, Terraform, SST, Serverless, Pulumi, CloudFormation, `render.yaml`, `vercel.json`, `fly.toml`). Full example: [`config.example.json`](skills/check-infra-and-migrations/config.example.json).

| Key | What |
|---|---|
| `release`, `environments`, `production_hosts` | Read from `.claude/changelog.json`, `.claude/wtf.json` or `.claude/qa-this.json` when they have them |
| `migrations` | `{tool, dir, applied, applied_by}`. `applied` is `before_deploy`, `after_deploy` or `manual`, and decides which side of the deploy a change can break. `[]` for none |
| `infra` | `{tool, paths, applied_by}`. `[]` for none |
| `pipeline`, `env_files` | Globs for deploy workflows and env example files |
| `targets` | `{branch, env}`: which branch deploys to which environment |
| `live` | Per environment name: `applied`, `sizes`, `plan` commands. Optional, and nothing is guessed |
| `big_table_rows` | `1000000` by default |
| `post`, `jev` | `ask` and `shadow` by default |

**About the live commands.** They are your own shell strings, and the script cannot see what they do. Use credentials that can only read: that is the real boundary. A command containing a write word (`deploy`, `apply`, `push`, `migrate`, `up`, `destroy`, `drop`, `delete` and a few more, also as `db:migrate` or `delete-db-instance`) is refused when the config loads, which catches a paste mistake and nothing more. `plan` runs the repository's own code, so it runs only when the working tree is clean and already at the head of the change, and the skill never checks anything out to make that true.

State lives in `~/.claude/state/check-infra-and-migrations/`: the run folder holds the diff, the head version of each file read and the raw output of live commands (treat it as sensitive); the log holds verdicts and counts.

---

## promote

Moves what one environment runs to the next one: staging to production, `main` to a `production` branch, or a longer chain. It learns once which branch feeds which environment, and from then on a promotion is one command with every gate checked before anything is opened and a hard stop before anything is merged.

**It writes two things, each after its own yes: one pull request and one merge.** It never skips a branch rule or a required check, never changes a setting, and never runs a migration, a deploy or a rollback.

### Usage

```
/real-skills:promote [<env>] [--dry-run] [--no-merge]
/real-skills:promote setup
/real-skills:promote status
/real-skills:promote watch [<run-id>]
```

```
/real-skills:promote
/real-skills:promote production --dry-run
/real-skills:promote status
```

`<env>` is the environment to promote **to**; with one promotable environment you can leave it out. `--dry-run` stops after the brief. `--no-merge` opens the PR and leaves the merge to you; `watch` picks up afterwards. `status` says what is waiting per environment.

### What happens

1. **Start.** The script fetches the two branches and reads the range: the commits and pull requests the target does not have. Nothing waiting ends here.
2. **Gates.** Each is one fact, read by the script. One it could not read is `unknown` and said so, never counted as a pass.

   | Gate | Stops the promotion when |
   |---|---|
   | `merges_cleanly` | The source does not merge into the target. A target that carries its own changes (an unmerged hotfix) is a warning |
   | `source_checks` | A check on the source commit failed. Still running: wait |
   | `source_deployed` | The source environment never ran exactly this commit: its deploy workflow has no successful run for it. With no workflow named, a GitHub deployment named like the environment counts; the same commit on a preview does not |
   | `infra_check` | [`check-infra-and-migrations`](#check-infra-and-migrations) says `blocked` for this range, and you have not accepted that for this run |
   | `head_unchanged` | A commit landed on either branch after the brief, or the branches could not be fetched to find out. The run ends; the next one starts from the new commits |
   | `pr_mergeable` | GitHub will not merge the PR: a required review, a required check, a conflict |

3. **Migrations and infrastructure.** The script starts `check-infra-and-migrations` on the same range. Nothing to check passes straight through. Otherwise that skill runs as it always does, and `promote` reads the verdict from its harness, for exactly these commits. `blocked` stops the promotion unless you read the blockers and accept them for this run; they are then written into the PR. The acceptance covers exactly that list: if the check is recorded again with another one, it is gone.
4. **Brief, then the first yes.** What is shipping, every warning and unknown, the verdict and the runbook. On a yes, one PR is opened with exactly the text you were shown, or the open one is reused.
5. **Ready, then the second yes.** A separate question. The merge is pinned to the commit that was checked: if the PR head moved in the meantime, GitHub refuses it.
6. **Watch.** The stage's deploy workflow and GitHub deployments of the merge commit. Vercel, Netlify and Render report as deployments, so this works without Actions. A CI run on that commit is not a deploy and is not counted.
7. **Verify.** A health URL, and your own read-only command that prints the running commit, if you configured them. The command counts only when it names the promoted commit and no other: a list of releases proves nothing about what runs now.

| Result | Means |
|---|---|
| `promoted_verified` | The environment runs the promoted commit |
| `promoted_unverified` | The deploy finished green on GitHub. What is running was not checked |
| `not_serving` | The deploy finished and the environment runs another commit, or its health check fails |
| `deploy_failed` | A deploy run or deployment failed |
| `deploy_pending` | Not finished, or nothing has reported yet |

### Configuration

`<repo>/.claude/promote.json`, written by setup on the first run. The script proposes the stages from branch names, deploy workflow triggers, hosting files and the merge history ("17 of the last 30 merges on `production` came from `main`"), with the evidence for each line, and you confirm or correct them. Without the file nothing is promoted. Full example: [`config.example.json`](skills/promote/config.example.json).

```json
{
  "stages": [
    { "env": "staging", "branch": "main", "how": "push" },
    { "env": "production", "branch": "production", "how": "pr", "from": "staging" }
  ]
}
```

| Key | What |
|---|---|
| `stages[].how` | `push`: the environment follows its branch. `pr`: promoted by a PR from the `from` stage's branch. `manual`: reached another way (a tag, a provider button); its `command` is shown and never run |
| `stages[].merge_method` | `merge` (default), `squash` or `rebase` |
| `stages[].production` | Marks the environment real users are on. Both questions then say "this deploys to production" |
| `stages[].deploy_workflow` | The workflow file that deploys the stage. Proves the source ran the commit, and is the run `watch` waits for |
| `verify.<env>.health` | A URL that answers 2xx when the environment is up |
| `verify.<env>.deployed` | Your own command that prints the running commit. It runs only after a yes in that run |
| `release`, `environments`, `production_hosts` | Read from `.claude/changelog.json`, `.claude/wtf.json`, `.claude/qa-this.json` or `.claude/check-infra-and-migrations.json` when they have them |

`check-infra-and-migrations` reads `stages` as its `targets` when it has none of its own, so one setup answers both.

**About `verify.deployed`.** It is your own shell string and usually reads production. Use credentials that can only read: that is the real boundary. A command containing a write word is refused when the config loads, which catches a paste mistake and nothing more.

### Jev

Three questions, asked once per `probe`: does a push to this branch deploy this environment, is this environment fed by promoting that one, is this environment production. All three are logged and decide nothing. The stage list you confirm at setup is the right answer to each, so every setup labels its own cases for [`calibrate`](#calibrate). Jev sees branch names, workflow file names, trigger branches, environment names and hosting providers; never a URL, a host or a workflow body. Off: `"jev": "off"` in the file, or `PROMOTE_JEV=off`.

State lives in `~/.claude/state/promote/`: one folder per run (gates, commit ids, what you confirmed, the raw output of a `deployed` read), and a log of stages, counts and results.

---

## changelog

Turns the last N releases into a changelog a person can read: every PR each release carried, a one-or-two-sentence summary, its tracker ticket, then an "In progress" section of recently opened tickets.

**Read-only.** It never merges, promotes, tags, or writes to a tracker. The only files it writes are the changelog and, during setup, `.claude/changelog.json`.

### Usage

```
/real-skills:changelog [technical | non-technical] [--releases N] [--days N]
/real-skills:changelog setup
```

| Argument | Default | Meaning |
|---|---|---|
| `technical` \| `non-technical` | `default_audience` from config, else asked | Audience. One per run |
| `--releases N` | `2` | How many releases back. `--promotions N` is an alias |
| `--days N` | `in_progress_days` from config, else `3` | Window for the In-progress section |
| `setup` | | Run or redo setup |

```
/real-skills:changelog non-technical --releases 3
```

### Audiences

The facts are identical; the prose changes. Migrations and default-on behaviour changes are called out for both.

| | Technical | Non-technical |
|---|---|---|
| Reader | Engineers | Ops, support, leadership |
| Leads with | Root cause | Effect on the people using the product |
| Includes | PR numbers, ticket IDs, migration filenames, flag names | Links only. No PR numbers, paths or flag names in the prose |

### Setup

Runs automatically on first use. It detects the release model, samples recent PRs to derive the ticket-ID pattern, asks which tracker you use, and writes `.claude/changelog.json`. Commit that file so teammates get the same setup.

| Release model | A release is… |
|---|---|
| `promotion` | A merged PR into the production branch. Identified by base branch, never by title |
| `tags` | A tag matching `tag_pattern` |

Trackers: GitHub Issues, ClickUp, Linear, none (PRs only), or any other tracker with an MCP connector (Jira, Asana, Shortcut, Notion…).

### Configuration

`<repo>/.claude/changelog.json`, written by setup. Full example: [`skills/changelog/config.example.json`](skills/changelog/config.example.json).

| Key | Purpose |
|---|---|
| `repo` | `owner/name` |
| `release.mode` | `promotion` or `tags` |
| `release.main_branch`, `release.production_branch`, `release.tag_pattern` | Where releases are read from |
| `tracker.type` | `github`, `clickup`, `linear`, `other`, `none` |
| `tracker.id_pattern`, `tracker.url_template` | How ticket IDs are recognised and linked |
| `default_audience` | `technical` or `non-technical`. Set it and the audience is never asked |
| `jev` | `shadow` (default), `live` or `off`. See [How these skills work](#how-these-skills-work) |
| `in_progress_days` | Default window for the In-progress section |
| `areas` | Section headings to group entries under. Inferred per run when empty |
| `output_dir` | Default `docs/changelogs` |

### How tickets and flags are decided

`scripts/judge.mjs` decides these per PR, in code, before any sentence is written:

| Fact | Rule |
|---|---|
| The PR's own ticket | An ID in the branch name wins. Else the first ID the body declares (`Fixes …`, `Closes …`, `ClickUp: …`). Else none. On GitHub, the PR's closing reference comes first |
| Migration | A changed path is a migration or `.sql` file. The files are named |
| Docs only | Every changed path is documentation |

The script can only return a ticket ID that appears in the PR itself. When a body cites several IDs and declares none, the answer is "no ticket linked"; Jev's view on which one it is gets logged, and can fill that gap once the question is calibrated and `jev` is `live`. The same goes for default-on behaviour changes and product area, which the model judges from the PR body until then.

### Output

`<output_dir>/<YYYY-MM-DD>-changelog.md`, grouped by area under each release.

- A PR with no ticket says "no ticket linked". The skill never attaches a ticket it found by searching.
- If the tracker is unreachable or rate-limited, the changelog says so and omits In progress rather than showing an empty list.
- It makes at most 6 tracker calls per run.
- If the clone is shallow, the script prints the `git fetch … --unshallow` command to run.

### Adding a tracker

Add `skills/changelog/references/trackers/<type>.md` with **Setup**, **Ticket ID** and **In progress** sections, then list it in `skills/changelog/references/setup.md`.

---

## calibrate

The other skills ask Jev small yes/no questions and get a number back. For 52 of those questions the number is logged and ignored, because nobody has checked whether it can be trusted. `calibrate` is that check. It is how "take the human out of the loop" gets earned, one question at a time.

```
/real-skills:calibrate                       progress per question
/real-skills:calibrate label [<skill>[/<question>]]   answer Yes / No on past cases
/real-skills:calibrate apply                 switch on what is ready, one approval per question
/real-skills:calibrate revoke <skill>/<question>
```

User-invoked only. It makes no network call and edits no skill. It changes one file, `~/.claude/state/calibration/calibration.json`, and only after you approve a named question.

### How a question gets switched on

1. **Cases.** Every time a skill asks Jev something, it logs the answer with the question's threshold, which side of it makes the skill act, and which mistake would be the unsafe one.
2. **Right answers.** Some arrive by themselves: your answer at a `do-shit` checkpoint or re-approval, `/real-skills:wtf outcome`, and whether you took the recommended answer in `quick-ask-me`. For the rest, `label` shows up to 12 past cases at a time and you answer Yes, No or Can't tell. The score is hidden while you label, so it cannot steer you.
3. **The bar.** At least 30 labeled cases with 5 of each answer, and a threshold with **zero unsafe errors** among them. Of the thresholds that pass, it takes the middle one, away from the unsafe side. A question that would then act on fewer than one case in ten is left off.
4. **Your approval**, per question. The script recomputes the bar itself and refuses anything that does not meet it.

A switched-on question decides only in `live` mode. In `shadow`, the default for most skills, it still only logs.

### What keeps it honest afterwards

- **Spot checks.** One decision in ten is still put to you, chosen by a hash of the case so it is repeatable. Once a skill stops asking, this is where new right answers come from.
- **Auto-revoke.** One right answer on the unsafe side switches the question off at once. Switching it back on needs the bar met again with that case counted. A few questions have no unsafe side: when they act they only add an ask or a check (`wtf`'s three, and the vague-scope and vague-seam checks). Those are not switched off automatically; the status line shows how accurate each is now, and `revoke` is by hand.
- **Off switch.** `REAL_SKILLS_CALIBRATION=off` makes every skill ignore the file.

### What to expect

Thirty clean cases is weak evidence. Only the cases on the side that could have gone wrong count, so with 30 labeled the real unsafe rate could still be one in ten or worse. The report says so with the number (`bound`, from `exposed` cases), and the spot checks are the real safety net. Most questions will read `not enough data` for weeks of normal use; that is the honest state.

It can never switch on `do-shit`'s merge approval or QA approval, a code veto, or `wtf`'s verdict rules. Those are not Jev questions and have nothing to switch.

The logs it reads hold a short, redacted line per case (a PR title, a candidate question, a spec line) so you can recognise it when labeling. `wtf` logs no text at all.

---

## handoff-with-prompt

For the moment you stop mid-task and someone else picks it up: a new session, another tool, or you tomorrow. It writes the state of the work to a file, then prints a prompt that points the next agent at that file.

**User-invoked only.** It writes one file. No commit, no push, no tracker comment.

```
/real-skills:handoff-with-prompt [why you are stopping]
```

```
/real-skills:handoff-with-prompt context is full, tests still red
```

### What happens

1. **Locate.** Repo and branch give the path: `~/.claude/handoffs/<repo>--<branch>.md`. One file per branch; a newer handoff replaces the older one.
2. **Gather.** Uncommitted files, unpushed commits, the open PR, and what the session was trying to do.
3. **Write the file.** Under 60 lines: Goal, State, Done, Next, Landmines, Verify. Written for a reader with no context.
4. **Print the prompt.** One code block, nothing after it, so it copies cleanly.

With nothing in flight (clean tree, nothing unpushed, no stated goal) it writes no file and prints no prompt.

### The prompt

At most 25 lines, in full sentences, with absolute paths. It tells the next agent to read the handoff file, then check it against `git status` and trust git where they differ. It also repeats the goal, the first next action, the landmines and the command that proves the work is done, so the agent can start even if it cannot read the file.

| It always says | Why |
|---|---|
| Working directory and handoff path, absolute | The next agent may start somewhere else |
| That a worktree is a worktree, and where the main checkout is | Same filenames live on another branch there |
| That uncommitted changes are work in progress | A fresh agent may otherwise discard them |
| Do not push, merge or open a PR until told | A new session starts with no approval. Delete the line if you want to give it |

No secret goes into the file or the prompt: an env var is named, never printed.

---

## Mods

Mods change Claude Code's own interface: a pane, a status line entry, a hook on tool calls. Each is a plugin of its own in the same marketplace, installed on its own, Claude Code only (no Codex).

### plan-progress

A **Plan** pane for a master plan that spans many sessions: its steps, each step's tasks, and how far along each one is.

```bash
claude plugin install plan-progress@jpcasa-skills
```

Start a new session afterwards.

- **Laid out from your docs.** `/plan-progress <request>` (a plans folder, a spec, a PR, a goal) has the agent read what it points at and fill the pane: one step per slice or milestone, each with its tasks, statuses taken from merged PRs, branches and what is on main rather than from checkboxes in the docs. A step that cannot start yet is marked blocked with a note saying why. The empty pane has a field for the same request.
- **Shows where things stand.** The title and overall percentage on top with a bar, then `X of Y steps · X of Y tasks` and when the plan last changed, then an optional one-line note such as the critical path. Each step row keeps one short value on the right, its task count; the step in progress gets its bar, percentage and `X of Y tasks` on a line of their own underneath. Steps weigh by their task count, so a ten-task step moves the overall bar more than a one-task one. The overall bar fills green; step, task and turn bars fill blue.
- **Collapses.** Click a step to open or close its tasks. The step in progress and blocked steps start open.
- **Nests the agent's turn.** The agent's own task list for the turn (`TodoWrite`, the desktop app's task list) shows under the step in progress as `This turn`.
- **Shows what is in progress.** A `Now` block under the overall bar names the step, then the task in progress on its own line, then its bar and how much of this turn is done. A task the agent has reported no progress for takes the share of its turn list that is done (2 of 4 steps is 50%), and the step and overall bars count it; the plan as stored keeps only what the agent reported. The status line shows the same.
- **A band above the prompt.** One row with the plan's percentage, the task in progress, and its bar and percentage on the right, on the terminal and the desktop app. Press it to open the pane; `[-]` collapses it. A mod cannot choose where the app seats its pane, so this is the spot that stays in view.
- **Kept per project.** The plan is stored under the session's project root and comes back in the next session there, pane open. The first prompt of that session tells the agent the plan is there to keep current.
- **Kept current.** `Check against the repo` at the bottom, or `/plan-progress refresh`, has the agent check open steps against the repo and send the changes.
- **Gives the agent a tool.** `mcp__plan-progress__plan` reads the plan back, replaces it (`steps`, each with `tasks`), or changes one step or task by position (`updates`: `status`, `progress` 0-100, `note`). Finishing a step's last task marks the step done.

| Command | Does |
|---|---|
| `/plan-progress` | Opens the pane and prints the plan |
| `/plan-progress <request>` | Opens the pane and asks the agent to lay out the plan from the request |
| `/plan-progress refresh` | Asks the agent to check the plan against the repo |
| `/plan-progress hide` | Closes the pane for this session |
| `/plan-progress clear` | Empties this project's plan |

One plan per project root. Two worktrees of one repo have separate roots, so separate plans.

---

## Repo layout

```
.claude-plugin/
  marketplace.json      marketplace "jpcasa-skills"
  plugin.json           plugin "real-skills" (root of this repo)
.codex-plugin/plugin.json             Codex plugin manifest
.agents/plugins/marketplace.json      Codex marketplace manifest
skills/                 each skill also has agents/openai.yaml (Codex display + invocation policy)
  do-shit/              orchestrator skill + harness (scripts/harness.mjs) + tracker adapters
  changelog/            skill + release-ranges.sh + judge.mjs + tracker adapters
  quick-ask-me/         skill + gate.mjs + CONTEXT/ADR formats
  ask-and-create-specs/ skill + spec-jev.mjs (reuses do-shit's Jev client; also create-spec's script)
  create-spec/          skill only: runs ask-and-create-specs/scripts/spec-jev.mjs
  create-plan/          skill + plan.mjs (lint, Jev judge; reuses do-shit's Jev client)
  wtf/                  skill + wtf.mjs (probe, cite, skew, verdict rules) + tracker, hosting and runtime adapters
  wtf-and-create-ticket/  skill + ticket.mjs (gate on wtf's log, body, one ticket per run; imports wtf's cite and state) + tracker reference
  improve-design/       skill + improve.mjs (moves, worktree and dev server, checks, blind comparison, verdict, pull request)
  solve-merge-conflicts/  skill + solve.mjs (conflicts, hunks, citations, resolutions, outside edits, merge commit, checks, push)
  fix-ci/               skill + fix.mjs (job logs cut to failures, classes, repro, shortcut flags, proof, commit, push, rerun, watch)
  clean-slop/           skill + slop.mjs (scope, checks before and after, cuts past slop, one local commit) + slop catalogue
  review-prs/           skill + review.mjs (citation check, drop rules, verdict, post) + lens checklists + review workflow
  qa-this/              skill + qa.mjs (methods, run, status, comment, report) + env and SQL rules + tracker adapters
  lets-do-uat/          skill + uat.mjs (flows, approval, capture receiver, steps, facts, status, docs, commit, artifact, comment) + tracker adapters
  check-infra-and-migrations/  skill + check.mjs (buckets, statement and infra rules, live reads, verdict, runbook, comment) + rules reference
  promote/              skill + promote.mjs (stages, gates, PR, pinned merge, watch, verify) + probe of branches and workflows
  calibrate/            skill + calibrate.mjs (status, label, apply, revoke) + lib/bar.mjs (the bar)
  handoff-with-prompt/  skill only: no script, no Jev
                        every skill that asks Jev carries scripts/lib/calibration.mjs (kept identical by a test)
                        do-shit, changelog, quick-ask-me, wtf, review-prs, qa-this, check-infra-and-migrations, promote,
                        improve-design, solve-merge-conflicts, fix-ci, lets-do-uat:
                        references/report-style.md; all but do-shit carry their own scripts/lib/jev.mjs + redact.jq
                        (kept identical by a test)
                        every skill that writes or plans code: references/code-style.md (ponytail; kept identical by a test)
agents/                 17 do-shit role agents, the review-prs reviewer and the improve-design critic,
                        spawned as real-skills:<role>
hooks/                  hooks.json + guard-roles.mjs (guards the role agents, the reviewer and the critic) + lib/redact.jq
mods/                   one plugin per mod, each its own marketplace entry
  plan-progress/        hooks/register.tsx (pane, tool, store, turn mirror, /plan-progress) + types/index.d.ts (state contract) + tests/
```

## Develop

```bash
claude plugin validate . --strict
```

```bash
env -u NODE_USE_SYSTEM_CA node --test skills/*/scripts/test/*.test.mjs
```

**Why `env -u NODE_USE_SYSTEM_CA`.** Claude Code sets `NODE_USE_SYSTEM_CA=1` for the commands it runs, and with it every `node` process reads the macOS keychain through `trustd` before it starts. The tests start `node` hundreds of times (`harness.test.mjs` alone about 160), many at once, and `trustd` answers them one by one: on a busy machine a bare `node -e 0` took 15 to 32 seconds instead of half a second, and the suite ran for more than 12 minutes without finishing. No test makes a real TLS call, so the suite does not need the system certificates. Drop the variable for a single skill's tests too: `env -u NODE_USE_SYSTEM_CA node --test skills/<name>/scripts/test/*.test.mjs`.

```bash
bash skills/changelog/scripts/test/release-ranges.test.sh
```

```bash
claude plugin validate mods/plan-progress --strict
```

```bash
claude plugin test mods/plan-progress
```

To try a mod from this checkout: `claude --plugin-dir mods/plan-progress`. The session lays the API types in `mods/<mod>/.claude-plugin/types/` (ignored by git), and `tsc -p mods/<mod>` type-checks it once they are there.

**Copied files.** `changelog`, `quick-ask-me`, `wtf`, `review-prs`, `qa-this`, `check-infra-and-migrations`, `promote`, `improve-design`, `solve-merge-conflicts`, `fix-ci` and `lets-do-uat` must work when installed as a single folder, so they carry copies of `jev.mjs`, `redact.jq` and `report-style.md`. Edit the source (`skills/do-shit/scripts/lib/jev.mjs`, `hooks/lib/redact.jq`, `skills/do-shit/references/report-style.md`), copy it over the others, and `sync.test.mjs` confirms they match. The same goes for `skills/calibrate/scripts/lib/calibration.mjs`, copied into every skill that asks Jev, `skills/do-shit/references/code-style.md`, copied into every skill that writes or plans code (its agent block goes verbatim into the build and plan agents, checked by `agents.test.mjs`), `skills/fix-ci/scripts/lib/flags.mjs`, copied into `clean-slop`, and `skills/qa-this/scripts/lib/env.mjs`, copied into `lets-do-uat`.

**Calibrating a Jev question.** Each script lists its unproven questions (for `ask-and-create-specs`, thresholds) in an `UNCALIBRATED` set and logs every answer as a case record with its threshold, direction and unsafe side. [`/real-skills:calibrate`](#calibrate) reads those records and switches a question on per machine. Removing an id from the set switches it on for everyone who installs the plugin: do that only with evidence from more than one machine. A new question needs a case record (see `kase(...)` in any script) and a line in `skills/calibrate/scripts/lib/catalog.mjs`; `sync.test.mjs` fails until both exist.

**Releasing.** Bump `version` in `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json` in any PR that changes what the plugin ships. `claude plugin update` compares that string, not the commit: with the version unchanged it reports "already at the latest version" and installed copies keep the old files.

**Adding a skill:** create `skills/<name>/SKILL.md` (frontmatter `name`, `description`, optional `argument-hint`) and `skills/<name>/agents/openai.yaml` for Codex, then add it to the tables at the top of this file and to the `description` in `.claude-plugin/plugin.json`.

## License

MIT. `skills/quick-ask-me` and `skills/ask-and-create-specs` build on [mattpocock/skills](https://github.com/mattpocock/skills) (MIT): their interview style follows `grill-with-docs`, the glossary format follows `domain-modeling`, and `references/CONTEXT-FORMAT.md` and `references/ADR-FORMAT.md` are adapted from `domain-modeling`.
