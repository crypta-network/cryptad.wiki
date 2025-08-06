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

A `release` branch is cut from `develop` to begin stabilizing a new version. No new features should be added to this branch.

##### 3.1 Release types: Year‑Rollover, Minor & Patch

All release types use a branch named `release/${version}`, created from `develop`. Despite differences in naming or cadence, they follow the same process:

- No new features after branch creation. Only bug fixes, docs, version bump, packaging, etc.

###### 3.1.1. Year-Rollover Release (New Major Version)
```bash
git checkout develop && git pull
git checkout -b release/${newYearSuffix}1.0.x

# After all release branch tasks done
# On release/261.0.x
./gradlew final # emits 261.0.0. Tag is created automatically
./gradlew final -Prelease.scope=patch   # later emits 261.0.1, etc.
```
And then PR to `main` titled `release: ${newYearSuffix}1.0.x`

###### 3.1.2. Minor Releases
```bash
git checkout develop && git pull
git checkout -b release/${currentMajor}.$((currentMinor+1)).x

# After all release branch tasks done
# On release/251.4.x
./gradlew final # emits 251.4.0. Tag is created automatically
./gradlew final -Prelease.scope=patch   # later emits 251.4.1, etc.
```
And then PR to `main` titled `release: ${currentMajor}.$((currentMinor+1)).x`

> **Tip:** To limit the scope of a minor release, use feature flags or cherry-pick specific commits. You can freeze the release branch while continuing other work on `develop`.

###### 3.1.3. Patch Releases

**a. Hotfix-style Patch (urgent):**
```bash
git checkout main && git pull
git checkout -b hotfix/${currentMajor}.${currentMinor}.$((patch+1))

# ... fix ...

# On release/251.4.x
./gradlew final -Prelease.scope=patch # emits 251.4.1, etc.
```
And then PR to `main` titled `hotfix: ${version}`

**b. From a Release Branch (non-urgent):**
```bash
git checkout release/${currentMajor}.${currentMinor}.x && git pull
git checkout -b bugfix/patch-${patch+1}

# ... fix ...

git push -u origin bugfix/patch-${patch+1}
# PR → release branch
# On release/251.4.x
./gradlew final -Prelease.scope=patch # emits 251.4.1, etc.
```
After tagging, merge into `elease/${currentMajor}.${currentMinor}.x` branch. The release branch is later merged to `main`.

##### 3.2 Release Branch Tasks (bugfixes, docs & other prep)

Once you’ve cut `release/${version}` from `develop`, all final stabilization work happens here:

1. **Last-minute bugfixes**  
   - If you find any issues specific to this upcoming release, branch off the release:  
     ```bash
     git checkout release/${version}
     git checkout -b bugfix/${version}-<short-desc>
     ```  
   - Commit with `fix: …`, push, and open a PR *into* `release/${version}`.  
   - After merge, cherry-pick the fix back into `develop` (or `main` for urgent hotfixes).

2. **Documentation generation & updates**  
   - Generate or update release docs (Javadoc, CLI help, markdown changelogs, etc.) directly on the release branch:  
     ```bash
     ./gradlew generateDocumentation
     git add docs/ CHANGELOG.md
     git commit -m "docs: update API docs and changelog for ${version}"
     ```  
   - Open a PR to `release/${version}` titled `docs: …`.

3. **Other release-prep tasks**  
   - Any version bump overrides, packaging tweaks or gating scripts (e.g. security scans, translation imports) should be done here.  
   - Commit under a descriptive prefix (`chore:`, `build:`) and open the PR against `release/${version}`.

4. **Final merge back**  
   - Once all release branch PRs are green, merge `release/${version}` into `main` (no squash).  
   - Tag the release, then back-merge `main` → `develop` so ongoing work picks up any fixes or docs.  

##### 3.3 Final merge & tagging

- After all release branch PRs are approved and checks pass, merge `release/${version}` into `main` (do *not squash*)  
- Create the release tag (e.g. `v${version}`) if necessary
- Merge `release/${version}` back into `develop` so that post‑release changes propagate forward

- Finally, delete the `release/${version}` branch once it’s merged and tagged.

---

#### 4. Hotfixes (on `main`)
```bash
git checkout main && git pull
git checkout -b hotfix/${version}
# ... fix ...
./gradlew final
```
1. PR to `main` titled `hotfix: ${version}`
2. After merge, back-merge `main` into `develop`

---

## Best Practices

- **Branch Protection**: Require reviews and passing CI before merges
- **Prefix Rules**: Enforce naming patterns (`feature/*`, `hotfix/*`, etc.)
- **CI on PRs Only**: All builds triggered via PRs; protect `main` and `develop`
- **Manual Versioning**: Use `-Prelease.version=x.y.z` to override
- **Clean Up**: Delete merged branches to reduce clutter

