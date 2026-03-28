# Azemble Connect — Platform User Guide (All Users)

This document explains **how to use Azemble Connect** end-to-end for:

- Individual Contributors (ICs)
- People Managers / Team Leads
- HR
- Founders / Leadership

It is intentionally “hyper-detailed” so it can double as training material and internal documentation.

---

## How to add screenshots to this guide

This repo includes a dedicated folder for screenshots:

- `docs/screenshots/`

Throughout this document you’ll see placeholders like:

```md
![Screenshot — Login](screenshots/01-login.png)
```

To add a screenshot:

1. Take the screenshot (PNG preferred).
2. Save it into `docs/screenshots/` using the referenced filename.
3. The image will automatically render in Markdown preview.

If you prefer different filenames, just update the Markdown image link.

---

## Table of contents

- [1. What Azemble Connect is](#1-what-azemble-connect-is)
- [2. Access model (roles, permissions, hierarchy)](#2-access-model-roles-permissions-hierarchy)
- [3. Logging in and first-time access](#3-logging-in-and-first-time-access)
- [4. Onboarding wizard (15 steps)](#4-onboarding-wizard-15-steps)
- [5. Navigating the app (sidebar, top bar, modals)](#5-navigating-the-app-sidebar-top-bar-modals)
- [6. Home dashboard](#6-home-dashboard)
- [7. Tasks (Delivery Board / Command Center)](#7-tasks-delivery-board--command-center)
- [8. Projects](#8-projects)
- [9. Budgets (Budget Allocation)](#9-budgets-budget-allocation)
- [10. Reporting (Reporting Table)](#10-reporting-reporting-table)
- [11. Contacts, Departments, Teams](#11-contacts-departments-teams)
- [12. Chat (Direct Messages)](#12-chat-direct-messages)
- [13. Leaves](#13-leaves)
- [14. Holidays](#14-holidays)
- [15. Leaves Calendar](#15-leaves-calendar)
- [16. Attendance](#16-attendance)
- [17. Meetings (Jitsi-enabled)](#17-meetings-jitsi-enabled)
- [18. Calendar](#18-calendar)
- [19. Announcements](#19-announcements)
- [20. Employee Onboarding (HR/Founder)](#20-employee-onboarding-hrfounder)
- [21. Notifications](#21-notifications)
- [22. Profile & password management](#22-profile--password-management)
- [23. Legal pages](#23-legal-pages)
- [24. Troubleshooting & FAQ](#24-troubleshooting--faq)

---

## 1. What Azemble Connect is

Azemble Connect is an internal company operating system used to:

- centralize daily work (tasks/projects)
- track attendance (check-in / check-out)
- manage leave (balances, requests, approvals)
- run scheduling (calendar + meetings)
- keep the org aligned (announcements, reporting chain)
- provide a people directory (contacts/teams)
- enable internal messaging (direct chat)

The platform is designed so users only see what they are allowed to access (RBAC + hierarchy).


![Screenshot — Home Dashboard](screenshots/02-home-dashboard.png)

---

## 2. Access model (roles, permissions, hierarchy)

Azemble Connect enforces access using:

- **authentication** (you must be logged in)
- **onboarding completion** (you must complete the 15-step setup)
- **permissions** (fine-grained “can view / can create / can approve / can manage”)
- **hierarchy** (higher roles can do additional actions, and see more org-wide context)

### 2.1 Roles

Users have a **primary role** (and potentially additional roles). Example roles you may see referenced in the UI:

- Founder
- HR
- Leadership roles (C-level/VP/etc.)
- Employee (default)

### 2.2 Permissions

The platform uses permission keys (examples):

- `home.view.own`
- `tasks.view.own`, `tasks.assign.team`, `tasks.update.own`
- `projects.view.team`, `projects.create.team`
- `leave.view.own`, `leave.request.own`, `leave.approve.team`
- `calendar.view.own`, `calendar.create.team`
- `attendance.mark.own`
- `message.view.own`, `message.send.own`
- `announcements.view.company`, `announcements.create.company`
- `teams.view.team`, `teams.manage.team`
- `reporting.view.team`, `reporting.manage.team`
- `holidays.view.company`, `holidays.manage.company`
- `leaves.calendar.view.team`

You do **not** need to memorize these. They are included here so admins can map policy to UI behavior.

### 2.3 Why you might not see a module

If you cannot see a sidebar item or get redirected away from a page, it’s usually because:

1. You are not logged in, or
2. You have not completed onboarding, or
3. Your role does not have the required permission(s)

**What to do**

- If you are new: finish onboarding first.
- If you are onboarded: ask Founder/HR/admin to assign the correct role/permissions.

---

## 3. Logging in and first-time access

### 3.1 Sign in

1. Open the Azemble Connect URL in your browser.
2. You will be redirected to the **Sign In** page if you are not authenticated.
3. Enter:
   - **Email** (your company email)
   - **Password**
4. Click **Sign In**.


![Screenshot — Login](screenshots/01-login.png)

### 3.2 What happens after login

After a successful login:

- If you are **not onboarded**, you will be sent to the onboarding wizard (setup step 1).
- If you are onboarded, the system redirects you to the first module you are allowed to access (home/tasks/calendar/attendance/chat/announcements/profile).

### 3.3 Logging out

- Open the profile menu (top-right) and click **Logout**.

---

## 4. Onboarding wizard (15 steps)

All new users must complete onboarding to unlock the platform.

### 4.1 How onboarding works

- Onboarding is a 15-step flow.
- You cannot skip ahead; each step must be completed in order.
- The platform stores onboarding progress and will return you to the next required step.


![Screenshot — Onboarding Wizard](screenshots/03-onboarding-wizard.png)

### 4.2 Step-by-step instructions (Steps 1–15)

Below are the steps and what you must do on each one.

#### Step 1 — Welcome

- Read the intro.
- Click **Continue** to begin.

#### Step 2 — Basic Name

Fill:

- **First Name** (required)
- **Last Name** (required)

What happens:

- Your display name is updated to `FirstName LastName`.

#### Step 3 — Contact Info

Fill:

- **Phone** (required)
- **Timezone** (required; example: `Asia/Calcutta`, `America/New_York`, etc.)

Why timezone matters:

- meetings, logs, and timestamps render in your chosen timezone where applicable.

#### Step 4 — Birth & Address

Fill:

- **Date of Birth** (required)
- **Address Line** (required)
- **City** (required)
- **Country** (required)

#### Step 5 — Emergency Contact

Fill:

- **Emergency Contact Name** (required)
- **Emergency Contact Phone** (required)

#### Step 6 — Avatar Upload

Upload:

- **Profile Picture** (required at onboarding time)

Tip:

- Use a clear headshot (square works best).

#### Step 7 — Employment Details

Fill:

- **Employment Type** (required; one of: Full-Time / Part-Time / Contract / Intern)
- **Job Title** (required)

#### Step 8 — Work Preferences

Fill:

- **Preferred Language** (required)
- **Work Mode** (required; one of: Hybrid / Remote / Onsite)

#### Step 9 — Skills

Fill:

- **Skills** (required; comma-separated text)

Example:

- `Laravel, PostgreSQL, Sales Ops, Project Management`

#### Step 10 — Bio

Fill:

- **Short Bio** (required)

Tip:

- Keep it short; people will read this in the directory context.

#### Step 11 — Accept Terms

Action:

- Check the box: “I have read and accepted the policy for this step.”
- (Optional) open policy links in a new tab to review.

#### Step 12 — Accept Privacy

Same as Step 11 (privacy policy).

#### Step 13 — Accept Security

Same as Step 11 (security policy).

#### Step 14 — Accept Secrecy

Same as Step 11 (secrecy / confidentiality policy).

#### Step 15 — Final Review

Action:

- Check “I confirm all details are correct.”
- Click **Finish Setup**

What happens:

- Your account is marked **Onboarded**
- You are redirected to your allowed landing page (Home/Tasks/etc.)

---

## 5. Navigating the app (sidebar, top bar, modals)

### 5.1 Sidebar navigation

The left sidebar is the primary navigation. Items may include:

- **Home**
- **Work** (submenu)
  - Tasks
  - Projects
  - Budgets
  - Reporting
- **People** (submenu)
  - Contacts
- **Chat**
- **Time Off** (submenu)
  - Leave Balance
  - Holidays
  - Leaves Calendar
- **Schedule** (submenu)
  - Attendance
  - Meetings
  - Calendar
- **Announcements**
- **Employee Onboarding** (HR/Founder)
- **Profile**

Your sidebar may show fewer items depending on permissions.


![Screenshot — Sidebar](screenshots/04-sidebar.png)

### 5.2 Top bar (clock + notifications + profile menu)

Typical top bar elements:

- A **clock** (auto-updates)
- A **notifications** button/dropdown
- A **profile menu** for profile actions and logout

### 5.3 Modals

Many “Create” actions open a modal dialog (instead of navigating to a new page).

Examples:

- Assign Task
- Add New Project
- Allocate Budget
- Request Time Off
- Add Holiday
- Create Calendar Event
- Publish Announcement

**Modal tips**

- Click the **X** button to close.
- Clicking outside the modal may close it.
- If a form fails validation, fix the highlighted/required inputs and resubmit.

---

## 6. Home dashboard

The Home page is a “Company operations overview” focused on your day-to-day.

### 6.1 What you see on Home

Common sections:

- Greeting (Good morning/afternoon/evening) and your name
- KPI cards:
  - **Open Tasks**
  - **Projects**
  - **Today Meetings**
- **Weekly Attendance Pulse**
  - Completed hours this week
  - Weekly target hours
  - Check In / Check Out button (depending on current open log)
- **Today Timeline**
  - list of your events with start/end time
- **Quick Links**
  - shortcuts to common modules you’re allowed to access
- **Assigned Tasks** (recent)
- **Recent Projects** (recent)
- **Announcements** (recent)


![Screenshot — Home KPIs](screenshots/05-home-kpis.png)

### 6.2 Check in / check out from Home

On the “Weekly Attendance Pulse” card:

- If you are currently checked in, you see **Check Out**
- If you are not checked in, you see **Check In**

Clicking these buttons immediately records your attendance event.

---

## 7. Tasks (Delivery Board / Command Center)

The Tasks page is a kanban-style “Delivery Board” that supports hierarchical assignment.

### 7.1 Key concepts

- Tasks are grouped by status:
  - **Planned** (`todo`)
  - **In Progress** (`in_progress`)
  - **Blocked** (`blocked`)
  - **Completed** (`done`)
- Tasks can be:
  - **personal** (created by you for yourself)
  - **assigned** (created by a manager/lead and assigned to a person)
- Tasks may be linked to a **Project**


![Screenshot — Task Board](screenshots/06-tasks-board.png)

### 7.2 Search and status filter

At the top of the Tasks page:

- **Search Task** (`q`): searches by title or description
- **Status Filter** (`status`): restricts results to a single status or all
- Click **Apply** to filter

### 7.3 Add a personal task (“Add New Task”)

1. Click **Add New Task**
2. In the modal:
   - **Task title** (required)
   - **Project** (optional; “No linked project” available)
3. Click **Save**

When to use personal tasks:

- quick reminders
- tasks that don’t need formal assignment/audit trail

### 7.4 Assign a task (manager/lead only)

If you have permission to assign, you will see **Assign Task**.

1. Click **Assign Task**
2. Fill the fields:
   - **Title** (required)
   - **Assignee** (required)
   - **Priority** (required: `low`, `medium`, `high`, `critical`)
   - **Linked Project** (optional)
   - **Due Date** (optional datetime)
   - **Visibility** (required: `own`, `team`, `department`, `company`)
   - **Description** (optional)
3. Click **Assign Task**

What happens:

- The task appears on the board for both the creator and assignee (subject to visibility rules).

### 7.5 Update task status

Each task card includes a **Status** dropdown.

1. Choose the new status (Planned / In Progress / Blocked / Completed)
2. Click **Update** (if present) or the form submits depending on UI

Suggested status usage:

- **Planned**: not started yet
- **In Progress**: actively being worked on
- **Blocked**: waiting on dependency (person, decision, resource)
- **Completed**: done and verified

### 7.6 Star / priority toggle

Tasks can be “starred” by toggling priority emphasis:

- Click the **star icon** on the task card to toggle highlighted priority state.

### 7.7 Archive a task

Some task cards include an archive/close icon.

Use archive when:

- the task is no longer relevant
- it should be removed from active board views without deleting historical context

---

## 8. Projects

Projects represent longer-running initiatives. They integrate with tasks (project progress is auto-updated from linked tasks).

### 8.1 View projects

In the table you will typically see:

- **Name**
- **Owner**
- **Status** (`planning`, `active`, `on_hold`, `completed`)
- **Progress %**


![Screenshot — Projects](screenshots/07-projects.png)

### 8.2 Create a project (if permitted)

1. Click **Add New Project**
2. Fill:
   - **Name** (required)
   - **Owner** (required)
   - **Status** (required)
   - **Progress %** (required; typically starts at 0)
   - **Starts On** (optional)
   - **Ends On** (optional)
   - **Description** (optional)
3. Click **Create Project**

### 8.3 Delete a project (if permitted)

If you can manage projects, you’ll see a **Delete** button for each project row.

1. Click **Delete**
2. Confirm if prompted

Note:

- Deleting a project may impact linked tasks’ reporting context.

---

## 9. Budgets (Budget Allocation)

Budgets are managed as private hierarchical envelopes (only participants in the budget chain can see that allocation).

### 9.1 View budget allocations

The main table typically shows:

- **From** (allocator)
- **To** (recipient)
- **Fiscal Year**
- **Amount**
- **Purpose**
- **Status**


![Screenshot — Budgets](screenshots/08-budgets.png)

### 9.2 Allocate budget (if permitted)

1. Click **Allocate Budget**
2. Fill:
   - **Allocate To** (recipient user)
   - **Fiscal Year** (example: current year)
   - **Amount (INR)** (number; supports decimals)
   - **Purpose** (optional text)
3. Click **Allocate**

### 9.3 Budget charts (leadership only)

If you have high-enough hierarchy access, you may also see:

- **Role Budget Allocation Pie**
- **Project Budget Allocation**

These visualize summary allocations.

### 9.4 Allocate budget to a project (if permitted)

1. Click **Allocate to Project**
2. Fill:
   - **Project**
   - **Fiscal Year**
   - **Amount (INR)**
   - **Notes** (optional)
3. Click **Allocate Project Budget**

---

## 10. Reporting (Reporting Table)

Reporting defines who reports to whom (org hierarchy). It also powers visibility rules for some modules.

### 10.1 View reporting table

The table shows:

- **Author** (employee)
- **Function** (role + department)
- **Status** (Online/Offline)
- **Reporting To**
- **Action** (Edit)

“Online” is typically determined by recent activity.


![Screenshot — Reporting](screenshots/09-reporting.png)

### 10.2 Edit a person’s manager

1. Click **Edit** for a user (or click **Update Reporting Chain**)
2. In the modal:
   - Choose **Employee**
   - Choose **Manager**
   - Add **Notes** (reason for change)
3. Click **Update Reporting Chain**

Tip:

- The “Edit” button pre-fills the modal with the selected employee and current manager.

### 10.3 Reporting history

Reporting changes appear in a history table including:

- employee
- old manager
- new manager
- changed by

Use history for audit and organizational clarity.

---

## 11. Contacts, Departments, Teams

The **Contact** page doubles as:

- People directory (contacts grid)
- Team administration (if you have permissions)


![Screenshot — Contacts](screenshots/10-contacts.png)

### 11.1 Search contacts

1. Use the search input: “Search contacts by name or email”
2. Click **Search**

### 11.2 Directory cards

Each contact card shows:

- avatar
- name
- email
- team/department/role (depending on profile completeness)

### 11.3 Departments (admins/managers only)

If you can manage teams, you can:

- **Add Department**
- **Add Team**

### 11.4 Create a team (if permitted)

In the “Add Team” modal you typically set:

- team name
- department linkage
- manager (if applicable)

### 11.5 Assign or change a team manager (if permitted)

From the Teams table:

1. Use the manager dropdown (if editable for you)
2. Click **Save**

### 11.6 Add a team member (if permitted)

From a team’s row:

1. Choose a user from the dropdown
2. Click **Add**

### 11.7 Delete a team (if permitted)

From a team’s row:

1. Click **Delete**
2. Confirm the prompt

Important:

- Deleting a team “removes the team” but should not delete user accounts.

---

## 12. Chat (Direct Messages)

Chat provides 1:1 direct messaging.

### 12.1 Chat layout

- Left: list of direct message conversations
- Right: message log and composer for selected conversation


![Screenshot — Chat](screenshots/11-chat.png)

### 12.2 Start a new direct message

1. Click **New DM**
2. Select a user
3. Start the conversation

### 12.3 Read and send messages

To send a message:

1. Click into the “Type your message” input
2. Enter your message (up to 4000 characters)
3. Click **Send**

### 12.4 Pin / unpin a conversation

In the DM list:

- Use the **pin** action to keep important DMs at the top.

### 12.5 Close a DM

If the UI shows a close action:

- Closing removes you from the DM participant list.
- If both participants close, the DM may be deleted.

### 12.6 Real-time behavior

Chat may update in real-time using a pub/sub provider (e.g., Ably) when configured.

If you do not see real-time updates:

- refresh the page
- confirm your network connectivity
- verify that real-time is configured for your environment

---

## 13. Leaves

Leaves is where you:

- see your leave balances
- request time off
- (if permitted) approve team leave
- (Founder) allocate leave balances


![Screenshot — Leaves](screenshots/12-leaves.png)

### 13.1 My Leave Balance

The table shows for the current year:

- **Type**
- **Allocated**
- **Used**
- **Remaining**

If you see “No leaves allocated yet”:

- Contact Founder/HR for allocation.

### 13.2 Request time off

1. Click **Request Time Off**
2. Fill the request:
   - leave type
   - start date
   - end date
   - reason (text)
3. Submit

Important rules:

- Requests must fit within your remaining balance.
- Status is initially `pending` until reviewed (if approvals are enabled for your org).

### 13.3 Review requests (managers/approvers)

If you can approve, you see **Team Leave Requests**.

For each pending request you can:

- **Approve**
- **Reject**

Use “Reject” when:

- insufficient balance
- conflicting schedule
- insufficient notice
- policy constraints

### 13.4 Create a Leave Type (approvers only)

If enabled for you:

1. Click **Create Leave Type**
2. Provide leave type details
3. Save

### 13.5 Allocate leaves (Founder only)

“Allocate Leaves” lets Founder allocate:

- to a **Single User**, or
- to **Everyone**

Fields:

- Allocation Scope (`user` or `everyone`)
- Employee (ignored if `everyone`)
- Leave Type
- Fiscal Year
- Allocated Days

---

## 14. Holidays

Holidays is the official (and optional) holiday calendar.

### 14.1 View holidays

Each row shows:

- Name
- Date
- Country code (example: `IN`)
- Type (Optional vs Mandatory)


![Screenshot — Holidays](screenshots/13-holidays.png)

### 14.2 Add a holiday (if permitted)

1. Click **Add Holiday**
2. Fill:
   - Name
   - Date
   - Country Code
   - Optional Holiday (checkbox)
3. Click **Add Holiday**

---

## 15. Leaves Calendar

Leaves Calendar shows an approved-leaves timeline (useful for planning).

### 15.1 What you see

- Employee name
- From date
- To date
- Duration (days)


![Screenshot — Leaves Calendar](screenshots/14-leaves-calendar.png)

---

## 16. Attendance

Attendance tracks check-ins/check-outs and weekly target progress.


![Screenshot — Attendance](screenshots/15-attendance.png)

### 16.1 Check in / check out

At the top of Attendance:

- If you have an open log, you see **Check Out**
- If you do not, you see **Check In**

Rules of thumb:

- Check in when you start work.
- Check out when you end your work day.

### 16.2 Weekly target progress

Attendance shows:

- Weekly minimum target (in hours)
- Hours completed so far this week
- Progress percentage

### 16.3 My Recent Logs

A log row contains:

- Check In timestamp
- Check Out timestamp (or “Active”)
- Hours (calculated from minutes)
- Status (Open/Closed)

### 16.4 Hierarchy Weekly Summary (managers)

If you have hierarchy visibility, you may see:

- team member name
- role
- hours this week
- whether they met the target

Use this for:

- early detection of attendance issues
- helping team members who are blocked

---

## 17. Meetings (Jitsi-enabled)

Meetings provides a meeting calendar and scheduling interface.


![Screenshot — Meetings](screenshots/16-meetings.png)

### 17.1 Upcoming meetings (sidebar)

The “You are going to” section shows:

- title
- date/time
- scope (Company vs Team)
- host

If a meeting is completed:

- “Join Disabled” appears

### 17.2 Join a meeting

If a meeting has a `meeting_link` and is not completed:

- Click **Join** to open the meeting link in a new tab.

### 17.3 Start a meeting (host only)

If you created the meeting, you may see **Start**.

- Click **Start** to start the meeting session (typically prepares the Jitsi room/link).

### 17.4 Create a meeting (if permitted)

1. Click **+ Add New Event**
2. Fill:
   - Title (required)
   - Description (optional)
   - Starts (required datetime)
   - Ends (required datetime)
   - Global (Yes/No)
   - Use Jitsi (Yes/No)
   - External Link (required only if Use Jitsi = No)
   - Invite Users (multi-select)
3. Click **Save Event**

Invite selection tip:

- Hold Ctrl/Cmd to select multiple users.

---

## 18. Calendar

Calendar aggregates:

- personal events/reminders
- meetings
- approved leaves
- holidays
- company-wide events (if created)


![Screenshot — Calendar](screenshots/17-calendar.png)

### 18.1 Calendar views

Use the view buttons:

- Day
- Week
- Month

### 18.2 Navigate dates

Use:

- left arrow: previous period
- Today: jump to current date
- right arrow: next period

### 18.3 Add an event (if permitted)

1. Click **Add Event**
2. Fill:
   - Title (required)
   - Type (required: Personal / Reminder / Meeting)
   - Description (optional)
   - Starts At (required)
   - Ends At (required)
   - Create as company-wide event (checkbox; typically restricted)
3. Click **Create Event**

Best practices:

- Use “Reminder” for personal reminders.
- Use “Meeting” type for non-Jitsi external meetings if needed.

---

## 19. Announcements

Announcements are company updates with rich formatting and branded presentation.


![Screenshot — Announcements Feed](screenshots/18-announcements.png)

### 19.1 Reading announcements

Each announcement card typically includes:

- author identity (name/avatar)
- timestamp
- optional cover image
- formatted content (Markdown or sanitized HTML)
- pinned status indicator (if pinned)

### 19.2 Create an announcement (if permitted)

1. Click **Create Announcement**
2. Fill:
   - **Title** (required)
   - **Content Format**
     - `markdown` (recommended for most updates)
     - `html` (for advanced layouts)
   - **Cover Image URL** (optional)
   - **HTML File Upload** (optional)
   - **Body** (required)
   - **Accent Color** (optional; e.g. `#0f172a`)
   - **Background Color** (optional; e.g. `#ffffff`)
   - **Text Color** (optional; e.g. `#1e293b`)
   - **Pin this announcement** (optional)
   - **Expires At** (optional)
3. Click **Publish**

Markdown tips:

- Use headings `#`, `##`
- Use lists `- item`
- Use links `[text](https://...)`
- Use images with `![](url)`

HTML tips:

- Keep HTML clean and minimal.
- The system sanitizes HTML before rendering (unsafe tags/attributes may be removed).

---

## 20. Employee Onboarding (HR/Founder)

Employee Onboarding is used by HR/Founder to create new employee accounts and manage onboarding.


![Screenshot — Employee Onboarding](screenshots/19-employee-onboarding.png)

### 20.1 View employee list

The list shows:

- name
- email
- role
- onboarded status (Yes/No)
- manager (reports-to)
- action (e.g., Fire for Founder in allowed cases)

### 20.2 Add an employee

1. Click **Add Employee**
2. Fill:
   - Name (required)
   - Email (required)
   - Role (required)
   - Reports To (optional)
   - Department (optional)
   - Team (optional)
3. Click **Create Employee**

Important:

- Employee code is auto-generated.
- Default temporary password is: **`password`**

Recommended process:

1. Create employee
2. Share initial credentials securely
3. Instruct employee to:
   - finish onboarding
   - change password immediately (Profile page)

### 20.3 Terminate (“Fire”) an employee (Founder only)

Founder may see a **Fire** button for eligible employees.

Common constraints:

- You cannot terminate your own account.
- Founder accounts cannot be terminated from this page.

---

## 21. Notifications

Notifications appear in the top bar (usually as a bell icon).

Typical examples:

- chat message notifications
- workflow events (task assignment, approvals, etc.)

### 21.1 Mark all as read

1. Open notifications
2. Click **Read all** (or equivalent)

This marks all unread notifications as read.


![Screenshot — Notifications](screenshots/20-notifications.png)

---

## 22. Profile & password management

Your Profile page is the authoritative place to update your:

- display name
- timezone
- personal profile details
- avatar
- password


![Screenshot — Profile](screenshots/21-profile.png)

### 22.1 Update profile details

1. Open **Profile**
2. Update fields:
   - Display Name
   - Timezone
   - First Name / Last Name
   - Phone (optional)
   - Avatar URL (optional)
3. (Recommended) Upload an avatar:
   - Avatar Upload file input
4. Click **Save Profile**

### 22.2 Change password

In the “Change Password” section:

1. Enter **Current Password**
2. Enter **New Password**
3. Enter **Confirm New Password**
4. Click **Save Profile**

If you do not want to change your password:

- leave password fields blank

---

## 23. Legal pages

Legal pages are available as standalone pages:

- Terms
- Privacy
- Security
- Secrecy

They are also linked in onboarding steps 11–14.


![Screenshot — Legal Pages](screenshots/22-legal.png)

---

## 24. Troubleshooting & FAQ

### 24.1 “I logged in but I can’t access anything”

Most common cause:

- onboarding is not complete

Fix:

- finish the onboarding wizard (all 15 steps)

### 24.2 “I can’t see Tasks/Projects/Leaves/etc. in the sidebar”

Cause:

- you don’t have the permission for that module

Fix:

- ask Founder/HR/admin to grant the needed access

### 24.3 “I can’t assign tasks / create projects / allocate budgets”

Cause:

- these are restricted actions

Fix:

- confirm you have the correct role (manager/lead/Founder) and permissions

### 24.4 “My meeting says ‘Join Disabled’”

Cause:

- the meeting ended (completed)

Fix:

- ask the host to schedule a new meeting window

### 24.5 “Chat is not updating in real-time”

Possible causes:

- browser tab lost connectivity
- real-time provider not configured in this environment

Fix:

- refresh the page
- check connectivity
- confirm environment has real-time enabled

### 24.6 “My leave request is pending”

Meaning:

- your request is waiting on a manager/approver decision

Next steps:

- give your manager time to review
- if urgent, notify your manager with context and dates

---

## Appendix: Screenshot file list

Place screenshots under `docs/screenshots/` using these names (or update links above):

- `01-login.png`
- `02-home-dashboard.png`
- `03-onboarding-wizard.png`
- `04-sidebar.png`
- `05-home-kpis.png`
- `06-tasks-board.png`
- `07-projects.png`
- `08-budgets.png`
- `09-reporting.png`
- `10-contacts.png`
- `11-chat.png`
- `12-leaves.png`
- `13-holidays.png`
- `14-leaves-calendar.png`
- `15-attendance.png`
- `16-meetings.png`
- `17-calendar.png`
- `18-announcements.png`
- `19-employee-onboarding.png`
- `20-notifications.png`
- `21-profile.png`
- `22-legal.png`

