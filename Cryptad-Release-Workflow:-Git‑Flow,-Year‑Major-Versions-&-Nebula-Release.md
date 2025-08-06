## Introduction to Git Flow

**Git Flow** is a branching strategy introduced by Vincent Driessen that structures development around two permanent branches—`main` (sometimes `master`) and `develop`—along with short-lived supporting branches for features, releases, hotfixes, and bugfixes. Its primary objectives are to maintain stability in production code, support parallel feature development, and clearly define release milestones.

> **Why We Use It**
>
> - Predictable branch names streamline automation for CI/CD, versioning, and changelogs.
> - Isolating release and hotfix work ensures that urgent production fixes don’t delay ongoing feature development.
> - The model aligns seamlessly with GitHub Pull Requests (PRs), our standard method for code review and CI validation.

If you're unfamiliar with Git Flow, we recommend reviewing Atlassian’s [visual guide](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) before proceeding. The rest of this guide assumes basic familiarity with the terminology and workflow.

---

## Versioning Scheme

### Year-Encoded Majors ("YYI")

- **Concept**: Use a three-digit major version where:
  1. **YY** = last two digits of the year (e.g., "25" for 2025)
  2. **I**  = sequential major release number within that year

- **Examples**:
  - `251.0.0` → first major release of 2025
  - `252.0.0` → second major release of 2025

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
| **release** | Pre-release stabilization             | `release/<version>` |
| **hotfix**  | Critical fixes to production          | `hotfix/<version>`  |

All changes are merged via GitHub Pull Requests. Each PR must:

1. Pass CI (build, test, lint).
2. Receive at least one approval.
3. Use **Squash & Merge** to maintain linear history.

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
2. Resolve comments, ensure CI passes
3. Squash & Merge the PR
4. Delete the branch (via GitHub or locally)

*Note: Merging features into `develop` triggers a minor version bump via Nebula Release.*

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
2. Cherry-pick to `release/*` if needed

---

#### 3. Release Workflow
```bash
git checkout develop && git pull
git checkout -b release/${version}
./gradlew release
```
1. Push and open a PR to `main` titled `release: ${version}`
2. Review changelog, version, and final fixes
3. Merge the PR without squashing
4. Back-merge `main` → `develop`

---

#### 4. Hotfixes (on `main`)
```bash
git checkout main && git pull
git checkout -b hotfix/${version}
# ... fix ...
./gradlew release
```
1. PR to `main` titled `hotfix: ${version}`
2. After merge, back-merge into `develop`

---

#### 5. Year-Rollover Release
```bash
git checkout develop && git pull
git checkout -b release/${newYearSuffix}1.0.0
./gradlew release
```
Proceed with standard release workflow

---

#### 6. Minor Releases
```bash
git checkout develop && git pull
git checkout -b release/${currentMajor}.$((currentMinor+1)).0
./gradlew release -Prelease.scope=minor
```
1. PR to `main` titled `release: ${currentMajor}.$((currentMinor+1)).0`
2. Tag is created automatically
3. Back-merge to `develop`

> **Tip:** To limit the scope of a minor release, use feature flags or cherry-pick specific commits. You can freeze the release branch while continuing other work on `develop`.

---

#### 7. Patch Releases

**a. Hotfix-style Patch (urgent):**
```bash
git checkout main && git pull
git checkout -b hotfix/${currentMajor}.${currentMinor}.$((patch+1))
# ... fix ...
./gradlew release -Prelease.scope=patch
```
1. PR to `main` titled `hotfix: ${version}`
2. Back-merge to `develop` (or `release/*` if open)

**b. From a Release Branch (non-urgent):**
```bash
git checkout release/${currentMajor}.${currentMinor}.0 && git pull
git checkout -b bugfix/patch-${patch+1}
# ... fix ...
git push -u origin bugfix/patch-${patch+1}
# PR → release branch
./gradlew release -Prelease.scope=patch
```
After tagging, merge into both `main` and `develop`

---

## Best Practices

- **Branch Protection**: Require reviews and passing CI before merges
- **Prefix Rules**: Enforce naming patterns (`feature/*`, `hotfix/*`, etc.)
- **CI on PRs Only**: All builds triggered via PRs; protect `main` and `develop`
- **Tag Pattern**: Use `release(/|-)\d+\.\d+\.\d+` for `nebulaRelease.releaseBranchPatterns`
- **Manual Versioning**: Use `-Prelease.version=x.y.z` to override
- **Clean Up**: Delete merged branches to reduce clutter

