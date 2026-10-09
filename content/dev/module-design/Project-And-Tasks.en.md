# Projects and Tasks Module

**This is one of the core modules of the system**, made up of the project module and the task module.

## Base structure

Each project has its own task group, containing a number of tasks. Tasks may have subtasks. Nesting depth defaults to a maximum of 5; enterprise admins can customize the depth.

A task has a status field mapped to the status table. Statuses are defined by enterprise admins and can transition. Upstream and downstream of each status are fixed; users can only move a status to a designated “next status”.

There is a terminal status that cannot transition further. It cannot be moved to any other status and is treated as archived.

> For status transitions we want mesh paths and cyclic paths, so we can indirectly support status rollback. Feasibility is still under evaluation.
