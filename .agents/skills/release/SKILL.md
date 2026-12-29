---
name: release
description: Use when preparing or publishing a new release of ClassRegistry — covers release notes, version bump, build, PyPI upload, and GitHub release creation
---
# Release

## Phase 1 — Research & draft (before touching any files)

### 1. Gather changes since last release
```bash
# Latest release (prints nothing if there is none)
gh api 'repos/{owner}/{repo}/releases?per_page=100' --jq '[.[] | select(.draft | not)][0].tag_name // empty'
# Latest release without GitHub's pre-release flag (prints nothing if there is none)
gh api 'repos/{owner}/{repo}/releases?per_page=100' --jq '[.[] | select((.draft or .prerelease) | not)][0].tag_name // empty'
# All commits since <last-tag>
git log <last-tag>..HEAD --oneline
```
`<last-tag>` is the first tag printed. The exception is a version without a pre-release segment (`4.0.0`, not `4.0.0a2`) following one or more with: where the two tags differ, it takes the second, so its notes cover the whole pre-release cycle for readers who skipped it. Ask the developer which version they're aiming for if they haven't said. Where the tag you need prints nothing, nothing earlier has shipped: drop `<last-tag>..` from every range below and gather the whole history.

### 2. Look up PR and issue context
For every merge commit, extract the PR number and fetch its description:
```bash
git log <last-tag>..HEAD --oneline --merges
gh pr view <number> --json title,body,labels
```

For every `#<number>` reference in commit messages, fetch the issue:
```bash
gh issue view <number> --json title,body,labels
```

### 3. Draft release notes
Using the commit list, PR descriptions, and issue context, draft the release notes following the _Writing Release Notes_ guide below, and write them to `release-<version>.md` in the repo root (gitignored; steps 7 and 11 read it). Name it for the likely version, and rename it if the version confirmed at the Phase 1 stop differs. When a bullet relates to a GitHub issue, prefix it with `[#number]`. Run the `nz-english` skill on the draft, then present it to the developer for review and incorporate feedback before proceeding.

### 4. Recommend version number
Based on the changes, recommend a semver bump:
- **major** — breaking changes
- **minor** — new features or behaviour changes, fully backwards-compatible
- **patch** — bug fixes only

Where the latest release and the next version share a pre-release cycle, bump only the pre-release segment (`4.0.0a2` → `4.0.0a3`) unless the developer says otherwise.

### 5. Gate: breaking changes require a migration guide
A **breaking change** is anything that makes previously-working code fail — at runtime, or under a type checker. Undocumented behaviour someone relied on still counts; "only a couple of users" measures blast radius, not compatibility.

A major version bump of a runtime dependency is also breaking: the release moves `[project] dependencies` onto a major the last release didn't require (check `git diff <last-tag>..HEAD -- pyproject.toml`). Dev groups never reach users, so they don't count. The bump counts whether or not our own code changed, because it can conflict with whatever else a user's environment installs. We don't audit which packages those are, or look for a known conflict to justify the label; the bump is the signal. If this release has no breaking change, skip to the stop below.

**First, settle the version.** Step 4 defines minor and patch as *fully backwards-compatible*, so a breaking change in anything but a major contradicts it. When that happens, stop and put it to the developer: bump to major, or keep the smaller bump and record why in an ADR. Neither pick it for them nor draft around it — the answer decides which guide the rest of this step is about, and a release drafted for one version and linked to another ships broken.

**Then the guide.** One guide per major line, `docs/upgrading_to_v<major>.rst` — never a per-minor page. `<major>` is the major being released, or, for a break shipped in a minor or patch, the major line it lands on.

It must:
- **cover *this* release's breaking change.** A guide left over from an earlier release satisfies nothing — its existence is what makes this the easy check to fake. A break shipped in a `.3.0` gets its own section in `upgrading_to_v<major>.rst`, headed by the version that introduced it.
- exist, be listed in the `docs/index.rst` toctree, and be linked from the upgrade-alert listing in **both** `docs/index.rst` and `README.rst` — the two carry the same listing and drift apart easily. The link syntax differs by file: `docs/index.rst` uses a Sphinx `:doc:` role targeting `upgrading_to_v<major>`; `README.rst` uses an absolute link to the published page, `` `Upgrading to ClassRegistry v<major> <https://class-registry.readthedocs.io/en/latest/upgrading_to_v<major>.html>`_ `` — the `:doc:` role renders as raw text on GitHub, where the README is read, and a relative link breaks on PyPI, which renders it too.
- follow _Writing a Migration Guide_ below.

