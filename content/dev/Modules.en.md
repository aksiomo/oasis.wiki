# Development Notes

Informal notes kept while organizing requirements during development.

## Database Schema Design

![Base schema design](assets/relations/oasis-base-relations.jpg)

Every entity carries **base metadata** (id, name, created/updated timestamps, etc.). Relations:

| Entity | Main fields | Relations |
| --- | --- | --- |
| User | status, role | Bound to a role; reaches projects via project permission machines |
| Role | status, permission machines | Aggregates menu permission machines |
| Project permission machine | accessible projects, operation type | User → project; controls project operations |
| Menu permission machine | target menu, operation type | Role → menu; controls menu visibility and actions |
| Menu | status | Targeted by menu permission machines |
| Project | status, task group | Owns a set of tasks |
| Task | status, subtask group | Belongs to a project; may nest subtasks; points to a task status |
| Task status | next status, previous status | State-machine transitions |

## Module Design

Split into identity/permission and project/task, matching the diagram.

### Identity and permission

- **User**: login principal; has status; linked to a role; gets project-level operations via project permission machines.
- **Role**: permission template; has status; attaches a set of menu permission machines.
- **Project permission machine**: maps a user to accessible projects and operation types (read/write, etc.).
- **Menu permission machine**: maps a role to a target menu and operation type.
- **Menu**: navigation / feature entry; has status.

### Projects and tasks

- **Project**: business container; has status and a task group.
- **Task**: nestable (subtask group); holds current status.
- **Task status**: directed state machine with previous / next status.

+ [Users and Auth](User-And-Auth.en)
+ [Projects and Tasks](Project-And-Tasks.en)
