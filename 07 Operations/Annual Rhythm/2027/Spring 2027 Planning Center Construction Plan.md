# Spring 2027 Planning Center Construction Plan

From [[07 Operations/Annual Rhythm/2027/Spring 2027 Leader Pathway Plan|Spring 2027 Leader Pathway Plan]] and [[06 Resources/Leader Development/Monthly Groups Ministry Newsletter|Monthly Groups Ministry Newsletter]].

## Document Status

**Build specification, December 16, 2026. Nothing below exists in Planning Center yet.** Paul asked for a construction plan that an agent with write access to Planning Center People can follow. Two objects are authorized:

| Object | Authority | Status |
|---|---|---|
| People workflow `Leader Season Renewal` | DEC-096 (renewal conversations and preparing Planning Center tools); Paul asked on December 16, 2026 to build workflows for spring launch readiness | Not built |
| People list `Current and Future Group Leaders` | DEC-100 (audience); Paul's December 16, 2026 request | Not built |

**Out of scope.** Do not change any existing workflow, step, list, form, or group. Do not add, move, or remove any card. Do not send any email or message. Do not create anything not named in this plan. Each of those needs Paul's own approval in the thread that does the work.

**Privacy.** This repository is public. Record object IDs and counts only, never names or contact details.

## Why the Groups OS Holds the Plan

The Planning Center connector available to Claude in this project reads People workflows, cards, lists, and list results, but in People it can create only notes and form submissions (audit, December 16, 2026). A builder needs either People access in the browser (Paul, or an agent using computer use in his signed-in session) or an API client with People write permission. Lists in particular may only be buildable in the browser; Planning Center's API documents lists, rules, and conditions, but this plan has not confirmed that they can be created through it.

## Known State (read December 16, 2026)

| Item | Value |
|---|---|
| Workflow category `Groups` | 99128 (holds all three existing Groups workflows) |
| Small Group Leader Application | 747380. Steps: `Welcome email / call ` (2048023), `Interviewed ` (2048024), `Attended Training ` (2048025), `Small Group Launched` (2048026). Step names carry a trailing space. 2 open cards. |
| Leader Development & Multiplication | 806489. Steps: `Invited` (2247359), `In the Pathway` (2247361), `Apprentice Identified` (2247362), `New Group Planned` (2247363). 0 cards. |
| Find a Small Group | 796627. Not touched by this plan. |
| List `Current Group Leaders` | 5442069. 15 people, auto-refresh monthly (`monthly_1`), match *any* of six group-type leader rules. Do not edit it: the January 2, 2027 newsletter uses it. |
| Default assignee | Every existing step uses the same assignee, the Groups Director. Read it from step 2048023 rather than copying an ID into this page. |

If any of these no longer match when you start, stop and report the difference before building.

## Build Order

1. Preflight checks.
2. Workflow `Leader Season Renewal` and its four steps.
3. List `Current and Future Group Leaders`.
4. Read back both objects.
5. Record the IDs in the vault.

The workflow comes first because it is independent. The list uses existing workflows only, so it does not depend on step 2.

### 1. Preflight

- Search People workflows by name `Leader Season Renewal` (include archived). If one exists, do not create a second; report it.
- Search lists by name `Current and Future Group Leaders`. Same rule.
- Confirm the Known State table above still holds.

### 2. Workflow: Leader Season Renewal

**Workflow fields**

| Field | Value |
|---|---|
| Name | `Leader Season Renewal` |
| Category | `Groups` (99128) |
| Campus | None (match the other Groups workflows) |
| Description | `Thank each serving group leader at the end of a season, hold a renewal conversation, and prepare continuing leaders for the next launch. Card notes record only the outcome and next action. A card here does not appoint anyone.` |
| Access | Groups Director as manager. Russ Daly with view access if his People permission allows it; if not, skip and report. |

**Steps, in this order** (sequence 0 to 3)

| Seq | Name | Description (paste exactly) |
|---|---|---|
| 0 | `Thank and Invite` | `The season is closing and the leader has not yet been invited to talk. Advance when the leader has received the thank-you and spring invitation (for Spring 2027, the January 2 newsletter) and a renewal conversation is arranged through personal follow-up.` |
| 1 | `Renewal Conversation` | `The conversation is arranged or has happened; the leader may be praying about it. Advance when the leader has given an answer. Note the outcome only: Continuing, Continuing with changes, Changing role, Resting, or Discerning. A leader who rests: complete the card here with a short note, and do not remove it.` |
| 2 | `Preparing for Next Season` | `The leader intends to continue. Advance when acknowledgements are verified (DEC-092), group details for the next listing are confirmed, and the leader knows the Collaboration date.` |
| 3 | `Awaiting Pastoral Disposition` | `Paul has recommended the leader and offering to Russ. Complete the card when Russ's disposition and any appointment are recorded in the approved place. A card here does not appoint anyone.` |

