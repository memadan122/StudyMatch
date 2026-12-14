# StudyMatch: Jira Setup Guide

This guide builds the StudyMatch Jira project described in the Final Documentation (Section 2.2 and Appendix D).
It takes about 30–40 minutes. Everything here is on Jira's **free plan** (up to 10 users).

Files in this folder:

| File | What it creates |
|---|---|
| `studymatch_backlog_import.csv` | 6 epics + 42 user stories (SM-4 to SM-51 on the live site) with story points, priority and a sprint label |
| `studymatch_risks_import.csv` | 10 risks as tasks labelled `risk` (likelihood, impact, owner, mitigation in the description) |

---

## Step 1. Create your free Jira site

1. Go to **https://www.atlassian.com/software/jira/free** and click **Get it free**.
2. Sign up with your student email and choose a site name, for example `studymatch-team` (your site becomes `studymatch-team.atlassian.net`).
3. When asked what you are working on, choose **Software development**. Skip the team invites for now.

## Step 2. Create the Scrum project

1. Go to **Projects → Create project**.
2. Choose **Software development → Scrum → Use template**.
3. Choose **Team-managed**.
4. Name: `StudyMatch`. Key: **`SM`** (this matters: the report refers to SM issue keys. Jira's template adds three sample items first, so the import starts at SM-4).
5. Click **Create project**.

Team-managed Scrum projects already have story point estimation turned on.

## Step 3. Import the backlog (epics and stories)

1. Click the **⚙ settings** icon (top right) → **System** → **External system import** → **CSV**.
   *(Newer Jira versions: in the project, open the **•••** menu at the top of the backlog → **Import work items** → **CSV**.)*
2. Upload `studymatch_backlog_import.csv` and continue.
3. Choose project **StudyMatch (SM)**.
4. Map the columns:

| CSV column | Jira field |
|---|---|
| Issue ID | Issue Id (or Work item Id) |
| Parent ID | Parent Id (or Parent) |
| Issue Type | Issue Type (Work type) |
| Summary | Summary |
| Description | Description |
| Story point estimate | Story point estimate |
| Priority | Priority |
| Labels | Labels |

5. Click **Begin import**. You should get **48** created issues: 6 epics, with each story linked under its epic.

## Step 4. Import the risk register

Repeat Step 3 with `studymatch_risks_import.csv` (columns: Issue Type, Summary, Description, Priority, Labels).
You should get **10** tasks labelled `risk`.

## Step 5. Create the five sprints

On the **Backlog**, click **Create sprint** five times, then rename each one (••• → Edit sprint):

| Sprint | Sprint goal | Dates |
|---|---|---|
| Sprint 0 | Discovery and set-up | 28 Sep – 9 Oct 2026 |
| Sprint 1 | Accounts and profiles | 12 Oct – 23 Oct 2026 |
| Sprint 2 | Matching and privacy | 26 Oct – 6 Nov 2026 |
| Sprint 3 | Groups, chat and booking | 9 Nov – 20 Nov 2026 |
| Sprint 4 | Trial, quality and release | 23 Nov – 4 Dec 2026 |

## Step 6. Move stories into their sprints

The quickest way is a bulk change:

1. Go to **Filters → Search work items**, switch to **JQL** and run:
   `project = SM AND labels = sprint-0`
2. Click **••• → Bulk change all**, then select all → **Edit** → **Sprint** = *Sprint 0* → confirm.
3. Repeat for `sprint-1` to `sprint-4`. Items labelled `later` stay in the backlog.

Check the totals on the backlog: Sprint 0 = 8 points, Sprint 1 = 21, Sprint 2 = 24, Sprint 3 = 26, Sprint 4 = 22.
*(The CSV holds the points that were **completed** in each sprint, so totals may be slightly lower. Add a small "carried over" story if you want the planned totals to match the report exactly.)*

## Step 7. Risk Register filter

1. **Filters → Search work items → JQL:**
   `project = SM AND labels = risk ORDER BY priority DESC`
2. **Save filter** → name it `Risk Register`.

## Step 8. Dashboard

1. **Dashboards → Create dashboard** → name `StudyMatch`.
2. Add these gadgets:
   - **Filter results** → Risk Register
   - **Sprint burndown** (or *Sprint health*) → StudyMatch board
   - **Issue statistics** → project SM, by *Status*
   - **Pie chart** → project SM, by *Assignee* (shows who is working on what)
3. Share the dashboard with your facilitator (••• → Share).

## Step 9. Automation (two simple rules)

**Project settings → Automation → Create rule:**

1. *Blocked alert*: Trigger **Work item flagged** → Action **Send email** to the assignee and to you.
2. *Due date reminder*: Trigger **Scheduled** (daily) with JQL `project = SM AND due = 2d` → Action **Send email** to the assignee.

## Step 10. Connect GitHub (optional, once the repo exists)

**Apps → Explore more apps → GitHub for Jira** → connect your GitHub account and choose the `studymatch` repository.
Put the issue key in branch names and commits (for example `feature/SM-41-availability-grid`) and the code shows up on the Jira issue.

## Step 11. Team and assignees

**People → Add people** to invite teammates (free for up to 10 users), then set an **Assignee** on each story.
Invite your facilitator so they can view the project.

## Step 12. Velocity report and screenshots for your evidence

The **velocity report** (Reports → Velocity) only fills in after sprints are **started and completed**.
To show it: start Sprint 0, move its stories to **Done**, complete the sprint, and repeat for each sprint.
Jira records the real date you complete each sprint.

Take screenshots of: the backlog, the active sprint board, the Risk Register filter, the dashboard and the velocity report.
They make good evidence for the GitHub `project` folder or an appendix.
