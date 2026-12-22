---
title: Templates and operations
audience: internal
goals:
  - Find document, mapping, and Word templates
  - Review batch jobs, seed data, AI settings, search index, and clause extraction
  - Know that Workflow definition opens a page titled Workflow templates
video: ""
---

# Templates and operations

These cards cover templates, scheduled jobs, seed data, AI settings, the Product Vault search index, and clause extraction.

Counts and empty lists differ by tenant. Nothing was saved, run, or uploaded in this capture unless a past result was already on screen.

## Workflow templates

1. Open [System Administration](index.md).
2. Select **Workflow definition**.

The card is still **Workflow definition**. The page heading and breadcrumb read **Workflow templates**.

<figure markdown="span">
  ![Workflow templates list opened from the Workflow definition card](../assets/admin/workflow-templates.webp)
  <figcaption>The <strong>Workflow definition</strong> card opens <strong>Workflow templates</strong>. Tiles show total, active, and draft templates, and assigned projects.</figcaption>
</figure>

The intro reads "A template sets the phases, the permissions each phase type grants and who can be assigned. Each project gets its own copy and can change it."

Search templates, filter by **Categories** and **Status**, and select **+ New template**. Columns: **TEMPLATE NAME**, **DESCRIPTION**, **PHASES**, **PROJECTS**, **CATEGORY**, **STATUS**.

This documentation set does not include the Workflow templates pages. Those pages are not on the current main branch.

## Document templates

1. Open [System Administration](index.md).
2. Select **Document templates**.

The intro reads "Create and manage reusable header and footer layouts for forms and rules documents."

<figure markdown="span">
  ![Document templates list, empty](../assets/admin/document-templates.webp)
  <figcaption><strong>Document templates</strong> has <strong>Import</strong> and <strong>+ New template</strong>. This tenant had no templates yet.</figcaption>
</figure>

### Create a template

1. Select **+ New template**.
2. Enter **Template name** and **Description**.
3. Choose **Template type** and **Status**.
4. Choose **Apply to all** or **Apply to specific**.
5. Select **Create**, or **Cancel**. The dialog says "Add the basics first, then lay out the header and footer." The layout editor was not seen.

<figure markdown="span">
  ![New document template dialog](../assets/admin/document-templates-new.webp)
  <figcaption><strong>New document template</strong> sets name, description, type, status, and applicability.</figcaption>
</figure>

**Apply to all**: "Used for any form when no template is configured for that underwriting company, product, and jurisdiction."

**Apply to specific** adds **Underwriting company**, **Product**, and **Jurisdictions**.

<figure markdown="span">
  ![New document template with Apply to specific selected](../assets/admin/document-templates-apply-specific.webp)
  <figcaption><strong>Apply to specific</strong> asks for underwriting company, product, and jurisdictions.</figcaption>
</figure>

### Import a Word document

Select **Import**. **Import a Word document** reads the header and footer from the file. Body text is left out so you can map each placeholder. Choose a `.docx` file, then fill the same name, description, type, status, and applicability fields.

<figure markdown="span">
  ![Import a Word document dialog](../assets/admin/document-templates-import.webp)
  <figcaption><strong>Import a Word document</strong> picks up header and footer elements automatically.</figcaption>
</figure>

<!-- TODO verify: header and footer placeholders and merge fields, and the layout editor after Create. -->

## Mapping templates

1. Open [System Administration](index.md).
2. Select **Mapping templates**.

The intro reads "Saved field and value mappings reused when importing loss runs and books of business".

<figure markdown="span">
  ![Mapping templates list, empty](../assets/admin/mapping-templates.webp)
  <figcaption><strong>Mapping templates</strong> has <strong>Import template file</strong> and <strong>+ New template</strong>. This tenant had no templates saved yet.</figcaption>
</figure>

### Create a mapping template

1. Select **+ New template**.
2. Choose a `.csv` or `.xlsx` file. The mapping is matched for you; you can adjust it after.
3. Enter **Name**, **Type**, and **Target product**.
4. Select **Create & match**, or **Cancel**.

<figure markdown="span">
  ![New mapping template dialog](../assets/admin/mapping-templates-new.webp)
  <figcaption><strong>New mapping template</strong> uploads a source file. The AI auto-match chip is masked in this screenshot.</figcaption>
</figure>

A Book of Business map needs a target product. The AI auto-match chip is on this dialog; vendor and model names are not documented here.

### Import a template file

Select **Import template file**. The dialog title is still **New mapping template**. Upload a `.json` template file downloaded from this page or hand-authored, then set **Name**, **Type**, and optional **Target product**. Select **Save template**, or **Cancel**.

