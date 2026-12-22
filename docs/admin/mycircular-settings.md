---
title: MyCircular settings
audience: internal
goals:
  - Open MyCircular automations, subscriptions, and imports
  - Read a company's subscriptions and activities
  - Prepare a MyCircular Excel upload, including a check-only run
video: ""
---

# MyCircular settings

MyCircular settings are the three cards **MyCircular automations**, **MyCircular subscriptions**, and **MyCircular imports**.

**Subscriptions** on these pages is the MyCircular company setting for bureaus, lines of business, and states. It is not a OneView subscription setting.

Companies still in MyCircular (MCA) keep automations and subscriptions there. Those records are shown here read only.

## MyCircular automations

1. Open [System Administration](index.md).
2. Select **MyCircular automations**.

The intro reads "A new circular that meets a company's automation gets that company's requirements, tasks and comments. Companies still in MyCircular (MCA) keep their automations there, shown here read only."

The list has a **Company** filter (**All companies**), an **Automation name** search (**Name contains**), and **New automation**. Columns: **COMPANY**, **NAME**, **OWNER**, **CREATED DATE**, **MODIFIED DATE**, **ACTIVE**.

List, new-automation, and add-condition screenshots are not published here because they show a company name that cannot appear in these docs. The steps below follow the flow notes.

### Create or open an automation

1. Select **New automation**, or select an existing automation row.
2. Set **Company**, **Name**, and **Active**.
3. Under **Conditions**, select **Add condition**. A new automation starts with "No conditions yet: add at least one."
4. On a condition, choose **Bureau** and **Line of business**. Line of business stays disabled until a bureau is picked. Use **Add row** for Field / Operator / Values (any of). Use **Copy** or **Remove** on the condition.
5. Set **Company requirements**: **Filing required**, **Workflow status**, **Company action**, and the requested and approved effective dates.
6. Add **Filing info**, **Tasks**, or **Comments** if needed.
7. Select **Save**, or **Cancel**. An existing automation also has **Delete**.

<figure markdown="span">
  ![Lower part of a MyCircular automation, with company requirements, filing info, tasks, and comments](../assets/admin/mycircular-automation-detail.webp)
  <figcaption>An automation can set company requirements, filing info, tasks, and comments. This view is the lower part of an existing automation.</figcaption>
</figure>

A circular meets the automation when it is of a condition's bureau and line of business (`*` means any) and passes its rows. The company's first active automation a circular meets is the one that runs.

The Bureau dropdown in this capture listed 25 options, including AAIS, ISO, NCCI, and WSRB. Nothing was saved.

## MyCircular subscriptions

1. Open [System Administration](index.md).
2. Select **MyCircular subscriptions**.

The intro reads "The bureaus, lines of business and states each MyCircular company follows decide which circulars it sees. Companies still in MyCircular (MCA) keep them there, shown here read only."

<figure markdown="span">
  ![MyCircular subscriptions company list](../assets/admin/mycircular-subscriptions.webp)
  <figcaption>The companies list has <strong>COMPANY</strong>, <strong>TENANT</strong>, <strong>WHERE</strong>, <strong>BUREAU LINES</strong>, and <strong>SUBSCRIPTIONS</strong>. Search with <strong>Name contains</strong>.</figcaption>
</figure>

### Open a company

Select a company row.

<figure markdown="span">
  ![A MyCircular company subscriptions grid](../assets/admin/mycircular-subscriptions-company.webp)
  <figcaption>A company page has <strong>Subscriptions</strong> and <strong>Activities</strong>. The subscriptions grid is line of business by state. A company still in MyCircular (MCA) is read only.</figcaption>
</figure>

On a company that has moved over, the capture showed **Copy from a company**, **Cancel**, and **Save subscriptions**. **Save subscriptions** stays disabled until a change. The subscriptions tab has a bureau list, a line-of-business by state grid, **Chosen** / **All lines**, and **Select all shown**.

The screenshot of a moved-over company is not published here because it shows a company name that cannot appear in these docs.

### Activities

Open the **Activities** tab. Helper text: "The choices of the Activity list when someone adds a task to one of this company's circulars." Use **Chosen** / **All** and the activity search. Each activity is a checkbox.

<figure markdown="span">
  ![Activities tab for a MyCircular company](../assets/admin/mycircular-subscriptions-activities.webp)
  <figcaption>The <strong>Activities</strong> tab lists the Activity choices for tasks on that company's circulars.</figcaption>
</figure>

Nothing was saved in this capture.

## MyCircular imports

1. Open [System Administration](index.md).
2. Select **MyCircular imports**.

<figure markdown="span">
  ![MyCircular imports upload form and empty Uploads list](../assets/admin/mycircular-imports.webp)
  <figcaption><strong>MyCircular imports</strong> has <strong>Choose file</strong>, <strong>Check only (write nothing)</strong>, and <strong>Upload</strong>. This tenant had no uploads yet.</figcaption>
</figure>

1. Select **Choose file**. The control accepts an Excel workbook (`.xlsx`), up to 20 MB.
2. Leave **Check only (write nothing)** ticked to check the file without writing, or clear it to upload.
3. Select **Upload**. **Upload** stays disabled until a file is chosen.

The first row must hold the headers named on the page. Names (state, line of business, type, status, bureau) must be MyCircular's. A circular that is already there is skipped, never changed. One circular per row, one state per row.

This capture had **Uploads 0** and "No uploads yet." Nothing was uploaded.

<!-- TODO verify: MyCircular import results, including a check-only run, a successful upload, and error states. No uploads existed in this tenant, and nothing was uploaded. -->

## Next

- [System Administration](index.md)
- [Filing groups](filing-groups.md)
