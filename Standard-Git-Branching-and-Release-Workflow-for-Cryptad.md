## Introduction to Git Flow

**Git Flow** is a branching strategy introduced by Vincent Driessen that structures development around two permanent
branches—`main` and `develop`—along with short-lived supporting branches for features, releases, and hotfixes. Its
primary objectives are to maintain stability in production code, support parallel feature development, and clearly
define release milestones.

> **Why We Use It**
>
> - Predictable branch names streamline automation for CI/CD, versioning, and changelogs.
> - Isolating release and hotfix work ensures that urgent production fixes don't delay ongoing feature development.
> - The model aligns seamlessly with GitHub Pull Requests (PRs), our standard method for code review and CI validation.

If you're unfamiliar with Git Flow, we recommend reviewing
Atlassian's [visual guide](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) before
proceeding. The rest of this guide assumes basic familiarity with the terminology and workflow.

---

## Versioning System (Single Integer Build Numbers)

### Why Single Integer Build Numbers?

Cryptad has transitioned from the SemVer versioning scheme to a simple single incrementing integer build number system.
This change was made for a critical technical reason:

**USK (Updatable Subspace Keys) Compatibility**: The auto-update mechanism in Cryptad relies on USK, which only supports
single incrementing integer versions. The previous semver versioning scheme (e.g., 0.7.5) was incompatible with USK's
requirements, making auto-updates complex and error-prone. By adopting single integer build numbers, we ensure reliable
and straightforward auto-update functionality.

### How It Works

- **Build Number**: A single integer that starts from `1` and increments by `1` for each release
- **Version Format**: `Crypta v[build number]+[git revision]`
    - Example: `Crypta v1+a1b2c3d`
    - The build number is the primary version identifier
    - The git revision provides additional context for debugging
- **Manual Versioning**: The build number is set manually in `build.gradle.kts`
- **Increment Policy**: Each release (whether feature release, patch, or hotfix) increments the build number by exactly
  1

### Examples

| Release Type    | Previous Build | New Build | Display Format        |
|-----------------|----------------|-----------|-----------------------|
| Feature Release | 1              | 2         | `Crypta v2+[git-rev]` |
| Patch/Hotfix    | 2              | 3         | `Crypta v3+[git-rev]` |
| Major Update    | 3              | 4         | `Crypta v4+[git-rev]` |

Note: There is no distinction between major, minor, or patch releases in the versioning number itself—all releases
simply increment the build number by 1.

---

## Git Flow with Native Git and GitHub PRs

We implement Git Flow using plain Git commands and GitHub PRs—no GitFlow CLI required.

### A. Branch Naming Conventions

| Branch Type | Purpose                        | Naming Pattern           |
|-------------|--------------------------------|--------------------------|
| **main**    | Production-ready code          | `main`                   |
| **develop** | Integration branch             | `develop`                |
| **feature** | New features                   | `feature/<name>`         |
| **bugfix**  | Non-urgent issues on `develop` | `bugfix/<name>`          |
| **release** | Release stabilisation          | `release/<build-number>` |
| **hotfix**  | Critical fixes to production   | `hotfix/<build-number>`  |

All changes are merged via GitHub Pull Requests. Each PR must:

1. Pass CI (build, test, lint).
2. Receive at least one approval.

Merge policy:

- **feature/** and **bugfix/** → squash-merge into `develop` for a linear history.
- **release/** and **hotfix/** → **regular** merge into `main`; then back-merge `main` → `develop`. This keeps the merge
  commit needed for the twin-merge step in Git-flow.

---

### B. Workflow Scenarios

#### 1. Feature Development

```bash
git checkout develop && git pull
git checkout -b feature/awesome-feature
# ... develop ...
git add . && git commit -m "feat: awesome feature"
git push -u origin feature/awesome-feature
```

1. Open a PR to `develop` titled `feat: awesome feature`
2. Squash & Merge the PR after it passes CI and is approved.

---

#### 2. Bugfixes (on `develop`)

```bash
git checkout develop && git pull
git checkout -b bugfix/null-pointer-guard
# ... fix bug ...
git add . && git commit -m "fix: guard against NPE in FooBar"
git push -u origin bugfix/null-pointer-guard
```

1. Open a PR to `develop` titled `fix: guard against NPE in FooBar`
2. If the fix is also needed on an active `release` branch, cherry-pick the commit.

---

#### 3. Release Workflow

##### 3.1 Creating a Release Branch

A `release` branch is cut from `develop` to begin stabilizing a new version. No new features should be added to this
branch.

```bash
# Determine the next build number (e.g., if current is 1, next is 2)
nextBuildNumber="2"

git checkout develop && git pull
git checkout -b release/${nextBuildNumber}
```

##### 3.2. Working on the Release Branch

Any last-minute fixes or documentation updates for the release happen here.

1. **Create a fix branch** from the `release` branch:
   ```bash
   git checkout release/2 && git pull
   git checkout -b bugfix/2-doc-typo
   ```
2. Commit your changes (`fix: ...`, `docs: ...`).
3. Open a PR for `bugfix/2-doc-typo` to be merged into `release/2`.
4. After merging, **cherry-pick the fix** into `develop` to ensure it's not lost.

##### 3.3. Finalizing a Release (Tagging and Merging)

1. **Confirm the build number in `build.gradle.kts`**:
   ```bash
   # On branch release/2
   # Confirm that build.gradle.kts has set the build number to 2. If not, update it and then
   git add build.gradle.kts
   git commit -m "chore: set build number to 2"
   ```
2. **Tag the release**:
   ```bash
   git tag v2
   git push origin v2
   ```
3. **Open a PR from `release/2` into `main`**. The title should be `release: Build 2`.
4. **Merge into `main`**. After approval and passing CI, merge it using a **regular merge commit (do NOT squash)**.
5. **Back-merge `main` into `develop`**. This is a critical step.
   ```bash
   git checkout develop && git pull
   git merge main # No-Fast-Forward merge to bring the exact production state into develop
   git push
   ```
6. **Update `develop` for next version**: Increment the build number in `build.gradle.kts` on the `develop` branch to
   prepare for the next release.
7. **Delete the release branch** via the GitHub UI or locally.
8. Follow [[Cryptad Release Workflow and Runbook]].

---

#### 4. Hotfixes (Urgent Production Fixes)

Hotfixes are for critical bugs in `main` and are branched directly from `main`.

1. **Create the `hotfix` branch from `main`**.
   ```bash
   # The build number for the hotfix (e.g., if current production is 2, hotfix will be 3)
   hotfixBuildNumber="3"

   git checkout main && git pull
   git checkout -b hotfix/${hotfixBuildNumber}
   ```
2. **Commit the fix**.
   ```bash
   # ... fix the bug ...
   git commit -m "fix: resolve critical security vulnerability"
   ```
3. **Update the build number and tag**.
   ```bash
   # Update build.gradle.kts to set build number to 3
   git add build.gradle.kts
   git commit -m "chore: set build number to 3"
   
   # Tag the hotfix
   git tag v1506
   git push origin v1506
   ```
4. **Open a PR from `hotfix/3` into `main`**.
5. **Merge into `main`** using a **regular merge commit**.
6. **Back-merge `main` into `develop`** to ensure the fix is incorporated into ongoing development.
   ```bash
   git checkout develop && git pull
   git merge main
   git push
   ```
7. **Ensure `develop` has the next build number**: After the back-merge, verify that `build.gradle.kts` on `develop` has
   a build number higher than the hotfix (e.g., 4).
8. Delete the `hotfix` branch.

---

## Version Management Best Practices

### Build Number Tracking

1. **Always increment by 1**: Every release, regardless of type, increments the build number by exactly 1
2. **No gaps**: Build numbers should be sequential with no gaps
3. **Manual updates**: The build number in `build.gradle.kts` must be updated manually as part of the release process
4. **Develop branch**: After each release, the `develop` branch should have its build number incremented to the next
   expected release number

### Auto-Update Compatibility

The single integer build number system ensures seamless integration with Cryptad's auto-update mechanism:

- USK keys can properly track and compare versions
- Nodes can easily determine if an update is available by comparing integers
- The update process is simplified and more reliable
