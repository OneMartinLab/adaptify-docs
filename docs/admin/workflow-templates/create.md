---
title: Create a workflow template
audience: external
goals:
  - Create a workflow template and give it phases
  - Choose who works on each phase
  - Connect the phases with Submit and Reject
video: ""
---

# Create a workflow template

Build a template in **Draft**, add its phases, choose the kind of assignee for each one, and connect the phases. Then set its [phase permissions](phase-permissions.md).

Sketch your process first: the phases, who acts in each one, where a rejection should go and what each phase may do. Then building the template goes quickly. Plan these:

- The phase names and their order.
- Which phases review or approve.
- The kind of assignee for each phase.
- Where a rejection should send the work back.

If you plan to use **User group** or **Specific people**, make sure the right user groups exist and have access to the product.

!!! warning "TODO verify"
    Where user groups are set up, and what makes a member "assignable", has not been checked. Confirm the path and add it here.

## Create the template

Start with a name, a short description and a **Category**. Leave **Status** on **Draft** while you build.

1. In **System Administration**, open the **Workflow definition** card. On the **Workflow templates** page, select **+ New template**. The **Create workflow** dialog opens.

    <figure markdown="span">
      ![The empty Create workflow dialog, with Workflow name, Description, Category and Status](../../assets/workflow-templates/create-dialog-empty.webp)
      <figcaption>The <strong>Create workflow</strong> dialog. <strong>Status</strong> starts as <strong>Draft</strong>, and <strong>Create</strong> stays disabled until every field is filled.</figcaption>
    </figure>

2. Fill in the fields. All four are required.
    - **Workflow name**, for example "Credit Approval".
    - **Description**. Say what the workflow is for.
    - **Category**. Choose **Clause Extraction**, **Form**, **Rate** or **Rule**. You can type to filter the list.
    - **Status**. Leave it on **Draft** while you build.

    <figure markdown="span">
      ![The Category list open in the Create workflow dialog, with Clause Extraction, Form, Rate and Rule](../../assets/workflow-templates/create-category-options.webp)
      <figcaption>Open <strong>Category</strong> and choose the kind of work this template is for.</figcaption>
    </figure>

3. Select **Create**. The dialog closes and the new template appears in the list, with **Draft** status and the phases **Select, End**.

    <figure markdown="span">
      ![The Workflow templates list after creating a template, showing the new template as Draft with phases Select, End](../../assets/workflow-templates/list-after-create.webp)
      <figcaption>The new template is in the list as <strong>Draft</strong>, with two phases: <strong>Select</strong> and <strong>End</strong>.</figcaption>
    </figure>

## Open the template and edit it

