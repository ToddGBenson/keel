# Self-review — TheHub #62510 (guard-bash.sh: the release-tag readers unescape a backtick body, read PowerShell's $$, and open <# only where a word starts)

Mode: solo (POAM-008); agent self-review per the operator's 2026-11-04 decision, pending the independent review the PO starts
PR: #227 (pair of binnacle #125)   Author: PO builder lane (Claude Opus 5.5, AI-authored)   Date: 2026-11-29 (UTC)
verdict: pass

A second read of #225 / binnacle #123 (TheHub #62331, #62350) found three classes of input that main
refused before #225 and allows since, while the shell runs a tag write: 37 inputs in the review's list.
It also found the lint job red on main. This PR fixes forward and keeps what #225 newly refuses. keel
is public, so this record describes the inputs by class. The literal inputs are corpus rows KB-701
to KB-749.

- **Opened / reviewed:** 2026-11-29T02:25Z (tests committed) → 2026-11-29T04:10Z (cold read of the full diff before this record; not merged in this session)

## The change (`.claude/hooks/guard-bash.sh`)

1. **bash, `tok_awk`:** a backtick body is read after bash's own unescaping.
   - In a body opened inside `"..."`, `\"` is read as the quote bash turns it into, in every state. Before this, the body's quotes were read the wrong way round, and a command between two of them was taken for text.
   - A `\\`, `` \` `` or `\$` in any backtick body, which bash unescapes and this reader does not, is a reading that can be wrong (`\004`).
   - So is a backtick inside a quote inside a backtick body, because bash ends the body there.
2. **PowerShell, `ps_tok_awk`:** in a double-quoted string, `$$` is read as the variable before any `$(`. So `"$$("` opens no subexpression, and `"$$$("` is `$$` followed by one.
3. **PowerShell, `ps_tok_awk`:** a `<#` opens a block comment only where a token starts.
   - In the middle of a bare word it is text, and the reading goes on. A new flag, `tq`, tracks a word made only of quoted strings, after which PowerShell does start a comment.
   - A `<#` with no `#>` now drops nothing and is a reading that can be wrong. Before this, it dropped the rest of the text.
4. **`tag_amb`:** the bare `{` in the case pattern is now `\{`, the same set of characters. This was ShellCheck SC1083, which made lint red on main.
5. **`docs/11-ai-agent-controls.md`:** the release-tag row and the list of readings that can be wrong.

Not changed: `tag_amb`'s judgment, and everything outside the two tokenizers.

## Verified independently

- **Red first.**
  - The tests went in before the fix: c932da7 (27 selftest rows, 37 corpus rows) and 144c7ed (12 more corpus rows of the same classes). The fix is 54c4063, and f72b3d0 adds one line to the docs.
  - At main's hook with the test commits' tests:
    - The 27 new selftest rows, run alone: 17 failed, exit 1. 16 block rows were allowed and 1 allow row was refused, a #225 false positive. The one block row that passes on main is an input #225 newly refuses, kept as a guard.
    - Corpus: 373 entries, 1284 hook runs: 98 failed (the 49 new rows, allowed in both parser modes; no other row failed), 44 open, exit 1.
- **Ground truth.** Every block row was run in bash 5.2.37 or pwsh 7.6.10, with git and gh replaced by stubs that print their arguments to stderr, and the shell runs the tag write in each.
  - The review's stubs printed to stdout. That hid a call inside an assignment, a command substitution or a pipeline, so two inputs it listed as running nothing do write a tag. Both are block rows here.
- **The review's 322 probes.**
  - Each was run through the real hook at this head, as a PreToolUse payload with a feature checkout as cwd, or a main checkout where the probe says so, at most 4 at a time. Each was also run through the shell with the stubs.
  - **Regressions, refused before #225 and allowed at main, with a write:** 42 of 42 refused.
  - **Newly refused by #225, with a write:** 47 of 47 refused.
  - **Refused by both:** 162 of 162 refused.
  - **Old holes of these classes:** 11 refused; 7 out-of-scope holes are still allowed, as on main.
  - **New refusals of a no-write input:** 1 that both earlier versions allowed (an escaped nested backtick that echoes a tag command). 2 more that main refused before #225 (PowerShell `<#` with no `#>`, and `$x = 1<#...`).
  - #225's false positives: 2 are allowed again, 8 are still refused.
- **Hooks identical.** `cmp` reports `guard-bash.sh`, `guard-write.sh` and `session-brief.sh` identical to binnacle's at the pair's head, and the `guard-bash.sh` sha256 is a0fc5ad0… in both repos. `selftest.sh` differs by design, and both PRs add the same 31 lines to it.
- **Full selftest, Git Bash 5.2.37, in 4 shards** (each check row once; the assertions outside `check()` in every shard): 891 rows (883 check rows and the 8 assertions outside `check()`), 0 failed, each of the 4 shards exit 0 (Git Bash, 2720 s; the hook and the selftest are unchanged since 54c4063, where it ran).
- **Corpus, this head, both parser modes:** 373 entries, 1284 hook runs, 0 failed, 44 open (the same 44 as main), exit 0.
- **Lint:** `ci/scripts/shellcheck.sh`, the Concourse `lint` task's script, with ShellCheck v0.10.0 (the CI image's version, the official release binary):
  - main: exit 1 (SC1083 at guard-bash.sh:2464);
  - here: exit 0;
  - `bash -n` over every `*.sh`: 34 files, 0 failed.
