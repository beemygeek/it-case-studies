# Hourly inventory mirror with safe deletion

**Project:** Read-only website inventory reporting | **Environment:** WooCommerce REST API, Google Apps Script, Google Sheets

## Situation

An inventory spreadsheet had to reflect the online store, including products removed from the website. A manually maintained sheet could silently leave stale products behind, creating inaccurate purchasing and inventory decisions.

## Investigation

A simple append-only export would not solve the deletion problem. Replacing all rows after an incomplete or failed API request could be worse than doing nothing, because missing pages might be mistaken for deleted products.

## Action

Implemented a one-way inventory mirror using an hourly scheduled script and a dedicated read-only credential. The online store remains the source of truth.

```mermaid
flowchart TD
    A["Hourly trigger or authorized refresh"] --> B["Fetch complete product pages"]
    B --> C{"Valid complete snapshot?"}
    C -->|Yes| D{"Unusually large removal?"}
    C -->|No| E["Keep previous inventory; record error"]
    D -->|Yes| F["Hold for review"]
    D -->|No| G["Replace active inventory view"]
    G --> H["Record successful time and row count"]
```

- Use stable product IDs, including variation handling, rather than product names to identify records.
- Validate pagination and expected totals before replacing the active view.
- After a complete valid run, remove deleted/unpublished products from the active view and retain the previous snapshot after errors.
- Hold unusually large removals for human review; keep manual notes separate from the synchronized data.
- Expose a status tab with the last successful refresh, record count and result; preserve least privilege throughout.

## Result

- The initial production run mirrored **hundreds of published products** and returned a successful result.
- An hourly trigger was installed and the first unattended refresh was independently confirmed successful.
- Local simulations exercised multi-page responses, product variations, deletion of stale rows, authentication failure and the mass-removal safeguard.

The sheet is private, and edits to it do not change website inventory. This mirrors the website, not a direct real-time supplier inventory feed.

## What this demonstrates

REST API integration, data consistency, idempotent synchronization, failure handling, monitoring and verification of an unattended production workflow.

No live inventory, private links, store credentials or internal source code are included in this public case study.
