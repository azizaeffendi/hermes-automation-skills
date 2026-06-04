# Contributing to Hermes Automation Skills

Thank you for helping improve this automation workflow library. Accurate, well-tested procedures save hours of debugging and prevent costly mistakes in production.

---

## 1. How to Contribute

1. **Fork** this repository
2. **Create a branch** with a descriptive name:
   - `add/monorepo-release-workflow`
   - `fix/docker-build-cache-step`
   - `improve/dependency-audit-edge-cases`
3. **Make your changes** (see What to Contribute below)
4. **Test your changes** by running the skill with an AI agent and confirming the output is correct and complete
5. **Open a Pull Request** against `main` with a clear title and description

---

## 2. What to Contribute

### Adding New Automation Workflows

- New workflows should cover a repeatable, well-defined task with a clear start state, end state, and success criteria
- Include every command needed — don't assume the agent will fill in obvious steps
- Specify the tools, runtimes, or platform versions the workflow targets
- If the workflow has destructive steps (deletes, force operations, overwrites), add explicit confirmation checkpoints

### Improving Step Accuracy

- If a step produces different output than described, or requires additional prerequisites, submit a correction
- Include the exact error or unexpected behavior you observed
- If the fix is version-specific, note which version introduced or fixed the issue

### Adding Edge Case Handling

- Real automation fails at the edges: empty directories, rate limits, network timeouts, partial failures
- If you have encountered an edge case not covered in an existing workflow, add a section describing the scenario, the symptom, and the recovery procedure
- Edge cases should be added to the relevant domain file, not as standalone files

### Adding New Automation Domains

- If you want to add a domain not currently covered, open an issue first to align on scope
- New domains should include at least 3 complete workflows before being submitted
- Follow the existing file structure: domain overview, workflows with step-by-step procedures, pitfalls, verification steps

---

## 3. Guidelines

- **Be precise.** Automation instructions are executed literally. Ambiguous steps cause failures. Use exact commands, flags, and expected outputs.
- **Explain the why.** When a step seems counterintuitive (e.g., "always run X before Y"), explain the consequence of skipping it. This helps agents provide better context to developers.
- **Test your changes with an AI agent.** Run the updated skill with Claude Code, Hermes Agent, or a compatible tool. Confirm the agent produces the correct workflow and that the steps work as described.
- **One topic per file.** Keep each file focused on a single automation domain. If a workflow spans multiple domains, put it in the most relevant domain and cross-reference the others.
- **Flag destructive operations clearly.** Any step that deletes data, overwrites files, or makes irreversible changes should be visually distinct (bold, warning callout, or explicit "DESTRUCTIVE" label) in the procedure.

---

## 4. Pull Request Checklist

Before submitting, confirm:

- [ ] The change addresses a single, well-scoped topic
- [ ] All commands are complete and tested
- [ ] Destructive steps are clearly labeled
- [ ] Edge cases and failure modes are documented
- [ ] Verification steps confirm the workflow completed successfully
- [ ] Existing formatting conventions are followed
- [ ] The PR description explains what changed and why

---

## 5. Code of Conduct

Be kind. Automation is a broad field and people come from many different backgrounds and toolchains. Disagreements about the best approach to a workflow are welcome — keep them technical and constructive. Personal attacks or dismissive responses are not acceptable.

---

## 6. License

By contributing to this repository, you agree that your contributions will be licensed under the [MIT License](./LICENSE) that covers this project. You retain the copyright to your contributions.

---

*Questions? Open an issue and we'll help you get started.*
