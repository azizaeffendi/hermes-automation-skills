# Git Workflow Automation Reference

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## Quick Reference

```bash
# Start new work
git checkout main && git pull origin main
git checkout -b feature/my-feature-name

# Daily cycle
git status
git add -p                        # stage hunks interactively
git commit -m "feat: add login endpoint"

# Sync with main before opening PR
git fetch origin
git rebase origin/main

# Push and open PR
git push -u origin feature/my-feature-name
gh pr create --fill

# Clean up after merge
git checkout main && git pull origin main
git branch -d feature/my-feature-name
git remote prune origin
```

---

## Conventional Commits

### Format

```
<type>(<scope>): <short summary>

[optional body]

[optional footer(s)]
```

- **type**: required, lowercase
- **scope**: optional, noun in parentheses describing the section affected
- **short summary**: imperative mood, no period, ≤72 characters
- **body**: wrapped at 72 chars, explains *what* and *why*, not *how*
- **footer**: `BREAKING CHANGE:`, `Closes #123`, `Co-authored-by:`

### Commit Types

| Type       | When to use                                              |
|------------|----------------------------------------------------------|
| `feat`     | New feature visible to the user or consumer              |
| `fix`      | Bug fix that corrects incorrect behavior                 |
| `docs`     | Documentation only (README, inline comments, JSDoc)      |
| `chore`    | Maintenance tasks with no production impact (deps bump)  |
| `refactor` | Code restructuring with no behavior change               |
| `perf`     | Performance improvement (faster, cheaper, smaller)       |
| `test`     | Adding or correcting tests; no production code change    |
| `build`    | Build system, CI config, or external dependency changes  |
| `ci`       | CI/CD pipeline changes                                   |
| `revert`   | Reverts a previous commit                                |

### Examples

```
feat(auth): add OAuth2 PKCE flow for mobile clients

Implements the RFC 7636 code-challenge mechanism so that mobile
apps can authenticate without exposing a client secret.

Closes #142
```

```
fix(queue): prevent duplicate job processing under high load

The distributed lock TTL was shorter than the job timeout,
allowing a second worker to pick up the same job before the
first finished. Increased TTL to 2x the max job duration.

Closes #207
```

```
chore(deps): upgrade express from 4.18.1 to 4.19.2

Security patch for CVE-2024-12345. No API changes.
```

```
feat!: drop support for Node 16

BREAKING CHANGE: Node 16 reached end-of-life 2023-09-11.
Minimum required version is now Node 18.
```

---

## Branch Naming Strategy

### Prefixes and When to Use Them

| Prefix      | Purpose                                      | Example                              |
|-------------|----------------------------------------------|--------------------------------------|
| `feature/`  | New functionality                            | `feature/user-profile-page`          |
| `fix/`      | Non-urgent bug fix                           | `fix/login-redirect-loop`            |
| `hotfix/`   | Urgent production bug (branch from tag/main) | `hotfix/payment-null-reference`      |
| `release/`  | Release preparation                          | `release/1.4.0`                      |
| `chore/`    | Maintenance, refactor, deps                  | `chore/upgrade-node-20`              |
| `docs/`     | Documentation only                           | `docs/update-api-reference`          |
| `test/`     | Test-only changes                            | `test/add-auth-integration-tests`    |
| `spike/`    | Exploratory/proof-of-concept (never merges)  | `spike/evaluate-deno-runtime`        |

### Naming Rules

- Use **lowercase** and **hyphens** only (no underscores, no spaces)
- Include the issue number when applicable: `fix/142-oauth-token-expiry`
- Keep it short but descriptive (3–6 words after the prefix)
- Never commit directly to `main` or `develop`

---

## PR Description Template

```markdown
## What changed
<!--
Describe the changes in plain English. What does this PR do?
One paragraph is usually enough.
-->

## Why
<!--
Why is this change needed? Link to the issue or user story.
Closes #<issue-number>
-->

## How to test
<!--
Step-by-step instructions a reviewer can follow to verify the change.
1. Run `npm run dev`
2. Navigate to /login
3. Click "Sign in with GitHub"
4. Verify redirect goes to /dashboard
-->

## Screenshots / recordings
<!-- For UI changes: before and after. Delete this section if N/A. -->

## Checklist
- [ ] Tests added or updated
- [ ] Documentation updated (README, inline comments, changelog)
- [ ] No secrets or credentials committed
- [ ] Breaking changes noted in the PR title with `!` or BREAKING CHANGE footer
- [ ] Dependent PRs linked (if any)
- [ ] Self-reviewed the diff before requesting review
```

---

## Merge Strategies

### Squash Merge — for feature branches

Use when the feature branch has messy WIP commits ("fix typo", "try this",
"revert previous"). The PR history is preserved but the branch timeline is
collapsed into one clean commit on `main`.

```bash
# Via GitHub UI: select "Squash and merge"
# Via CLI:
git merge --squash feature/my-feature
git commit -m "feat(scope): concise summary of the entire feature"
```

**Rule:** The squashed commit message must follow Conventional Commits.

### Merge Commit — for release branches

Preserves the exact history of the release branch on `main`. Creates a
visible merge point useful for rollbacks.

```bash
git merge --no-ff release/1.4.0 -m "chore(release): merge 1.4.0 into main"
git tag -a v1.4.0 -m "Release 1.4.0"
```

### Rebase Rules