**If any of that is missing, the release stops here** — write it first.

Release notes do not satisfy this gate. They are read once, by people who already know a release happened; the guide is what someone finds months later when their code breaks and they don't yet know why.

```bash
ls docs/upgrading_to_v<major>.rst                        # exists
rg 'upgrading_to_v<major>' docs/index.rst README.rst     # index: toctree + alert; README: alert
uv run make -C docs clean && uv run make -C docs html SPHINXOPTS=-W    # builds, and it isn't orphaned
```
Then read the guide and confirm it covers this release's break. No command checks that for you.

**Stop here. Get explicit confirmation of the release notes and version number before continuing.** Once the version is confirmed, add or drop the `[!CAUTION]` block to match it (see _Writing Release Notes_).

---

## Phase 2 — Publish (after confirmation)

### 6. Bump version on `develop`
On a branch off an up-to-date `develop` (`git checkout develop && git pull`),
edit `__version__` in `src/class_registry/__init__.py` directly — Hatch
reads the version from there, since `pyproject.toml` declares it `dynamic`.
Commit the file, push the branch and open a pull request into `develop`: a
ruleset requiring pull requests rejects a direct push.
**Stop here. Wait for the user to confirm the PR is merged before continuing**,
so the release PR carries the bump.

### 7. Open release PR
```bash
gh pr create --base main --head develop --title "Release v<version>" --body-file release-<version>.md
```
**Stop here. Wait for the user to confirm the PR is merged before continuing.**

### 8. Switch to `main`
```bash
git checkout main && git pull
```

### 9. Build
```bash
uv sync --group=dev
rm -rf dist
uv build
```
Sync first — pulling `main` may have brought in dependency changes. Artefacts
land in `dist/`. Nothing under `dist/` is tracked, so removing the whole
directory is safe — and necessary: under zsh `rm -f dist/*` aborts with `no
matches found` when `dist/` is empty or absent, and otherwise skips uv's
`.gitignore`. `uv build` recreates both.

### 10. Tag and push
```bash
git tag -a <version> -m "Release <version>"
git push origin <version>
```
`<version>` must match `__version__` in
`src/class_registry/__init__.py`; `pyproject.toml` declares
the version dynamic and does not carry it.

### 11. Create GitHub release

**a. Append checksums to the release notes file:**
```bash
shasum -a 256 dist/phx_class_registry-* >> release-<version>.md
```

**b. GPG-sign the build artefacts and the notes, publishing the signing key's fingerprint.** Run this as one command, since each part needs the variables the one before it sets. It runs in a subshell, so each failure exits non-zero after one ❌ line saying where:
```bash
(
pkg=dist/phx_class_registry
gpg_url=https://github.com/todofixthis.gpg
# Removes any copy signed by an earlier run, so a failed run leaves none
rm -f release-<version>.md.asc

# RELEASE_GPG_KEY where set; else the key git signs with, where git signs with
# GPG; else gpg's pick of the keys under the commit email. Under gpg.format ssh
# or x509, user.signingkey names a key of another kind
GPG_KEY=$(git config user.email)
case "$(git config gpg.format)" in
  '' | openpgp) GPG_KEY=$(git config user.signingkey || echo "$GPG_KEY") ;;
esac
GPG_KEY=${RELEASE_GPG_KEY:-$GPG_KEY}

# --yes overwrites signatures left by an earlier, interrupted run
for f in "$pkg"-*.whl "$pkg"-*.tar.gz; do
  gpg --yes --local-user "$GPG_KEY" --detach-sign "$f" \
    || { echo "❌ Couldn't sign $f with key '$GPG_KEY'"; exit 1; }
done

# The primary-key fingerprint of the key that signed, read from a signature,
# since several keys can share one email address. Fields are cut rather than
# read with awk: Claude Code replaces a dollar sign and digit in a skill invoked
# with arguments, which would rewrite awk's field references
sig=$(ls "$pkg"-*.whl.sig | head -n 1)
GPG_FINGERPRINT=$(gpg --status-fd 1 --verify "$sig" "${sig%.sig}" 2>/dev/null | grep '^\[GNUPG:\] VALIDSIG ' | cut -d' ' -f12)
[ -n "$GPG_FINGERPRINT" ] || { echo "❌ Couldn't verify $sig"; exit 1; }

# Users import the key from GitHub, so it must be published there
published=$(curl -fsSL "$gpg_url") \
  || { echo "❌ Couldn't fetch $gpg_url"; exit 1; }
printf '%s\n' "$published" \
  | gpg --show-keys --with-colons \
  | grep '^fpr:' | cut -d: -f10 \
  | grep -qx "$GPG_FINGERPRINT" \
  || { echo "❌ Signing key '$GPG_FINGERPRINT' isn't published at $gpg_url"; exit 1; }

# Fills in the fingerprint, then writes release-<version>.md.asc with the key
# just checked
sed -i.bak "s/<fingerprint>/$GPG_FINGERPRINT/" release-<version>.md \
  && rm release-<version>.md.bak \
  && gpg --yes --local-user "$GPG_FINGERPRINT" --clearsign release-<version>.md \
  || { echo "❌ Couldn't fill in or sign release-<version>.md"; exit 1; }
echo "✅ Signed with $GPG_FINGERPRINT, published on GitHub"
)
```
On a non-zero exit, stop and pass the ❌ line on to the developer. Users import the key from that GitHub URL, so a release signed with an unpublished key can't be verified. Where gpg picked an unpublished key from several under one email, ask the developer for the published key's fingerprint, and re-run with `RELEASE_GPG_KEY=<fingerprint>` on its own line before the `(`. Once it's fixed, re-run this step alone: step a has already added the checksums.

