# Code Review Automation Reference

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## Quick Reference

```bash
# View PR diff before reviewing
gh pr view <number> --web
gh pr diff <number>

# Check out PR locally for testing
gh pr checkout <number>

# Leave a review from CLI
gh pr review <number> --approve -b "LGTM, tested locally"
gh pr review <number> --request-changes -b "Please address the security issue in auth.js"
gh pr review <number> --comment -b "Optional nit: consider extracting this function"

# View CI status on PR
gh pr checks <number>

# Merge after approval
gh pr merge <number> --squash --delete-branch
```

---

## Review Checklist

Work through these dimensions for every non-trivial PR. You do not need to
find something in each category — the goal is systematic coverage, not
manufactured feedback.

### 1. Correctness

- [ ] Does the code do what the PR description says it does?
- [ ] Are edge cases handled (null/undefined, empty collection, zero, negative numbers)?
- [ ] Are error paths handled (what happens when the DB call fails? the HTTP request times out?)?
- [ ] Are there off-by-one errors in loops or index arithmetic?
- [ ] Is concurrent access handled (race conditions, double-writes)?
- [ ] Does the code handle encoding correctly (UTF-8, URL encoding, HTML encoding)?
- [ ] Are floating-point comparisons done with an epsilon, not `==`?

### 2. Security

- [ ] Is all user input validated and sanitized before use?
- [ ] Are database queries parameterized (no string interpolation in SQL)?
- [ ] Are authentication and authorization checks present on new endpoints?
- [ ] Is sensitive data (passwords, tokens, PII) masked in logs?
- [ ] Are secrets and credentials coming from environment variables, not hardcoded?
- [ ] Are file paths sanitized (no path traversal via `../`)?
- [ ] Are redirects validated against an allowlist (no open redirect)?
- [ ] Is output escaped before rendering to prevent XSS?

### 3. Performance

- [ ] Are there N+1 queries (a query inside a loop that could be batched)?
- [ ] Are expensive operations cached where appropriate?
- [ ] Is pagination in place for endpoints that return unbounded collections?
- [ ] Are database columns used in WHERE/ORDER BY indexed?
- [ ] Are large files or uploads streamed, not buffered fully in memory?

### 4. Maintainability

- [ ] Is the code readable without needing to trace through the whole module?
- [ ] Are functions short and focused (do one thing)?
- [ ] Are variable and function names descriptive and consistent with the codebase?
- [ ] Is duplicated logic extracted into a shared utility?
- [ ] Are magic numbers replaced with named constants?
- [ ] Is there a comment where the *why* is not obvious from the code?

### 5. Tests

- [ ] Are new behaviors covered by tests?
- [ ] Are bug fixes accompanied by a test that would have caught the bug?
- [ ] Are test names descriptive ("should return 401 when token is expired")?
- [ ] Are tests isolated (no shared mutable state between test cases)?
- [ ] Are edge cases tested, not just the happy path?
- [ ] Is test coverage for the changed files not lower than before the PR?

---

## Security Review Flags

The following patterns always trigger a mandatory security review before
the PR can be merged. If you see any of these, add the `security-review`
label and request a second reviewer with security expertise.

| Pattern                                           | Risk                            |
|---------------------------------------------------|---------------------------------|
| SQL string interpolation: `"SELECT * WHERE id=" + id` | SQL injection                |
| `eval()`, `exec()`, `os.system()` with user input | Remote code execution           |
| `innerHTML`, `dangerouslySetInnerHTML`            | XSS                             |
| `fs.readFile` / `fs.writeFile` with user-supplied path | Path traversal             |
| Hard-coded credential: `password = "abc123"`     | Credential exposure              |
| JWT `none` algorithm check or `alg: "none"`       | Auth bypass                     |
| New dependency with zero downloads or stars       | Supply chain risk                |
| Sending raw `Error.stack` to the client           | Information disclosure           |
| `CORS: *` on an authenticated endpoint            | Cross-origin data theft          |
| Redirect to `req.query.next` without validation  | Open redirect                    |
| `allowedOrigins.includes(origin)` with substring  | Origin spoofing                 |
| Modifying `process.env` at runtime               | Unexpected behavior across requests |

---

## Automated Review Comment Format

When leaving an automated or scripted review comment, use this format so
comments are actionable and easy to triage:

```
**[CATEGORY]** Short summary of the finding.

**File:** `path/to/file.js:42`

**Problem:** What is wrong and why it matters.

**Suggestion:**
```language
// proposed replacement code
```

**References:** link to docs, CVE, or style guide if applicable.
```

Example:

```
**[SECURITY]** Parameterize the SQL query to prevent injection.

**File:** `src/users/repository.js:87`

**Problem:** The `userId` value is concatenated directly into the SQL string.
If `userId` comes from user input, an attacker can inject arbitrary SQL.

**Suggestion:**
```javascript
// Before
const rows = await db.raw(`SELECT * FROM users WHERE id = ${userId}`);

// After
const rows = await db.raw('SELECT * FROM users WHERE id = ?', [userId]);
```

**References:** https://owasp.org/www-community/attacks/SQL_Injection
```

---

## When to Request Changes vs. Approve with Comments

### Request Changes

Use "Request changes" when:

- The code introduces a **security vulnerability** (SQL injection, XSS, missing auth check)
- The code is **functionally incorrect** and would break behavior in production
- Tests are missing for new logic where the behavior is non-trivial
- A **breaking change** is undocumented or not reflected in the version bump
- The PR description is absent and the intent cannot be inferred from the diff

Request changes with a clear explanation of exactly what must change:

```
Requesting changes on two points:

1. The SQL query on line 87 must be parameterized (see comment).
2. The /admin endpoint has no authentication check. All admin routes
   must call `requireRole('admin')` before the handler.

Happy to re-review once these are addressed.
```

### Approve with Comments

Use "Approve" (possibly with inline comments) when:

- The code is correct and safe but you have **optional suggestions** (naming, style)
- You notice a **minor improvement** that the author can take or leave
- The suggestion is a **future enhancement**, not required for this PR

Mark optional comments clearly:

```
nit: consider extracting this into a `formatDate` utility — not blocking.
optional: could memoize this if called frequently, but fine for now.
future: once we add pagination, this loop will need to be replaced.
```

---

## Review Anti-Patterns to Avoid

**1. Nitpicking style that the linter should enforce.**  
If the codebase has ESLint/Prettier configured, do not leave comments about
indentation, semicolons, or quote style. Fix the linter config instead.

**2. Drive-by approvals.**  
Clicking "Approve" after reading only the changed lines without understanding
the context. At minimum, read the test file and the module the change touches.

**3. Reviewing the author, not the code.**  
Comments like "you always do this wrong" or "typical" are personal attacks.
All feedback must be about the code: specific, actionable, and respectful.

**4. Blocking on personal preference.**  
"I would have written it differently" is not a reason to request changes.
Request changes only for correctness, security, and standards violations.

**5. Late review of large PRs.**  
A 2,000-line PR that sat open for 4 days is a review failure. PRs should be
sized for a 30–60 minute review. If you receive a large PR, ask the author
to split it and explain how.

**6. Re-raising resolved comments.**  
If a discussion was resolved and the author addressed it, do not reopen it
without new information. Trust the resolution process.

**7. Silently approving with unresolved security flags.**  
If you flagged something as a security concern, do not approve until it is
genuinely resolved, even under schedule pressure.

---

## Pitfalls

1. **Review fatigue from large diffs.** Reviewers lose focus after ~400
   lines. Break features into stacked PRs: data layer first, then business
   logic, then API surface.

2. **Approving without running the code.** Static review misses runtime
   issues. For non-trivial changes, `gh pr checkout <number>` and run the
   app or affected tests locally.

3. **Not reviewing tests.** Test quality is as important as implementation
   quality. A test that only checks `expect(result).toBeDefined()` provides
   false confidence.

4. **Letting PRs age.** A PR open more than 3 days has increasing merge
   conflict risk and loses context. Establish a team SLA (e.g., first
   review within 24 business hours).

5. **Missing the forest for the trees.** Getting absorbed in naming nits
   while missing a logic error in the algorithm. Do a high-level pass
   (architecture, data flow) before the line-by-line pass.

---

## Verification

```bash
# Confirm CODEOWNERS is configured
cat .github/CODEOWNERS

# Verify branch protection requires reviews
gh api repos/{owner}/{repo}/branches/main/protection \
  | jq '.required_pull_request_reviews'

# List open PRs awaiting your review
gh pr list --search "review-requested:@me"

# Run linter and tests locally on a checked-out PR
gh pr checkout 42
npm ci && npm run lint && npm test

# Check if required status checks all pass
gh pr checks 42
```
