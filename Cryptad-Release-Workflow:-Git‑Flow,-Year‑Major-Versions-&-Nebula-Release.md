## Introduction to Git Flow

**Git Flow** is a branching strategy proposed by Vincent Driessen. It organises work around two permanent branches—`main` (sometimes `master`) and `develop`—plus a set of short‑lived supporting branches for features, releases, hotfixes, and bugfixes. The key goals are to keep production code stable, enable parallel feature work, and provide clear milestones for releases.

> **Why we use it**
>
> - Predictable branch names make automation (CI/CD, versioning, changelogs) straightforward.
> - Isolating release/hotfix work means urgent production fixes never block feature development.
> - The model maps cleanly onto GitHub Pull Requests (PRs), our standard vehicle for code review and CI checks.

If you are new to Git Flow, skim Atlassian’s visual guide for a quick primer before diving in. The rest of this page assumes the terminology and conventions described there.

---

## Versioning Scheme

### Year‑Encoded Majors (“YYI”)

- **Concept**: Encode the major version as a three‑digit number where

  1. **YY** = last two digits of the calendar year (e.g., “25” for 2025)
  2. **I**  = iteration count of major releases in that year (1 for first, 2 for second, etc.)

- **Examples**

  - `251.0.0` → first major release of 2025
  - `252.0.0` → second major release of 2025

---

## Using the Git Flow Branching Model with Native Git & GitHub PRs

We follow Git Flow conventions with plain Git commands and GitHub Pull Requests (no GitFlow CLI is required).

### A. Branch Naming Conventions

| Branch Type | Purpose                               | Naming Pattern      |
| ----------- | ------------------------------------- | ------------------- |
| **main**    | Production‑ready code                 | `main`              |
| **develop** | Integration branch                    | `develop`           |
| **feature** | New features                          | `feature/<name>`    |
| **bugfix**  | Non‑urgent defects found on `develop` | `bugfix/<name>`     |
| **release** | Stabilisation for an upcoming release | `release/<version>` |
| **hotfix**  | Critical fixes for production         | `hotfix/<version>`  |

Every change is merged through a GitHub **Pull Request**. All PRs must:

1. Pass CI checks (build, tests, lints).
2. Receive at least one approving review.
3. Use *Squash & Merge* to keep history linear.

---

### B. Workflow Scenarios

In the command snippets below, you will see placeholders such as `${yearMajor}`, `${currentMajor}`, `${currentMinor}`, `${patch}`, `${version}`, and `${newYearSuffix}`. These are **not** shell variables unless you explicitly set them. Their purposes are:

- `yearMajor` – three‑digit YYI major code for the next release (e.g., `251`).
- `currentMajor` – major component of the version currently on `main`.
- `currentMinor` – minor component on the branch you are patching or releasing.
- `patch` – patch component that you increment for a hotfix.
- `version` – full SemVer string (`<major>.<minor>.<patch>`).
- `newYearSuffix` – last two digits of the new calendar year (used when starting the first release after January 1st). Replace these placeholders manually—or by exporting them as environment variables—before running the commands.

#### 1. Feature Development

```bash
# Create feature branch
git checkout develop && git pull
git checkout -b feature/awesome‑feature
# ... develop ...

git add . && git commit -m "feat: awesome feature"
git push -u origin feature/awesome‑feature
```

1. Open a **PR to** `develop` titled `feat: awesome feature`.
2. Address review comments and wait for CI to turn green.
3. Click **Squash & Merge**.
4. Delete the branch via the GitHub UI (or `git branch -d` locally).

*Nebula Release bumps the ****minor**** component when features merge into ****develop****.*

---

#### 2. Bugfixes (on `develop`)

```bash
git checkout develop && git pull
git checkout -b bugfix/null‑pointer‑guard
# ... fix bug ...

git add . && git commit -m "fix: guard against NPE in FooBar"
git push -u origin bugfix/null‑pointer‑guard
```

1. Open a **PR to** `develop` titled `fix: guard against NPE in FooBar`.
2. After merge, cherry‑pick to any open `release/*` branch if required.

---

#### 3. Creating a Release

```bash
git checkout develop && git pull
git checkout -b release/${yearMajor}.0.0
./gradlew release   # Generates version & tag, updates gradle.properties
```

1. Push the branch and open a **PR to** `main` titled `release: ${yearMajor}.0.0`.
2. Review focuses on changelog, version string, and last‑minute fixes.
3. **Merge the PR** (squash disabled; keep full history).
4. After merge, create a **back‑merge PR** from `main` → `develop` to sync.

---

#### 4. Hotfixes (on `main`)

```bash
git checkout main && git pull
git checkout -b hotfix/${currentMajor}.${currentMinor}.$((patch+1))
# ... critical fix ...
./gradlew release
```

1. Push branch and open a **PR to** `main` titled `hotfix: ${version}`.
2. After approval & CI, merge the PR and tag is pushed automatically.
3. Immediately open a **PR from** `main` → `develop` to propagate the hotfix.

---

#### 5. Year‑Rollover Release

At the start of a new calendar year, the `yearMajor` iteration resets:

```bash
git checkout develop && git pull
git checkout -b release/${newYearSuffix}1.0.0
./gradlew release
```

Proceed as in the normal release workflow (PR to `main`, then back‑merge).

---

## Best Practices

- **Branch Protection**: Enforce required reviews and passing CI before merge.
- **Prefix Enforcement**: Protect patterns (`feature/*`, `bugfix/*`, `hotfix/*`, `release/*`).
- **CI on PRs Only**: All builds run on PRs; `main` / `develop` are protected.
- **Tag Regex**: Configure `nebulaRelease.releaseBranchPatterns` to `release(/|-)\d+\.\d+\.\d+`.
- **Manual Overrides**: Use `-Prelease.version=x.y.z` to force versions.
- **Housekeeping**: Close and delete merged branches to avoid clutter.

