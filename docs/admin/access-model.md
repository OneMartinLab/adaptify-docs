---
title: How access works
audience: internal
goals:
  - Follow how permissions, roles, user groups, and users fit together
  - Tell a user group from a filing group
  - See how this applies to filing records
video: ""
---

# How access works

Access follows one chain. Permissions are grouped into roles. Roles and a record filter are granted to user groups. Users get their access from the user groups they belong to.

A user group and a filing group do different jobs. Both are called groups.

Role names, group names, and counts differ by tenant.

## The chain

| Piece | What it holds | Where you set it |
|---|---|---|
| Permission | Resource actions for features and data | [Roles and permissions](roles-and-permissions.md) |
| Role | Permissions on the role | [Roles and permissions](roles-and-permissions.md) |
| User group | Roles and a record filter | [User access and assignment](user-access-and-assignment.md) |
| User | Access from the user groups they belong to | [User access and assignment](user-access-and-assignment.md) |

- **Permission management** creates permissions "by assigning resource actions that define access to specific features and data". A permission page lists **Roles with this permission**.
- **Role management** defines roles. A role page has **Permissions**.
- A user group holds roles and a record filter. The intro on **User access and assignment** reads "Roles and record filters are granted to user groups. Direct grants on a user are exceptions."
- A user gets access from the groups they belong to. Helper text on **Add new user**: "Roles and record access come from user groups. A user in no group can sign in but sees nothing; you can add them to groups later."
- A direct grant on a user is an exception, for when no group fits. On the user page: "Use a direct grant only when no group fits, such as temporary coverage. Each needs a reason, and an expiry date is recommended."

The record filter on a user group uses **Insurance type**, **LOB**, **Group**, **UW company**, and **Product**. "Leave a field empty to include all values. A record is in scope when it matches every field you set."

<!-- TODO verify: the permission → role → user group model in product terms. The screens show permissions on roles, and roles on user groups; the pack does not describe the full model. -->
<!-- TODO verify: what the Record filter field Group selects, and whether it is related to a filing group. -->

## User groups and filing groups

| | User group | Filing group |
|---|---|---|
| What it decides | What a person can do, and on which records, through roles and a record filter | Which filing records a group of people sees |
| Where you set it | [User access and assignment](user-access-and-assignment.md) | [Filing groups](filing-groups.md) |
| Who is in it | Members of the user group | People in this group |
| If a person is in none of them | A user in no user group can sign in but sees nothing | Anyone in no filing group of this company sees all of its filings |

Each filing group belongs to a company. The Filing groups intro reads "People in no group see all of the company's filing records; people in groups see only those groups, one at a time." A filing is in the group when it meets every condition. People in the group see only its filings.

## Filing records example

This example uses OneView, the area where you track filing records. [Filing Manager](../filing-manager/index.md) is where you prepare a filing for submission to a regulator. See [OneView](../oneview/index.md).

<!-- TODO verify: whether the left navigation now labels this area Filing records. Current OneView pages still say OneView. The Dec 22 System Administration capture did not recapture the left navigation. -->

Roles on a user group can include **Filing records viewer**, **Filing records contributor**, **Filing records analyst**, **Filing records company admin**, and **Filing records admin**. Role names differ by tenant.

### A person in a Filing records viewer user group

1. Open [User access and assignment](user-access-and-assignment.md).
2. Create a user group, or open an existing one.
3. Grant the role **Filing records viewer**.
4. Set the **Record filter**, or leave fields empty to include all values.
5. Add the person under **Members**.

The person gets that role and that record filter from the group.

<!-- TODO verify: what Filing records viewer, and the other Filing records roles, let a person do in OneView. Role descriptions were not captured in this pack. -->

### A person in a filing group

1. Open [Filing groups](filing-groups.md).
2. Open a filing group for the company, or create one.
3. Add the person under **Members**, labelled "People in this group".

People in the group see only its filings. The members helper reads "Anyone in no filing group of this company sees all of its filings."

<!-- TODO verify: how a person who belongs to two filing groups switches between them. The list intro says people in groups see those groups, one at a time. -->

### When both apply

A person can be in a user group and in a filing group. How the user group's roles and record filter combine with filing group membership is not yet verified.

<!-- TODO verify: how user-group roles and the record filter combine with filing-group membership for OneView. The sources describe each area on its own. They do not show a person who has both. -->
<!-- TODO verify: whether a person in a filing group, and in no user group, still sees nothing after sign-in. The Add new user helper and the filing-group helper describe different empty states. -->

## Next

- [User access and assignment](user-access-and-assignment.md)
- [Roles and permissions](roles-and-permissions.md)
- [Filing groups](filing-groups.md)
