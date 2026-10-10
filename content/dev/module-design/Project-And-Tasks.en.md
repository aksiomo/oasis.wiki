# Projects and Tasks Module

**This is one of the core modules of the system**, consisting of the project module and the task module.

## Base Design

### Projects

Projects are the foundation of task management. A project is attached directly to a user and bound to an enterprise. When a user leaves the enterprise, the project is unbound from that user and bound to the enterprise owner account. When an enterprise is closed, its projects are deleted.

Each project has its own set of tasks.

### Tasks

A task belongs to a project and describes work currently in progress for that project.

Tasks may have subtasks. Nesting depth defaults to a maximum of 5; enterprise admins can customize the depth.

Every task has a creator. At creation, the creator may assign the task to any company member in the project (including themselves) as assignee, or leave it unassigned. There may be multiple assignees. The creator can never be changed, even if that user has been deactivated.

Tasks can flow. Flow has two kinds:

- Status flow: the task moves from one status to another. This is usually one-way and one step at a time: no rollback, no skipping. Exception: the project is configured with cyclic statuses or skip-to targets.
- Member flow: the task moves from one set of assignees to another. For example, assignees were “Zhang San, Li Si”; Zhang San flows the task to “Li Si, Wang Wu”, and Zhang San drops off. Member flow assignment can only be done by an assignee or the creator.

Both kinds of flow can happen at the same time, e.g. assigning new assignees while also changing the task status.

![Task flow example](/assets/illustrations/module-design-project-and-tasks/task-flow.jpg)

### Task Status

Each project has its own status system, with at least one status, applied to all tasks under that project. In this system there is exactly one initial status, and zero or more non-initial statuses. Every task is initialized to the initial status on creation.

Except for the initial status, which only has successor statuses, every other status has at least one predecessor and zero or more successors. When a task undergoes status flow, it can only move from the current status to a designated successor status.

![Status design example](/assets/illustrations/module-design-project-and-tasks/status-design.jpg)

### Task Comments

Each status of a task has task comments. Comments are bound only to the task and the status; they do not change with member flow.

## Database Table Design

### Common fields on every table

If a table does not declare a primary key, use this ID as the primary key; otherwise use the table’s own declared key.

| Field | Type | Default | Nullable | Constraint | Field notes | Other notes |
|---|---|---|---|---|---|---|
| ID | UUID | - | N | PRI | ID | - |
| CreatedAt | DATETIME | current | N | - | Created at | - |
| UpdatedAt | DATETIME | current | N | - | Last updated at | - |
| DeletedAt | DATETIME | - | Y | - | Deleted at | If this field is empty, the record has not been deleted |

### Tasks

#### Task status

| Field | Type | Default | Nullable | Constraint | Field notes | Other notes |
|---|---|---|---|---|---|---|
| Title | STRING | - | - | - | Title | - |
| Description | STRING | "" | Y | - | Content | - |
| Color | STRING | "#FFFFFF00" | N | - | Status tag color | RGBA HEX string |

#### Task status upstream/downstream

| Field | Type | Default | Nullable | Constraint | Field notes | Other notes |
|---|---|---|---|---|---|---|
| PrevStatusID | UUID | - | N | - | Upstream status | - |
| NextStatusID | UUID | - | N | - | Downstream status | - |
| (PrevStatusID, NextStatusID) | PRI | - | N | PRI | Composite primary key | - |

#### Task flow records

| Field | Type | Default | Nullable | Constraint | Field notes | Other notes |
|---|---|---|---|---|---|---|
| Task | UUID | - | N | - | Bound task | - |
| Status | UUID | - | N | - | Task status | - |
| SortNum | INT | - | N | - | Order field | Determines the order of flow records; starts at 0 and increments by 1 on each flow |

#### Task flow–assignment join table

| Field | Type | Default | Nullable | Constraint | Field notes | Other notes |
|---|---|---|---|---|---|---|
| TaskFlow | UUID | - | N | - | Bound task flow record | - |
| AssignedBy | UUID | - | N | - | Who assigned | - |
| AssignedTo | UUID | - | N | - | Assigned to | - |
| AssignedAt | DATETIME | - | N | - | When assigned | - |

#### Task

| Field | Type | Default | Nullable | Constraint | Field notes | Other notes |
|---|---|---|---|---|---|---|
| Title | STRING | - | N | - | Task title | - |
| Description | STRING | "" | Y | - | Content | - |
| CreatedBy | UUID | - | N | - | Who created the task | - |

#### Task comments

| Field | Type | Default | Nullable | Constraint | Field notes | Other notes |
|---|---|---|---|---|---|---|
| TaskID | UUID | - | - | - | Bound task | - |
| StatusID | UUID | - | - | - | Bound task status | - |
| Content | STRING | - | N | - | Comment content | Markdown |
| CreatedBy | UUID | - | - | - | Commenter | - |

## Design notes

- As of 2026/10/09: For status flow, we want mesh paths and cyclic status paths so we can indirectly support status rollback. Feasibility is still under evaluation.
- As of 2026/10/10: The status table needs a join table for many-to-many.
- As of 2026/10/10: Considering flow now; implement flow in one go so later changes after development are not as hard.
- As of 2026/10/10: First-pass database table design is done; foreign-key constraints etc. still need further decisions.
