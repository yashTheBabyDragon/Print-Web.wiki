# Users and Permissions

Print-Web uses a role-based access control (RBAC) system defined in `backend/app/permissions.py` with a numeric rank hierarchy.

## Roles and Default Ranks

| Role | Default Rank | Default Capabilities |
| :--- | :--- | :--- |
| `student` | `0` | Upload, preview, slice, and submit print jobs (`slicer:use`) |
| `tech` | `50` | Manage all classes, students, quotas, job/account approvals, printers, filaments, and profiles |
| `teacher` | `50` | Manage own classes, students, quotas, password resets, and own job/account approvals |
| `admin` | `100` | Full access to all permissions, including `settings:manage` and `updates:manage` |

Non-admin accounts are always stripped of `settings:manage` and `updates:manage`.

## Creating Staff Accounts and Using Presets

Staff with `accounts:view` and `accounts:create_tech` or `accounts:create_teacher` can manage staff accounts under **Admin > Account Management**:

1. Click to create a new staff account and enter their username/email, display name, and password.
2. Choose a starting permission preset:
   * `teacher_default` (rank `50`, role `teacher`) for managing own classes, students, and approvals
   * `lab_tech` (rank `50`, role `tech`) for managing all printers, filaments, profiles, classes, and approvals
   * `printer_operator` (rank `40`, role `tech`) for managing printer slots, filaments, and job approvals without full printer creation/deletion
   * `coordinator` (rank `70`, role `teacher`) for overseeing classes and approvals across teachers
3. Toggle individual permissions on or off if the account needs custom access. Staff can only edit accounts with a lower hierarchy rank than their own.

## Student DA Registration and Quotas

Students sign up using a 7-digit DA number:

* If a teacher or tech has already added the DA to a class (`ClassEnrollment`) or the DA whitelist (`DAWhitelist`), the student's account activates immediately on registration.
* If the DA is not in a roster, the student selects a **Responsible teacher** during registration and enters a pending state until that teacher approves the account in **Approvals**.
* Every student inherits their class's default **Max (g)** active weight budget and **Max (min)** print duration (or the global lab defaults if unassigned). Teachers can set per-student overrides in **Classes & Students**.
