# Project Management Automation Reference

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## Quick Reference

```bash
# Generate release notes from git log
git log v1.3.0..v1.4.0 --pretty=format:"- %s (%h)" --no-merges

# Generate structured changelog with conventional-changelog
npx conventional-changelog-cli -p angular -i CHANGELOG.md -s -r 0

# List all closed issues in a milestone
gh issue list --milestone "v1.4.0" --state closed

# Create a new milestone
gh api repos/{owner}/{repo}/milestones -X POST \
  -f title="v1.5.0" -f due_on="2026-07-01T00:00:00Z"

# Close a milestone
gh api repos/{owner}/{repo}/milestones/<number> -X PATCH -f state=closed

# Export sprint metrics
gh issue list --label "sprint-current" --json number,title,assignees,labels | jq .
```

---

## Release Notes Generation

### From git log (quick)

```bash
# All commits between two tags
git log v1.3.0..v1.4.0 \
  --pretty=format:"- %s (%h)" \
  --no-merges | sort

# Grouped by type (using grep)
echo "### Features"
git log v1.3.0..v1.4.0 --pretty=format:"%s" --no-merges | grep "^feat" | sed 's/^feat[^:]*: /- /'

echo "### Bug Fixes"
git log v1.3.0..v1.4.0 --pretty=format:"%s" --no-merges | grep "^fix" | sed 's/^fix[^:]*: /- /'

echo "### Other"
git log v1.3.0..v1.4.0 --pretty=format:"%s" --no-merges | grep -vE "^(feat|fix|chore|docs)" | sed 's/^/- /'
```

### With conventional-changelog (recommended)

```bash
# Install once
npm install -g conventional-changelog-cli

# Generate notes for the latest release only
conventional-changelog -p angular -r 1

# Update CHANGELOG.md with the latest release
conventional-changelog -p angular -i CHANGELOG.md -s

# Regenerate the full CHANGELOG from scratch
conventional-changelog -p angular -i CHANGELOG.md -s -r 0
```

### GitHub Release via CLI

```bash
# Create a GitHub release with auto-generated notes
gh release create v1.4.0 \
  --title "v1.4.0 — OAuth2 PKCE & Queue Fix" \
  --generate-notes \
  --target main

# Create with manually written notes from a file
gh release create v1.4.0 \
  --title "v1.4.0" \
  --notes-file RELEASE_NOTES.md \
  --target main
```

---

## CHANGELOG.md Format

