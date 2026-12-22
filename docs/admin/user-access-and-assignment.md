---
title: User access and assignment
audience: internal
goals:
  - Open User access and assignment and read the User groups and Users tabs
  - Create a user group with a record filter, roles, and members
  - Add a user, open a user, and see where direct grants sit
video: ""
---

# User access and assignment

**User access and assignment** is the User Settings area. Roles and record filters are granted to user groups. Direct grants on a user are exceptions.

Group names, role names, and counts differ by tenant. The screens below are from the Adaptify super tenant on 22 December 2026.

## Open User access and assignment

1. Open [System Administration](index.md).
2. Select **User access and assignment**.
3. The intro reads "Roles and record filters are granted to user groups. Direct grants on a user are exceptions."
4. Use the **User groups** and **Users** tabs.

<figure markdown="span">
  ![User groups tab of User access and assignment](../assets/admin/user-access-groups.webp)
  <figcaption>The <strong>User groups</strong> tab lists each group, its record filter, members, status, and whether assignment is on. <strong>+ New group</strong> is at the top right.</figcaption>
</figure>

## How access works

- A user group holds roles and a record filter.
- A user gets access from the groups they belong to.
- A user in no group can sign in but sees nothing. You can add them to groups later.
- A direct grant is an exception, for when no group fits.

The **User access and assignment** card still says "MGA / program record access". The record filter on a group has no MGA or Program field.

## User groups

The **User groups** tab has **+ New group**. Columns: **GROUP**, **DESCRIPTION**, **RECORD FILTER**, **MEMBERS**, **STATUS**, **ASSIGNMENT**.

Some group descriptions read "Created from the previous roles and record access of N users." Those descriptions can disagree with the **MEMBERS** count.

Select a group row to open it.

<figure markdown="span">
  ![A user group detail with record filter, roles, and effective access](../assets/admin/user-access-group-detail.webp)
  <figcaption>A group has <strong>Group name</strong>, <strong>Description</strong>, a <strong>Record filter</strong>, <strong>Roles</strong>, and an <strong>Effective access</strong> panel.</figcaption>
</figure>

On the group:

- **Record filter.** "Leave a field empty to include all values. A record is in scope when it matches every field you set." Fields: **Insurance type**, **LOB**, **Group**, **UW company**, **Product**. **MATCHES** summarizes the records in scope.
- **Effective access** shows the group member, grants and where they come from, products, and whether the group is assignable.
- **Roles** is a checkbox list. Each role has a short description.

Members, **Deactivate group**, **Delete group**, and **History** sit below the fold on the group page. Those controls were viewed; nothing was saved.

<!-- TODO verify: the members and History section of a group. The pack captured it, but the screenshot shows a company name that cannot be published, so this page describes the controls from the flow notes only. -->

## Create a user group

1. On **User groups**, select **+ New group**.
2. Enter **Group name** and **Description**.
3. Set the **Record filter**, or leave fields empty to include all values.
4. Select the **Roles** this group grants.
5. Under **Assignment**, turn on **Use this group for assignment** if records can be assigned to this group. Helper text: "When on, records can be assigned to this group. Members who can edit the record are eligible."
6. Under **Members**, use **Add member** and **Choose a user**.
7. Select **Save group**, or **Cancel** to leave without saving.

<figure markdown="span">
  ![New group page with Group name, record filter, and roles](../assets/admin/user-access-new-group.webp)
  <figcaption><strong>New group</strong> starts with <strong>Group name</strong>, the record filter, and the roles list. <strong>Effective access</strong> reads "Add members to this group to preview their access."</figcaption>
</figure>

<figure markdown="span">
  ![Lower part of New group, with assignment, members, Cancel and Save group](../assets/admin/user-access-new-group-roles.webp)
  <figcaption>Scroll for <strong>Assignment</strong>, <strong>Members</strong>, <strong>Cancel</strong>, and <strong>Save group</strong>.</figcaption>
</figure>