- **The other PR-check suites, Git Bash:** every other `test/*.test.py`, the node test and the agent evals pass, `hook-tag-timing` and `hook-heredoc-timing` included. 4 fail here and fail the same way on main: hook-deadline, hook-fail-closed and hook-write-fail-closed (`os.symlink` needs a Windows privilege), and validate-pipeline (its subprocess output is None on this host). CI runs them.
- **CI at f72b3d0:** Concourse `pr-checks` passed ("Verified: pr-checks passed"). GitHub Actions `unit-suites` on ubuntu passed, with the selftest at 891 passed, 0 failed, and the corpus at 373 entries, 1284 hook runs, 0 failed, 44 open. The record commit after it adds only this file.
- **Merge order:** `git merge-tree` with keel #226 (eb6d7a5) exits 0, with no conflict.

## Agent findings

- developer · security-engineer · qa-engineer: not run by the builder. The PO starts the independent review.

## Not verified

- Linux, the python:3.13 pr-checks image and mawk were not run on this host, because this work is docker-free. The Linux runs are CI's (above).
- bash 3.2 (macOS) was not run.
- hook-deadline, hook-fail-closed, hook-write-fail-closed and validate-pipeline cannot run on this host (see above). CI runs them.
- PowerShell 5.1 was not measured. The `$$` and `<#` rules were measured with pwsh 7.6.10 only.
- The blunt judge's new false positive is measured on one input. Other ordinary commands holding an escaped backtick or backslash in a backtick body, next to a release-shaped word and a tag-writing word, would be refused too. Unverified how common that is.

## Cold-read notes

- The `\"` rewrite runs before every other branch of the main loop, including the unprovable-comment state (`cm`). This is right because bash unescapes the whole body text first, but it means a `\"` inside a single quote inside such a body becomes `"`, which is still text there.
- `indqbt()` is true when any open backtick level was opened inside `"..."`. A backtick inside a `$( )` inside a quoted backtick is unescaped once by the outer body, as bash does. A further level of escaping is a `\\`, which is reported as unreadable.
- The PowerShell `tq` flag is saved and restored across a `"$( )"` body (`ftq`), so a `<#` after `"$(...)"` gets the same reading as after any other quoted word.
- Expression mode (`$x = 1<#...`) stays stricter than PowerShell, which reads a comment there. It is one of the two no-write refusals above, and main refused it before #225.
