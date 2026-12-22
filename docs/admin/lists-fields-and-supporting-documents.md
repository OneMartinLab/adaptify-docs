---
title: Lists, fields, and supporting documents
audience: internal
goals:
  - Set up lists and list values, including Line of Business
  - Add a custom field
  - Set up supporting document types and the required-document definitions
video: ""
---

# Lists, fields, and supporting documents

Use **Lists** for dropdown values, **Custom fields** for tenant-specific attributes, and **Supporting documents** for document types and the required-document matrix.

List names, value counts, and field counts differ by tenant.

## Lists

1. Open [System Administration](index.md).
2. Select **Lists**.

The intro reads "Values used in dropdowns across rating, workbench and reports".

<figure markdown="span">
  ![Lists page with the list of lists and values for the selected list](../assets/admin/lists.webp)
  <figcaption><strong>Lists</strong> has search, <strong>+ New list</strong>, and the values for the selected list. Use <strong>Edit details</strong>, <strong>Paste values</strong>, <strong>Add abbreviation column</strong>, and <strong>+ Add value</strong>.</figcaption>
</figure>

The left side lists each list and its value count. **Show inactive** reveals inactive values. Drag rows to reorder. Abbreviation columns are optional.

This capture included ACCOUNT_TYPE, Flag Type, Form Type, Group, Underwriting Company, Insurance Type, Line of Business, MGA, and Program. **MGA** and **Program** had 0 values.

<!-- TODO verify: what MGA and Program lists are for, and whether a list can be deleted or only made inactive. -->

### Create a list

1. Select **+ New list**.
2. Enter **List name**. **Code** is auto-generated from the name.
3. Optionally enter **Description**.
4. Choose **Standalone** or **Depends on another list**.
5. Set **Status** to **Active** or **Inactive**.
6. Select **Create and add values**, or **Cancel**.

<figure markdown="span">
  ![New list dialog](../assets/admin/lists-new.webp)
  <figcaption><strong>New list</strong> names the list first. Values and abbreviations are added on the next screen.</figcaption>
</figure>

### Line of Business

Open **Line of Business**. It depends on **Insurance Type**. Use **Flat** or **Grouped by Insurance Type**. When grouped, use **+ Add value under {Insurance Type}**.

<figure markdown="span">
  ![Line of Business list grouped by Insurance Type](../assets/admin/lists-lob.webp)
  <figcaption><strong>Line of Business</strong> depends on <strong>Insurance Type</strong>. Values can be shown grouped by insurance type.</figcaption>
</figure>

**Underwriting Company** depends on **Group**. Create the Group value first, then add companies under that group. See [Before you start](../product-vault/before-you-start.md) for the Product Vault setup steps.

<!-- TODO verify: whether Underwriting Company must depend on Group. The Product Vault page says it does; this Lists capture shows Underwriting Company nested under Group. -->

## Custom fields

1. Open [System Administration](index.md).
2. Select **Custom fields**.

The intro reads "Define tenant-specific fields and where they appear. Internal names are storage keys — avoid renaming after data exists. Display order is unique within each Applies to domain. Changes apply when you save from the editor."

<figure markdown="span">
  ![Custom fields page with no field definitions](../assets/admin/custom-fields.webp)
  <figcaption><strong>Custom fields</strong> lists field definitions. This tenant had none. Select <strong>+ Add field</strong> to add one.</figcaption>
</figure>

The capture report lists columns **LABEL**, **APPLIES TO**, **TYPE**, **REQUIRED**. This tenant's list was empty, so those columns were not visible.

### Add a field

1. Select **+ Add field**.
2. Enter **Internal name**, **Label**, **Applies to**, **Display order**, and **Type**.
3. Types in this capture: **Text**, **Number**, **Single select (list)**, **Checkbox**.
4. Save from the dialog, or close it. Nothing was saved in this capture.

<figure markdown="span">
  ![Add field dialog with Type list open](../assets/admin/custom-fields-add.webp)
  <figcaption><strong>Add field</strong> asks for internal name, label, applies to, display order, and type.</figcaption>
