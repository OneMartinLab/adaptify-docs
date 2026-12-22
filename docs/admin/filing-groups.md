---
title: Filing groups
audience: internal
goals:
  - Open Filing groups and read the list
  - Create a filing group with a company, conditions, and members
  - Know that OneView subscriptions are not configured on this page
video: ""
---

# Filing groups

**Filing groups** is the Filing settings area. People in no group see all of the company's filing records; people in groups see only those groups, one at a time.

The list heading is **Filing groups**. The add button is **New filing group**. The page path is `/settings/oneview-projects`.

OneView subscriptions are not configured on this page. Each group belongs to a company. That company is the control shown here.

## Open Filing groups

1. Open [System Administration](index.md).
2. Select **Filing groups**.
3. The intro reads "People in no group see all of the company's filing records; people in groups see only those groups, one at a time."

<figure markdown="span">
  ![Filing groups list with Company, Filing group, Conditions, Members, and Updated](../assets/admin/filing-groups.webp)
  <figcaption>The list heading is <strong>Filing groups</strong>. Columns are <strong>COMPANY</strong>, <strong>FILING GROUP</strong>, <strong>CONDITIONS</strong>, <strong>MEMBERS</strong>, and <strong>UPDATED</strong>. <strong>New filing group</strong> is at the top right.</figcaption>
</figure>

The **COMPANY** column has a filter control on the header.

<!-- TODO verify: whether the COMPANY column and the Company field on New filing group appear for a tenant admin, or only for the super tenant. This capture is the super tenant. -->

## Filter by company

1. Select the filter icon on the **COMPANY** column header.
2. Tick one or more companies.
3. Select **OK**, or **Reset**.

## Create a filing group

1. Select **New filing group**.
2. Choose **Company** and enter **Name**.
3. Add conditions if the group should not cover all of the company's filings.
4. Add people under **Members**, labelled "People in this group".
5. Select **Save**, or **Cancel**.

<figure markdown="span">
  ![New filing group form with Company, Name, Conditions, and Members](../assets/admin/filing-groups-new.webp)
  <figcaption><strong>New filing group</strong> has a <strong>Company</strong> dropdown and a <strong>Name</strong>. With no conditions, the group covers all of the company's filings.</figcaption>
</figure>

A filing is in the group when it meets every condition. People in the group see only its filings.

Empty conditions: "No conditions: the group covers all of the company's filings."

Members helper: "Anyone in no filing group of this company sees all of its filings."

## Add a condition

1. Select **Add condition**.
2. Choose **Field**, **Operator**, and **Values (any of)**.
3. Select **Remove** to drop a row.

<figure markdown="span">
  ![Add condition row with Field list open](../assets/admin/filing-groups-condition.webp)
  <figcaption>A condition row has <strong>Field</strong>, <strong>Operator</strong>, <strong>Values (any of)</strong>, and <strong>Remove</strong>. The Field list includes <strong>Project name</strong> and <strong>Project number</strong>.</figcaption>
</figure>

The Field list includes **Line of business**, **NB eff date**, **Project name**, **Project number**, **RB eff date**, **Reviewer**, and **SERFF #**. **Project name** and **Project number** still use the word Project.

<!-- TODO verify: the full Field list on a filing group condition. This capture shows part of the list. -->

## Open an existing filing group

Select a filing group row. The detail page has **Cancel**, **Delete**, and **Save**. **Company** is read-only; **Name** is editable. On an existing group, the conditions table uses **Values (none of)**. Members use the same "People in this group" picker.

<!-- TODO verify: how a person who belongs to two filing groups switches between them. The list intro says people in groups see those groups, one at a time. -->

## Next

- [OneView](../oneview/index.md)
- [User access and assignment](user-access-and-assignment.md)
- [System Administration](index.md)
