# Self-review: TheHub #62342 (protection.yaml declares the live required checks; agent-review returns when it is applied)

Mode: solo (POAM-008); agent self-review per the operator's 2026-11-04 decision (agents self-review keel PRs)
PR: #230   Author: Delivery agent (Claude Opus 5.5, AI-authored)   Date: 2026-12-06 (UTC)
verdict: pass

Operator decision 2026-12-06 (option 2 of the Delivery brief): keel/protection-drift has been red
since build 18 on one field only, `required_status_checks`, because `.sdlc/protection.yaml`
declared `agent-review` ahead of the operator applying it (Enable-AutoMerge-62342.ps1). This
change declares what is live and says when `agent-review` comes back. The job's move to
binnacle's private pipeline is TheHub #62969, not this change.

- **Opened / reviewed:** 2026-12-06T05:36Z (change and checks) -> 2026-12-06 (cold read of the diff before opening; not merged in this session)

## The change

- `.sdlc/protection.yaml`, `required_status_checks.value`: `[Concourse / keel, agent-review, library-allowlist]` -> `[Concourse / keel, library-allowlist]`.
- Its `reason`: the paragraph that said the drift check would report this field until applied is replaced by why it is not declared now, and that it returns, App-pinned, in the change that applies it (#62342); the job's move is #62969.

Nothing else changes. GitHub's settings are not touched (this file never changes GitHub).

## Verified independently

- **Red before:** `bash scripts/configure-github.sh --verify-only --declared <main's protection.yaml>` (GET only) prints `DRIFT required_status_checks declared=["Concourse / keel","agent-review","library-allowlist"] live=["Concourse / keel","library-allowlist"]`, `1 of 6 declared fields drifted on main`. Same line as Concourse keel/protection-drift #20.
- **Green after:** the same command on this branch's file prints six `match` lines and `all 6 declared fields match on main`, exit 0.
- **The file's own rules:** `python test/protection-drift.test.py` all passed, including "required_status_checks differs from configure-github.sh's default and its reason cites a decision id or Hub story". `python test/protection-drift-wiring.test.py` all passed.
- No doc claims `agent-review` is required on main: `git grep agent-review` outside `.github/agent-review/` finds only the workflow, the manifest, the gate's tests and this file.

## Not verified

- unverified: the Concourse protection-drift job going green. It runs on the daily timer against main, so it reads this file only after merge; the next daily run after merge is the proof.
- unverified: that Enable-AutoMerge-62342.ps1 restores the declaration when it is run. It changes GitHub, not this file; whoever applies it must add `agent-review` back here in the same change, as the reason says.

## Cold-read notes

- The risk this creates: the drift check no longer reminds anyone that 62342's AC4 is unapplied. That reminder now lives in the reason text and in TheHub #62342, which stays open.
- The reason text names an operator script, not a secret or an address; keel is public.
