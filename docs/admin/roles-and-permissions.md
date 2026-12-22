---
title: Roles and permissions
audience: internal
goals:
  - Open Role management and Permission management
  - Add a role or a permission
  - Open a role or permission and read what it contains
video: ""
---

# Roles and permissions

**Role management** defines roles. **Permission management** defines permissions. User groups then grant roles to people. See [User access and assignment](user-access-and-assignment.md).

Role names, permission counts, and who can open these cards can differ by tenant and admin level.

<!-- TODO verify: whether Role management and Permission management appear for a tenant admin today. Both cards were on the super-tenant landing page on 22 December 2026. Role management was not on the 9 December tenant-admin view. -->

## Role management

1. Open [System Administration](index.md).
2. Select **Role management**.

The intro reads "Define and manage user roles, responsibilities, and access patterns".

<figure markdown="span">
  ![Role management list with totals and role rows](../assets/admin/role-management.webp)
  <figcaption><strong>Role management</strong> shows total, system, and custom role counts. Columns are <strong>ROLE NAME</strong>, <strong>DESCRIPTION</strong>, <strong>TYPE</strong>, <strong>PERMISSIONS</strong>, and <strong>USERS</strong>.</figcaption>
</figure>

Search with "Search roles by name, description, or permissions…". Select **+ Add role** to add a role. Select a row to open it.

This capture listed Filing records and MyCircular roles, plus Organization Administrator, Product Development, Read Only User, User administrator, and Super Admin. The earlier OneView role names on the previous admin page are not the names on this list.

### Add a role

1. Select **+ Add role**.
2. Enter **Role name** and optional **Description**.
3. Select **+ Create role**, or **Cancel**.

<figure markdown="span">
  ![Create new role dialog](../assets/admin/role-management-add.webp)
  <figcaption><strong>Create new role</strong> asks for <strong>Role name</strong> and <strong>Description</strong>.</figcaption>
</figure>

<!-- TODO verify: how permissions are attached when a role is first created. The create dialog only shows name and description. -->

### Open a role

<figure markdown="span">
  ![Role detail with users assigned and permissions selected](../assets/admin/role-detail.webp)
  <figcaption>A role page shows <strong>USERS ASSIGNED</strong>, <strong>PERMISSIONS SELECTED</strong>, <strong>Role information</strong>, and <strong>Users</strong>. <strong>Permissions</strong> starts below the fold. <strong>Save changes</strong> is at the top right.</figcaption>
</figure>

Nothing was saved in this capture.

## Permission management

1. Open [System Administration](index.md).
2. Select **Permission management**.

The intro reads "Create and configure permissions by assigning resource actions that define access to specific features and data".

<figure markdown="span">
  ![Permission management list](../assets/admin/permission-management.webp)
  <figcaption><strong>Permission management</strong> shows total permissions, unique resources, categories, and average actions per permission. Columns are <strong>PERMISSION NAME</strong>, <strong>DESCRIPTION</strong>, <strong>CATEGORY</strong>, <strong>ACTIONS</strong>, and <strong>ASSIGNED ROLES</strong>.</figcaption>
</figure>

Search with "Search permissions by name or description…". Select **+ Add permission**, or select a row.

### Add a permission

1. Select **+ Add permission**.
2. Enter **Permission name**, **Category**, and optional **Description**.
3. Select **+ Create permission**, or **Cancel**.

<figure markdown="span">
  ![Create new permission dialog](../assets/admin/permission-management-add.webp)
  <figcaption><strong>Create new permission</strong> asks for <strong>Permission name</strong>, <strong>Category</strong>, and <strong>Description</strong>.</figcaption>
</figure>

### Open a permission

<figure markdown="span">
  ![Permission detail with roles and resources and actions](../assets/admin/permission-detail.webp)
  <figcaption>A permission page has <strong>Permission information</strong>, <strong>Roles with this permission</strong>, and <strong>Resources and actions</strong>. Use <strong>Delete</strong> or <strong>Save changes</strong>.</figcaption>
</figure>

**Resources and actions** lists modules on the left and a tree of actions on the right.

Nothing was saved in this capture.

<!-- TODO verify: the permission → role → user group model in product terms. The screens show permissions on roles, and roles on user groups; the pack does not describe the full model. -->

## Next

- [User access and assignment](user-access-and-assignment.md)
- [System Administration](index.md)
