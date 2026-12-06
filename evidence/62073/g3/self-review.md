# Self-review — TheHub #62073: keyed signatures bind repository, tag and commit (61779 B, verifier half)

PR: #229 (binnacle pair: ToddGBenson/binnacle#128)   Author: Claude Opus 5.5 (AI-authored)   Date: 2026-12-06
Story: 62073 is the Concourse `release` job for binnacle. Its four replay/rollback criteria from
the review of #206 / binnacle #103 must close **before** `--key` is wired, and they live in this
platform-owned verifier. The job itself is a later change (the story is split: its G5 approval
source cannot be a `production` environment review on a private repository, and needs an
operator decision first).

verdict: pass

## The change

`scripts/platform-release.sh`:
- **`statement`** (new): writes the release statement a keyed signer signs, five LF lines:
  `platform-release-statement/v1`, `repo:` (lowercased), `tag:`, `commit:` (read from the
  repository, never given) and `manifest-sha256:`. Each field is validated first (an `OWNER/REPO`
  slug, `git check-ref-format`, 40 hex), so no value can add a line or a field.
- **`verify --key`** now rebuilds that statement from `--repo`, `--tag`, the commit the tag
  resolves to and the manifest, through the same function, and checks the signature over it. It
  never reads a statement from the release. A bundle presented under another tag (same commit or
  later), another repository, or made over the bare manifest, does not verify.
- **`--trusted-ref HEAD` is refused in keyed mode**, before any git or cosign work: the key is read
  from the trusted ref, and HEAD is whatever is checked out. Keyless still accepts HEAD.
- **`--insecure-ignore-tlog=true`** in keyed mode: keyed releases are trusted for the key on the
  trusted branch and the statement, not a log entry. Measured with cosign 3.1.3: without it, a key
  signature is not checked at all until Sigstore's TUF root is fetched.
- Nits from #206: an empty or whitespace-only `.github/cosign.pub` now exits with a `REFUSED:`
  line (it exited 1 silently: `grep -v` exits 1 on no lines, and pipefail ended the script);
  `--key=PATH` and `--key --` are tested; the header no longer calls keyed mode "the same".
- Temporary files (the key copy, the statement) go through one EXIT trap.
- **The tag is looked up exactly** (review B1, added after the first review). `statement` and
  `verify` (both modes) resolve the tag through one function, `resolve_tag`: `git
  check-ref-format refs/tags/TAG`, then one `git for-each-ref` read that must list exactly
  `refs/tags/TAG` with no symref target, and only that ref's object is peeled to a commit. The
  first version used `git rev-parse refs/tags/TAG^{commit}`, git's loose lookup, which resolved a
  describe name (`v9.9.9-1-g<sha prefix>`), a tag named `refs/tags/v2.0.0` for `v2.0.0`, a branch
  named `refs/tags/v3.0.0` for `v3.0.0`, `V1.3.0` for a loose `v1.3.0` on a case-insensitive
  filesystem, and a symbolic ref under `refs/tags/` that follows a branch. So the header's "the
  commit is read from DIR" and this record's "a tag the repository does not hold is refused" were
  false until this change.

Keyless is unchanged: its cosign argv test is untouched and passes.

## Verified independently

Review B1 (commits b50b531 and 2a69f37 add the tests, 96c10cd the fix):

- **Red on e37396b's script:** the B1 tests committed first, the script still e37396b's, on this
  Windows host: **rc=1, `16 FAILED`, 121 `[ok]`**. For each of the five names (describe name,
  `refs/tags/refs/tags/v2.0.0`, branch `refs/tags/v3.0.0`, `V1.3.0`, symbolic `v4.0.0`) three
  checks fail: `statement` wrote a statement, and `verify --key` (with a forged statement) and
  keyless `verify` reached cosign and passed. The 16th, a name with a `^{commit}` suffix, was
  already refused, under the "not in the repository" message rather than "not a valid tag name".
- **Green with the fix:** Windows host **rc=0, 137 `[ok]`, `all passed`**; python:3.13 container
  (`--network none --cpus 2 --memory 2g`, under the shared docker-test lock, PyYAML installed
  offline from the hash-pinned `ci/requirements.txt`): **rc=0, 137 `[ok]`, `all passed`**. On
  Linux the case check is a guard (the filesystem is case-sensitive, so the old lookup also
  refused it). The same container on e37396b's script: **rc=1, `12 FAILED`, 125 `[ok]`**, the
  other four names' three checks each.
- ShellCheck 0.10.0 (`koalaman/shellcheck-alpine:v0.10.0`, `-S warning`) on the fixed script:
  clean, rc=0. `test/supply-chain.test.py`, `test/test-manifest.test.py`,
  `test/self-review-docs.test.py` and `node test/selfreview-check.test.js` pass on the host.

The first review's evidence, at e37396b:

- `test/platform-release.test.py` in python:3.13 (the CI image), `--network none`,
  `--cpus 2 --memory 2g`, under the shared docker-test lock: **rc=0, 120 checks `[ok]`, `all passed`**.