**Settings on every step**

| Setting | Value |
|---|---|
| Action | Assign to a person (`action_type` `assign`) |
| Default assignee | Same person as step 2048023 |
| Mark overdue after / expected response time | Off (`0`). The 7, 14, and 10 day targets in the pathway plan are suggestions Paul has not approved. |
| Skip conditions | Off |
| Auto snooze | Off |
| Automatic actions and list automations | None |

**Do not add cards.** Paul adds Fall leaders himself.

**API note.** If building through the People API (v2), the workflow is `POST /people/v2/workflows` and each step is `POST /people/v2/workflows/{workflow_id}/steps` with `name`, `description`, `sequence`, and the default assignee. Confirm the endpoints accept writes for your credentials before relying on them; otherwise build in the browser ([Create a workflow](https://help.planningcenter.com/en/139204-create-a-workflow.html)).

### 3. List: Current and Future Group Leaders

Audience under DEC-100: current group leaders, plus future leaders Paul has already had a first conversation with.

**Build by duplicating** `Current Group Leaders` (5442069) with **Actions → Duplicate**. That copies its six leader rules exactly and leaves the original untouched. Rename the copy `Current and Future Group Leaders`.

**Add two rules** to the copy:

| Rule | Conditions (all must match inside the rule) |
|---|---|
| Future leader, application path | Include: Workflows → `Small Group Leader Application` → *is in process* → any time. Exclude: on step `Welcome email / call `. |
| Future leader, development path | Include: Workflows → `Leader Development & Multiplication` → *is in process* → any time. Exclude: on step `Invited`. |

Then set the list to match **any** rule.

**If the step condition is not offered.** Planning Center's published list conditions for Workflows are *has been added*, *has been completed*, *is in process*, and *never added*, with no step choice. A step-level list has existed in this account before (list 5428619, "Small Group Leader Application on step '1. Welcome email / call '"), which suggests a step filter is reachable, possibly from the workflow step's own list option. If you cannot express "not on the first step," **stop after the two *is in process* conditions are drafted, do not save the list, and report to Paul.** Including uncontacted prospects would break DEC-100.

**Settings**

| Setting | Value |
|---|---|
| Results should show | Exact matches |
| Auto-refresh | Daily (nightly). Do not use an *In a list* condition: Planning Center warns that lists referencing other lists should not auto-refresh. |
| Category / campus | Match `Current Group Leaders` (currently none) |
| Collaborators | Groups Director as manager |
| Automations | None |
| Mailchimp sync | Off |

### 4. Read Back

Use read tools after building. Report any mismatch rather than fixing it with a second build.

| Check | Expected |
|---|---|
| Workflow found by name | Exactly one, category 99128, not archived |
| Steps | Four, sequences 0–3, names as above, `action_type` `assign`, same default assignee as 2048023, `expected_response_time_in_days` 0, skip conditions off, no auto snooze |
| Workflow cards | 0 total |
| Automations on workflow | 0 |
| List found by name | Exactly one, `auto_refresh` true, status complete |
| List count | At least the current `Current Group Leaders` count (15 on December 1), plus open cards past the first step in the two workflows. On December 16 that was 1 Small Group Leader Application card at Interviewed and 0 Leader Development cards, so expect about 16, less any overlap. Explain any other number by counts only. |
| Original list 5442069 | Unchanged rules, still auto-refresh monthly |
| Existing workflows 747380, 806489, 796627 | Unchanged step count, names, and settings |

### 5. Record the Result

On a branch, in one pull request:

- This page: fill the IDs below and change the status table to `Built` with the date.
- [[07 Operations/Workflows/Planning Center Groups|Planning Center Groups]]: add the new workflow under section 3 and the list as the newsletter audience.
- [[06 Resources/Leader Development/Monthly Groups Ministry Newsletter#Audience List|Monthly Groups Ministry Newsletter]]: record the list ID.
- [[00 Dashboard/Biweekly Review Queue|Biweekly Review Queue]] BWR-050: update the next action.
- Counts only. No names.

| Object | ID | Built on | Read back |
|---|---|---|---|
| Workflow `Leader Season Renewal` | — | — | — |
| List `Current and Future Group Leaders` | — | — | — |

## Connections

- [[07 Operations/Annual Rhythm/2027/Spring 2027 Leader Pathway Plan|Spring 2027 Leader Pathway Plan]] — why the workflow exists and how it is used
- [[06 Resources/Leader Development/Monthly Groups Ministry Newsletter|Monthly Groups Ministry Newsletter]] — why the list exists
- [[07 Operations/Workflows/Planning Center Groups|Planning Center Groups]] — operating boundaries
- [[08 Archive/Decisions/Decision History#DEC-096 — Spring 2027 Leader Renewal and January Leader Conversations|DEC-096]], [[08 Archive/Decisions/Decision History#DEC-100 — Newsletter Audience Includes Future Leaders|DEC-100]]