In this capture the roles list included Filing records admin, Filing records analyst, Filing records company admin, Filing records contributor, Filing records viewer, MyCircular admin, MyCircular analyst, MyCircular basic user, MyCircular company admin, MyCircular power plus user, MyCircular power user, MyCircular viewer, Organization Administrator, Product Development, Read Only User, and User administrator. **Super Admin** was not in that list. Role names and descriptions differ by tenant.

Nothing was saved in this capture, so this page does not describe what happens after **Save group**.

## Users

The **Users** tab has **+ Add user**. Columns: **USER**, **STATUS**, **TITLE**, **GROUPS**, **DIRECT GRANTS**, **PRODUCTS**.

<figure markdown="span">
  ![Users tab of User access and assignment](../assets/admin/user-access-users.webp)
  <figcaption>The <strong>Users</strong> tab lists status, title, groups, direct grants, and products. <strong>+ Add user</strong> is at the top right.</figcaption>
</figure>

**PRODUCTS** uses the form "Edit n · View n of n". **DIRECT GRANTS** shows **None** or a dash.

Select a user row to open the user.

## Add a user

1. On **Users**, select **+ Add user**.
2. Fill **Email**, **First name**, **Last name**, and **Tenant user type** (**Internal** or **External**).
3. Optionally set **Title**, **Manager**, and **User groups**.
4. Select **+ Add user**, or **Cancel**.

<figure markdown="span">
  ![Add new user dialog](../assets/admin/user-access-add-user.webp)
  <figcaption><strong>Add new user</strong> asks for email, name, tenant user type, title, manager, and user groups.</figcaption>
</figure>

Helper text: "Roles and record access come from user groups. A user in no group can sign in but sees nothing; you can add them to groups later."

<!-- TODO verify: what changes between Internal and External tenant user type. The dialog shows both options; the pack does not record the difference. -->

Nothing was saved in this capture.

## Open a user

The user page shows status, **Edit**, and **Actions**. The summary includes **TENANT USER TYPE**, **JOB TITLE**, **EMAIL**, **MANAGER**, **LAST ACTIVE**, **GROUPS**, and **DIRECT GRANTS**.

<figure markdown="span">
  ![User detail with group memberships and direct grants](../assets/admin/user-access-user-detail.webp)
  <figcaption>A user page lists group memberships, effective access, and direct grants. <strong>Add a direct grant</strong> starts at the bottom of the screen.</figcaption>
</figure>

- **Group memberships**: **Add to group**, **Choose a group**, **Add**. Each membership shows the role and whether it is assignable, with **Remove**.
- **Direct grants (exceptions)**: "Use a direct grant only when no group fits, such as temporary coverage. Each needs a reason, and an expiry date is recommended." Empty state: "No direct grants — all access comes from groups."

**Actions** lists **Reset password**, **Make Super Admin**, and **Remove from tenant**. No deactivate action is shown on that menu.

<figure markdown="span">
  ![User Actions menu with Reset password, Make Super Admin, and Remove from tenant](../assets/admin/user-access-user-actions.webp)
  <figcaption><strong>Actions</strong> on a user lists <strong>Reset password</strong>, <strong>Make Super Admin</strong>, and <strong>Remove from tenant</strong>.</figcaption>
</figure>

<!-- TODO verify: whether a user can be deactivated anywhere other than this Actions menu. The menu has no deactivate item. -->

## Give a user a direct grant

The user page has an **Add a direct grant** form below the fold. The form fields were not visible in the screenshots.

<!-- TODO verify: Add a direct grant form fields. The capture report lists Role, Insurance type, LOB, Group, UW company, Product, Reason, Expires, and Add direct grant. Those fields were below the fold and were not captured. -->

Nothing was saved, so this page does not describe the result of adding a grant, resetting a password, making a Super Admin, or removing a user from the tenant.

## Next

- [Roles and permissions](roles-and-permissions.md)
- [System Administration](index.md)
