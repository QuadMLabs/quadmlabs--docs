---
title: Sprint Workload by Assignee
sidebar_position: 1
---

# Sprint Workload by Assignee

A free Jira dashboard gadget that shows how much work each person has in the sprint, what changed since it started, and what each person usually finishes.

Jira's built-in reports show the sprint as a whole. This gadget shows it per person, on the dashboard, so the team can see in one place whether the work is balanced before the sprint goes wrong.

## Preview

|Active sprint|Velocity|Closed sprint report|
|---|---|---|
|![Active sprint](../../static/img/sprint-workload/sprint.png)|![Velocity](../../static/img/sprint-workload/velocity.png)|![Closed sprint report](../../static/img/sprint-workload/report.png)|

## What it shows

### Workload per person

For the active sprint of a board, or for any JQL query, the gadget adds up each person's work and splits it into To do, In progress and Done.

It can sum story points, original estimate, remaining estimate or simply count work items, and subtasks can be included or left out. With a capacity per person set, whoever is over it shows in red.

### What changed since the sprint started

Next to what each person has now, the gadget shows what they had when the sprint started and the difference. Work added mid-sprint, re-estimated or reassigned is visible at once.

### Velocity

What each person completed in the last 3 or 6 closed sprints, their average per sprint and the team's. The average also appears next to the current load, as "Usual / sprint".

### Closed sprint reports

For any closed sprint: what was planned at the start, what was added later, the final scope, what was completed and what was left unfinished, per person, with the work items behind each number.

## Project Information

The gadget was built with Atlassian Forge and UI Kit. Everything runs on Atlassian: the gadget reads Jira from the browser with the permissions of the person viewing the dashboard, and it has no servers of its own.

<details>
  <summary>Technical Details</summary>

|Component          | Usage                                       |
|-------------------|---------------------------------------------|
|Jira Cloud         | Target platform                             |
|Atlassian Forge    | Application platform                        |
|Forge UI Kit       | Gadget and settings UI, charts and tables   |
|React + TypeScript | Frontend development                        |
|Jira REST API      | Work item search and change history         |
|Jira Agile REST API| Boards, sprints and estimation settings     |
|Jest               | Unit tests                                  |
|Forge CLI          | Development and deployment                  |

</details>

<details>
  <summary>How "At start" is measured</summary>

Jira Cloud does not report the moment a sprint was started, only its start date. The gadget uses that date as the baseline and rebuilds, from each work item's change history, who it was assigned to, how it was estimated and whether it was in the sprint at that moment.

Work items removed from the sprint before it ended are not included in the reports.

</details>

## Privacy

The gadget only reads Jira data, with the viewing user's permissions, and sends nothing outside Atlassian. See the [privacy policy](./privacy.md).

## Support

For questions or problems with the gadget, write to [info@quadmlabs.com](mailto:info@quadmlabs.com).