4. Select the new row. The template page shows the name with a **Draft** badge, the description, **CATEGORY** and **ASSIGNED PROJECTS**, plus **Delete** and **Edit**. It has two tabs: **Phases** and **Phase permissions**.

    <figure markdown="span">
      ![A new template's page, with Delete and Edit buttons and a Business phases list with Select and End](../../assets/workflow-templates/template-detail-new.webp)
      <figcaption>Every new template starts with a <strong>Select</strong> phase (Data entry) and an <strong>End</strong> phase (Finalize).</figcaption>
    </figure>

5. Select **Edit**. **Cancel** and **Save changes** appear at the top. You can now change the name, description, **Status** and **Category**, and **+ Add phase** appears next to **Business phases**.

    <figure markdown="span">
      ![A template in Edit mode, with Cancel, Save changes, editable fields and Add phase](../../assets/workflow-templates/template-edit-mode.webp)
      <figcaption>In Edit mode, the header shows <strong>Cancel</strong> and <strong>Save changes</strong>.</figcaption>
    </figure>

## Set up the first phase

Phases are the steps of your process. Rename the first phase and choose its type and assignee. You pick the *kind* of person here. You don't name anyone. The actual people are chosen each time a project is created.

6. In **Business phases**, select the first phase. Under **Phase details**:
    - **Phase name**: rename it to suit your process, for example **Draft**.
    - **Phase type**: choose one of **Approve**, **Data Entry**, **Finalize**, **Review** or **Sub-Flow**. For a starting step, choose **Data Entry**.

    <figure markdown="span">
      ![The Phase type list open, with Approve, Data Entry, Finalize, Review and Sub-Flow](../../assets/workflow-templates/phase-type-options.webp)
      <figcaption>Open <strong>Phase type</strong> to choose the kind of step. The list has a search box.</figcaption>
    </figure>

7. Under **Assignment**, open **Assign to** and choose the kind of assignee, for example **Project initiator**.

    <figure markdown="span">
      ![The first phase renamed Draft with Phase type Data Entry and Assign to set to Project initiator](../../assets/workflow-templates/first-phase-assignment.webp)
      <figcaption>The first phase, renamed <strong>Draft</strong>, with <strong>Assign to</strong> set to <strong>Project initiator</strong>.</figcaption>
    </figure>

See [Phases, assignees and actions](phases-and-assignees.md) for what each **Assign to** option means.

## Add the remaining phases

Add the steps you need. Each new phase lands just before **End**.

8. Select **+ Add phase**. In the **Add business phase** dialog:
    - Enter a **Phase name**, for example **Peer Review**.
    - Choose a **Phase type**: **Review** (the default), **Approve** or **Sub-Flow**.
    - Select **Add phase**. The button stays disabled until you enter a name.

    <figure markdown="span">
      ![The Add business phase dialog with Peer Review entered and the Review type selected](../../assets/workflow-templates/add-phase-dialog.webp)
      <figcaption>In <strong>Add business phase</strong>, name the phase and choose its type.</figcaption>
    </figure>

9. With the new phase selected, choose **Assign to**, for example **User group**.

    <figure markdown="span">
      ![Peer Review phase with Assign to set to User group, showing all four Assign to options](../../assets/workflow-templates/assign-to-options.webp)
      <figcaption>Each option has a short description. The info box explains that the person who creates the project picks the actual group or people.</figcaption>
    </figure>

10. Repeat steps 8 and 9 for each remaining step. For example, add **Manager Approval** with type **Approve** and **Assign to** set to **Specific people**.

New phases go in just before **End**. In this example the order is **Draft**, **Peer Review**, **Manager Approval**, **End**. To remove a phase you added, use its delete icon. The icon is disabled on the first phase and on **End**.

!!! warning "TODO verify"
    No way to reorder phases has been seen. Confirm whether you can.

11. Assigning **Specific people**? Two more settings appear: **Decision policy** (**All** or **Any**) and **Execution option** (**Parallel** or **Sequential**). They start as **All** and **Sequential**.

    <figure markdown="span">
      ![Manager Approval with Specific people selected and the Decision policy and Execution option settings showing](../../assets/workflow-templates/specific-people-options.webp)
      <figcaption><strong>Decision policy</strong> and <strong>Execution option</strong> appear when <strong>Assign to</strong> is <strong>Specific people</strong>.</figcaption>
    </figure>

    !!! warning "TODO verify"
        Confirm what **Decision policy** and **Execution option** do at runtime, and add a plain description here.

## Connect the phases

Tell **Submit** where to go next, and tell **Reject** where to send work back.

12. For each phase, scroll to **Actions**. Each action has an **Action type** and a **Next phase**.
    - **Data Entry** phases have **Submit** only.
    - **Review** and **Approve** phases have **Submit** and **Reject**.
    - **Submit** needs a **Next phase**. **Reject** is optional.
    - **Next phase** lists the other phases, so a phase can't lead to itself.

    <figure markdown="span">
      ![The Next phase list open for Submit, listing the other phases and End](../../assets/workflow-templates/next-phase-options.webp)
      <figcaption>Open <strong>Next phase</strong> to choose where <strong>Submit</strong> or <strong>Reject</strong> sends the work.</figcaption>
    </figure>

13. Set every transition. In this example:

    | Phase | **Submit** goes to | **Reject** goes to |
    |---|---|---|
    | **Draft** | **Peer Review** | None |
    | **Peer Review** | **Manager Approval** | **Draft** |
    | **Manager Approval** | **End** | **Peer Review** |

    <figure markdown="span">
      ![Peer Review actions: Submit goes to Manager Approval and Reject goes to Draft](../../assets/workflow-templates/review-phase-actions.webp)
      <figcaption><strong>Peer Review</strong>: <strong>Submit</strong> goes to <strong>Manager Approval</strong>, and <strong>Reject</strong> sends the work back to <strong>Draft</strong>.</figcaption>
    </figure>

    Check every phase, including the first. Make sure each **Submit** leads where you intend.

    !!! warning "Set the first phase's Next phase"
        A new template's first phase starts with **Submit** going to **End**. Point it at your next phase so the work goes through every review.

## Allow sub-flows (optional)

Want assignees to start related work during a phase? Pick the other templates they can use as sub-projects.

14. In **Allowed sub-flows**, choose one or more other templates. The card says: "Assignees can manually create sub-projects using these workflows during this phase." If you choose none, the card reads "No sub-flows configured".

    <figure markdown="span">
      ![The Allowed sub-flows list open, showing the other templates](../../assets/workflow-templates/allowed-sub-flows.webp)
      <figcaption><strong>Allowed sub-flows</strong> lists your other templates. Assignees can create sub-projects from them while this phase is active.</figcaption>
    </figure>

    !!! warning "TODO verify"
        How assignees start a sub-project at runtime, and how a **Sub-Flow** phase type differs from **Allowed sub-flows**, has not been checked.

## Save

15. Select **Save changes**. A green "Changes saved successfully" message appears and the page returns to view mode.

    <figure markdown="span">
      ![The template in view mode with a Changes saved successfully message at the top right](../../assets/workflow-templates/saved-toast.webp)
      <figcaption>After you save, the template is back in view mode.</figcaption>
    </figure>

## Next

- [Set phase permissions](phase-permissions.md)
- [Phases, assignees and actions](phases-and-assignees.md)
