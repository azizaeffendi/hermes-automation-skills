# Security Policy

## Supported Versions

This repository contains automation workflows, procedures, and AI agent skills. The content is actively maintained and updated.

| Version | Supported |
| ------- | --------- |
| latest (main) | Yes |

---

## Reporting a Vulnerability

If this skill produces **incorrect or destructive automation instructions**, report it immediately.

Automation runs with elevated permissions and at scale. An instruction that causes data loss, exposes secrets, or breaks deployments is a serious problem regardless of intent. We take the accuracy and safety of every automation procedure seriously.

### How to Report

Open a [GitHub Issue](../../issues/new) with the label `security-content-issue` and include:

1. **Which file** contains the incorrect or dangerous instruction (full path or link)
2. **What the instruction says** (quote the relevant section)
3. **Why it is incorrect, destructive, or unsafe** (explanation with references if possible)
4. **What the correct instruction should be** (your suggested fix or direction)

> For disclosures where following this skill's guidance caused real data loss or a security incident in a production system, you may also contact the author directly via GitHub.

---

## What to Expect

| Timeline | Action |
| -------- | ------ |
| Within 48 hours | Acknowledgement of your report |
| Within 7 days | Assessment and initial response |
| Within 14 days | Fix published or explanation provided |

You will be credited in the changelog for valid reports unless you prefer to remain anonymous.

---

## Scope

### In Scope

- Automation commands that could cause irreversible data loss (e.g., unguarded `rm -rf`, force-push to main)
- Procedures that expose secrets or credentials (e.g., logging env vars, insecure secret passing)
- CI/CD patterns that bypass security gates or allow unauthorized deployments
- Docker or container configurations with dangerous defaults (privileged mode, host mounts, etc.)
- Dependency management steps that skip integrity checks or install from untrusted sources
- Backup procedures with missing verification steps that create false confidence in data safety

### Out of Scope

- Stylistic disagreements about workflow preferences
- Requests for new automation domains (use a standard feature request issue instead)
- Vulnerabilities in third-party tools referenced (report those upstream)

---

## Philosophy

Automation amplifies both good and bad practices. A single flawed instruction in an automated workflow can run thousands of times before anyone notices. We take every safety report seriously and will always prioritize correctness over speed of execution.

---

*Maintained by [azizaeffendi](https://github.com/azizaeffendi)*
