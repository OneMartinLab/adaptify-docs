---
title: Filing records
audience: external
goals:
  - Find and read your company's filing history
  - Filter, search, and save searches
  - Open a filing's detail and its SERFF PDF
  - Export filings, browse the libraries, and run reports
video: ""
---

# Filing records

**Filing records** holds your company's filing history: each state filing, when it was submitted and closed, its status, and the forms, rates, rules and documents filed with it. You can view, search and export this history. You can't add, edit or delete filings here.

## Open Filing records

1. Select **Filing records** in the left navigation.
2. The page opens on the **State filings** tab.

The page has four tabs:

| Tab | What it shows |
|---|---|
| **State filings** | Every filing, one per row. The tab shows the number of filings. |
| **Forms library** | Forms across your filings. |
| **Rate/rule library** | Rate and rule exhibits across your filings. |
| **Reports** | Reports on your filings, such as days to approval. |

## Switch the filing group

The selector at the top right of the page sets which filings you see. It opens on your group with **All Filings**. Choose a narrower group, such as one line of business or one state, to limit every tab to that group.

<!-- TODO verify: what the narrower groups are and who sets them up. Seen: "<Group> - All Filings", one line-of-business group and one state group. -->

## Find filings on the State filings tab

Each row is one filing. Columns, from left to right:

- **Submit date** and **Close date**
- **State**, **LOB** and **Type**
- **Company**
- **SERFF / I-File #**, **State filing #** and **Company tracking #**
- **Status** and **Description**
- **Analyst** and **Reviewer**
- **NB eff date** and **RB eff date**

Scroll right to see the columns that don't fit. Statuses you may see include **Submitted**, **Assigned**, **Pending Industry Response**, **Closed**, **Draft** and **Internal Drawer Filing**.

To narrow the list:

- **Filter a column.** Select the funnel on the column header, set the filter, and apply it.
- **Sort a column.** Select the column header.
- **Search several fields at once.** Use **Advanced search**. See [Search for filings](#search-for-filings).

Use the page numbers at the bottom right to move through the list.

<!-- TODO verify: column sort, column filter types and page size were not exercised in this session. They are carried over from the existing OneView pages. -->

### Clear filters

- **Reset filters** clears the column filters.
- **Reset all** clears every filter and search.

Both stay disabled until a filter or search is set.

## Open a filing's detail

Select **+** at the start of a row to expand it. The row opens with these tabs, and each tab except **Comments** shows a count:

| Tab | What it holds |
|---|---|
| **Forms** | The forms in the filing. |
| **Rates/rules** | The rate and rule exhibits in the filing. |
| **Supporting documentation** | Supporting documents filed with the filing. |
| **Objections** | Objections from the state, and responses. |
| **Filing notes** | Notes on the filing. |
| **Advisory org** | Advisory organization details. |
| **Superseded** | Items the filing replaces. |
| **Comments** | Dated comments on the filing, such as "Filing submitted via SERFF." |

The detail is read-only. There are no edit or reply controls.

<!-- TODO verify: contents of Objections, Filing notes, Advisory org and Superseded were not opened. Whether clicking the row itself (not +) expands it. -->

## Open the SERFF PDF

The **SERFF / I-File #** column shows the filing's tracking number as a link. Select the link to open the filing's SERFF PDF.

<!-- TODO verify: the link was not opened. The existing filing-detail page says the SERFF / I-File # link expands the row instead. Filings without a PDF show the number as plain text. -->

## Search for filings

1. Select **Advanced search** on the toolbar. A drawer opens on the right.
2. Fill in one or more fields. The drawer says: "Filings that match every field filled in. Text fields match any part of the text."
3. Select **Search**.

The **Main** section is open and includes submit and close date ranges, **State**, **LOB**, **Type**, company, SERFF / I-File #, state filing #, company tracking #, **Status**, description, analyst, reviewer, and NB and RB effective date ranges.

These sections start collapsed: **Forms**, **Rates/rules**, **Supporting documentation**, **Objections**, **Filing notes**, **Advisory organization** and **Comments**.

**Clear and search** empties the drawer.

<!-- TODO verify: "Clear and search" label and behaviour; fields inside the collapsed sections. -->

## Save a search

1. Set the filters or search you want to keep.
2. Select **Save search**.
3. Enter a **Name**. **Name** is required. Add a **Description** if you want one.
4. To open the grid with this search next time, select **Open the grid with this search**.
5. Select **Save**.

<!-- TODO verify: where saved searches are listed and how to open one later. The existing OneView pages tie saved searches to the Project selector, which this page no longer shows. Saved-search alerts are in the role matrix but were not seen. -->

## Choose columns

1. Select **Columns**.
2. Select or clear the checkbox for each column. Drag a column to change its order.
3. Select **Save**.

The dialog shows how many columns are shown, for example "15 of 15 shown". **Reset to default** restores the default columns and order. **Cancel** closes the dialog without changes.

## Mark filings as read or unread

1. Select the checkbox on one or more rows.
2. Select **Mark as read** or **Mark as unread**.

Both buttons stay disabled until you select a row.

<!-- TODO verify: how read and unread rows look in this grid. The October 2026 OneView guide says unread records are bold. -->

## Export filings

1. Filter or search the list to the filings you want.
2. Select **Export**. The **Export filings** dialog shows how many filings match.
3. Under **Type**, choose one:
    - **Complete export**: all columns, and the filing tabs (forms, rates and rules, supporting documentation, advisory org, objections, notes, superseded) where your access includes them.
    - **Quick export**: general filing information, such as submit date, close date, state, LOB, type, company, SERFF / I-File #, status, description, and NB and RB effective dates.
4. Under **Format**, choose **Excel (XLSX)** or **CSV**. A CSV export is a zip of CSV files when the export has tabs.
5. Select **Export**.

!!! warning "Limit of 1,000 filings"
    An export can hold up to 1,000 filings. If more than 1,000 filings match, the dialog shows "More than 1000 filings. Please use search or filters to narrow the record count." and **Export** stays disabled.

<!-- TODO verify: whether selecting rows limits the export to those rows. The existing export page says the heading becomes "Export selected filings" when rows are selected. -->

## Browse the Forms library and Rate/rule library

The **Forms library** lists forms across your filings. The **Rate/rule library** lists rate and rule exhibits.

| Forms library columns | Rate/rule library columns |
|---|---|
| **Attachment(s)** | **Attachment(s)** |
| **Form name** | **Exhibit name** |
| **Form #** | **Rule #** |
| **Edition date** | |
| **Status**, **State**, **LOB**, **SERFF #** | **Status**, **State**, **LOB**, **SERFF #** |

Both libraries have **Advanced search**, **Save search**, **Reset filters**, **Reset all**, **With attachments only**, **Show older versions**, **Columns** and **Export**.

- **With attachments only** hides items that have no attachment.
- **Show older versions** adds earlier versions of each item.

<!-- TODO verify: library export options and limits; whether attachment icons open the file; which statuses each library shows. -->

## Run a report

1. Open the **Reports** tab.
2. Under **Report**, choose one:
    - **Average Number of Days to Approval Report**
    - **Average Number of Days to Disposition Report**
    - **Form(s) Detail Report**
    - **Form(s) Status Report**
    - **RA RU Detail Report**
    - **RA RU Status Report**
3. Fill in the criteria you need: **Submitted from**, **Submitted to**, **States**, **Lines of business**, **Filing description contains**, **Sort by** and **Order**.
4. Select **Generate**.

**Clear** empties the criteria.

<!-- TODO verify: report output was not generated. Whether reports can be exported or downloaded. -->

## Next

- [MyCircular](../mycircular/index.md)
