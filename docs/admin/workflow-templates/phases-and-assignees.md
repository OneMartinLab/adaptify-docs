---
title: Phases, assignees and actions
audience: external
goals:
  - Choose the right phase type for each step
  - Know what each Assign to option means
  - Know which actions each phase type has
video: ""
---

# Phases, assignees and actions

A template is a chain of business phases. Each phase has a type, an assignee, and actions that lead to the next phase. This page is a quick reference. To build a template, see [Create a workflow template](create.md).

## Phase types

| Phase type | Use it for | Actions |
|---|---|---|
| **Data Entry** | The starting step, where the work is prepared. | **Submit** |
| **Review** | A check by a reviewer. | **Submit** and **Reject** |
| **Approve** | A sign-off. | **Submit** and **Reject** |
| **Sub-Flow** | TODO verify | TODO verify |
| **Finalize** | The last step, **End**. It runs automatically and grants nothing. | None |

Every template starts with two phases: a **Select** phase (**Data Entry**) and an **End** phase (**Finalize**). You can rename and retype the first phase. You can't delete it or **End**.

**Add phase** offers **Review**, **Approve** and **Sub-Flow**. To use **Data Entry** or **Finalize**, change the **Phase type** of an existing phase.

## Assign to

**Assign to** sets the kind of assignee for a phase. You choose the actual people or groups when you create a project.

| Option | What it means |
|---|---|
| **User group** | "One task that any assignable member of the chosen group can pick up" |
| **Specific people** | "Named people, chosen for each project" |
| **Project initiator** | "The project owner chosen when the project is created" |
| **Assign at runtime** | "Whoever submits the previous phase picks the assignee" |

**Assign at runtime** is available on every phase after the first.

!!! note "Who can be assigned"
    "Who is assigned is chosen on each project. When a project is created from this template, its creator picks the user group or people for each phase. Only assignable members of user groups with access to the project's product are offered."

### Decision policy and Execution option

These two settings appear only when **Assign to** is **Specific people**.

| Setting | Choices | Starts as |
|---|---|---|
| **Decision policy** | **All**, **Any** | **All** |
| **Execution option** | **Parallel**, **Sequential** | **Sequential** |

!!! warning "TODO verify"
    Confirm what each choice does at runtime, and how a **User group** phase decides when several members could act.

!!! warning "TODO verify"
    Confirm how the person who submits the previous phase picks the assignee when **Assign to** is **Assign at runtime**.

## Actions

Each phase has an **Actions** card. Each action row has an **Action type** and a **Next phase**.

- **Submit** moves the work forward. Its **Next phase** is required.
- **Reject** sends the work back. Its **Next phase** is optional.
- **Next phase** lists only the other phases.
- You can't add other actions or conditions.

## Allowed sub-flows

**Allowed sub-flows** says: "Assignees can manually create sub-projects using these workflows during this phase." You choose from your other templates. Leave it empty if you don't need it.

!!! warning "TODO verify"
    Confirm how sub-flows behave when a project is running.

## Next

- [Create a workflow template](create.md)
- [Set phase permissions](phase-permissions.md)
