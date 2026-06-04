---
name: New Automation Workflow
about: Propose or track the creation of a new automation workflow, skill, or pipeline
title: "feat(automation): [name of the new workflow]"
labels: ["type:feature", "scope:automation", "priority:medium"]
assignees: []
---

## Workflow Name

<!-- Short, descriptive name for this automation (e.g., "Nightly dependency audit") -->

## Purpose

<!-- What task does this workflow automate? What manual work does it replace?
     What is the trigger and what is the expected outcome? -->

## Trigger

- [ ] Push to branch
- [ ] Pull request opened/updated
- [ ] Scheduled (cron)
- [ ] Manual (workflow_dispatch)
- [ ] Webhook event
- [ ] Other: ___

## Workflow Steps (High Level)

1. 
2. 
3. 

## Inputs

| Input name | Type   | Required | Description |
|------------|--------|----------|-------------|
|            | string |          |             |

## Outputs / Artifacts

<!-- What does this workflow produce? (e.g., test report, built image, notification) -->

## Tools / Services Required

- [ ] Docker
- [ ] GitHub Actions
- [ ] Slack webhook
- [ ] AWS / GCP / Azure
- [ ] Database
- [ ] Other: ___

## Error Handling

<!-- What should happen if the workflow fails?
     Notification? Rollback? Retry? Leave the system in a known state? -->

## Success Criteria

<!-- How do we know this automation is working correctly in production? -->

- [ ] 
- [ ] 

## References

<!-- Links to existing similar automations, documentation, or prior art. -->

## Checklist

- [ ] I verified no existing workflow already covers this use case
- [ ] I described the trigger clearly
- [ ] I listed all external service dependencies
- [ ] I described the error handling behavior