**c. Build the release body** — concatenate the notes and the signed copy:
```
<contents of release-<version>.md>

---

````
<contents of release-<version>.md.asc>
````
```
Write this to `release-<version>-body.md`.

**d. Create the release and upload all artefacts:**
```bash
gh release create <version> dist/* \
  --title "ClassRegistry v<version>" \
  --notes-file release-<version>-body.md
```
For a version with a pre-release segment (`4.0.0a2`), add `--prerelease`, so GitHub labels it and leaves `Latest` on the last release without one. A `0.y.z` version without a segment carries the `[!CAUTION]` alert but not this flag.
`dist/*` picks up the `.whl`, `.tar.gz`, and `.sig` files.

### 12. Upload to PyPI
```bash
# Publishes only if the keyring can supply the token
keyring get https://upload.pypi.org/legacy/ __token__ >/dev/null 2>&1 && \
  uv publish --username __token__
```
The token comes from the developer's keyring: `[tool.uv]` in `pyproject.toml`
sets `keyring-provider = "subprocess"`, so uv shells out to a `keyring`
executable on `PATH`. Run the check first — it exits non-zero when the keyring
cannot supply the token, and prints nothing either way. Never echo the token to
confirm it; that puts a live credential in the transcript.

**If the check fails, stop here** and ask the developer to set
`UV_PUBLISH_TOKEN` (which takes precedence over the keyring) and run the publish
themselves. You cannot export it into their shell, and discovering this by
running the upload means failing the release's one irreversible step.

### 13. Clean up
```bash
rm -f release-<version>.md release-<version>.md.asc release-<version>-body.md
rm -rf dist
git checkout develop && git pull
```
`-f` so a re-run does not fail on a file already removed. `dist` goes too — its
artefacts and `.sig` files are on the GitHub release and PyPI by now. To correct
a release afterwards, fetch those assets back with `gh release download
<version>`: a rebuilt wheel may not be byte-identical, so its checksums would
disagree with the published notes.

### 14. Close related GitHub issues
For every issue referenced in the release notes, close it with a comment:
```bash
gh issue close <number> --comment "Implemented in [v<version>](https://github.com/todofixthis/class-registry/releases/tag/<version>)."
```

---

## Writing Release Notes

### Structure
```markdown
# ClassRegistry v<version>

> [!CAUTION]
> **Pre-release software — here be dragons**
> This is an early release. APIs, configuration formats, and CLI flags may change without notice in future versions. Bugs and crashes are possible.

<one-sentence summary of the release character>

> [!WARNING]
> **Breaking changes**
> - {what changed}
>   - {migration instructions}
>   - {error you'll see if you don't migrate}
>
> Full migration guide: [Upgrading to ClassRegistry v{major}](https://class-registry.readthedocs.io/en/latest/upgrading_to_v{major}.html)

## New features
## Enhancements
## Bug fixes

> [!NOTE]
> **Verifying release artefacts**
> 1. Import the signing key: `curl https://github.com/todofixthis.gpg | gpg --import`
> 2. Download the `.whl` or `.tar.gz` and its matching `.sig` file from the release assets
> 3. Verify: `gpg --verify phx_class_registry-<version>-py3-none-any.whl.sig phx_class_registry-<version>-py3-none-any.whl`
>
> Key fingerprint: `<fingerprint>`

