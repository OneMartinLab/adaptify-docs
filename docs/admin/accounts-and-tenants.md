---
title: Accounts and tenants
audience: internal
goals:
  - Open Account provisioning and New tenant setup
  - Import a tenant configuration file
  - Know that Account management still exists, and that the way to reach it is unconfirmed
video: ""
---

# Accounts and tenants

Use **Account provisioning** for customer organization accounts. Use **New tenant setup** for onboarding drafts. The older **Account management** page still exists for the current organization, with no card on the landing page.

## Account provisioning

1. Open [System Administration](index.md).
2. Select **Account provisioning**.

The intro reads "Manage customer organization accounts, licenses and subscription plans".

The list is **Customer accounts**, with search by account name and **Types** and **Status** filters. Columns: **ACCOUNT ID**, **ACCOUNT NAME**, **ACCOUNT TYPE**, **STATUS**. Buttons: **Import tenant** and **+ New account**.

The customer-accounts list screenshot is not published here because it shows company names that cannot appear in these docs.

Select a row to open the account. In this capture the account detail had tabs **Overview**, **Subscriptions**, **Filing setup**, **Form numbering**, **AI configuration**, **Document storage**, **Activity**, and **Support access**, with **Export tenant** and **Edit**. Only **Overview** was opened. That screenshot is not published here for the same reason.

<!-- TODO verify: whether a row in Account provisioning opens the old Account management page. The row opened a different account detail with eight tabs. -->

### Create a new account

Select **+ New account**. The capture report lists **Account name**, **Account type**, **Street address**, **Apt/suite**, **City**, **State**, **ZIP code**, **NAIC enabled**, and **Account manager**.

The New account dialog screenshot is not published here because the list behind it shows company names that cannot appear in these docs.

<!-- TODO verify: New account dialog fields against a screenshot that can be published. -->

Nothing was saved.

### Import a tenant

1. Select **Import tenant**.
2. The **Import tenant** page shows **Imports**, search by account name, a **Status** filter, **Refresh**, and **New import**.

<figure markdown="span">
  ![Import tenant page with an empty Imports list](../assets/admin/account-provisioning-import.webp)
  <figcaption><strong>Import tenant</strong> lists imports. This capture had none yet.</figcaption>
</figure>

The capture report also mentions a **Tenants** tab. That tab is not visible on the published screenshot.

3. Select **New import**.
4. Step 1 is **Choose file**. Choose a **Configuration file**, then **Review**. Step 2 is **Preview**.

<figure markdown="span">
  ![New import wizard, Choose file step](../assets/admin/account-provisioning-new-import.webp)
  <figcaption><strong>New import</strong> starts at <strong>Choose file</strong>. The note says the import is queued for the batch job and does not create the account yet.</figcaption>
</figure>

On-screen note: "Import is queued for the batch job. Review compares the export with the new account. Import does not create the account yet. The batch job creates it and writes the records."

<!-- TODO verify: what importing a tenant does after the batch job runs, and whether it can be reversed. Nothing was imported in this capture. -->

## New tenant setup

1. Open [System Administration](index.md).
2. Select **New tenant setup**.

<figure markdown="span">
  ![New tenant setup landing page with no draft tenants](../assets/admin/new-tenant-setup.webp)
  <figcaption><strong>New tenant setup</strong> lists draft tenants. <strong>+ Start new setup</strong> was not opened in this capture.</figcaption>
</figure>

The intro reads "Resume an in-progress onboarding draft, or start a new one. Drafts are not live tenants — they only become accounts in Account Provisioning after you Apply & Provision."

**Draft tenants** has search "Search by tenant name or ID" and **+ Start new setup**. Empty state: "No draft tenants yet — click "Start new setup" to begin guided onboarding."

<!-- TODO verify: New tenant setup past the landing page. Start new setup was not clicked, so the guided onboarding steps are unknown. -->

## Account management

The landing page has no **Account management** card. The page still loads at `/settings/user-provisioning`. The breadcrumb is **System Administration** › **Account management**. The heading is the current organization name.

<figure markdown="span">
  ![Account management Overview for the current organization](../assets/admin/account-management.webp)
  <figcaption><strong>Account management</strong> has <strong>Overview</strong>, <strong>Form numbering</strong>, <strong>AI configuration</strong>, and <strong>Activity</strong>. Overview has no Edit control in this capture.</figcaption>
</figure>

<!-- TODO verify: how an admin reaches /settings/user-provisioning now. The page loads by direct URL. No card and no link from Account provisioning were seen. -->

### Overview

**Overview** shows **Account details**, **Primary contact**, **SSO**, **SERFF integration**, and **Session timeout** (**Idle Timeout (minutes)**, **Warning Duration (minutes)**). There is no Edit control on Overview in this capture.

<!-- TODO verify: who changes account details, SSO, SERFF integration, and session timeout. -->

### Form numbering

Open **Form numbering**, then **Edit**. Segments are joined left to right. Palettes: **From the product** (Insurance type, Line of business, Group, Underwriting company, State), **Product custom fields**, and **Text and separators** (Space, Hyphen, Slash, Custom text).

<figure markdown="span">
  ![Account management Form numbering tab](../assets/admin/account-form-numbering.webp)
  <figcaption><strong>Form numbering</strong> builds a pattern from product fields, custom fields, and separators.</figcaption>
</figure>

<!-- TODO verify: where form-number abbreviations come from. -->

### AI configuration

**AI configuration** has key fields and **Edit**. This page does not show key values.

The AI configuration screenshot is not published here because it shows AI vendor names.

<!-- TODO verify: whether AI configuration should be documented for customers, and what each key field is for. The fields have no explanatory text on screen. -->

### Activity

**Activity** lists account events such as **User Added** and **Item Deleted**.

<figure markdown="span">
  ![Account management Activity tab](../assets/admin/account-activity.webp)
  <figcaption><strong>Activity</strong> is a feed of account events. Names and emails are masked.</figcaption>
</figure>

## Next

- [System Administration](index.md)
- [User access and assignment](user-access-and-assignment.md)