Follow the [Keep a Changelog](https://keepachangelog.com) standard.

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- New feature descriptions go here while work is in progress

## [1.4.0] — 2026-06-01

### Added
- OAuth2 PKCE flow for mobile authentication (#142)
- Support for bulk user import via CSV endpoint (#158)

### Changed
- Rate limiting now uses sliding window instead of fixed window (#153)
- Increased default JWT expiry from 1h to 8h for improved UX

### Fixed
- Duplicate job processing under high queue load (#207)
- Race condition in session creation during concurrent logins (#212)

### Security
- Updated express from 4.18.1 to 4.19.2 (CVE-2024-29041)

### Deprecated
- `GET /v1/users/me` — use `GET /v2/profile` instead. Removed in 2.0.0.

## [1.3.2] — 2026-05-14

### Fixed
- Null reference error in payment webhook handler (#198)

## [1.3.0] — 2026-05-01

### Added
- Webhook event delivery with retry logic (#175)
- Dark mode support in the dashboard (#180)

[Unreleased]: https://github.com/azizaeffendi/myapp/compare/v1.4.0...HEAD
[1.4.0]: https://github.com/azizaeffendi/myapp/compare/v1.3.2...v1.4.0
[1.3.2]: https://github.com/azizaeffendi/myapp/compare/v1.3.0...v1.3.2
[1.3.0]: https://github.com/azizaeffendi/myapp/releases/tag/v1.3.0
```

**Section rules:**
- `Added` — new features
- `Changed` — changes in existing functionality
- `Deprecated` — soon-to-be removed features
- `Removed` — removed features
- `Fixed` — bug fixes
- `Security` — vulnerabilities patched

---

## Issue Triage Process

### Label Taxonomy

```
type:bug              Something is broken
type:feature          New capability requested
type:chore            Maintenance, docs, refactoring
type:question         Support request

priority:critical     Production broken, data loss risk
priority:high         Important feature, significant impact
priority:medium       Normal backlog item
priority:low          Nice to have

status:needs-info     Waiting for reporter to provide more details
status:in-progress    Actively being worked on
status:blocked        Waiting on external dependency
status:ready          Triaged and ready to pick up

scope:api             Affects the API layer
scope:auth            Authentication or authorization
scope:db              Database schema or queries
scope:ui              Frontend / dashboard
scope:infra           Infrastructure, CI/CD, deployment
```

### Priority Matrix

|                        | High Impact | Low Impact |
|------------------------|-------------|------------|
| **High Urgency**       | P1: Critical | P2: High  |
| **Low Urgency**        | P2: High    | P3: Medium |

**Urgency** = how quickly it needs to be addressed (deadline, SLA breach)  
**Impact** = how many users or how much revenue is affected

### Triage Workflow

1. New issue arrives → assign `status:needs-info` if reproduction steps are missing
2. Reproduction confirmed → assign `type:*` and `scope:*` labels
3. Apply priority matrix → assign `priority:*`
4. Add to the appropriate milestone (or Backlog if not in scope)
5. Assign to a team member or leave unassigned in the sprint backlog

---

## Sprint Planning Checklist

Complete these steps at the start of every sprint (typically 2 weeks).

**Before the meeting:**
- [ ] Backlog is refined — all items have acceptance criteria and estimates
- [ ] Previous sprint is closed — unfinished items moved or de-prioritized
- [ ] Milestone is updated — items in the milestone match the sprint goal
- [ ] Priority labels are current — no stale P1 items in backlog

**During the meeting:**
- [ ] Review the sprint goal (one sentence: what does "done" look like?)
- [ ] Select backlog items — team commits to items they can complete
- [ ] Assign items to team members
- [ ] Identify dependencies or blockers
- [ ] Confirm Definition of Done is understood by all

**After the meeting:**
- [ ] Apply `sprint-current` label to selected items
- [ ] Create sprint summary in `#engineering` Slack channel
- [ ] Set up any needed tracking issues for larger epics
- [ ] Confirm CI/CD is green before sprint begins

---

## Milestone Tracking

```bash
# List milestones with open issue counts
gh api repos/{owner}/{repo}/milestones \
  | jq '.[] | {title, due_on, open_issues, closed_issues}'

# List open issues in a milestone
gh issue list --milestone "v1.5.0"

# Calculate completion percentage
OPEN=$(gh api repos/{owner}/{repo}/milestones/<number> | jq '.open_issues')
CLOSED=$(gh api repos/{owner}/{repo}/milestones/<number> | jq '.closed_issues')
echo "Progress: $CLOSED / $(($OPEN + $CLOSED)) = $(echo "scale=0; $CLOSED*100/($OPEN+$CLOSED)" | bc)%"

# Burn-down: issues closed per day (requires gh issue list + date filtering)
gh issue list --milestone "v1.5.0" --state closed --json closedAt \
  | jq '[.[] | .closedAt[:10]] | group_by(.) | map({date: .[0], count: length})'
```

**Milestone health signals:**
- Green: > 60% closed at sprint midpoint
- Yellow: 40–60% closed at midpoint; may need scope reduction
- Red: < 40% closed at midpoint; scope reduction or timeline slip likely

---

## Pitfalls

1. **Not updating the CHANGELOG before release.** If the CHANGELOG is
   updated retroactively from git history, scope and context are lost.
   Require CHANGELOG updates as part of the PR checklist.

2. **Milestones without due dates.** A milestone with no due date is a
   wish list. Every active milestone must have a due date to enable
   burn-down tracking.

3. **Overloading a sprint.** Teams that add more items than capacity at
   planning feel constant pressure and carry over items every sprint.
   Use velocity data from past sprints to limit commitment.

4. **Not closing stale issues.** Issues open for more than 6 months without
   activity are noise. Triage them monthly — close invalid ones, bump
   priority on still-relevant ones.

5. **Release notes that only list PR numbers.** "Merged #142, #158, #207"
   is useless to users and stakeholders. Write release notes in plain
   English from the user's perspective.

6. **Skipping postmortems and retrospectives.** The same problems recur
   because the root causes were never addressed. Run a retrospective at
   every sprint end and a postmortem after every significant incident.

---

## Verification

```bash
# Confirm conventional-changelog is generating correctly
conventional-changelog -p angular -r 1

# Confirm CHANGELOG.md is up to date
head -30 CHANGELOG.md

# Confirm all issues in milestone are triaged
gh issue list --milestone "v1.5.0" --json labels \
  | jq '[.[] | select(.labels | map(.name) | any(startswith("priority")) | not)]'
# Should return an empty array []

# Confirm milestone due date is set
gh api repos/{owner}/{repo}/milestones | jq '.[] | select(.title == "v1.5.0") | .due_on'

# Confirm sprint label exists
gh label list | grep sprint
```
