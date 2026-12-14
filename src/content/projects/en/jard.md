---
title: Jard (جرد)
description: Rebuilding an inventory system frontend, improving reporting and data modelling, and extending the product for multiple warehouses.
pubDate: 2026-10-09
updatedDate: 2026-12-14
heroImage: ../../../assets/images/projects/jard-thumbnail.png
heroImageAlt: Jard dashboard in Arabic showing an operational warehouse summary
tech: [Angular 22, .NET 10, EF Core 10, SQL Server, Spartan UI, Tailwind CSS]
links:
  demo: https://jard-ims.runasp.net
featured: true
caseStudy:
  label: Inventory and warehouse management system
  problem: An outdated interface and slow, inconsistent reporting, alongside frontend architecture and data-modelling problems.
  result: A rebuilt interface, unified server-generated reports, improved data modelling and permissions, and support for multiple warehouses.
---

Jard is an inventory, warehouse, and custody management system. The work began with a request to improve the interface of an existing application. Once I had it running and explored how it was used, it became clear that the challenge went beyond restyling pages. Reporting, frontend architecture, and parts of the API and data model all needed attention.

I rebuilt the Angular frontend, moved PDF report generation to .NET with QuestPDF, and corrected data-modelling issues. As the product’s needs grew, I added support for multiple warehouses, a dashboard, and review workflows for selected operations.

The public version uses a synthetic name and data to protect the client’s identity. [Read the full case study](/posts/jard-case-study/).

## Redesign in diagrams

A large part of the work was understanding the existing database and deciding what needed to be renamed, restructured, replaced, or added. These diagrams show the move from the previous model to the redesigned schema, along with the relationships between its core modules.

[![Redesign map showing the fate of the previous system's tables](../../../assets/images/projects/jard-diagrams/03-redesign-map.png)](/diagrams/jard/03-redesign-map.svg)

_A map of tables that were renamed, restructured, replaced, dropped, or added._

[![Jard architecture overview with Angular, ASP.NET Core, application and domain layers, and EF Core](../../../assets/images/projects/jard-diagrams/04-jard-overview.png)](/diagrams/jard/04-jard-overview.svg)

_System components and supporting services, including operations logging and PDF reporting._

### Data model comparison

[![Diagram of the previous database schema](../../../assets/images/projects/jard-diagrams/01-legacy-erd.png)](/diagrams/jard/01-legacy-erd.svg)

_The previous data model before restructuring._

[![Diagram of the redesigned Jard database schema](../../../assets/images/projects/jard-diagrams/02-jard-erd.png)](/diagrams/jard/02-jard-erd.svg)

_The redesigned model, with clearer entities, relationships, and movement records._

### Module diagrams

[![Diagram of warehouses, access, membership, and operations logging](../../../assets/images/projects/jard-diagrams/05-erd-tenancy-access.png)](/diagrams/jard/05-erd-tenancy-access.svg)

_Warehouses, user membership, permissions, and operations logging._

[![Diagram of items, stock, movements, orders, units, and recipients](../../../assets/images/projects/jard-diagrams/06-erd-inventory-stock.png)](/diagrams/jard/06-erd-inventory-stock.svg)

_Items, stock balances, movements, orders, and the many-to-many relationship between recipients and units._

[![Diagram of dispenses, their items, and records](../../../assets/images/projects/jard-diagrams/07-erd-dispensing.png)](/diagrams/jard/07-erd-dispensing.svg)

_Dispense operations, item details, and their records._

[![Diagram of custody, transfers, returns, and warehouse keeper handover](../../../assets/images/projects/jard-diagrams/08-erd-custody.png)](/diagrams/jard/08-erd-custody.svg)

_Custody, transfers, and returns with explicit review states._

## What changed

- **One reporting flow:** Instead of a separate page for every report, users choose a report type and its filters from one interface, then view or download the PDF.
- **Server-side report generation:** Queries and PDF generation moved from Angular to the .NET API. The server queries SQL Server and creates documents with QuestPDF, rather than sending large data sets to the browser to be processed and rendered as HTML before conversion to PDF.
- **More consistent reports:** The original system had four reports. The current version has about fourteen. Some were added after the initial scope was complete, so this is an approximate count of the current system, not a claim that all were delivered in one release.
- **A structured Angular frontend:** I rebuilt the frontend with reusable components and a clearer separation of features and services, replacing oversized components that had accumulated thousands of lines and responsibilities.
- **A more accurate data model:** The recipient-to-unit relationship changed from one-to-many to many-to-many through a join table and data migration, so one person can be associated with multiple units without being duplicated as a separate person.
- **Database-level constraints:** Unique constraints were added where records must be unique, while accounting for the fact that a name alone does not always identify a person.
- **Warehouse selection:** Users can switch warehouses from a selector in the interface, while administrators can use a central dashboard.
- **Dashboard:** Operational summaries and charts help users review key information.
- **Review workflow:** Custody transfer and release requests move through review states. A request can be accepted, rejected, or returned with a reviewer comment.
- **Authentication for shared devices:** The access token is kept in application memory and the refresh token in an `httpOnly` cookie. Session behavior was designed to end when the tab closes, as requested by the client.
- **Maintainable backend components:** The .NET API uses EF Core with SQL Server, and QuestPDF generates reports.

## Additional implementation details

- **Warehouse scoping and permissions:** Requests are tied to the user’s active warehouse, and the server validates membership rather than relying on a value supplied by the browser alone.
- **Custody management:** Transfers and returns have explicit workflow states and recorded request and review dates. The system also supports warehouse responsibility handover.
- **Operations history:** Important changes are recorded so they can be reviewed later.
- **Attachments:** Uploads pass through a temporary staging step before being attached to a saved record, with cleanup for abandoned temporary files.
- **Arabic PDF reports:** Reports are typeset for Arabic text and generated for the selected operation and data.
- **Backend architecture:** The backend is organized into domain, application, infrastructure, and API layers, using CQRS, MediatR, FluentValidation, Mapster, and Serilog.
- **Frontend structure:** The interface uses feature areas loaded on demand and shared Spartan components, with Angular signals, TanStack Table for data grids, ApexCharts for the dashboard, and dayjs for date handling.

## Report generation flow

1. The user selects a report type and filters in the unified interface.
2. The application sends those selections to the .NET API.
3. The server runs the required queries against the database.
4. QuestPDF creates the report and returns it to the interface to view or download.

Data processing and document generation now happen on the server instead of loading and processing all report data in the browser.

## Technology

**Frontend:** Angular 22 with standalone components, signals, and feature areas loaded on demand, using Spartan UI, Tailwind CSS v4, and daisyUI. Supporting tools include TanStack Table for data grids, ApexCharts for the dashboard, and dayjs for dates.

**Backend:** .NET 10, ASP.NET Core API, and EF Core, with SQL Server for data storage and QuestPDF for report generation. The work included updating relationships, constraints, and data migrations for the redesigned model.

## Screenshots and diagrams

Images and diagrams in this public case study are illustrative and do not contain the client’s real records.
