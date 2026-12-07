---
title: <% tp.file.title %>
type: procedure
tags: [procedure]
jurisdiction: [BC, CA]
status: draft
last-reviewed: <% tp.date.now("YYYY-MM-DD") %>
review-due: <% tp.date.now("YYYY-MM-DD", 365) %>
reviewers: []
card-icon: ""              # Material Design icon name for this page's card on the Procedures index, e.g. needle (FRONTMATTER.md)
aliases: []
---
<!-- Which group of procedures this page covers and what lives on other pages: scope, privileging and courses are on
     Scope, Training and Privileging; consent, infection control and local anesthesia are on Before Any Procedure;
     when a procedure is indicated, and a condition's guidelines, stay on the condition page.
     Sources unconfirmed because their sites block checks (UNOPENED-SOURCES.csv), and what was left out and why. -->
<!-- The page is its frontmatter plus <% tp.file.title %>.csv beside it, one row per line; the site build writes it in here.
     Copy NPPR - Procedure.csv beside the page and rename it to the page's name. Edit the sheet, not this page.
     Columns: List sheets in NPPR-FRAMEWORK.md. The intro line is the first row (kind md, no heading); it points to
     Scope, Training and Privileging and to Before Any Procedure.
     Sections: one section per group of procedures (a step-by-step guide or video per procedure, the format and length
     in its note; a Canadian step-by-step source first, such as the procedure's Saskatchewan Polytechnic textbook chapter,
     then high-yield reviews and videos), then Patient Resources (aftercare handouts). No Key Sources section: every
     source sits in the section for its procedure (Joe, 2026-11-16).
     No steps, doses or indications in our own words: link the source. Every linked top-level row carries a region code
     from docs/regions.csv (the jurisdiction the content is written for); a regulator's rule is its province's code with only=yes.
     Aliases: every procedure on the page by its plain and clinical names (earwax removal, cerumen), for the search. -->
<div class="nppr-filter" data-ai="off" data-placeholder="Filter, e.g. biopsy"></div>

<!-- nppr-list: <% tp.file.title %>.csv style=condition -->
