<div align="center">

<img src="https://img.shields.io/badge/⚡-Hermes%20Automation%20Skills-0EA5E9?style=for-the-badge" alt="Hermes Automation Skills" />

# hermes-automation-skills

### Developer workflow automation for Hermes Agent

*Stop doing manually what your agent can do for you.*

<br/>

[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.0.0-brightgreen?style=for-the-badge)](CHANGELOG.md)
[![Hermes Agent](https://img.shields.io/badge/Hermes%20Agent-Native-7C3AED?style=for-the-badge)](https://hermes-agent.nousresearch.com)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Compatible-F97316?style=for-the-badge)](https://claude.ai/code)
[![Skills](https://img.shields.io/badge/Automation%20Domains-8-0EA5E9?style=for-the-badge)](#what-it-automates)

</div>

---

## What Is This?

**hermes-automation-skills** is a collection of developer workflow automation skills for Hermes Agent. Each skill encodes a complete, production-tested workflow into structured instructions your agent follows precisely — no guessing, no improvising.

Think of it as a team of expert senior engineers who each specialize in one area: one who knows exactly how to set up CI/CD pipelines, one who manages dependencies safely, one who writes perfect Git commit messages, one who monitors production systems.

You describe what you need. The agent does it correctly.

---

## What It Automates

<table>
<thead>
<tr><th>#</th><th>Domain</th><th>What the Agent Does For You</th></tr>
</thead>
<tbody>
<tr>
<td>01</td>
<td>🔀 <strong>Git Workflow</strong></td>
<td>Branch naming, conventional commits, PR descriptions, merge strategies, conflict resolution</td>
</tr>
<tr>
<td>02</td>
<td>🐳 <strong>Docker & Containers</strong></td>
<td>Multi-stage builds, health checks, compose setup, image optimization, registry push/pull</td>
</tr>
<tr>
<td>03</td>
<td>⚙️ <strong>CI/CD Pipelines</strong></td>
<td>GitHub Actions workflows, test automation, deployment gates, environment promotion</td>
</tr>
<tr>
<td>04</td>
<td>🔍 <strong>Code Review</strong></td>
<td>Automated review checklists, diff analysis, security flags, style enforcement</td>
</tr>
<tr>
<td>05</td>
<td>📊 <strong>Monitoring & Alerts</strong></td>
<td>Health check setup, alert thresholds, on-call runbooks, incident response templates</td>
</tr>
<tr>
<td>06</td>
<td>📦 <strong>Dependency Management</strong></td>
<td>Safe upgrade paths, breaking change detection, license compliance, audit reports</td>
</tr>
<tr>
<td>07</td>
<td>💾 <strong>Backup & Recovery</strong></td>
<td>Backup verification, restore testing, retention policies, disaster recovery runbooks</td>
</tr>
<tr>
<td>08</td>
<td>📋 <strong>Project Management</strong></td>
<td>Issue triage, sprint planning assistance, release notes generation, changelog updates</td>
</tr>
</tbody>
</table>

---

## Installation

### Hermes Agent

```bash
hermes skill install https://github.com/azizaeffendi/hermes-automation-skills
```

### Claude Code

```bash
npx skills add https://github.com/azizaeffendi/hermes-automation-skills --skill hermes-automation
```

### Manual

```bash
git clone https://github.com/azizaeffendi/hermes-automation-skills.git

# Project-level
cp -r hermes-automation-skills/hermes-automation/ .claude/skills/hermes-automation/

# Global
cp -r hermes-automation-skills/hermes-automation/ ~/.hermes/skills/hermes-automation/
```

---

## Usage

### Activate the Full Skill

```
/hermes-automation
```

### Domain-Specific Commands

```bash
# Git workflow
"Set up conventional commits for this project"
"Write a PR description for my current branch"
"Resolve this merge conflict intelligently"

# Docker
"Create a production-ready Dockerfile for this Node.js app"
"Optimize my Docker image — it's 2GB"
"Set up docker-compose for local development"

# CI/CD
"Create a GitHub Actions workflow that tests, builds, and deploys"
"Add a deployment gate that requires passing tests"
"Set up branch protection rules"

# Code review
"Review this PR for issues before I merge"
"Check this diff for security problems"
"Is this code production-ready?"

# Monitoring
"Create an alert if API response time exceeds 2 seconds"
"Write a runbook for this service going down"
"Set up health checks for my containers"

# Dependencies
"Are any of my dependencies vulnerable?"
"What would break if I upgrade React to v19?"
"Generate a dependency audit report"
```

---

## Example: Git Workflow Automation

**Before Vibe Guard (manual):**
```
git add .
git commit -m "fix stuff"
git push
```

**With hermes-automation:**
```
"Commit my changes with a proper message"

→ Agent analyzes the diff, generates:
   feat(auth): add JWT refresh token rotation

   - Implements automatic refresh token rotation on every use
   - Adds 30-day absolute expiry for refresh tokens
   - Invalidates all tokens on password change

   Closes #142
```

---

## Example: Docker Optimization

```
"My Docker image is 1.8GB. Optimize it."

→ Agent produces:
   1. Multi-stage build separating build and runtime
   2. .dockerignore to exclude node_modules, .git, tests
   3. Alpine base image for runtime stage
   4. Layer caching optimization for dependencies
   5. Non-root user for security
   
   Result: 180MB (90% reduction)
```

---

## Repository Structure

```
hermes-automation/
├── SKILL.md                           ← Master skill: entry points, routing
└── references/
    ├── git-workflow.md                ← Branch strategy, commits, PRs, merges
    ├── docker-automation.md           ← Dockerfiles, compose, optimization
    ├── cicd-pipeline.md               ← GitHub Actions, GitLab CI, deployment
    ├── code-review.md                 ← Review process, checklists, automation
    ├── monitoring-alerts.md           ← Health checks, alerts, runbooks
    ├── dependency-management.md       ← Audits, upgrades, license compliance
    ├── backup-recovery.md             ← Backup strategies, restore testing
    └── project-management.md          ← Issues, releases, changelogs
```

---

## Design Principles

Every automation skill in this library follows 4 rules:

1. **Concrete steps, not vague guidance** — numbered procedures the agent follows exactly
2. **Verification included** — every workflow ends with how to confirm it worked
3. **Pitfalls documented** — known failure modes written down so the agent avoids them
4. **Copy-paste ready** — all commands are exact, tested, and work without modification

---

## Contributing

Have an automation workflow that saves you time? Encode it as a skill and share it.

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding new automation domains.

---

<div align="center">

**[Skill Documentation](hermes-automation/SKILL.md)** · **[Changelog](CHANGELOG.md)** · **[Security Policy](SECURITY.md)**

<br/>

Made with ❤️ by [azizaeffendi](https://github.com/azizaeffendi)

*If this skill saved you time, give it a ⭐*

</div>