- Allowed: rebasing your own feature branch onto `main` before opening a PR
- Forbidden: rebasing any shared branch (a branch others have checked out)
- Forbidden: rebasing after a PR has been reviewed (invalidates comment threads)

```bash
# Safe rebase workflow before PR
git fetch origin
git rebase origin/main
# Fix any conflicts, then:
git push --force-with-lease  # NOT --force
```

`--force-with-lease` refuses to overwrite if someone else pushed since your
last fetch. Always use this instead of `--force`.

---

## Conflict Resolution

### Systematic Approach

1. **Fetch latest** before starting any resolution.
2. **Understand both sides** — read the conflicting code in context, not
   just the marked lines.
3. **Check intent** — look at the commit messages on both sides to
   understand *why* each change was made.
4. **Resolve toward the intent**, not just toward one side or the other.
5. **Run tests** after resolution before marking as resolved.
6. **Document non-obvious choices** in a comment or the merge commit message.

### Tool-Assisted Steps

```bash
# Set a 3-way merge tool (VS Code example)
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'

# Start merge tool on a conflicting rebase
git mergetool

# Alternatively, use IntelliJ / WebStorm
git config --global merge.tool intellij
git config --global mergetool.intellij.cmd 'idea merge $LOCAL $REMOTE $BASE $MERGED'

# After all conflicts are resolved
git rebase --continue
# or
git merge --continue

# Abort if things go wrong
git rebase --abort
git merge --abort
```

### Conflict Markers Reference

```
<<<<<<< HEAD (your branch)
const timeout = 5000;
=======
const timeout = 3000;
>>>>>>> origin/main (incoming)
```

Delete all three marker lines along with the version you are *not* keeping
(or combine them if both changes should be kept).

---

## Tagging and Releases

### Semantic Versioning

```
MAJOR.MINOR.PATCH[-pre.N]

1.0.0       → initial stable release
1.0.1       → patch: backward-compatible bug fix
1.1.0       → minor: new backward-compatible feature
2.0.0       → major: breaking change
2.0.0-rc.1  → release candidate
```

**Increment rules:**
- `PATCH` — fix commits only
- `MINOR` — at least one feat commit, no breaking changes
- `MAJOR` — at least one BREAKING CHANGE footer or `!` commit

### Release Process

```bash
# 1. Create and prepare release branch
git checkout -b release/1.4.0 main

# 2. Bump version in package.json / pyproject.toml
npm version 1.4.0 --no-git-tag-version
# or manually edit the file, then:
git add package.json
git commit -m "chore(release): bump version to 1.4.0"

# 3. Update CHANGELOG.md (see project-management.md)

# 4. Final sanity tests, then merge to main
git checkout main
git merge --no-ff release/1.4.0 -m "chore(release): merge release/1.4.0"

# 5. Tag the merge commit
git tag -a v1.4.0 -m "Release 1.4.0

Highlights:
- feat(auth): OAuth2 PKCE flow
- fix(queue): duplicate job prevention
- perf(cache): 40% faster cache lookups"

# 6. Push tag and branch
git push origin main --tags

# 7. Merge back to develop (if using gitflow)
git checkout develop
git merge --no-ff release/1.4.0
git push origin develop

# 8. Delete release branch
git branch -d release/1.4.0
git push origin --delete release/1.4.0
```

### Listing and Deleting Tags

```bash
git tag --sort=-version:refname | head -10   # latest 10 tags
git show v1.4.0                               # tag details
git tag -d v1.4.0                             # delete local tag
git push origin --delete v1.4.0              # delete remote tag
```

---

## Pitfalls

1. **Force-pushing to a shared branch.** Any `git push --force` on `main`,
   `develop`, or a branch with an open PR will overwrite others' work and
   invalidate review comment threads. Use `--force-with-lease` on your own
   feature branches only.

2. **Committing secrets.** Once a secret is in git history, rotating the
   credential is not enough — you must rewrite history with
   `git filter-repo` or BFG, which is painful and risky. Use
   `git-secrets` or a pre-commit hook that scans for patterns.

3. **Giant commits.** A 3,000-line commit is impossible to review meaningfully.
   Stage changes interactively with `git add -p` and commit logical units.

4. **Rebasing shared branches.** If two developers share a branch and one
   rebases, the other's local copy diverges silently. Only rebase branches
   that only you have checked out.

5. **Ignoring merge conflicts silently.** Some tools "resolve" conflicts by
   accepting one side wholesale without understanding the other. Always read
   both sides before resolving.

6. **Long-lived feature branches.** Branches open for more than a week
   accumulate drift. Rebase onto `main` at least every two days to keep
   conflicts small.

7. **Inconsistent commit messages.** Without Conventional Commits enforced by
   a linter (commitlint), release notes generation and automated changelogs
   break. Add `commitlint` with a `commit-msg` hook via `husky`.

---

## Verification

```bash
# Verify Conventional Commits linter is configured
cat .commitlintrc.json

# Verify pre-commit hooks are installed
ls .husky/

# Dry-run commitlint against recent commits
npx commitlint --from HEAD~5 --to HEAD --verbose

# Check branch protection rules (requires gh CLI)
gh api repos/{owner}/{repo}/branches/main/protection

# Verify tag is pushed and visible
git ls-remote --tags origin | grep v1.4.0

# Confirm no secrets in last 50 commits
git log -50 --all -- | git diff-tree --stdin -p | grep -iE "(password|secret|token|key)\s*="
```
