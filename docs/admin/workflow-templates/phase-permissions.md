---
title: Set phase permissions
audience: external
goals:
  - Choose what each phase's assignee can do
  - Save the template and make it Active
video: ""
---

# Set phase permissions

Give each phase just what it needs. Phase permissions control what the assignee can do in the project while a phase is active. You set them for each phase on the **Phase permissions** tab.

The tab says: "What the assignee can do in the project while each business phase is active. Finalize runs automatically and grants nothing."

## Set permissions

1. Open the template and select **Edit**.
2. Open the **Phase permissions** tab. It shows a grid of checkboxes. Each row is a permission and each column is a phase. A column header shows the phase name, its type and a count, for example **DRAFT / DATA ENTRY · 5 OF 12**.

    <figure markdown="span">
      ![The Phase permissions tab in Edit mode, with a column for each phase and a row for each permission](../../assets/workflow-templates/permissions-all-ticked.webp)
      <figcaption>The <strong>Phase permissions</strong> tab in Edit mode. Each column is a phase, and each row is something the assignee can do.</figcaption>
    </figure>

3. Go through every column. Tick what the phase should allow. Untick anything it shouldn't do, then save. Review each phase on its own, and take extra care with permissions that change or delete work, such as **Delete form**.

    <figure markdown="span">
      ![The Phase permissions grid after unticking, with 5 of 12 for Draft, 2 of 12 for Peer Review and 1 of 12 for Manager Approval](../../assets/workflow-templates/permissions-after-unticking.webp)
      <figcaption>Give each phase only what it needs. Here, <strong>Draft</strong> has 5, <strong>Peer Review</strong> has 2 and <strong>Manager Approval</strong> has 1.</figcaption>
    </figure>

4. Select **Save changes**. The "Changes saved successfully" message appears, and the grid is read-only again.

An example for a **Form** template:

| Phase | Allowed |
|---|---|
| **Draft** | **Add form**, **Create new form**, **Edit form document**, **Edit metadata**, **View package** |
| **Peer Review** | **Edit form document**, **View package** |
| **Manager Approval** | **View package** |

## Permissions by category

The rows depend on the template's **Category**.

- **Form:** **Add form**, **Create new form**, **Delete form**, **Edit form document**, **Edit metadata**, **View package**, **View submission detail - state action**, **Add objection**, **Create response**, **View response package**, **Update submission**, **View response document**.
- **Rate:** **Add rate**, **Create new rate**, **Edit rate document**, **Edit rate metadata**, **Delete rate**, **View rate package**.
- **Rule:** **Add rule**, **Create new rule**, **Delete rule**, **Edit rule metadata**, **View rule package**, **Edit rule document**.

## When changes apply

"Changes apply to projects created from now on. Projects already using this template keep the permissions they were created with."

## Set the template to Active

Happy with your template? Set **Status** to **Active** when it's ready:

1. Go back to **Workflow templates**. Your template is in the list with its phases, its **CATEGORY** and its **STATUS**. Open it to see every phase.
2. Select **Edit**, set **Status** to **Active**, and select **Save changes**.

!!! warning "TODO verify"
    This step was not tried. Confirm that **Active** is what makes a template available when someone creates a project.

## Next

- [Create a workflow template](create.md)
- [Phases, assignees and actions](phases-and-assignees.md)
