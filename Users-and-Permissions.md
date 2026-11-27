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

## Permission Presets

`backend/app/permissions.py` provides named presets that admins can assign when creating or editing staff accounts:

* `teacher_default` (rank `50`, role `teacher`)
* `lab_tech` (rank `50`, role `tech`)
* `printer_operator` (rank `40`, role `tech`, focused on printer slots, filaments, and job approvals)
* `coordinator` (rank `70`, role `teacher`)

## Student Registration and Quotas

Students register with a 7-digit DA number (`/api/auth/check-da/{da}` and `/api/auth/register`).

* If the DA is already in a class roster (`ClassEnrollment`) or the DA whitelist (`DAWhitelist`), the account is approved automatically.
* Otherwise, the student selects a teacher and the account enters a pending state until approved via `/api/admin/account-requests/{user_id}/decision`.
* Teachers and techs can enroll students individually, in bulk, or via CSV import (`/api/admin/classes/{class_id}/import-csv`), transfer students between classes, reset student passwords, and adjust or refresh print budgets (`/api/admin/students/refresh-budget`).
