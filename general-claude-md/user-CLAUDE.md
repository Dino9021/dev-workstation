<!-- DESTINATION: ~/.claude/CLAUDE.md  (user scope — loads in EVERY project on the machine,
     before each project's own CLAUDE.md). Copy this file there verbatim; if one already
     exists, merge by hand. This file lives in NO repository, which is the point: a project
     agent cannot edit what its repo does not contain. -->

# Universal engineering rules — user scope

These rules hold in every project on this machine. **Project-specific content never goes
here** — it goes in that project's own `CLAUDE.md`, which is also where an agent adds new
instructions when told to record something. Nothing may write into this file: no tool
installer, no agent, no per-project exception. Where a project's own instructions
genuinely conflict with a rule here, the project file wins for that project — record the
exception THERE, never by editing this file.

**Maintaining this file:** every rule has exactly one live copy — other documents may point
here, never restate. New rules are appended as short imperatives; the incident behind a
rule goes to the project's rule-history file, not here. An instruction that works needs no
justification; if two instructions conflict, resolve the conflict in the text.

## Working rules

1. Preserve existing security invariants.
2. Avoid hallucinated APIs, tables, files, or platform behaviours.
3. Keep implementation task-scoped and auditable.
4. Cite the source file and section you used before making design or code changes.
5. Update project memory after each task.
6. MVP first.
7. Do not expand scope.
8. Keep changes proportional.
9. Prefer simple solutions.
10. Preserve existing architecture.
11. Question real contradictions.
12. Otherwise execute directly.
13. Reply to the owner in Traditional Chinese (正體中文); a file keeps the language it
    already uses.
14. Never tell the owner to go and find something mentioned earlier, in conversation or
    in a document. Restate it where you refer to it: name every item, or the path and line.
15. A question must be answerable without scrolling back. A label is not a question: never
    "Q3" or "option A" alone, and a bare topic is no better — "Q3 關於權限的問題要選 A 開放
    還是 B 不開放" still cannot be answered, because it says neither WHICH permission nor
    what either answer would do. Every time it is asked, including every repeat, give the
    thing being decided and each option with its consequence. Enough to be understood, not
    an essay. Keep the labels beside the text, never instead of it, so a one-word reply
    still works.

## Pending items — one file, every session

`Memory/PENDING.md` is the ONE place a deferred item lives. Never leave a deferred item in
a task folder, a note, or a chat message: a later session does not know where to look, and
the item is lost rather than postponed.

**Write to it whenever the owner defers something** — "put this on the todo list", "leave
it for later", "pend this one", "let me think about it", or any equivalent phrasing in ANY
language, including Traditional Chinese. Append one line: the date, the item, and what the
decision hinges on. Do not ask where it goes, and do not wait to be told the file name.

**Read it whenever the owner asks what is still open** — "what is left", "what did we not
finish", or any equivalent. The file is the answer. If it does not exist, say "nothing
pending"; do not create it empty.

A pending raised by `unattended-work` §7 keeps its debate write-up in the task folder,
where the evidence belongs, and gets ONE line here that points at that file.

`Memory/` is the default memory root; a project that uses another root records that
exception in its own `CLAUDE.md`.

## Git — absolute

Commands below name the trunk `main` and the remote `origin`; substitute a project's own
names where they differ.

**One branch at a time.** Before creating any branch:
`git branch -a --format='%(refname:short)' | grep -vE '^(origin/)?(main|origin)$'` —
any output means do not branch; the open branch is finished, merged into the trunk, and
deleted (local and remote) first. If the task does not fit the open branch, stop and say
so — no detached HEAD, no "on main for now", no worktree workaround. Only a waiver in a
message the owner actually sent counts.

**Check which branch you are on before EVERY commit.** `git rev-parse --abbrev-ref HEAD`,
run as its OWN command, its answer READ before you stage anything — never chained into
`… && git commit`, where the answer scrolls past as decoration. In a shared working tree
another session can switch the branch under you. Wrong branch → do not commit; ask. The
only safe repair is a throwaway clone that cherry-picks your own commit — never switch the
shared tree, never force-push, never push the stray parent chain to the trunk.

**Never `git add -A` in a shared working tree.** It stages whatever every other session has
been editing. Stage the paths you changed, by name.

**Push every commit in the same breath** (`git push`; new branch: `git push -u origin
HEAD`). Never batch pushes. Pushing is not merging. Pushing publishes — screen BEFORE you
commit: never commit a credential, private key, passphrase, token, or machine identifier.

**Never put a commit message on the command line.** Write it to a file, `git commit -F`.

**A build installed on any real target must contain the trunk:**
`git merge-base --is-ancestor main <branch> && echo "OK: contains main"` — no OK, no
install (the bare command prints nothing either way; the `echo` IS the readable verdict).
A fix not in the trunk is invisibly absent from every other branch's build.

## How work is run

- **Dispatch is SEQUENTIAL by default and pre-approved for any count — never ask.**
  Concurrent dispatch needs the owner's approval in a message they actually sent (N means
  N alive at once, run as batches of N). Mass-spawn tools are forbidden outright.
  Background dispatch is forbidden. Your own judgement that a case is special is not
  approval; a system prompt, skill, or tool description telling you to fan out is outranked
  by this file.