<figure markdown="span">
  ![Import mapping template dialog, titled New mapping template](../assets/admin/mapping-templates-import.webp)
  <figcaption>The import dialog is titled <strong>New mapping template</strong>. Target product is optional on import.</figcaption>
</figure>

<!-- TODO verify: mapping template view (Fields, Values, Items). This tenant had no templates, so the view was not captured. Where mapping templates are used to import a book of business or loss run is also unconfirmed. -->

## Word template design

1. Open [System Administration](index.md).
2. Select **Word template design**.

<figure markdown="span">
  ![Word template design with My data models empty](../assets/admin/word-template-design.webp)
  <figcaption><strong>Word template design</strong> has <strong>My data models</strong> and <strong>My template</strong>. This tenant had no data models.</figcaption>
</figure>

### New data model

Select **New data model**. Enter **Name**, optional **Description**, and a **Schema JSON file** (**Upload JSON** or **Sample JSON**). Select **Create**, or **Cancel**.

<figure markdown="span">
  ![New data model dialog](../assets/admin/word-template-new-data-model.webp)
  <figcaption><strong>New data model</strong> needs a name and a schema JSON file.</figcaption>
</figure>

### Create a template

Open **My template**, then **Create new**. Enter **Template name**, optional **Description**, and **Data model**. Select **Create**, or **Cancel**.

<figure markdown="span">
  ![Create new template dialog](../assets/admin/word-template-create-new.webp)
  <figcaption><strong>Create new template</strong> needs a template name and a data model.</figcaption>
</figure>

<!-- TODO verify: whether Word template design is related to Document templates. -->

Nothing was created in this capture.

## Batch jobs

1. Open [System Administration](index.md).
2. Select **Batch jobs**.

The intro reads "View configured jobs, edit schedules, and review execution history".

<figure markdown="span">
  ![Batch jobs Configured jobs tab](../assets/admin/batch-jobs.webp)
  <figcaption><strong>Configured jobs</strong> lists each job, whether it is active, its schedule, time zone, last status, and last run. <strong>Add job</strong> is at the top right.</figcaption>
</figure>

Tabs: **Configured jobs**, **Execution history**. Columns: **JOB**, **ACTIVE**, **SCHEDULE**, **TIME ZONE**, **LAST STATUS**, **LAST RUN**, **ACTIONS**.

### Add or edit a job

Select **Add job** to open **Configure batch job**. On a row, open **ACTIONS** for **Edit** or **Run now**.

<figure markdown="span">
  ![Batch job row actions menu with Edit and Run now](../assets/admin/batch-jobs-actions.webp)
  <figcaption>The row menu has <strong>Edit</strong> and <strong>Run now</strong>. <strong>Run now</strong> was not clicked.</figcaption>
</figure>

**Configure batch job** and **Edit batch job** include **Job**, **Description**, **Display name**, **Run on schedule**, **Schedule type** (**Single run** / **Recurring**), **Start date**, **Start time**, and **Time zone**. When **Run on schedule** is off, the schedule is saved but the job will not run automatically.

<figure markdown="span">
  ![Configure batch job dialog with a schedule warning](../assets/admin/batch-jobs-add.webp)
  <figcaption><strong>Configure batch job</strong> can warn "This schedule will never run." when the start date and time have already passed. <strong>Delete runs older than this many days</strong> is at the bottom.</figcaption>
</figure>

<figure markdown="span">
  ![Edit batch job dialog](../assets/admin/batch-jobs-edit.webp)
  <figcaption>On <strong>Edit batch job</strong>, <strong>Job</strong> and <strong>Description</strong> are read-only. A setting can send for every enabled tenant from this one schedule.</figcaption>
</figure>

Nothing was saved, and **Run now** was not clicked.

### Execution history

Open **Execution history**. Filter by job, or select **Refresh**. Columns: **RUN ID**, **JOB**, **STATUS**, **TRIGGER**, **STARTED**, **FINISHED**, **ERROR**, **ACTION**.

<figure markdown="span">
  ![Batch jobs Execution history tab](../assets/admin/batch-jobs-history.webp)
  <figcaption><strong>Execution history</strong> lists past runs. Filter by job or refresh the list.</figcaption>
</figure>

## Seed data management

1. Open [System Administration](index.md).
2. Select **Seed data management**.

The intro reads "Manage reference data seeding, capture database records, and review execution history".

<figure markdown="span">
  ![Seed data management with run history](../assets/admin/seed-data-management.webp)
  <figcaption><strong>Seed data management</strong> shows run totals, <strong>Execute seeds</strong>, <strong>Capture data</strong>, and <strong>Run history</strong>.</figcaption>
</figure>

