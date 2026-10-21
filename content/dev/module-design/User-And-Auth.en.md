# Users and Permissions

As a core part of the system, the permission model needs careful design—especially user authorization and client trust, which are central to application security.

## Base Design

### User module design

Permissions depend on the user module: no users, no permissions. The user module comes first.

The user model is made of base fields, display fields, and auth fields, as follows.

- Base fields: id, created at, etc.;
- Display fields: name, avatar path, etc.;
- Auth fields: email, phone number, etc.;

Because email/phone are used for verification and each user binds a unique email/phone, there is no username field. Email or phone is the login identity.

### Login flow design

Login has two paths: first-time login and day-to-day login. They differ in whether a password must be set and whether login methods (phone and email) must be verified/bound.

See the example below: left is the **first-time login flow**, right is the **day-to-day login flow**.

![Login flow example](assets/illustrations/module-design-user-and-auth/login-flow.jpg)

## Database Table Design

### Common fields on every table

If a table does not declare a primary key, use this ID as the primary key; otherwise use the table’s own declared key.

| Field | Type | Default | Nullable | Constraint | Field notes | Other notes |
|---|---|---|---|---|---|---|
| ID | UUID | - | N | PRI | ID | - |
| CreatedAt | DATETIME | current | N | - | Created at | - |
| UpdatedAt | DATETIME | current | N | - | Last updated at | - |
| DeletedAt | DATETIME | - | Y | - | Deleted at | If this field is empty, the record has not been deleted |

### Users

| Field | Type | Default | Nullable | Constraint | Field notes | Other notes |
|---|---|---|---|---|---|---|
| Email | STRING | - | N | UNI | Email | - |
| Phone | STRING | - | N | UNI | Phone number | - |
| Password | STRING | - | N | - | Password | MD5-hashed |
| Nick | STRING | - | N | - | Display name | Business layer defaults to the user’s email |
| Birthday | DATE | - | Y | - | Birthday | May be empty for privacy |
| Available | BOOL | True | N | - | Account availability | Whether the account is banned |

### User TOTP secrets

| Field | Type | Default | Nullable | Constraint | Field notes | Other notes |
|---|---|---|---|---|---|---|
| UserID | UUID | - | N | FOR | User ID | Foreign key |
| Secret | STRING | - | N | - | Encrypted TOTP secret | - |
| Enabled | BOOL | False | Y | - | Whether enabled | - |
| VerifiedAt | TIMESTAMP | - | Y | - | Last verified at | Used to prevent replay |

### User TOTP backup codes

| Field | Type | Default | Nullable | Constraint | Field notes | Other notes |
|---|---|---|---|---|---|---|
| UserID | UUID | - | N | FOR | User ID | Foreign key |
| SecretID | UUID | - | N | FOR | Related secret table ID | Foreign key |
| RecoveryCode | STRING | - | N | - | Encrypted TOTP recovery code | - |
| Enabled | BOOL | False | N | - | Whether enabled | - |
| Used | BOOL | False | N | - | Whether used | - |

### Roles

| Field | Type | Default | Nullable | Constraint | Field notes | Other notes |
|---|---|---|---|---|---|---|
| Name | STRING | - | N | UNI | Role name | - |
| Available | BOOL | - | N | - | Whether the role is available | - |

### User–role join table

| Field | Type | Default | Nullable | Constraint | Field notes | Other notes |
|---|---|---|---|---|---|---|
| UserID | UUID | - | N | - | User ID | - |
| RoleID | UUID | - | N | - | Role ID | - |
| (UserID,RoleID) | PRI | - | N | PRI |  | - |

### Role–permission join table

Permissions can be of several kinds, e.g. project permissions, menu permissions. The permission module does not model those contents; the owning modules (projects, menus, etc.) handle them.

Typically this join table looks like:

| Field | Type | Default | Nullable | Constraint | Field notes | Other notes |
|---|---|---|---|---|---|---|
| RoleID | UUID | - | N | - | Role ID | - |
| MenuID | UUID | - | N | - | Menu ID | - |
| (RoleID,MenuID) | PRI | - | N | PRI |  | - |

## Design notes

- As of 2026/10/11: Started designing the user module.
- As of 2026/10/21: User permission module largely done. (Project permissions and menu permissions are delegated to the corresponding submodules.)
