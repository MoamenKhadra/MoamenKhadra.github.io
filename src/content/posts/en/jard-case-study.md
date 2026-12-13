---
title: 'Jard: when a request to polish the UI revealed a deeper problem'
description: 'The story of rebuilding an inventory system, moving PDF reports from the browser to the server, and improving its data model and user experience.'
pubDate: 2026-12-12
updatedDate: 2026-12-12
tags: [case-study, product-engineering, angular, dotnet]
categories: [Case Study]
translationKey: jard-case-study
heroImage: ../../../assets/images/projects/jard-thumbnail.png
heroImageAlt: Jard dashboard with synthetic sample data
pinned: false
toc: true
---

## It started with: “We want the interface to look better”

The client reached out about an inventory management system. They wanted to improve the interface and make the reports look better. We scheduled a call so I could see the system and estimate the work.

During the call, the client shared their screen. The application had an Angular frontend, a .NET API, and a SQL Server database. The interface clearly needed work, so it would have been easy to think this was mostly a matter of restyling pages. Before changing anything, though, I got the system running locally and started learning what it actually did and what mattered most to the client.

## The reports were the first thing I looked at

Reports were not a side feature. They were the system’s most important capability for the client. Yet every report had its own page, layout, and process. There was no single place to choose a report type and its filters.

More significantly, report generation happened in the browser. The frontend requested large amounts of data from the API, processed it in Angular, and rendered it in an HTML table. When the user clicked print, the page was converted to a PDF. Some reports pushed memory usage beyond one gigabyte, and the experience was very slow.

That was when I understood the goal was not just to make reports look nicer. We needed to change how they were generated, because reporting was at the heart of the product.

## The problem went beyond the interface

As I explored more screens, I found different pages doing nearly the same job, and very large components with too many responsibilities. One component was over seven thousand lines long. There was no clear structure for shared components, features, and their services, and some dependencies were installed but unused.

I also found work in the frontend that belonged in the API or database. For example, checking whether a new item name already existed meant requesting every item and looping through the list in the browser. Some edit screens relied on records loaded by a “get all” request instead of fetching the specific record. The database also lacked enough unique constraints to prevent duplicates at their source.

There were data-modelling problems too. Recipients and units, for example, were modelled as if each recipient belonged to only one unit, even though a person could work with several. This could make the same person appear as separate records and complicate recipient-based reports.

## We agreed to expand the scope

After analysing the frontend, I told the client that many changes would need to happen in the API as well, not only in Angular. They suggested contacting the backend developer who had previously worked on the system. That was one possible way to proceed.

Instead, I asked the client to share the API source code so I could inspect it and understand the work myself. At the start, I had received a built version of the API simply to run the system locally. Now it was clear that real changes to the backend and database were needed.

I chose to handle both parts because the project’s size was a good fit for one developer. With multiple people, the work would require ongoing coordination and dependencies between frontend and API changes. I could deliver the agreed scope as one coherent effort. This was a choice about the project’s size and workflow, not a judgement about the previous developer.

## We planned the experience before writing the UI

I did not jump straight into building components. First, I worked with the client to decide which pages should be removed, combined, or moved; what steps users followed for each operation; and how the new reporting flow should work. Then I established a consistent visual foundation with Spartan UI, chose a new palette, and designed a logo for the system.

Given the state of the old code, I decided to rebuild the Angular frontend rather than keep extending oversized, difficult-to-change components. Starting again was not just about having a clean slate. It gave the interface a clear structure for features, shared components, and services, making future improvements easier.

## Reports now start from one place

Instead of a separate page for every report, I built one screen where users choose a report type and the relevant filters. They can then generate the report and view or download the PDF.

We moved PDF generation from Angular to the .NET API. Queries now run on the server against the database, then .NET builds the report with QuestPDF and returns it to the interface. The browser no longer has to load all the data and convert a large HTML page into a PDF. Performance improved noticeably, and the reporting experience became consistent.

The old system had four reports. The current version has about fourteen; some were added after the initial scope was complete. I’m giving this as an approximate count of the system’s current state, not claiming that all reports were delivered in the same release.

## We fixed the data at its source

Once I was working in the API and database, I could address the causes of some issues rather than hide their symptoms in the interface. We added appropriate database constraints for values that should be unique. But when we found that names alone could not distinguish some people, we did not force name uniqueness; we changed the identification approach to fit the actual data.

I also changed the recipient-to-unit relationship to many-to-many, with a join table and a data migration. A person could now be associated with multiple units without appearing as a different person in each one. This also made it possible to build reports and filters around selecting a recipient rather than retyping a name each time.

## Then we needed to support multiple warehouses

After the foundations were in place, the client asked for support for multiple warehouses. I added a selector at the top of the interface so users could switch to the warehouse they needed, while administrators could access a central dashboard for the wider operation.

We also added a dashboard with summaries and charts, and reviewed which figures would actually help the client. For custody transfers and releases, we added a review flow: a request starts under review, then can be accepted, rejected, or returned with a reviewer’s comment.

Authentication was another area we revisited. Instead of storing the access token in `localStorage`, it is kept in application memory, while the refresh token is stored in an `httpOnly` cookie. We designed the session behavior around shared devices, so the session ends when the tab closes, as the client required.

## What I took away from the project

The biggest lesson for me was that a client’s first request does not always describe the whole problem. They asked for a visual refresh, but to deliver something useful I had to understand that reports were the core capability, try the system, and examine the user journey, API, and underlying data.

I was also reminded to put each responsibility in the right place: what belongs in the browser, and what belongs on the server or in the database. And the environment where a system is used is part of its design. Shared devices, for example, shaped the session decision here.

When a client is not technical, gathering requirements takes questions, explanation, and clear options. I explained the trade-offs of each proposal and left the final decision to the client. They own the product; my role is to help them make an informed choice and deliver what we agree on well.

Before starting a similar project, document the scope and deliverables, understand who will use the system and on which devices, and identify the capability that cannot afford to fail. That prevents late surprises and helps the solution fit the day-to-day work.

---

The public demo, presented as Jard, uses synthetic data and includes no client, organization, country, or real record details.

[Back to the Jard project page](/projects/jard/)
