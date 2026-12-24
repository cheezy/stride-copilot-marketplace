# Releasing / syncing the marketplace

This marketplace **vendors a pinned copy** of each plugin's tree under `plugins/<name>/`, and the catalog at [`.github/plugin/marketplace.json`](.github/plugin/marketplace.json) records each plugin's `version`. Because the plugin files live in this repo (not behind an external URL), a new upstream plugin release does **not** reach marketplace users until the vendored copy and the catalog version are re-synced here.

Run this process every time an upstream plugin (e.g. [`stride-copilot`](https://github.com/cheezy/stride-copilot)) cuts a new release.

## Three version numbers to keep straight

These are three independent things — do not sync one to another:

- **Catalog version** — `metadata.version` in `marketplace.json`. Describes the marketplace catalog itself. Bump it only when the catalog structure changes — in practice, only when a plugin is **added** (see [Adding a new plugin](#adding-a-new-plugin)) — not on every plugin release.
- **Plugin entry version** — the `version` on each object in the `plugins[]` array. This **must equal the vendored plugin's own `plugin.json` version**. This is the field that goes stale on a plugin release.
- **Catalog tag series** — this repository's own `git` tags (`v2.35.0` and counting). This series is **independent of the catalog version and of every plugin version**: it advances by one minor bump per release of *this repo*, whether that release was a plugin sync or a new plugin. It is **not** derived from `metadata.version` (which sits far behind, and only moves when a plugin is added) and **not** derived from the plugin's `X.Y.Z`. Never reuse a plugin's version as the catalog tag — the two series collide in shape, and a plugin tag and a catalog tag with the same name point at unrelated trees. Take the next free number in this repo's own series:

  ```bash
  git tag --list --sort=-v:refname | head -1   # highest existing catalog tag
  ```

The README [`Plugins` table](README.md#plugins) also lists each plugin's version for humans — keep it in sync with the plugin entry version too.

## Sync steps

Assume the upstream plugin has just tagged a new version (e.g. `stride-copilot` `vX.Y.Z`). From the repository root:

1. **Re-vendor the plugin tree**, excluding the source `.git` directory and any secret files:

   ```bash
   rsync -a --checksum --delete \
     --exclude='.git' \
     --exclude='.stride' \
     --exclude='.stride_auth.md' \
     --exclude='.env' \
     --exclude='.env.local' \
     --exclude='*.local' \
     --exclude='.stride-env-cache' \
     --exclude='.stride-changed-files.json' \
     /path/to/stride-copilot/ plugins/stride-copilot/
   ```

   `--checksum` compares file contents: without it `rsync` skips a file whose size and time match, so an edit that keeps a file's length, such as a version bump, can be left out of the copy. `--delete` ensures files removed upstream are also removed from the vendored copy. Never copy `.git`, the `.stride/` runtime dir, `.stride_auth.md`, `.env*`, `*.local`, or the `.stride-env-cache` / `.stride-changed-files.json` runtime artifacts — this repo is **public**.

   This exclude list is **identical to the one in [Adding a new plugin](#adding-a-new-plugin)** below, and to the `stride-codex-marketplace` `RELEASE.md`. Keep all three in lockstep: the plugin repo you rsync *from* sits beside a real `.stride_auth.md`, so this list is the primary containment. Do not rely on the vendored copy's own `.gitignore` catching a stray — that is luck, not design.

2. **Bump the plugin entry version** in `.github/plugin/marketplace.json` so the `stride-copilot` entry's `version` matches the vendored `plugins/stride-copilot/plugin.json` version (`X.Y.Z`).

3. **Update the README `Plugins` table** version cell to the same `X.Y.Z`.

4. **Verify** the source path resolves and the versions match:

   ```bash
   node -e "const m=JSON.parse(require('fs').readFileSync('.github/plugin/marketplace.json')); const p=m.plugins.find(x=>x.name==='stride-copilot'); const v=JSON.parse(require('fs').readFileSync('plugins/stride-copilot/plugin.json')).version; require('fs').accessSync('plugins/stride-copilot/plugin.json'); if(p.version!==v) throw new Error('version mismatch: entry '+p.version+' != vendored '+v); console.log('synced at', v)"
   ```

5. **Check the fleet against the port canon** — this is what stops a stale vendored copy shipping:

   ```bash
   bash ../stride/scripts/check-port-canon.sh
   ```

   Exit `0` is clean. Exit `2` means no verdict was possible: the run proved nothing, its quiet is not a pass, and the sync stops until it can be run. Exit `1` lists the drift, and a line naming a copy vendored from this repo can mean one of two different things — tell them apart before acting:

   - **A stale copy** — the vendored tree is behind its source port. The tell: the port's *own* line for the same rule is clean, or the vendored tree differs from the port (`diff -r` with the same eight excludes the step 1 `rsync` uses, for example `diff -r --exclude=.git --exclude=.stride --exclude=.stride_auth.md --exclude=.env --exclude=.env.local --exclude='*.local' --exclude=.stride-env-cache --exclude=.stride-changed-files.json ../stride-copilot-lite plugins/stride-copilot-lite`). This blocks the sync: go back to step 1 and re-vendor, then re-run this step. Never fix it by editing the vendored tree — that is the whole reason the copies are copies.
   - **A faithful copy of a port-side gap** — the port's own line for the same rule is red too, and `diff -r` as above prints nothing: the copy is byte-identical to the port, and the gap is in the port. Re-vendoring cannot clear it, so it is not this sync's defect. It is the source port's: the fix is the anchor placed beside the port's own statement of the rule, released from the port, then re-vendored here. Do not hold this sync hostage to it and do not hand-edit the copy — record it instead: name the rule and the copy in the sync commit body and in the catalog release notes, as a known port-side gap this release carries. (`stride/docs/port-canon.md` asks that a non-zero result be read as blocking; for a faithful copy the release it blocks is the source port's, and this note is how the catalog makes that visible rather than silent.)

   Compare against the port's working tree, as `rsync` does — not against its last tag; the catalog vendors the port's checkout, so a tag-based diff reports differences that are not drift. A line naming a *port* instead is that port's to fix by placing the anchor beside its own statement of the rule — not by editing an `applies_to` row in the canon, which would only record that the port does not owe what it does. This step sits here, ahead of the commit, because a red result at this point costs one re-run of step 1 and nothing else.

6. **Stage the re-vendored tree and secret-scan it and the whole history**, from the repository root:

   ```bash
   CATALOG_ROOT="$(git rev-parse --show-toplevel 2>/dev/null)"
   if [ -n "$CATALOG_ROOT" ] && grep -q '"name": "stride-copilot-marketplace"' "$CATALOG_ROOT/.github/plugin/marketplace.json" 2>/dev/null; then
     cd "$CATALOG_ROOT"
     git add -A
     SECRET_RE='BEGIN [A-Z ]*PRIVATE KEY\|ghp_[A-Za-z0-9]\{20,\}\|github_pat_[A-Za-z0-9_]\{20,\}\|stride_dev_[A-Za-z0-9+/=]\{30,\}\|stride_prod_[A-Za-z0-9+/=]\{30,\}'
     git --no-pager grep -n -G --cached "$SECRET_RE"
     git --no-pager grep -n -G "$SECRET_RE" $(git rev-list --all)
   else
     echo "REFUSED: not inside a stride-copilot-marketplace checkout. Nothing was staged or scanned; cd into the catalog and run this block again."
   fi
   ```

   **Expect literally zero output from both scans.** Any hit is a real finding — stop, do not commit, and rotate the credential. There is no allow-list to consult and none to widen. A `REFUSED:` line is output too: the block found no catalog to scan, so nothing has passed and the commit below must not run. See [About the secret-scan pattern](#about-the-secret-scan-pattern) for why each clause is shaped the way it is; do not simplify it without re-reading that section.

   Only when both scans printed nothing, commit and push:

   ```bash
   git commit -m "Sync stride-copilot to X.Y.Z"
   git push origin main
   ```

   **The scans and the commit are separate blocks on purpose.** `git grep` prints a hit and carries on, so a single block pasted whole would commit and push whatever the scans had just reported. Its exit status also reads backwards for a gate — `0` means it found a match — so do not chain the commit onto a scan with `&&` or run the block under `set -e`.

   **Stage first, because history alone cannot see what you are about to commit.** `$(git rev-list --all)` lists commits, so the second scan reads committed history only, and the files step 1's `rsync` has just copied in sit in no commit yet. `git add -A` puts every one of them in the index — new files, changed files, and the removal of any file `rsync --delete` dropped — and `git grep --cached` reads the index, which is exactly the tree the commit records. Keep the history scan as well: the index cannot see a credential that an earlier commit added and a later one removed.

   **Run from the root, and without `-I`.** `git grep` searches only the current directory and below, while `git add -A` stages the whole tree, so from a subdirectory both scans would come back empty over files they never read; the `cd` to the top level removes that. And `-I` would skip every file git treats as binary — including any plain-text file a vendored `.gitattributes` marks `binary` or `-diff` — so a credential there would reach the commit with no output at all. Without it, a match in such a file is reported as a `Binary file … matches` line, which is a hit like any other. A compressed archive or non-UTF-8 text is opaque to both scans either way, so a vendored tree should not carry one.

   **The block checks it is in this catalog before it does anything.** Run from inside another git work tree, `git rev-parse --show-toplevel` names *that* repository, so an unguarded `cd` would stage its files and scan a tree that is not the catalog, printing the same nothing a pass prints. Where there is no work tree at all — inside `.git`, or outside any repository — it prints nothing, and `cd ""` succeeds silently in bash, zsh and sh, so the block would run wherever it was pasted. So the block stages and scans only when the top level holds `.github/plugin/marketplace.json` naming `stride-copilot-marketplace`, and otherwise prints a `REFUSED:` line and touches nothing. It skips rather than calling `exit`, which would close the terminal the block was pasted into. `bash scripts/test-scan-guard.sh` re-runs every one of these cases, in bash and zsh, in a throwaway clone it deletes afterwards.

   **Keep `-G`.** `SECRET_RE` is a basic regular expression — its `\|` and `\{30,\}` mean alternation and a repeat count only in that mode — and `git grep` otherwise takes its mode from the operator's `grep.patternType` or `grep.extendedRegexp` setting. Under `extended` or `perl` those characters are literals, the pattern matches nothing, and both scans print the empty output this step reads as a pass. Under `fixed` the whole pattern is one literal string that matches only a copy of its own definition, so a real token goes unreported beside that self-match. `-G` (`--basic-regexp`) fixes the mode on the command line, so the gate means the same thing on every machine.

   **Keep `--no-pager`.** In a terminal, `git grep` starts the pager, and a pager started by the first scan reads the keystrokes of the lines pasted after it — so the history scan is swallowed or mangled and never runs, or worse, `less` treats the pasted text as its own commands. Under git's default `LESS=FRX` that happens on any index hit, however short; with a `LESS` or `core.pager` that drops `-F`, the pager holds the terminal even when the index scan found nothing. `--no-pager` prints straight to the terminal, so a pasted block runs every line it shows. It is an option to `git` itself, so it goes before `grep`, never after.

   **What a hit costs depends on which scan printed it.** The index scan prints `<path>:<line>:` (or `Binary file <path> matches`); the history scan prints `<commit>:<path>:<line>:` (or `Binary file <commit>:<path> matches`). Read the two outputs together, because a token that is already committed and still in the tree is reported by *both*:

   - **A history hit** is already in a commit, normally one that has been pushed, and neither unstaging nor a re-vendor clears it — rotate the credential at once, and stop the release for a human to decide what happens to that history. Every index line for the same path is part of this hit, not a separate, recoverable one.
   - **An index hit with no history hit for the same path** has not left your machine through this repository: `git restore --staged .` unstages the tree, and the fix belongs where the file comes from — the source plugin for anything under `plugins/`, then re-vendor from step 1; this repository's own tree for anything else, since a re-vendor does not touch it — then scan again. Still rotate the credential: the source plugin's own repository may already carry it.

7. **Tag the catalog** with the next free number in *this repo's* tag series — **not** the plugin's `X.Y.Z`, and **not** `metadata.version` (see [Three version numbers to keep straight](#three-version-numbers-to-keep-straight)). Writing `vA.B.C` for that catalog tag:

   ```bash
   git tag --list --sort=-v:refname | head -1   # highest existing catalog tag
   git tag vA.B.C
   git push origin vA.B.C
   ```

8. **Cut the GitHub release** for that tag:

   ```bash
   gh release create vA.B.C --title "vA.B.C" --notes "Sync stride-copilot to X.Y.Z"
   ```

   The tag is `vA.B.C` (this repo's series); the plugin version `X.Y.Z` belongs in the notes, describing *what* the release syncs.

   **Publishing a release requires the user's explicit authorization in that turn.** It creates a public artifact on a public repository, and authorization to perform the sync — or to run any earlier step here — does not carry over to this one. If you have not been told to release in the current turn, stop after step 7 and ask.

   A sync that stops before these two steps leaves the catalog pushed but unreleased. That is the gap this section exists to close, so treat steps 7 and 8 as part of the release, not as optional follow-up.

## Checklist

- [ ] Vendored tree re-synced with `--delete`, no `.git` / secret files copied
- [ ] `marketplace.json` plugin entry `version` == vendored `plugin.json` version
- [ ] README `Plugins` table version updated to match
- [ ] Verify command prints `synced at X.Y.Z`
- [ ] Port-canon drift check run; every line naming a copy vendored from this repo is gone, or is classified as a faithful port-side gap and recorded in the commit body and release notes
- [ ] From the repository root, tree staged with `git add -A`, then both secret scans — the staged tree (`--cached`) and the history — return zero output, before the commit block runs
- [ ] Committed and pushed
- [ ] Catalog tagged `vA.B.C` — next free number in this repo's series, not the plugin's `X.Y.Z` — and the tag pushed
- [ ] GitHub release cut for `vA.B.C`, with the user's explicit authorization in that turn

## Adding a new plugin

The **Sync steps** above re-version a plugin that is *already* in the catalog. Adding a **new** plugin is a different flow: you create a fresh vendored copy and a new `plugins[]` entry, and — because the catalog's content changes — you bump `metadata.version`. Use this when registering a plugin for the first time (e.g. how `stride-copilot-ideation` was added alongside `stride-copilot`).

Assume the new plugin `<name>` has a tagged release `vX.Y.Z`. From the repository root:

1. **Vendor the new plugin tree** into a fresh `plugins/<name>/`, excluding `.git`, the gitignored `.stride/` runtime dir, and any secret files:

   ```bash
   rsync -a --checksum --delete \
     --exclude='.git' \
     --exclude='.stride' \
     --exclude='.stride_auth.md' \
     --exclude='.env' \
     --exclude='.env.local' \
     --exclude='*.local' \
     --exclude='.stride-env-cache' \
     --exclude='.stride-changed-files.json' \
     /path/to/<name>/ plugins/<name>/
   ```

   Never copy `.git`, the `.stride/` runtime dir, or any secret file — this repo is **public**.

2. **Add a new `plugins[]` entry** to `.github/plugin/marketplace.json` with `name`, a concise one-line `description`, `version` (`X.Y.Z`, equal to the vendored `plugin.json` version), and `source` (`./plugins/<name>`). Leave the existing entries untouched.

3. **Bump `metadata.version`** (a minor bump) — adding a plugin changes the catalog content. This is the key difference from a version sync, which leaves `metadata.version` alone.

4. **Add a README `Plugins` table row** for the new plugin, matching the entry's version and description.

5. **Verify** every entry's `version` equals its vendored `plugin.json` version and every `source` resolves:

   ```bash
   node -e "const m=JSON.parse(require('fs').readFileSync('.github/plugin/marketplace.json')); m.plugins.forEach(p=>{const v=JSON.parse(require('fs').readFileSync(p.source.replace(/^\.\//,'')+'/plugin.json')).version; if(p.version!==v) throw new Error(p.name+' entry '+p.version+' != vendored '+v); require('fs').accessSync(p.source.replace(/^\.\//,'')+'/plugin.json')}); console.log('all '+m.plugins.length+' plugins resolve and versions match')"
   ```

6. **Check the fleet against the port canon**, exactly as in the [Sync steps](#sync-steps). A newly vendored copy is a copy from its first commit, not from its first re-sync, so it answers to the same check — and catching a stale one here costs a re-run of step 1 rather than a follow-up release.

   ```bash
   bash ../stride/scripts/check-port-canon.sh
   ```

7. **Stage the new plugin tree and secret-scan it and the whole history**, from the repository root, exactly as in [Sync steps](#sync-steps) step 6:

   ```bash
   CATALOG_ROOT="$(git rev-parse --show-toplevel 2>/dev/null)"
   if [ -n "$CATALOG_ROOT" ] && grep -q '"name": "stride-copilot-marketplace"' "$CATALOG_ROOT/.github/plugin/marketplace.json" 2>/dev/null; then
     cd "$CATALOG_ROOT"
     git add -A
     SECRET_RE='BEGIN [A-Z ]*PRIVATE KEY\|ghp_[A-Za-z0-9]\{20,\}\|github_pat_[A-Za-z0-9_]\{20,\}\|stride_dev_[A-Za-z0-9+/=]\{30,\}\|stride_prod_[A-Za-z0-9+/=]\{30,\}'
     git --no-pager grep -n -G --cached "$SECRET_RE"
     git --no-pager grep -n -G "$SECRET_RE" $(git rev-list --all)
   else
     echo "REFUSED: not inside a stride-copilot-marketplace checkout. Nothing was staged or scanned; cd into the catalog and run this block again."
   fi
   ```

   **Expect literally zero output from both scans.** Any hit is a real finding — stop, do not commit, and rotate the credential. Staging first matters even more here: the new plugin tree is entirely untracked, so the history scan alone sees none of it, and only the staged-tree scan (`git grep --cached`) reads it before the commit. This is the same pattern as the [Sync steps](#sync-steps); keep the two identical, and read step 6 there for why the blocks are separate, why the block refuses to run outside this catalog, why the scan runs from the root without `-I` and with `-G` and `--no-pager`, and what an index hit costs against a history hit. See [About the secret-scan pattern](#about-the-secret-scan-pattern).

   Only when both scans printed nothing, commit and push:

   ```bash
   git commit -m "Add <name> as a marketplace plugin"
   git push origin main
   ```

### Add-a-plugin checklist

- [ ] New plugin vendored into `plugins/<name>/`, no `.git` / `.stride` / secret files copied
- [ ] New `plugins[]` entry added (existing entries untouched), entry `version` == vendored `plugin.json` version
- [ ] `metadata.version` bumped (minor)
- [ ] README `Plugins` table row added
- [ ] Verify command prints `all N plugins resolve and versions match`
- [ ] Port-canon drift check run; the new vendored copy does not appear in its output, or appears only as a faithful port-side gap that is recorded
- [ ] From the repository root, tree staged with `git add -A`, then both secret scans — the staged tree (`--cached`) and the history — return zero output, before the commit block runs
- [ ] Committed and pushed

## About the secret-scan pattern

The scan in both flows above is one pattern; keep them identical. Each clause is shaped deliberately, and simplifying any of them reintroduces a bug this repo has already had.

| Clause | Why it is shaped this way |
|---|---|
| `stride_dev_[A-Za-z0-9+/=]\{30,\}` | **This repo's own product tokens.** A real Stride bearer token is **always exactly 43** characters after the prefix — the generator is `:crypto.strong_rand_bytes(32) \|> Base.encode64(padding: false)`, so the length is fixed, and `Base.encode64` (not `url_encode64`) emits the `A-Za-z0-9+/` alphabet, never a run-breaking `_` or `-`. The vendored plugins carry ~12 synthetic fixtures (`stride_dev_PRODUCTIONTOKEN`, `stride_dev_TEST_TOKEN_FOR_SMOKE_TEST_ONLY`, `stride_dev_your_token_here`, …) whose longest unbroken run is **15** characters — every one is either short or broken by an `_`. The `{30,}` bound sits between 15 and 43, so it catches every real token and reports none of the fixtures. A bare `stride_dev_` clause would fire on all 12, and a scan that is always red is a scan everyone learns to ignore. |
| `stride_prod_[A-Za-z0-9+/=]\{30,\}` | Same reasoning for production tokens. |
| `BEGIN [A-Z ]*PRIVATE KEY` | Matches `BEGIN RSA/EC/OPENSSH/… PRIVATE KEY`. It is **not** `BEGIN .*PRIVATE KEY`, because `.*` matches the literal `.*` in this file — the old pattern reported *this document* as a leak on every run, forever, via `git rev-list --all`. `[A-Z ]*` cannot match `.` or `*`, so the pattern no longer finds itself. |
| `ghp_[A-Za-z0-9]\{20,\}` / `github_pat_[A-Za-z0-9_]\{20,\}` | Real GitHub tokens, not the bare prefixes. The bare form matched this file's own prose and the pattern text itself. |

Two consequences worth keeping:

- **Zero output is the pass condition.** There is no `| head` and no `grep -v` allow-list, because the pattern excludes fixtures and self-matches structurally rather than filtering them after the fact. An allow-list rots as fixtures are added; a shape-based bound does not.
- **The pattern runs as two scans, and neither alone is enough.** `git grep --cached` reads the staged tree — exactly what the commit will record, including everything step 1 has just re-vendored, which sits in no commit yet. `git grep ... $(git rev-list --all)` reads every commit, so a token committed and later removed is still caught, but it cannot see the uncommitted tree at all. That is also why a self-matching pattern is unacceptable: it would be permanently red in both.

To re-validate after editing the pattern: plant a self-describing fake token in a scratch file — 43 unbroken letters and digits after the prefix, with no `_` or `-`, which would break the run the `{30,}` bound measures — stage it, confirm the staged-tree scan reports it, unstage and delete it, and confirm both scans then return nothing.
