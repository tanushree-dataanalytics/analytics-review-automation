# Analytics Review Automation

An n8n workflow built for the **Analytics team at Adikteev**, as part of my internship.

I was involved in this project, and to really understand how it works, I rebuilt the first part of it myself, node by node, in a separate test workflow (`Analytics Review Automation - Test`).

> **Note:** This is a learning project, not the production workflow.

---

## The problem

The Analytics team gets many data requests. Before this workflow, finished work was often missing key things: no link to the code, no ticket ID, a changed template with no explanation, or the output saved in the wrong place.

These gaps were usually found **after delivery**, which meant extra rework and slow, manual reviews.

**Goal:** cut post-delivery rework by 50% by catching these problems automatically, before work is marked as done.

---

## What we built

An n8n automation that reviews every analytics task on its own:

- **Review workflow**: checks each task, gives it a **Process Respect Score**, and tells the requester what to fix.
- **Weekly summary workflow**: posts a weekly report of the scores to the team's Slack channel.

---

## What it does

Every 10 minutes, the workflow:

1. Gets the tasks in the Asana **Under Review** section.
2. Checks that the task has a valid **GitHub commit link**. If not, it comments on the task.
3. Gets the analysis file from GitHub.
4. Checks that the **ticket ID** is in the code.
5. Checks that the task's **scope** is filled in.
6. Checks whether the analysis uses a **template** or is **ad hoc**.
7. Runs an AI **code review** with Dust.
8. Checks that the output sheet is in the shared **Drive folder**.
9. Gives a **Process Respect Score** and sends the requester a **Slack DM** with feedback.
10. Saves the result to the **review log** and moves the task to **Reviewed**.

Every Friday at 11:00 (Paris time), a summary is posted to the team's Slack channel.

### The 5 checks

| Check | What passes |
|---|---|
| **GitHub link** | The task links to the relevant code. |
| **Ticket ID** | The ticket ID is in the analysis code. |
| **Template match** | The analysis follows the expected template. |
| **Code review** | Dust finds no critical mistakes. |
| **Output folder** | The output sheet is in the shared Drive folder, or marked as not applicable. |

### Template vs. ad hoc analyses

Not every analysis uses a template. The workflow handles each case:

- **Template-based analysis**: the GitHub file is checked against the template (section banners, Hive tables, title). Changes that aren't explained score 0.
- **First-time ad hoc analysis**: scores 1 and is added to the ad hoc tracking sheet.
- **Repeated or similar ad hoc analysis**: still scores 1, but is flagged in the tracking sheet, and the requester gets a Slack message suggesting they turn it into a reusable template.

To spot repeats, the workflow compares the task's title and summary with the ad hoc log.

---

## Flow diagram

```mermaid
flowchart TD
    A(["Every 10 minutes"]) --> B["Get tasks in Asana: Under Review"]
    B --> C["Read task fields"]
    C --> D{"GitHub link exists and valid?"}
    D -->|No| E["Comment on Asana task: fix the GitHub link"]
    D -->|Yes| F["Get commit and analysis file from GitHub"]
    F --> G["Check ticket ID in code"]
    G --> H{"Scope complete?"}
    H --> I{"Template used?"}
    I -->|Yes| J["Check against template"]
    I -->|No| K["Ad hoc check and tracking sheet"]
    J --> L["Code review with Dust"]
    K --> L
    L --> M["Check output Drive folder"]
    M --> N["Calculate Process Respect Score"]
    N --> O["Send Slack DM to requester"]
    O --> P["Save to review log"]
    P --> Q["Move task to Reviewed"]
    R(["Every Friday 11:00"]) --> S["Read review log"]
    S --> T["Post weekly summary to Slack channel"]
```

---

## Tools

| Tool | Used for |
|---|---|
| **n8n** | Running the workflows |
| **Asana** | Source of tasks |
| **GitHub** | Getting and checking the code |
| **Dust** | AI code review |
| **Slack** | Feedback DMs and weekly summary |
| **Google Sheets / Drive** | Review log, ad hoc tracking, output folder |

---

## Status

In testing during December 2026, using real tickets before the full team adopts it.

**Next steps:**

1. Watch the full flow: scoring → Slack notification → review → review log → weekly summary.
2. Find and fix issues and edge cases as they come up.
3. Track weekly results and collect team feedback to decide if it's ready for adoption.