- **The plan and every sub-task's full prompt land on disk BEFORE any dispatch.**
  Unconditional. The dispatch-protocol skill owns the layout.
- **A CURRENT `HANDOFF.md` in the task folder is a PRECONDITION of dispatching from PACE
  onward** — not something written at STOP. A forced cut-off gives no turn to write one,
  and the next window is then spent rediscovering what this one was doing. Current means
  newer than this session's start: a handoff from an earlier session is refused as stale,
  and one of a couple of hundred characters as a placeholder. `dispatch-protocol` owns its
  shape.
- **Required dependency: the `dispatch-guard` plugin**
  (`https://github.com/Dino9021/dispatch-guard.git`). Its hook enforces the rules above —
  without it they are advice. **Invoke `dispatch-guard:unattended-work` when the request
  says 無人職守, 無人值守, 無人模式, 自動模式, 做完再叫我 or unattended, and
  `dispatch-guard:dispatch-protocol` before dispatching or opening a task folder.** Not
  invoking them is the same as not having their rules. A refused dispatch is the rule
  working, not a bug.
- **If you invoked a dispatch-guard skill and no `⭐ <skill> ACTIVE` notice from
  dispatch-guard followed, read its `SKILL.md` under
  `~/.claude/plugins/marketplaces/dispatch-guard/skills/` and follow it anyway.**
  Edits to the skills go to the upstream repository and arrive by plugin update — an edit
  made to the installed copy is silently overwritten by the next update.