</figure>

**Required** is listed in the capture report and was below the fold in this screenshot.

<!-- TODO verify: the Required control on Add field, where Single select options are defined, and where custom fields appear for end users. -->

## Supporting documents

1. Open [System Administration](index.md).
2. Select **Supporting documents**.

The card text reads "Configure supporting documents and the required-document matrix by LOB, filing type, and jurisdiction". The page intro reads "Configure supporting documents and contextual rules by line of business, filing type, and jurisdiction."

Use **Back to System Administration** to return. Tabs: **Doc types**, **Definitions**.

### Doc types

<figure markdown="span">
  ![Supporting documents Doc types tab](../assets/admin/supporting-doc-types.webp)
  <figcaption>The <strong>Doc types</strong> tab lists sequence, code, display name, whether a signature is required, status, and template. Select <strong>+ New doc type</strong>, or the edit pencil on a row.</figcaption>
</figure>

Columns: **SEQ**, **CODE**, **DISPLAY NAME**, **REQUIRES SIG.**, **STATUS**, **TEMPLATE**, **ACTIONS**.

### Add or edit a doc type

**New doc type** and **Edit doc type** share these fields: **Code**, **Display name**, **Sequence**, **Description**, **Requires signature**, **Category**, **Exhibit label**, **Content kind**, **Render mode**, **Template file** (**Upload .docx**), **Template file name**. **Status** sits below the fold on the edit dialog.

<figure markdown="span">
  ![Edit doc type dialog](../assets/admin/supporting-edit-doc-type.webp)
  <figcaption><strong>Edit doc type</strong> includes content kind, render mode, and a template file upload.</figcaption>
</figure>

**Render mode** options: **Static (upload .docx)**, **Placeholder (uploaded per filing)**, **Template engine (merge fields)**. The screen does not explain those options.

<figure markdown="span">
  ![New doc type dialog with Render mode options open](../assets/admin/supporting-render-mode.webp)
  <figcaption><strong>Render mode</strong> offers Static, Placeholder, and Template engine.</figcaption>
</figure>

<!-- TODO verify: whether Template engine is ready for customers, and whether the supporting-document catalogue is customer-edited or Adaptify-maintained. -->

### Definitions

Open **Definitions**. Filter by **Filing type**, **Jurisdiction**, and **Doc type**, then **Apply**. Select **+ New definition**.

<figure markdown="span">
  ![Supporting documents Definitions tab](../assets/admin/supporting-definitions.webp)
  <figcaption>The <strong>Definitions</strong> tab is the required-document matrix. <strong>REQUIRED?</strong> shows values such as R, O, and C. The legend is on the information icon.</figcaption>
</figure>

Columns: **FILING TYPE**, **TYPE / SUBTYPE TOI**, **JURISDICTION**, **DOC TYPE**, **REQUIRED?**, **SEQ**, **TEMPLATE**, **ACTIONS**.

### New definition

1. Select **+ New definition**.
2. Set **Filing type**, **Jurisdiction**, **Type of insurance**, **Subtype of insurance**, **Doc type**, **Required?**, and **Status**.
3. Select **OK**, or **Cancel**.

<figure markdown="span">
  ![New definition dialog](../assets/admin/supporting-new-definition.webp)
  <figcaption><strong>New definition</strong> sets filing type, jurisdiction, insurance type, doc type, required, and status.</figcaption>
</figure>

The **Doc type** dropdown is in code order (D001, D002, D003, and so on).

<figure markdown="span">
  ![Doc type dropdown on New definition, in code order](../assets/admin/supporting-doc-type-dropdown.webp)
  <figcaption>The <strong>Doc type</strong> list is in code order.</figcaption>
</figure>

<!-- TODO verify: Filing type options on New definition versus the list, how Optional is set, whether multi-select Doc type creates one row per type, and where supporting documents surface for end users. -->

Nothing was saved in this capture.

## Next

- [System Administration](index.md)
- [Before you start](../product-vault/before-you-start.md)
