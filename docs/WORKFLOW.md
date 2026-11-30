# Workflow & Working Agreement

How changes move through the ClaimLens repository. This applies to everyone, including the project owner and AI assistants.

## 1. Branches

| Branch | Role | How it changes |
|---|---|---|
| `main` | **Production.** Always releasable. | Only by pull request from `staging` (or a `hotfix/*` branch) |
| `staging` | **Pre-release.** Tested before going to production. | Only by pull request from `dev` (or back-merge of a hotfix) |
| `dev` | **Integration.** Finished work comes together here. | Only by pull request from a work branch |
| `feature/*`, `fix/*`, `docs/*`, `chore/*`, `refactor/*`, `test/*` | Short-lived work branches | Created locally from `dev`, deleted after merge |
| `hotfix/*` | Urgent production fix | Created from `main`, merged into `main`, then back into `staging` and `dev` |

**Nobody commits or pushes directly to `main`, `staging` or `dev`.** GitHub rulesets enforce this.

## 2. Flow

```
dev ──► feature/xyz (local) ──PR──► dev ──PR──► staging ──PR──► main
                                                              ▲
main ──► hotfix/xyz ──PR───────────────────────────────────────┘ ──► back-merge to staging and dev
```

### Step by step

1. **Update `dev`:** `git switch dev && git pull`
2. **Create a work branch:** `git switch -c feature/r01-days-billed`
3. **Make changes** on that branch only.
4. **Review the changes:** `git status` and `git diff`, so the changed files are seen before staging.
5. **Stage and commit** with a Conventional Commit message and a sign-off: `git commit -s -m "feat(rules): add R01 days billed vs days stayed"`
6. **Push the branch:** `git push -u origin feature/r01-days-billed`
7. **Open a pull request into `dev`** and fill in the template.
8. **Merge** once checks pass and the owner approves. Then **delete the branch**.
9. **Promote** when ready: open a PR `dev → staging`, test, then a PR `staging → main`.

## 3. Naming

**Branches:** `<type>/<short-description>` in lower-case with hyphens, e.g. `feature/payable-engine`, `fix/indian-date-parsing`, `docs/workflow`.

**Commits:** [Conventional Commits](https://www.conventionalcommits.org/)

```
<type>(<optional scope>): <short summary in present tense>
```

| Type | Use for |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `test` | Adding or fixing tests |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `chore` | Tooling, config, dependencies |
| `ci` | CI workflows |

Every commit is **signed off** (`git commit -s`), per the DCO in [CONTRIBUTING.md](../CONTRIBUTING.md).

**PR titles** follow the same format as commits, since the squash commit uses the PR title.

## 4. Merge methods

| Into | Method | Why |
|---|---|---|
| `dev` (from work branches) | **Squash merge** | One clean commit per feature |
| `staging`, `main` (promotions, hotfixes) | **Merge commit** | Keeps `dev`, `staging` and `main` sharing the same history, so they don't drift apart |

## 5. Branch protection (GitHub rulesets)

Applied to `main`, `staging` and `dev`:

- Pull request required before merging (no direct pushes)
- Force pushes blocked
- Branch deletion blocked
- Required status checks must pass (once CI exists)
- Required approvals: **0**. GitHub does not let authors approve their own PRs, and this is a single-maintainer project. The owner's approval is given explicitly before every merge (Section 6). Raise this to 1 when there is a second maintainer.

### Automated checks (GitHub Actions)

All runs are visible in the repository's **Actions** tab.

| Workflow | Runs on | What it checks |
|---|---|---|
| **CI** (`ci.yml`) | Push and PR to `dev`/`staging`/`main`, manual | Backend: ruff, black, pytest, no GPL/AGPL deps. Frontend: lint, test, build, no GPL/AGPL deps. Each job skips with a notice until its folder exists. |
| **Secret scan** (`secret-scan.yml`) | Push and PR to `dev`/`staging`/`main`, manual | Gitleaks scans the full history for API keys and tokens |
| **DCO** (`dco.yml`) | PR into `dev` | Every commit has a `Signed-off-by:` line matching its author |
| **PR title** (`pr-title.yml`) | PR to any protected branch | Title follows Conventional Commits |

## 6. Working agreement with AI assistants

When an AI assistant (e.g. Claude Code) works on this repo:

1. **Account check first.** Before any push, PR or merge, check that `gh auth status` shows **suhanibibin** and `git config user.email` is the owner's personal email. If not, stop. Never use any work or organisation account.
2. **Work on a local branch only**, created from `dev`.
3. **Show the changed files and diff** before staging anything.
4. **Ask before each of these, separately:** commit, push, open PR, merge, promote to `staging`, promote to `main`, change repo settings. A request to *make* a change is not approval to commit or push it.
5. **Never** force push, rewrite published history, or bypass branch rules.

## 7. Before every PR

- [ ] Branch is up to date with `dev`
- [ ] No secrets, `.env` files or real claim documents in the diff
- [ ] Tests added or updated, and passing
- [ ] Docs updated if behaviour or structure changed
- [ ] Commits signed off
