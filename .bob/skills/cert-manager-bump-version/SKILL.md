---
name: cert-manager-bump-version
description: Use when the user wants to bump, increment, or release a new version of ibm-cert-manager-operator (e.g. "bump version to 4.2.28", "prepare a version bump PR"). Updates all version-bearing files, commits with sign-off, pushes, and opens a PR. Base branch and old version can be specified.
metadata:
  argument-hint: "[new-version] [base-branch (default origin/master)] [old-version (default: read from base branch)]"
---

# Bump ibm-cert-manager-operator version

Repeatable workflow for the "Bump up version to X.Y.Z for CPFS ..." PRs (reference: PR #503, 4.2.25 -> 4.2.26; PR #505, 4.2.26 -> 4.2.27).

Inputs (take from the `/cert-manager-bump-version` arguments or from the user's request; use `ask_followup_question` for anything missing or ambiguous):

| Input | Default | Notes |
|-------|---------|-------|
| `NEW_VERSION` | none, required | e.g. `4.2.27` |
| `BASE_BRANCH` | `origin/master` | Any remote branch, e.g. `origin/release-4.2`. Must be `<remote>/<branch>`. |
| `OLD_VERSION` | read from `BASE_BRANCH` | Only override if the user states it, or if the base branch has mixed versions (see Step 1). |
| `CPFS release` | none, required | Used in the commit/PR title. Do not guess it. |
| bump jetstack suffix? | none, ask | See Step 1. |

## Step 1 - Discover and confirm versions

1. `git fetch origin` (or the remote part of `BASE_BRANCH`). Confirm `BASE_BRANCH` exists: `git rev-parse --verify <BASE_BRANCH>`.
2. Unless the user gave `OLD_VERSION`, read it from the base branch: `git show <BASE_BRANCH>:Makefile | grep -n "VERSION ?= "` (the `else` branch of `ifdef BUILD_VERSION`; ignore `PREV_VERSION`).
3. Cross-check: `git show <BASE_BRANCH>:helm/Chart.yaml | grep version`. If it disagrees with the Makefile, or the user-supplied `OLD_VERSION` is not what the base branch contains, stop and ask the user which to use.
4. Derive the helm-migration versions: `0.0.` + the dotted version with dots removed (`4.2.26` -> `0.0.4226`, `4.2.27` -> `0.0.4227`). Call them `OLD_MIG` / `NEW_MIG`. This scheme was only observed for two-digit patch numbers (4225 -> 4226); if the new patch number reaches 100 or the minor/major changes, confirm the scheme with the user first.
5. Operand image tags look like `...:<VERSION>-jetstack.<JETSTACK_VER>` (currently `1.18.5`). Find the current value: `git show <BASE_BRANCH>:config/manager/manager.yaml | grep jetstack`. Use `ask_followup_question` to ask whether to bump the `-jetstack.<ver>` suffix as well. If yes, ask for `NEW_JETSTACK_VER`. If no, leave it unchanged (it is an upstream cert-manager version, separate from the operator version; PR #503 did not change it).
6. Ask for the CPFS release name if it was not given.

## Step 2 - Create a branch off the base branch

```bash
git checkout -b bump-version-<NEW_VERSION> <BASE_BRANCH>
```

If a local or remote branch with that name already exists, ask the user for a different name instead of overwriting.

## Step 3 - Replace the version strings

Files that contain the version (verified from PR #503):

| File | What changes |
|------|-------------|
| `Makefile` | `VERSION ?= OLD` |
| `bundle/manifests/ibm-cert-manager-operator.clusterserviceversion.yaml` | sample CR `version`, `olm.skipRange` (`<OLD`), CSV `name` (`...vOLD`), 4 operand image env tags, `spec.version`, 4 `relatedImages` tags |
| `config/manager/manager.yaml` | 4 operand image env tags (`...:OLD-jetstack.<ver>`) |
| `config/manifests/bases/ibm-cert-manager-operator.clusterserviceversion.yaml` | `olm.skipRange`, 4 `relatedImages` tags (leave `version: 0.0.0` alone) |
| `config/samples/operator_v1_certmanagerconfig.yaml` | `version: "OLD"` |
| `controllers/resources/certmanager.go` | `version: OLD` in the embedded CertManagerConfig template |
| `helm/Chart.yaml` | `version`, `appVersion` |
| `helm-cluster-scoped/Chart.yaml` | `version`, `appVersion` |
| `helm-migration/Chart.yaml` | `version`, `appVersion` use `OLD_MIG` -> `NEW_MIG` |
| `helm/templates/deployment.yaml` | operator image tag and 4 operand image tags |

Do not hand-edit each file. Use a repo-wide replace that skips `go.sum`, then review the diff:

```bash
git ls-files | grep -v go.sum | xargs grep -lE "<OLD_VERSION_REGEX>|<OLD_MIG>" \
  | xargs sed -i '' -e 's/<OLD_VERSION_REGEX>/<NEW_VERSION>/g' -e 's/<OLD_MIG>/<NEW_MIG>/g'
```

- `<OLD_VERSION_REGEX>` is the old version with dots escaped (`4\.2\.26`). On Linux drop the `''` after `-i`.
- Only if the user chose to bump the jetstack suffix, run a second replace on the files that contain it (it only changes the part after `-jetstack.`):

```bash
git ls-files | grep -v go.sum | xargs grep -l "jetstack\.<OLD_JETSTACK_REGEX>" \
  | xargs sed -i '' -e 's/-jetstack\.<OLD_JETSTACK_REGEX>/-jetstack.<NEW_JETSTACK_VER>/g'
```

  `<OLD_JETSTACK_REGEX>` is the old suffix with dots escaped (`1\.18\.5`). The same 4 files already in the table above are expected (`bundle` CSV, `config/manager/manager.yaml`, base CSV, `helm/templates/deployment.yaml`); no new files should appear.

### Verify

```bash
git diff --stat
grep -rnE "<OLD_VERSION_REGEX>|<OLD_MIG>" --exclude-dir=.git --exclude-dir=vendor . | grep -v go.sum
# only if the jetstack suffix was bumped:
grep -rn "jetstack\.<OLD_JETSTACK_REGEX>" --exclude-dir=.git --exclude-dir=vendor . | grep -v go.sum
```

The greps must return nothing. `git diff --stat` should list exactly the 10 files above, with equal additions and deletions (35/35 in the last bump without a jetstack change; the jetstack change adds no new lines because those lines already change for the version). If a file is missing or an unexpected one appears, investigate before committing, since the file list may have changed since PR #503.

## Step 4 - Commit with sign-off

```bash
git add -A
git commit -s -m "Bump up version to <NEW_VERSION> for <CPFS release>"
git log -1 --format='%an <%ae>%n%B'
```

The author and `Signed-off-by` come from the repo's `git config user.name` / `user.email`. Check that output matches `git config --list --show-origin | grep user\.`. If not, fix with `git commit --amend --reset-author -s -m "<same message>"`.

## Step 5 - Push and open the PR

The PR targets the branch name from `BASE_BRANCH` without the remote prefix (`origin/master` -> `master`).

```bash
git push -u origin bump-version-<NEW_VERSION>
gh pr create --repo IBM/ibm-cert-manager-operator --base <BASE_BRANCH_NAME> \
  --head bump-version-<NEW_VERSION> \
  --title "Bump up version to <NEW_VERSION> for <CPFS release>" \
  --body "Bump operator version from <OLD_VERSION> to <NEW_VERSION>, following the same set of files as #503."
```

If the jetstack suffix was bumped, add a sentence to the body: "Also bump the operand jetstack suffix from <OLD_JETSTACK_VER> to <NEW_JETSTACK_VER>."

If the commit is amended after pushing, use `git push --force-with-lease origin bump-version-<NEW_VERSION>`.

Report the PR URL to the user.
