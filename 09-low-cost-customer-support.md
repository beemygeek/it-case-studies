# Website-to-help-desk workflow without a new subscription

**Project:** Small-business customer support | **Environment:** WordPress, Google Forms, Google Sheets, Gmail

## Situation

A small technology business needed one accessible support route for customer questions about compatibility, setup, troubleshooting, orders and returns. A paid ticketing product would add recurring costs and another system to maintain.

## Investigation

The priority was to verify that a customer could reach the form, submit a request without requiring a Google account, and that the owner would receive and record the request. Existing contact, quote and order routes also needed to remain available.

## Action

- Added a clear support entry point to the public website.
- Connected the intake form to a private spreadsheet and submission notifications.
- Created a human-operated ticket tracker with clear stages: New, In progress, Waiting and Resolved.
- Defined a short operating routine for responding to requests and recording status.
- Documented the workflow and tested the actual customer-facing path instead of relying on a configuration screen alone.

```mermaid
flowchart LR
    A["Customer support page"] --> B["Intake form"]
    B --> C["Private response log"]
    B --> D["Email notification"]
    C --> E["Human ticket triage"]
    D --> E
    E --> F["Response and status tracking"]
```

## Result

An end-to-end website-path test reached both the private response sheet and the email notification. The support button is live, the response tracker is available, and the workflow uses existing tools without a new paid help-desk subscription.

Customer response and resolution are performed by a person; the workflow does not claim to auto-resolve cases.

## What this demonstrates

Requirements analysis, accessible intake design, SaaS integration, operational documentation, data access boundaries and end-to-end verification.

No customer submissions, contact information or internal links are included here.