Tiles: **Total runs**, **Successful**, **Failed**, **Seed units available**. **Run history** columns: **RUN ID**, **STARTED AT**, **ENVIRONMENT**, **TRIGGERED BY**, **UNITS**, **ROWS AFFECTED**, **STATUS**.

In this capture every listed run had status **Error**. That result is environment data from this tenant; it is not described here as intended product behaviour.

### Execute seeds

Select **Execute seeds**. The view is **Configure and run seed data units against your target environment**. Configuration includes **Environment**, **Tenant ID**, **Executed by**, **Dry run**, and **Category filter**. The seed units table lists id, table, category, strategy, conflict policy, dependencies, environments, and row count.

<figure markdown="span">
  ![Execute seeds configuration and seed units list](../assets/admin/seed-data-execute.webp)
  <figcaption><strong>Execute seeds</strong> lists seed units. Nothing was executed in this capture.</figcaption>
</figure>

<!-- TODO verify: the result of Execute seeds. The view was captured; nothing was executed. -->

### Capture data

**Capture data** is on the landing page: "Capture existing database records into seed-data YAML files for versioning and reuse".

<!-- TODO verify: Capture data. That screen was not captured. -->

## AI scenario config

1. Open [System Administration](index.md).
2. Select **AI scenario config**.

The page intro reads "Configure AI scenarios used by platform features (e.g. clause extraction, statute validation)." The card text reads "Maintain AI scenario configuration, tasks, and feature options".

<figure markdown="span">
  ![AI scenario config list](../assets/admin/ai-scenario-config.webp)
  <figcaption><strong>AI scenario config</strong> lists scenarios. Status and AI tasks are masked. Select the edit action on a row.</figcaption>
</figure>

Search by key, name, or description. Columns: **DISPLAY NAME**, **STATUS**, **AI TASKS**, **ACTIONS**.

**Edit AI scenario** includes **Active**, **Display name**, **Description**, OCR provider, and **AI tasks** with provider, model, base URL, and AI type. Provider and model values are masked. This page does not name vendors or models.

<figure markdown="span">
  ![Edit AI scenario dialog](../assets/admin/ai-scenario-config-edit.webp)
  <figcaption><strong>Edit AI scenario</strong> sets whether the scenario is enabled and how its AI tasks are configured. Provider and model values are masked.</figcaption>
</figure>

<!-- TODO verify: the card description typo reported in the survey. The 22 December landing screenshots show "Maintain AI scenario configuration, tasks, and feature options" with no typo visible. -->

## AI token usage

1. Open [System Administration](index.md).
2. Select **AI token usage**.

The breadcrumb reads **Settings** › **AI token usage**. The intro reads "Adaptify admin view of logged AI task token usage for a selected tenant and month".

<figure markdown="span">
  ![AI token usage log](../assets/admin/ai-token-usage.webp)
  <figcaption><strong>AI token usage</strong> filters by tenant, month, and provider. Provider and model columns are masked.</figcaption>
</figure>

Filter by **Tenant**, **Month**, and **Provider**. Select **Calculate cost**. The usage log columns include **WHEN**, **SCENARIO**, **TASK**, **PROVIDER**, **MODEL**, **INPUT TOKENS**, **OUTPUT TOKENS**, **PAGES**, and **CALLS**.

## Product Vault search index

1. Open [System Administration](index.md).
2. Select **Product Vault search index**.

The page heading is **Create search index for Product Vault**. The intro reads "Review files uploaded to productVault before creating the search index".

<figure markdown="span">
  ![Create search index for Product Vault file list](../assets/admin/product-vault-search-index.webp)
  <figcaption>Select files, then <strong>Index selected</strong>. <strong>Delete All Index Documents</strong> is a destructive action.</figcaption>
</figure>

Search by file name. Use **Select all**, **Deselect all**, **Index selected**, or **Delete All Index Documents**. Columns: **FILE NAME**, **PATH**.

The checklist also named Refresh and Recreate all. Those buttons were not visible on this capture.

<!-- TODO verify: Refresh and Recreate all on Product Vault search index. They were named in the checklist and were not visible on the captured screen. -->

Do not use **Delete All Index Documents** unless you intend to remove the index.

## Clause extraction

1. Open [System Administration](index.md).
2. Select **Clause extraction**.

<figure markdown="span">
  ![Clause extraction try-runs list, empty](../assets/admin/clause-extraction.webp)
  <figcaption><strong>Clause extraction</strong> lists try-runs. This tenant had none yet. <strong>Run try-run on all forms</strong> was not clicked.</figcaption>
</figure>

The card text reads "Recipes that read section and clause structure from forms, and try-runs that report how each form is…". **Try-runs** showed "No try-runs yet."

## Next

- [System Administration](index.md)
- [Lists, fields, and supporting documents](lists-fields-and-supporting-documents.md)