- **Red on the old code:** the branch's test file against origin/main's
  `scripts/platform-release.sh`: **rc=1, `22 FAILED`**: every `statement` check (no such
  subcommand), the keyed pass over the statement, `--insecure-ignore-tlog=true`, the HEAD and
  branch-carrying-its-own-key refusals, the empty/blank-key REFUSED line, and the four
  bare-manifest checks: one bundle over the bare manifest VERIFIED for v1.2.0, for a second tag
  on the same commit, for a later tag with the same platform files, and for another repository.
  That is the replay/rollback the #206 review found, reproduced on main.
- **End to end, offline, with the real cosign** the pipeline pins (3.1.3 linux-amd64, sha256
  `4629c757…7f71`, checked against the publisher's `cosign_checksums.txt`) and a THROWAWAY key pair
  made in the container (never the transit key, never Vault), `--network none`: **rc=0, 17 of
  17**: `cosign public-key` of the signing key equals `.github/cosign.pub` on main (and a different key is caught as a mismatch);
  manifest on the tag's tree; `statement`; `cosign sign-blob --key --tlog-upload=false
  --use-signing-config=false` over the statement (the bundle has no log entry); `cosign
  attest-blob` SLSA provenance over the manifest, same key and flags; `verify --key --trusted-ref
  main --tree` passes; `verify-blob-attestation` passes against main's key. Refused: the same bundle
  under a second tag on the same commit, under a later tag, for another repository; an altered
  manifest; a bundle over the bare manifest; `--trusted-ref HEAD`; a checked-out branch carrying its
  own key (HEAD refused; against main's key, its signature does not verify).
- ShellCheck 0.10.0 (binnacle's shellcheck task image, on the identical script): clean at
  severity >= warning. Three info notes on new lines, all of kinds the script already carries:
  SC2018/SC2019 on `tr 'A-Z' 'a-z'` (the slug is checked ASCII-only first, so A-Z is exact) and
  SC2015 on `[ ] && [ ] || die`, the form `verify` already uses.
- binnacle's `scripts/platform-release.sh` and `test/platform-release.test.py` are byte-identical
  to keel's on both branches (sha256 `a51784de…` and `60c47378…`), as they were before.
- keel's shellcheck task and lint and test stages, in their CI images: shellcheck (`koalaman/shellcheck-alpine:v0.10.0`) clean, 34 files at severity >= warning;
  `STAGE=lint` rc=0 (15 of 15 lint-stage test files); `STAGE=test` rc=0 (27 of 28 test files
  passed; 1 not run, `test/selfreview-check.test.js`, which needs node and the python:3.13 image
  lacks it, as in CI). Each stage ran on its own fresh checkout of the branch.

## Not verified

- The release signing key has signed no release yet: the release job is a later change, and
  this one never touches Vault. The e2e stands a local key in for it; cosign's hashivault provider
  is exercised for the first time by that job.
- No consumer passes `--key` yet: binnacle's `verify-artifact` still verifies keyless with
  `--trusted-ref HEAD`, which this change leaves accepted. The job's change moves it to
  `--key --trusted-ref main`.
- The offline end-to-end with the real cosign was not re-run after the B1 fix (2026-12-06 ~02:50Z).
  The fix changes only the tag lookup, which runs before cosign, and the stubbed suite covers it;
  the e2e's 17 checks above are e37396b's.
- Two constraints on the release job's slice, not this one (review nits N1, N2): the job must
  pass `--trusted-ref main` literally, never a parameter; and an attestation made with the same
  key must not stand in for the release signature (attest only the manifest, which no statement
  equals, or have the job require a plain message signature over the statement).

## Cold-read notes

- The statement is the security boundary now, so read `write_statement` first: each field is
  validated before it is printed (slug regex, `git check-ref-format`, 40 hex, a 64-hex digest),
  so no input can add a line, and the format line is fixed at `v1` with a comment saying a
  changed format gets a new version rather than a new meaning.
- `verify --key` takes the commit from `resolve_tag`: the ref named exactly `refs/tags/TAG` in
  the repository it was given, the same read `statement` and keyless `verify` use; the statement
  never comes from the release assets. A cold reader should confirm that no code path reads a
  statement file, and that no other `rev-parse` of a tag name remains.
- The repository is lowercased in the statement because GitHub names are case-insensitive; the
  tag is not (git tags are case-sensitive, and `resolve_tag` refuses a tag the repository does
  not hold under that exact name). Tests pin both: the repository's case passes, and `V1.3.0`
  for a loose `v1.3.0` is refused.
- `--insecure-ignore-tlog=true` reads as alarming. In keyed mode it is the decision recorded in
  binnacle ADR-0001 D3: there is no log entry to check, and without the flag cosign 3 will not
  check a key signature offline at all. Keyless mode does not pass it (its argv test is unchanged).
- The HEAD refusal is keyed-only on purpose: keyless verification trusts the workflow identity in
  the certificate, not a key on the checked-out tree, and binnacle's `verify-artifact` still
  calls keyless with HEAD until the release job's change moves it.
