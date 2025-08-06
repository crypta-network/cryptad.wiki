## Introduction to Git Flow

**Git Flow** is a branching strategy introduced by Vincent Driessen that structures development around two permanent branches—`main` (in our repo. If your repo still uses `master`, substitute it wherever you see `main`.) and `develop`—along with short-lived supporting branches for features, releases, hotfixes, and bugfixes. Its primary objectives are to maintain stability in production code, support parallel feature development, and clearly define release milestones.

> **Why We Use It**
>
> - Predictable branch names streamline automation for CI/CD, versioning, and changelogs.
> - Isolating release and hotfix work ensures that urgent production fixes don’t delay ongoing feature development.
> - The model aligns seamlessly with GitHub Pull Requests (PRs), our standard method for code review and CI validation.

If you're unfamiliar with Git Flow, we recommend reviewing Atlassian’s [visual guide](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) before proceeding. The rest of this guide assumes basic familiarity with the terminology and workflow.

---

## Versioning Recap (YYI+SemVer)

- `MAJOR (YYI)` — calendar encoded: `25`(year)`1`(first major) → `251`
- `MINOR` — auto‑bumped whenever `develop` is merged to a **release** branch
- `PATCH` — hot‑fixes and cherry‑picked bug‑fixes; `x` in **release** branch name marks the whole patch line

Examples:

| Scenario            | Branch            | GA Tag(s) Emitted       |
| ------------------- | ----------------- | ----------------------- |
| First minor of 2025 | `release/251.0.x` | `251.0.0`, `251.0.1`, … |
| Fourth minor of 2025 | `release/251.3.x` | `251.3.0`, `251.3.1`, … |


---

## Git Flow with Native Git and GitHub PRs

We implement Git Flow using plain Git commands and GitHub PRs—no GitFlow CLI required.

### A. Branch Naming Conventions

| Branch Type | Purpose                               | Naming Pattern      |
|-------------|----------------------------------------|---------------------|
| **main**    | Production-ready code                 | `main`              |
| **develop** | Integration branch                    | `develop`           |
| **feature** | New features                          | `feature/<name>`    |
| **bugfix**  | Non-urgent issues on `develop`        | `bugfix/<name>`     |
| **release** | Minor line stabilisation & patches             | `release/<major>.<minor>.x` |
| **hotfix**  | Critical fixes to production          | `hotfix/<version>`  |

All changes are merged via GitHub Pull Requests. Each PR must:
1. Pass CI (build, test, lint).
2. Receive at least one approval.

For **release** branches, the patch segment should be replaced by x. Major and minor segments must always be numeric (e.g. release/251.3.x).

Merge policy:
- **feature/** and **bugfix/** → squash-merge into `develop` for a linear history.
- **release/** and **hotfix/** → **regular** merge into `main`; then back-merge `main` → `develop`. This keeps the merge commit needed for the twin-merge step in Git-flow.

---

### B. Workflow Scenarios

In the examples below, placeholders like `${yearMajor}`, `${version}`, and `${patch}` are **not** shell variables unless explicitly set. Use them symbolically or set them as environment variables.

- `yearMajor`: The YYI major version (e.g., `251`)
- `version`: Full SemVer string (`<major>.<minor>.<patch>`)
- `currentMajor`: major component of the version currently on main
- `currentMinor`: minor component on the branch you are patching or releasing
- `patch`: Patch version to increment
- `newYearSuffix`: Last two digits of the year for new major series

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

A `release` branch is cut from `develop` to begin stabilizing a new version. No new features should be added to this branch.

**a. Year-Rollover Release (New Major Version)**
```bash
git checkout develop && git pull
git checkout -b release/${newYearSuffix}1.0.x # e.g. release/261.0.x

```

**b. Minor Release**
```bash
git checkout develop && git pull
git checkout -b release/${currentMajor}.$((currentMinor+1)).x # if current version is 251.3.1, create a new branch release/251.4.x
```

##### 3.2. Working on the Release Branch

Any last-minute fixes or documentation updates for the release happen here.

1.  **Create a fix branch** from the `release` branch:
    ```bash
    git checkout release/251.4.x && git pull
    git checkout -b bugfix/251.4-doc-typo
    ```
2.  Commit your changes (`fix: ...`, `docs: ...`).
3.  Open a PR for `bugfix/251.4-doc-typo` to be merged into `release/251.4.x`.
4.  After merging, **cherry-pick the fix** into `develop` to ensure it's not lost.

##### 3.3. Finalizing a Release (Tagging and Merging)

This process applies to **all** release types (minor, patch, etc.).

1.  **Finalize the version and tag it.** On the `release` branch, run the finalization script.
    ```bash
    # On branch release/251.4.x
    # For the first release on this line (e.g., 251.4.0)
    ./gradlew final -Prelease.scope=minor # Emits tag v251.4.0

    # For a subsequent patch on this line (e.g., 251.4.1)
    ./gradlew final -Prelease.scope=patch # Emits tag v251.4.1
    ```
2.  **Open a PR from `release/251.4.x` into `main`**. The title should be `release: Version 251.4.0`.
3.  **Merge into `main`**. After approval and passing CI, merge it using a **regular merge commit (do NOT squash)**.
4.  **Back-merge `main` into `develop`**. This is a critical step.
    ```bash
    git checkout develop && git pull
    git merge main # No-ff merge to bring the exact production state into develop
    git push
    ```
5.  **Delete the release branch** via the GitHub UI or locally.

---

#### 4. Hotfixes (Urgent Production Fixes)

Hotfixes are for critical bugs in `main` and are branched directly from `main`.

1.  **Create the `hotfix` branch from `main`**.
    ```bash
    # Variable for clarity
    version="251.4.1" # The version you are fixing and releasing

    git checkout main && git pull
    git checkout -b hotfix/${version}
    ```
2.  **Commit the fix**.
    ```bash
    # ... fix the bug ...
    git commit -m "fix: resolve critical security vulnerability"
    ```3.  **Finalize and tag the version**.
    ```bash
    # On the hotfix/251.4.1 branch
    ./gradlew final # This should update version files and create tag v251.4.1
    ```
    **[FIX]** Corrected the confusing comment about being on a `release` branch.
4.  **Open a PR from `hotfix/251.4.1` into `main`**.
5.  **Merge into `main`** using a **regular merge commit**.
6.  **Back-merge `main` into `develop`** to ensure the fix is incorporated into ongoing development.
    ```bash
    git checkout develop && git pull
    git merge main
    git push
    ```
    **[FIX]** Clarified that `main` must be merged into `develop`.
7.  Delete the `hotfix` branch.

---

## Best Practices

- **Branch Protection**: Require reviews and passing CI before merges
- **Prefix Rules**: Enforce naming patterns (`feature/*`, `hotfix/*`, etc.)
- **CI on PRs Only**: All builds triggered via PRs; protect `main` and `develop`
- **Manual Versioning**: Use `-Prelease.version=x.y.z` to override
- **Clean Up**: Delete merged branches to reduce clutter