# SHA256 Checksums
```

Lead every pre-release's notes with the `[!CAUTION]` block, verbatim, directly under the title: a pre-release is any `0.y.z` version, or one with a pre-release segment (`4.0.0a1`, `2.0.0rc1`, `1.1.0.dev1`). Omit it from every other release. Only include the `[!WARNING]` block if there are breaking changes — but when it is present, the migration guide link is **required**, not optional. Omit any section that has no entries.

A filled-in breaking changes alert:
```markdown
> [!WARNING]
> **Breaking changes**
> - `SomeClass.old_method()` removed
>   - Replace with `SomeClass.new_method()`
>   - You'll know you need to migrate if you see: `AttributeError: 'SomeClass' object has no attribute 'old_method'`
>
> Full migration guide: [Upgrading to ClassRegistry v{major}](https://class-registry.readthedocs.io/en/latest/upgrading_to_v{major}.html)
```

### Grouping related items
- **2–4 related bullets:** nest as a hierarchical sublist under the parent bullet
- **5+ related bullets:** promote to a `###` subheading within the section

### Content filter

**Always include**
- New capabilities developers can use
- Architectural decisions
- Behaviour changes
- Breaking changes

**Usually omit**
- Technical details of how something works internally
- Configuration consolidation (unless it changes developer-facing behaviour)
- Code organisation changes
- Dependency updates (include only if resolving a critical or high-severity vulnerability, or a major bump to a runtime dependency, which is a breaking change)
- Improvements to coding agent instructions

**Always omit**
- Formatting, linting, minor refactoring
- Test coverage updates

---

## Writing a Migration Guide

`docs/upgrading_to_v<major>.rst`. It stays unreachable until wired into three slots: the `docs/index.rst` toctree, and the upgrade-alert listing in **both** `docs/index.rst` and `README.rst`. The two listings (one bullet per major upgrade) drift apart easily — add the bullet to each, or the README goes stale. Their link syntax differs: `docs/index.rst` uses a Sphinx `:doc:` role targeting `upgrading_to_v<major>`; `README.rst` uses an absolute link to the published page, `` `Upgrading to ClassRegistry v<major> <https://class-registry.readthedocs.io/en/latest/upgrading_to_v<major>.html>`_ `` — `:doc:` renders as raw text on GitHub, where the README is read, and a relative link breaks on PyPI, which renders it too.

One page covers a whole major line: the move onto it, and any break shipped later within it. Say so in the opening paragraph — someone already on the new major has no reason to guess that "Upgrading to ClassRegistry v<major>" is where a later break within it is written down. Breaks after the major boundary get their own `Changes in v<version>` section; the major boundary itself is the page's main content.

Write for someone who upgraded, hit an error, and does not yet know a release caused it. They arrive by searching the error text — not by reading release notes.

Each breaking change needs four things:

1. **What changed**, in terms of what the developer wrote, not what the internals do.
2. **The error they'll actually see** — copy it verbatim from the tool. Never paraphrase a compiler; they match on this text.
3. **The fix**, as code.
4. **Whether runtime behaviour changed.** If it didn't, say so plainly and early — it converts a panic into a chore.

Then add what the fix leads them into next:

- **Second-order traps.** A fix that lands people in a subtler failure needs that failure documented beside it, with its error text.
- **Facts stranded in ADRs.** ADRs are not in the toctree and readers never see them. If an ADR holds the only explanation of something a migrating developer needs, the guide is where it goes.

For a runtime dependency's major bump, name the dependency and the old and new majors, and show the resolver's error for a conflicting pin. Don't list which packages might conflict.

Verify every code sample and every error message by running it.

Before wiring the guide in, run two passes over the draft:

### Audience-surrogate review

Dispatch one subagent on the main model (a reasoning task, not a cheap one), given only the draft and cast as the reader above. It must resolve its problem from the guide alone and flag every place it stays stuck: an error string it can't match verbatim against what a tool emits, a fix it can't apply without knowledge the guide assumes, unexplained jargon, a missing second-order trap or stranded-ADR fact. Address the feedback before continuing.

### Conciseness pass

Tighten the reviewed draft: cut repetition, merge overlapping fixes, drop hedging and prose that restates a code sample. The surrogate review optimises for completeness and leaves the draft longer than it needs to be, so weigh each addition and keep only what earns its place. Never trim two things for length: **verbatim error text and code fixes** — readers match on them — and any **migration step**. Then, since this project uses NZ English, run `phx:nz-english` over the result.
