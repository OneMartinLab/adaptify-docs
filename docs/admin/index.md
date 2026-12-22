---
title: System Administration
audience: internal
goals:
  - Open System Administration and find the card for the task you need
  - Know that the cards you see can differ by tenant and admin level
  - Open the page for User access and assignment, Filing groups, or MyCircular settings
video: ""
---

# System Administration

**System Administration** is where administrators configure Adaptify for their organization: users and roles, filing groups, lists, templates, and related settings.

## Open System Administration

1. In the left navigation, under **Administration**, select **System Administration**.
2. The page heading is **System Administration**. The intro reads "Configure your application settings, manage users, and control system behavior".
3. Select a card to open that area.

<figure markdown="span">
  ![System Administration landing page with cards in one grid](../assets/admin/system-administration.webp)
  <figcaption><strong>System Administration</strong> opens as one grid of cards, with no section headings.</figcaption>
</figure>

<figure markdown="span">
  ![Lower part of the System Administration grid, including Seed data management and Product Vault search index](../assets/admin/system-administration-scroll.webp)
  <figcaption>Scroll the landing page to reach the remaining cards, including <strong>Seed data management</strong> and <strong>Product Vault search index</strong>.</figcaption>
</figure>

The cards sit in one ungrouped grid. Counts, company names, and which cards appear can differ by tenant and by admin level.

<!-- TODO verify: which cards a tenant admin sees today. The super tenant saw 26 cards on 22 December 2026; a tenant admin saw 9 cards on 9 December 2026. A current tenant-admin capture was not in this pack. -->

## Find a card

Use the card name on screen. The landing page has no section headings. The groups below are a guide to the cards.

### User access and assignment

| Card | What it is for |
|---|---|
| **User access and assignment** | Grant roles and record access through user groups, with direct grants as exceptions. See [User access and assignment](user-access-and-assignment.md). |

The card text says "Grant roles and MGA / program record access through user groups, with direct grants as exceptions". The record filter on a group uses **Insurance type**, **LOB**, **Group**, **UW company**, and **Product**. There is no MGA or Program field on that filter.

### Filing groups

| Card | What it is for |
|---|---|
| **Filing groups** | Decide which filing records each group of people sees, and who is in each group. See [Filing groups](filing-groups.md). |

OneView subscriptions are not configured on this page. Each filing group belongs to a company; that company is the only company control shown.

### MyCircular settings

| Card | What it is for |
|---|---|
| **MyCircular automations** | Keep each MyCircular company's automations: what a new circular gets when it meets one. |
| **MyCircular subscriptions** | Keep the bureaus, lines of business and states each MyCircular company follows, and its activities. |
| **MyCircular imports** | Upload new circulars from an Excel file and follow each upload. |

See [MyCircular settings](mycircular-settings.md).

### Other admin areas

| Card | Page |
|---|---|
| **Account provisioning** | [Accounts and tenants](accounts-and-tenants.md) |
| **New tenant setup** | [Accounts and tenants](accounts-and-tenants.md) |
| **Role management** | [Roles and permissions](roles-and-permissions.md) |
| **Permission management** | [Roles and permissions](roles-and-permissions.md) |
| **Lists** | [Lists, fields, and supporting documents](lists-fields-and-supporting-documents.md) |
| **Custom fields** | [Lists, fields, and supporting documents](lists-fields-and-supporting-documents.md) |
| **Supporting documents** | [Lists, fields, and supporting documents](lists-fields-and-supporting-documents.md) |
| **SERFF updates** | [SERFF and reference data](serff-and-reference.md) |
| **SERFF type of insurance setting** | [SERFF and reference data](serff-and-reference.md) |
| **SERFF integration** | [SERFF and reference data](serff-and-reference.md) |
| **NAIC group setting** | [SERFF and reference data](serff-and-reference.md) |
| **Workflow definition** | Opens a page titled **Workflow templates**. See [Templates and operations](templates-and-operations.md). |
| **Document templates** | [Templates and operations](templates-and-operations.md) |
| **Mapping templates** | [Templates and operations](templates-and-operations.md) |
| **Word template design** | [Templates and operations](templates-and-operations.md) |
| **Batch jobs** | [Templates and operations](templates-and-operations.md) |
| **Seed data management** | [Templates and operations](templates-and-operations.md) |
| **AI scenario config** | [Templates and operations](templates-and-operations.md) |
| **AI token usage** | [Templates and operations](templates-and-operations.md) |
| **Product Vault search index** | [Templates and operations](templates-and-operations.md) |
| **Clause extraction** | [Templates and operations](templates-and-operations.md) |

There is no **Account management** card on this landing page. See [Accounts and tenants](accounts-and-tenants.md).

<!-- TODO verify: how an admin reaches the Account management page (/settings/user-provisioning) now that its card is gone. No link from Account provisioning to that page was seen. -->

## Card paths

Open a card from the landing page. These are the paths for each card.

| Card | Path |
|---|---|
| Account provisioning | `/settings/account-provisioning` |
| New tenant setup | `/settings/new-tenant-setup` |
| Lists | `/settings/lists` |
| Custom fields | `/settings/custom-fields` |
| Filing groups | `/settings/oneview-projects` |
| SERFF updates | `/settings/oneview-uploads` |
| MyCircular automations | `/settings/mycircular-automations` |
| MyCircular subscriptions | `/settings/mycircular-subscriptions` |
| MyCircular imports | `/settings/mycircular-imports` |
| Role management | `/settings/role-management` |
| User access and assignment | `/settings/access-assignment` |
| Permission management | `/settings/permission-management` |
| Workflow definition | `/settings/workflow-definition` |
| AI scenario config | `/settings/ai-scenario-config` |
| AI token usage | `/settings/ai-task-token-usage` |
| Mapping templates | `/settings/mapping-templates` |
| NAIC group setting | `/settings/naic-group-setting` |
| SERFF type of insurance setting | `/settings/serff-toi-setting` |
| SERFF integration | `/settings/serff-integration-config` |
| Clause extraction | `/settings/clause-extraction` |
| Batch jobs | `/settings/batch-jobs` |
| Word template design | `/settings/word-template-design` |
| Document templates | `/settings/document-templates` |
| Supporting documents | `/settings/supporting-document-management` |
| Seed data management | `/settings/seed-data-management` |
| Product Vault search index | `/settings/datafix/create-search-index-for-product-vault` |

## Next

- [User access and assignment](user-access-and-assignment.md)
- [Filing groups](filing-groups.md)
- [MyCircular settings](mycircular-settings.md)
- [Preferences](preferences.md)
