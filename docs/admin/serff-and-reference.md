---
title: SERFF and reference data
audience: internal
goals:
  - Run a SERFF daily check and upload SERFF filing PDFs
  - Load SERFF type of insurance and NAIC group reference data
  - Set the SERFF API type for a state
video: ""
---

# SERFF and reference data

Use **SERFF updates** for customer filings kept in Adaptify. Use the SERFF and NAIC setting cards for reference data and the API type per state.

Who can open these cards can differ by admin level. This capture is the Adaptify super tenant.

<!-- TODO verify: whether a tenant admin sees SERFF updates, SERFF type of insurance setting, SERFF integration, and NAIC group setting. -->

## SERFF updates

1. Open [System Administration](index.md).
2. Select **SERFF updates**.

The intro reads "SERFF filings for customers whose filings are kept in Adaptify. Check the day's SERFF export to see which PDFs to download, then upload them; a new SERFF # adds a filing, a known one updates it."

Tabs: **Daily check**, **PDF uploads**. The path is `/settings/oneview-uploads`.

### Daily check

<figure markdown="span">
  ![SERFF updates Daily check tab](../assets/admin/serff-updates-daily-check.webp)
  <figcaption><strong>Daily check</strong> has a drop zone for the day's SERFF export, a <strong>Waiting for PDF</strong> list, and <strong>Recent checks</strong>.</figcaption>
</figure>

1. Drop the day's SERFF filing export, or select **Browse files**. The file is the export as SERFF downloads it (`.xls`), or saved as `.xlsx`, up to 5 MB. Each filing is compared for SERFF # and status with the filings kept in Adaptify; no filing is changed.
2. Review **Waiting for PDF**. Columns: **SERFF #**, **COMPANY**, **STATE**, **STATUS**, **CHANGED IN SERFF**, **CHECKED**. Use **Copy SERFF #s** or **Ignore** on a row.
3. Open **Recent checks** and **Show more** if needed.

Nothing was uploaded in this capture.

<!-- TODO verify: what Ignore does on a Waiting for PDF row. -->

### PDF uploads

Open **PDF uploads**.

<figure markdown="span">
  ![SERFF updates PDF uploads tab](../assets/admin/serff-updates-pdf-uploads.webp)
  <figcaption><strong>PDF uploads</strong> accepts SERFF filing PDFs, up to 40 MB each. Past uploads show applied and not-applied results.</figcaption>
</figure>

1. Drop SERFF filing PDFs, or select **Browse files**. PDF, up to 40 MB each.
2. Select **Upload**. Filings of companies not managed here yet are not applied.

A past upload can show **Done with problems**. An expanded row can show "Not applied" with **Retry**. Uploader names are masked in the screenshot.

## SERFF type of insurance setting

1. Open [System Administration](index.md).
2. Select **SERFF type of insurance setting**.

<figure markdown="span">
  ![SERFF type of insurance setting reference list](../assets/admin/serff-toi-setting.webp)
  <figcaption>The SERFF type of insurance list is read only. Use search, <strong>Download sample</strong>, and <strong>Load</strong>.</figcaption>
</figure>

The intro reads "Load SERFF Type of Insurance reference data from the official PDF. The list below is read only." Search by type, sub-type, description, or NAIC line. Columns include **TYPE OF INSURANCE**, **SUB-TYPE OF INSURANCE**, **DESCRIPTION**, **NAIC ANNUAL STATEMENT LINE**, and **EFFECTIVE DATE**.

Nothing was loaded in this capture.

## SERFF integration

1. Open [System Administration](index.md).
2. Select **SERFF integration**.

The page heading is **SERFF integration configuration**. The intro reads "Configure the SERFF API type used for each state."

<figure markdown="span">
  ![SERFF integration configuration with a state grid](../assets/admin/serff-integration.webp)
  <figcaption>Select a state, then read its <strong>API TYPE</strong>. Select <strong>Edit</strong> to change it.</figcaption>
</figure>

1. Select **Edit**.
2. Select a state.
3. Choose **API TYPE**. Options in this capture: **SOAP** and **RESTful**.
4. Select **Save changes**, or **Cancel**.

<figure markdown="span">
  ![SERFF integration edit view with API type dropdown open](../assets/admin/serff-integration-edit.webp)
  <figcaption>In edit mode, choose <strong>SOAP</strong> or <strong>RESTful</strong> for the selected state.</figcaption>
</figure>

This page does not show credentials. Nothing was saved.

## NAIC group setting

1. Open [System Administration](index.md).
2. Select **NAIC group setting**.

<figure markdown="span">
  ![NAIC group setting reference list](../assets/admin/naic-group-setting.webp)
  <figcaption>The NAIC carrier group list is read only. Use search, <strong>Download sample</strong>, and <strong>Load from Excel</strong>.</figcaption>
</figure>

The intro reads "Load NAIC carrier group reference data from the official carrier list Excel file. The list below is read only." Search by company number, name, state, or status. Columns include **CO NO**, **GRP**, **COMPANY NAME**, **STATE**, **STATUS**, **STATEMENT TYPE**, **DATA YEAR**, **PUBLICATION DATE**, **SOURCE NAME**, and **ACTIVE IN LOV**.

Nothing was loaded in this capture.

## Next

- [Filing groups](filing-groups.md)
- [System Administration](index.md)
