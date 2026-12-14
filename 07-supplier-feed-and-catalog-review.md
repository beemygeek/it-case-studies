# Supplier feed validation and catalog change control

**Project:** Small-business technology retail operations | **Environment:** Windows, Python, FastAPI, SQLite, WinSCP, WooCommerce REST API

## Situation

A technology reseller relies on distributor flat files for product costs, stock, categories, and discontinued items. Manually comparing a changing supplier catalog with the website creates two risks: advertising unavailable products and listing products at a loss.

The existing local application needed a safer, simpler way to load the approved files and review changes without requiring a distributor website login.

## Investigation

- Confirmed the supplier file formats and identified fields required for matching, cost and availability.
- Reviewed website SKUs and product identifiers to detect duplicates, missing matches and ambiguous records.
- Found that a price can satisfy a markup rule while still losing money after freight, handling, payment fees or returns. A supplier's estimated retail price is also not evidence of customer demand.

## Action

Worked with AI-assisted development to extend the existing application rather than replace its data or settings.

```mermaid
flowchart LR
    A["Approved supplier files"] --> B["Validate and stage"]
    B -->|Accepted| C["Local supplier snapshot"]
    B -->|Rejected| D["Retain last good snapshot"]
    C --> E["Read-only catalog review"]
    F["WooCommerce published products"] --> E
    E --> G["Stock and margin exceptions"]
    G --> H["Human review of proposed changes"]
```

Key controls:

- Validate structure, file freshness, duplicate identifiers and unexpectedly large catalog changes before importing.
- Stage a complete snapshot and keep the last successful copy if a pull fails.
- Keep the review separate from writes to the online store. Estimate contribution using landed cost and fee assumptions; account for minimum advertised price restrictions.
- Check candidates against existing products and stage new listings as drafts pending final imagery, fulfillment and competitive pricing review.
- Preserve the existing application and its data. Use the approved Windows software workflow without disabling operating-system protections.

## Result

- Validated and imported **40,000+ supplier records** into the local application on Windows.
- Independently refreshed hundreds of existing website product records and checked the post-import export; **50 additional products** were prepared as unpublished drafts.
- Offline tests covered stale/incomplete files, duplicate rows, large changes, mocked transfer outcomes and read-only reporting.
- The automatic supplier transfer and live local website comparison remain in commissioning; the Windows folder import is verified. No claim of guaranteed profit or sales is made.

## What this demonstrates

Defensive data ingestion, repeatable catalog audits, practical release control, and clear separation between a successful import, a proposed business change and a verified production update.

The commercial source, raw supplier files, product identifiers, pricing policies and credentials remain private.
