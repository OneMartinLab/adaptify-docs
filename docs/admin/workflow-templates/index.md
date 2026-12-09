---
title: Workflow templates
audience: external
goals:
  - Know what a workflow template is and what it controls
  - Find the Workflow templates list in System Administration
  - See how projects use your templates
video: ""
---

# Workflow templates

Workflow templates let you shape approvals around the way your team works: your phases, your people, and exactly what each phase can do.

A workflow template is the approval path your company wants a piece of work to follow. You choose the phases, who works on each one, where **Submit** and **Reject** lead, and what each phase is allowed to do. When someone creates a project from the template, they pick the actual people, and the project gets its own copy. Company admins build and manage templates in **System Administration**.

## Why use templates

- **Your process, your phases.** Name each phase your way and pick its type: **Data Entry**, **Review**, **Approve** or **Sub-Flow**. Every template ends with **End**, which runs automatically.
- **The right people, picked for each project.** Choose the kind of assignee for each phase: **User group**, **Specific people**, **Project initiator** or **Assign at runtime**. The project's creator picks the actual group or people.
- **Clear approvals, with a way back.** Each phase's **Submit** leads to the phase you choose. **Review** and **Approve** phases also get **Reject**, so work can go back for another pass.
- **Each phase does only what it should.** **Phase permissions** let you decide what the assignee can do while each phase is active, such as letting reviewers view the package without deleting forms. Projects already using the template keep the permissions they were created with.

## Open Workflow templates

1. In the left navigation, under **Administration**, open **System Administration**.
2. Choose **Workflow templates**.

<figure markdown="span">
  ![The Workflow templates page, with summary cards and a Templates list with Template name, Description, Phases, Projects, Category and Status columns](../../assets/workflow-templates/list-with-new-template.webp)
  <figcaption>The <strong>Workflow templates</strong> page. Select <strong>+ New template</strong> to add one. This page is admin-only.</figcaption>
</figure>

The page opens with this line: "A template sets the phases, the permissions each phase type grants and who can be assigned. Each project gets its own copy and can change it."

Summary cards count your templates: **TOTAL TEMPLATES**, **ACTIVE TEMPLATES** and **DRAFT TEMPLATES**. Below them, the **Templates** list has these columns: **TEMPLATE NAME**, **DESCRIPTION**, **PHASES**, **PROJECTS**, **CATEGORY** and **STATUS**.

To find a template, use **Search** or the **Categories** and **Status** filters. Select a row to open the template.

## Category and status

Every template has one **Category**. It says which kind of work the template is for: **Form**, **Rate**, **Rule** or **Clause Extraction** when you create it.

!!! warning "TODO verify"
    The template page shows **Category** only. It has no field for a line of business or a project type. Confirm how a template is tied to a line of business or project type, and where that is set.

Every template also has a **Status**: **Draft**, **Active** or **Inactive**. New templates start as **Draft**, so you can build them first.

!!! warning "TODO verify"
    Confirm whether **Active** is what makes a template available when someone creates a project, and what **Draft** and **Inactive** do at that point.

## How projects use a template

- When someone creates a project from a template, that person picks the user group or people for each phase. Only assignable members of user groups with access to the project's product are offered.
- Each project gets its own copy of the template.
- Permission changes apply to projects created from then on. Projects already using the template keep the permissions they were created with.

!!! warning "TODO verify"
    Confirm who can change a project's copy of a template, and where they do it.

## What a template includes

| Part | What it does | Learn more |
|---|---|---|
| **Business phases** | The steps of the process, in order. | [Phases, assignees and actions](phases-and-assignees.md) |
| **Assignment** | The kind of person who works on each phase. | [Phases, assignees and actions](phases-and-assignees.md) |
| **Actions** | **Submit** and **Reject**, and the phase each one leads to. | [Phases, assignees and actions](phases-and-assignees.md) |
| **Phase permissions** | What the assignee can do while a phase is active. | [Set phase permissions](phase-permissions.md) |

## Next

- [Create a workflow template](create.md)
- [Set phase permissions](phase-permissions.md)