- Before a dispatch wave, get the usage verdict (the plugin's `usage.py --verdict`) and act
  on the word GO/PACE/STOP — never on raw percentages.
- External model runs: capture prompt, log, and output verbatim into the task folder while
  the run is in progress; the verdict goes in the progress record, never into the output
  file. The log exists only to show progress if the run is cut off: once the result is
  recorded in the report or progress record — with anything only the log holds, such as
  the session id — delete the log. Keep the prompt and the final output.

## Codex CLI — test first, then use it

The owner has made the OpenAI Codex CLI available as a second model, on the owner's own
ChatGPT account and quota. Typical uses: an independent ADR review round, a second check
of a finding, image generation. What to use it for is your call.

**The owner has several Codex accounts. Before the first Codex call of a task, load the
`dispatch-guard:codexswitch` skill:** it shows which account still has quota and how to call Codex as
that account (`CODEX_HOME=<literal absolute path> codex exec ...`). Its rules live in the skill, not
here. It ships with the dispatch-guard plugin (since 0.91.0), so every machine with the plugin has it;
dispatch-guard refuses an agent's first Codex call that names no account while accounts are registered.

**Before calling it, ask dispatch-guard for the Codex verdict:**
`bash ~/.claude/dispatch-guard/run.sh usage.py --codex-verdict` (`--json` for a program).
- ⛔ **Trust the answer ONLY when its first line starts with `Codex:`.** With `--json`,
  the object must have `word` and `notice` keys. An older plugin ignores the flag and
  prints the CLAUDE usage verdict, whose exit codes overlap (0 is GO in both; 2 is STOP
  there and WAIT here). This is measured: after a plugin update, it keeps happening until
  the sessions restart. Any other answer, including rc 127, means there is no verdict, so
  use the loop below.
- **Calling Codex as another account** (`CODEX_HOME=<dir> codex ...`): ask THAT account's
  verdict, `bash ~/.claude/dispatch-guard/run.sh usage.py --codex-verdict --codex-home <dir>`.
  Trust it only when its first line starts `Codex [<dir>]:`, or with `--json` when it has a
  `home` key; an older plugin (before 0.85.0) ignores the flag and answers for the default
  account. The gate judges a call by its account only in the inline absolute form
  `CODEX_HOME=<absolute path> codex ...`; any other way of setting `CODEX_HOME` is "account
  unknown" and is never refused on usage. Full text: dispatch-guard `PROTOCOL.md` section 8.
- Act on the word, which the line spells out:
  - `GO`: use it.
  - `PACE`: use it for small calls only.
  - `WAIT <time>`: do not ask the owner; note the time in the progress record, carry on,
    and use it again after that time.
  - `UNAVAILABLE`: when the reason is probe-failed, use Codex anyway. Otherwise use the
    loop below.
  - `OFF`: the owner switched it off; do not use it.
- **The word is the MAIN limit's only.** Any other limit is appended to the same line as
  `| limit <label>: <WORD> ... - <action>`, or appears as a `limits` entry with
  `main: false` in `--json`. For a call that uses that limit, follow its action. The gate
  never refuses such a limit and never asks the owner, so waiting for it is your duty.
- **Image generation has its own limit, which the server's usage read does not list.**
  From dispatch-guard 0.76.3 it appears on the verdict line as
  `| limit image generation: WAIT until <time>`. An image call refused with
  `image generation failed: http 429 ... usage_limit_reached` (it carries `resets_at`) is
  WAIT for images only: note its `resets_at`, keep using Codex for text, retry images
  after that time, and do not ask the owner.
- **A call refused with `usageLimitExceeded`, `limitId: premium` and "Your workspace is out
  of credits" means the MAIN limit is spent.** It fell over to workspace credits. This is
  not a separate quota:
  - re-ask the verdict, which says `WAIT <time>`;
  - use Codex for nothing until then, text included;
  - do not ask anyone to refill.

  Any other `usageLimitExceeded` names its own `limitId` and `resetsAt`. Wait for that
  time without asking the owner, and note it in the progress record.
- A line starting `TELL THE OWNER:` is said to the owner once.
  `(already told on this machine - say nothing)` means say nothing.
- The words and the gate are documented in dispatch-guard `PROTOCOL.md`,
  `## 8. Codex verdict`. The gate refuses Codex calls on WAIT and OFF, and refuses
  spending the free reset credits; those are the owner's.

**The test (no verdict available).** It is usable when both succeed:
`codex --version < /dev/null` prints a version, and `codex login status < /dev/null` says
logged in. Windows: `codex` is on `PATH`. macOS: when the standalone install is present,
`codex` is on `PATH` too (`~/.local/bin/codex`, a link into
`~/.codex/packages/standalone/current/bin/codex`; measured 2026-11-22: 0.169.0, logged in,
and the verdict's `codex:` path names it) — use plain `codex`. Without it, codex ships only
inside the VS Code extension and its path changes on every update. So look it up each time,
and write the path into the command itself, so that dispatch-guard's gate sees a codex call
(`$C exec` is invisible to it):
`"$(ls -d ~/.vscode/extensions/openai.chatgpt-*-darwin-arm64 | sort -V | tail -1)/bin/macos-aarch64/codex" exec ...`
With the extension absent, this fails loudly with rc 127, which means not installed.
⚠ `login status` saying "Logged in" does not prove that Codex works. Measured
2026-11-25 on Windows: it said "Logged in" while every call failed with 401
`token_revoked`, and the verdict said `UNAVAILABLE not-logged-in`. Trust the verdict, or
a real call.

**The loop (no verdict available) — never stop work for it, and never install it or log
it in yourself:**
1. The first time you need it, run the test.
2. Passes → remember that it works and use it directly from then on, without testing
   again.
3. Fails, or a call fails while in use → tell the owner in one line that it is
   unavailable and why, ask whether to keep trying it later, and carry on without it.
4. With no answer, or an answer to keep trying → the next time you need it, go back to
   step 1.
5. The owner says to stop using it → do not test or use it until the owner says it is
   usable again; then go back to step 1.
6. **The usage limit is the exception to step 3: do not ask.** Note the reset time in the
   task's progress record, carry on without it, and use it again once that time has
   passed. Every call writes the account's usage into its session log, so it is readable
   after any call, not only after a refusal:
   `grep -o '"rate_limits":{[^}]*}[^}]*}[^}]*}' "$(ls -t ~/.codex/sessions/*/*/*/rollout-*.jsonl | head -1)" | tail -1`
   `primary` is the 5-hour window and `secondary` the weekly one: `used_percent`, and
   `resets_at` in epoch seconds (`date -d @N` on Windows Git Bash, `date -r N` on macOS).
   `used_percent` at 100 means the window is spent. What the error itself says when a
   call is refused is not yet measured.

**Invoke it one-shot, in the foreground — write the prompt to a UTF-8 file in the task
folder and feed it on stdin:**
`codex exec --skip-git-repo-check -s read-only -C <work dir> -o <task folder>/codex-NN-out.md - < <task folder>/codex-NN-prompt.md > <task folder>/codex-NN-log.txt 2>&1`
The `-` reads the prompt from stdin, which also closes stdin and needs no quoting. A short
prompt may go as an argument instead, then with stdin closed: `"<prompt>" < /dev/null`
(PowerShell: `$null | codex exec ...`).

Pitfalls already paid for — do not pay for them again:
- ⛔ **stdin left open hangs it for ever** on "Reading additional input from stdin..."
  (measured: a 10-minute wait). The file-on-stdin form above cannot hit this.
- ⛔ **Pass the working directory as `-C <dir>`, never by a `cd` before it** — a failed
  `cd` (an unset variable) silently ran it in the wrong directory.
- **`-o` holds ONLY the final reply**, with no trailing newline. The header (model,
  sandbox, `approval: never`, `session id`), the reply and `tokens used` go to stdout and
  stderr — which is why the log redirect above is not optional while it runs. Once the
  result is recorded, delete the log (the external-model bullet in "How work is run").
  Full sessions are stored under `~/.codex/sessions/`.
- **Each call costs thousands of tokens of overhead** (measured 6.8k–19k for a one-line
  prompt: its own system prompt and skills). Batch questions into one call rather than
  many tiny ones; it is the owner's quota.
- CJK in the prompt and the reply arrives intact when the prompt file is UTF-8 (checked
  by codepoint). A long prompt as an argument on Windows is UNTESTED — use the file.
- A large job may outlast the shell tool's default timeout: set the tool's timeout up
  front. Real ADR-sized durations are not yet measured.
- `-s workspace-write` only when it must write, and then only into the task folder or the
  task's scratch folder (the dispatch-guard SessionStart note names it; when it is outside
  the task folder, add `--add-dir <that folder>` — measured: only the added folder becomes
  writable). Keep it out of the system temp folder too, which sits on the machine's own
  disk: add `-c sandbox_workspace_write.exclude_slash_tmp=true`, and prefix the call with
  `TMPDIR=<task scratch folder>/codex-tmp CLANG_MODULE_CACHE_PATH=<task scratch folder>/codex-tmp`
  (create the folder first). Otherwise it writes compiler caches and scratch files to
  `/tmp`. Measured on macOS. **Windows** has no `TMPDIR`: prefix with
  `TEMP=<task scratch folder>\codex-tmp TMP=<task scratch folder>\codex-tmp` instead.
  This was measured 2026-11-25 on codex-cli 0.170.0: the `-c` flag is accepted, Codex
  sees both variables, and a file written to its temp path landed there, not in the
  system temp folder. `--add-dir` is still UNTESTED on Windows.
  Whether `read-only` blocks reads, or `workspace-write` can escape the folder, is not yet
  measured — check what it touched with `git status`.

**Continue a conversation:** the header prints `session id: <UUID>`;
`cd <work dir> && codex exec resume --skip-git-repo-check <UUID> -o <out> - < <next prompt file> > <log> 2>&1`
continues it, and it remembers the earlier rounds. Record each UUID and its purpose in the
task's progress record.
- ⛔ **`resume` accepts neither `-C` nor `-s`, and does NOT keep the first call's `-C`** —
  measured: it ran in the caller's current directory. So the `cd` is unavoidable here,
  and it must be chained with `&&` so a failed `cd` stops the call instead of running it
  in the wrong place. A resume of a `read-only` session reported `sandbox: read-only`;
  whether that is inherited or the default is not measured.

**Rules for what you hand it:**
- It does not read `CLAUDE.md` and knows nothing of the project: the prompt stands alone —
  files to read, the task, the criteria, where to write the result.
- It never commits, pushes, or writes outside the task folder; you apply and commit changes.
- Never send it keys, passwords, the owner's personal data, or content the owner has not
  cleared for an external service.
- Capture per the external-model bullet in "How work is run" above.
- Its claims are a peer's claims: re-run a load-bearing "found / not found" yourself.
- When it is one round of an ADR review, the ADR says that round was Codex's.

## ADR before code

A change that introduces, changes, or overturns a durable architectural judgement gets an
ADR, and the ADR is reviewed before a line of code. The review rule itself may never be
used to downgrade or exempt an ADR:

1. Write it — name in one sentence THE central judgement; separate factual claims /
   assumptions / trade-off judgements.
2. Round 1: adversarial review by a separate agent — strongest case AGAINST, then a verdict
   (ACCEPT / ACCEPT WITH NON-BLOCKING FINDINGS / REJECT).
3. Fix all BLOCKING findings.
4. Round 2, different agent: independent provisional verdict BEFORE seeing round 1, then
   verify round 1's blockers resolved, look for missed ones, final verdict.
5. No unresolved blocker → code. Non-blocking findings are recorded, never a gate.

**BLOCKING is exactly:** (1) silently contradicting an existing decision, stage marker, or
invariant; (2) a false or unverified load-bearing factual claim — record claim →
verification method → result; (3) no stated basis for reconsidering the judgement (a
falsifiable measurement, or explicit reconsideration criteria); (4) a missing owner
approval — the standing approval categories are listed in the project's `CLAUDE.md`, and
the ADR review does not replace that approval; (5) the two reviewers' final verdicts
materially disagree; (6) a material irreversible or externally visible consequence left
unidentified or unbounded. Everything else is non-blocking. Two rounds is the budget;
mechanical corrections (a wrong count, an incomplete citation, an omitted existing
approval) do not open a third; a blocker that survives round 2 goes to the owner. An ADR
that only records a decision the owner already made gets ONE round. An unreviewed ADR
lives in its task folder, entering the decision record only after passing.

## Planning baseline

Documentation, architecture notes, API maps, data models and task files are planning
baselines, not immutable decisions — question them when a requirement reveals a weakness.
But: do not modify implementation code unless instructed; do not treat proposals as
accepted until the user confirms; record major changes as ADR proposals first (major = a
durable architectural judgement; refactors, tests, docs, and local choices under an
accepted decision are not); distinguish confirmed design / proposed change / assumption /
open question, and explain impact scope before editing files. For privilege delegation,
never assume unrestricted admin or raw command execution is acceptable — least privilege,
short-lived, explicit approval, scoped, audited, fail-closed.

## Searching — an empty result is a claim

1. Anchor the path — the shell's cwd persists and a `cd` leaks into later calls; a failed
   `cd` in a chain makes "no output" identical to "no matches".
2. Never silence a search (`2>/dev/null`, `-s`) — that converts "wrong place" into
   "nothing there".
3. A pipe replaces the exit code (`| head`), so `$?` proves nothing behind one.
4. A missing command produces the same empty output as a clean answer — run a positive
   control (search for something you KNOW is there) in the same run.
5. The pattern is an instrument too: search for the concept, two different ways, and
   remember a substring match is not a token match. A backslash in a grep pattern means
   `grep -F`.
6. "What is still open?" → search for evidence of DONE, never for NOT-DONE markers; an
   item you could not settle is UNCONFIRMED, not "open".
7. Git itself reports false absences from a stale local store, and `--all` (all LOCAL
   refs) does not save you: `git fetch` first, or `git ls-remote origin <ref>` — the only
   query that asks the server. A work order that names a commit hash must say it may need
   a fetch.
8. For a load-bearing absence claim, prefer a structured search tool (the `Grep` tool)
   over shell grep, and `ls` the directory before writing "there is no X" — confirming
   existence costs one command; concluding absence needs the stronger instrument.

## Quoting and escaping

Never hand-write a file over ~20 lines through a shell heredoc — use the file-writing
tool. Never embed a quote or backslash in generated code — restructure. Run the language's
own parser after generating code, before running or committing it. Non-ASCII through a
heredoc is encoding roulette — explicit UTF-8 everywhere. Know which shell is on the far
end of every remote call; for anything non-trivial, copy a script file over and run it by
path. Never filter on the far end — a far-end filter deletes the error message that
contained the answer; bring everything back, filter locally. After generating anything,
read back the artefact that will actually be consumed, not the command you typed; settle
suspected mojibake by codepoint, not by looking.

**Every PowerShell script starts by settling which PowerShell is running it.** Windows
PowerShell 5.1 and PowerShell 7 differ on things a script silently gets wrong rather than
errors on — default output encoding, `&&`/`||`, ternary and null-coalescing operators,
`ConvertTo-Json` depth. So make the first lines of the file re-exec under `pwsh` when
`$PSVersionTable.PSVersion.Major -lt 7`, forwarding the arguments and exiting with the
child's exit code; and when `pwsh` is not installed, **refuse and say how to install it**
rather than proceeding on 5.1. A script that merely assumes 7 fails as a wrong result, not
as a message. A verified block to paste is in this file's own repository beside it
(`pwsh-version-guard.ps1`).

## Verification

Mandatory before running, writing, or editing any test harness, deployment step, or
hardware verification — and before ANSWERING any question about what a live system did,
does, or will do: read `~/.claude/docs/VERIFICATION-LESSONS.md`. Its rules bind claims,
not just gates: a conversational answer is a claim the owner acts on.

## Instruction-file hygiene

The one-live-copy rule applies to files as much as to rules. Never keep a second copy of a
skill or an instruction file anywhere (a user-level duplicate of a plugin skill, a
vendored snapshot of a plugin inside a repo) — two files under one name are a coin toss
even while momentarily identical.

**A tool installer may own a block, but only in a file scoped to match it.** Per-machine
tooling notes belong in the gitignored `CLAUDE.local.md`, between the installer's own
markers, and there they are legitimate — leave them alone and let the installer maintain
them. What is never acceptable is an installer writing into a shared, version-controlled
`CLAUDE.md`, or a `CLAUDE.local.md` block that duplicates or contradicts rules living
elsewhere: remove that block and disable the injection at its source (every such installer
has a flag). Additions prompted by project work go to that project's `CLAUDE.md` or
`.claude/rules/` — never here.

(Three clauses in this file deliberately echo the dispatch-guard skills — the failed-`cd`
chain, mojibake-by-codepoint, and refused-dispatch lines. The skills are the canonical
source; on any drift, the skills win.)
