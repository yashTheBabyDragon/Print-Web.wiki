# Teacher Guide

Teachers and lab staff manage classes, student rosters, print quotas, and approval requests from the **Teacher Portal** (or **Admin** dashboard, depending on assigned permissions).

A desktop or tablet screen is required for the management dashboard.

## 1. Manage Classes and Enroll Students

Open **Classes & Students** in the dashboard.

### Creating a Class

1. Click **New class**.
2. Enter the **Course name** (for example `3DP-101 - 3D Design`) and **Course code** (`3DP-101`).
3. If you have `classes:manage_all` (such as a coordinator, tech, or admin), choose the **Teacher** who owns the class.
4. Set the class **Default active budget (g)** and **Default max duration (min)**, then save.

To update a class later, select it and click **Edit class**. Check **Apply this budget to existing students** if you want the updated class limits to overwrite current students' active limits.

### Enrolling Students

Select a class from the filter, then add students using any of three methods:

1. **Single DA**: Enter a 7-digit DA number (and optional name/overrides) and click **Add to class**.
2. **Bulk add**: Click **Bulk add** and paste one student per line as `DA` or `DA, Name` (for example `2345678, Alex Tremblay`), then click **Import students**.
3. **CSV import**: Upload a CSV formatted with columns `da,name,max_active_grams,max_print_minutes`.

Students enrolled in a class roster activate their accounts immediately when they register with that DA number.

### Transferring or Removing Students

* Click **Transfer** next to a student to move their enrollment to another class.
* Click **Remove from class** to unenroll a student from the current class.
* Deleting a class disables students who do not belong to any other active class.

## 2. Adjust Quotas and Reset Passwords

In the student list under **Classes & Students**:

* Edit a student's **Max (g)** or **Max (min)** override to grant higher or lower limits than their class default. Leave blank to fall back to the default limit.
* Toggle a student's status between **Active** and **Disabled** as needed.
* Click **Reset password** to generate a one-time temporary password to share with a student who forgot theirs.

## 3. Review Account Requests and Print Approvals

### Pending Account Requests

When a student registers with a DA number that is not in any class roster or whitelist, they select a teacher and enter a pending state.

1. Open **Approvals** (or click the pending requests banner in **Classes & Students**).
2. Review the student's name and 7-digit DA number.
3. Approve the request (which activates the student account) or reject it.

### Print Job Approvals

When a student slices a job that exceeds their active weight budget or max duration limit and submits an approval request, it appears in the **Approvals** tab with the student's note, printer, filament, estimated grams, and estimated duration.

* Click **Approve** to send the sliced G-code directly to the assigned FDM Monster printer queue.
* Click **Reject** to move the job to `Rejected`, refund the reserved grams to the student's active budget, and optionally include an **Admin note** explaining why.
