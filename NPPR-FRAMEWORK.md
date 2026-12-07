# NPPR Framework

Exported 2026-10-09 from the NPPR Framework doc (https://claude.ai/code/artifact/5e9d248a-789d-4815-8f25-a3c965081661). The doc is the master copy: re-export this file whenever the doc changes. Part 1 is the framework; Part 2 is the step-by-step build prompts. The "Section page lists" part of Part 1 comes from the NPPR.ca master plan (https://claude.ai/artifact/8pVpBPZ5hLjistCczBVaow), agreed by Joe on 2026-10-26.

## What to read

This file is about 130 KB. Read this table, then only the sections it names for the task: find a heading with a search for `^## ` or the bold lead-in, and read that range. Rules in CLAUDE.md apply to every task.

| Task | Read |
|---|---|
| New or updated condition, population, assessment, procedure, prescribing, practice or resource page | Page standard; the Source map rows for the page (All topics plus its system or population); Before every pull request |
| Approaches page or list sheet change | In Page standard: List sheets, Sources registry, Regions; Before every pull request |
| Link fix, year or version change | In Page standard: Sources registry, Regions; Before every pull request |
| Search aliases, synonyms, search scripts | In Page standard: Search, Keeping the search structure; Before every pull request |
| Where a new page or topic belongs, index pages, a new tab | Recommended structure; Section page lists (the section concerned) |
| Running a numbered build step | Where to run each step; that step under Step 0 or Phases 1 to 4; Before every pull request |
| A source that would not open, or allowed domains | Cloud environments |
| Evidence Packs, llms.txt, loading guidelines into AI tools | Loading guidelines into AI tools; Phase 3: AI layer |
| Reviewers, review dates, governance | Governance |
| Cleaning up project files or memory | Library and memory |
| Background only, rarely needed | Summary; Comparable Canadian sites; Strengths and gaps; Roadmap; Sources |

---

# Part 1: Benchmarking and Structure

## Summary

NPPR is the only open, BC-first, NP-focused index of Canadian practice sources. The sites it resembles each do one job. Some publish their own guidance (BC Guidelines, PEER, RxFiles, AMMI Canada's antibiotic guidance). Others are referral or advice services (Pathways, RACE) or member portals (NNPBC). The one national index of Canadian guidelines, CMA's CPG Infobase, was shut down in December 2023.

The recommendation is for NPPR to fill that gap for BC NPs: a curated, dated index of the current BC and Canadian sources for each topic, readable by a clinician at the bedside and by an AI tool. NPPR should link to guidance and record its version and date, not write its own clinical recommendations.

Three changes get it there:

1. **One structure and one page standard.** Nine top-level sections (Recommended structure), a fixed list of body systems, and a sources registry that records each source's publisher, jurisdiction, version and the date it was last checked.
2. **An Evidence Pack for each condition.** A page, generated from that frontmatter, that lists the exact current guideline and algorithm PDFs an NP needs to load into Heidi Evidence's My Library or another AI tool, with a manifest showing what is current and what has been superseded.
3. **Visible currency.** A review date on every page, automated weekly link checks, and a review step on GitHub before clinical pages are published.

## Comparable Canadian sites

Each of these does one job well. None indexes current BC and Canadian sources by topic for NPs, and none is set up for loading into an AI tool. Details come from each site's own pages, checked 2026-10-09.

| Site | Who makes it | Audience and access | What it offers | Lesson for NPPR |
| --- | --- | --- | --- | --- |
| [BC Guidelines](https://www2.gov.bc.ca/gov/content/health/practitioner-professional-resources/bc-guidelines) | GPAC, a joint committee of the BC Ministry of Health and Doctors of BC | BC practitioners; free | Provincial guidelines by topic; the whole collection downloads as one 67.7 MB ZIP | The main BC source. The single ZIP makes it easy to load into an AI library. |
| [Pathways](https://divisionsbc.ca/provincial/what-we-do/practice-support/pathways) | Divisions of Family Practice; regional administrators curate the data | Family physicians in a division, their staff, and NPs; login required | Specialist wait times and expertise, patient and physician resources, Referral Tracker | Link to it from each condition page instead of duplicating it. |
| [RACE](https://healthcareexcellence.ca/en/resources/race-rapid-access-to-consultative-expertise) | Providence Health Care, Vancouver Coastal Health, Shared Care Committee | Family physicians and NPs; one phone line, Mon to Fri 8:00 to 17:00 PT | Real-time phone advice from specialists | Give each condition page an Advice and referral block. |
| [PEER resources](https://acfp.ca/research-and-tools/peer-resources/) and [Tools for Practice](https://cfpclearn.ca/tools-for-practice-library/) | PEER team (pharmacists, nurses, family physicians) with ACFP; hosted on CFPCLearn | Mainly family physicians; articles emailed free, 0.25 Mainpro+ credits each | 200+ evidence summaries; simplified guidelines for chronic pain, lipids and opioid use disorder | Link these as plain-language evidence summaries on condition pages. |
| [RxFiles](https://www.rxfiles.ca/rxfiles/modules/aboutus/AboutUs.aspx) | RxFiles Academic Detailing, University of Saskatchewan | Front-line practitioners; app needs a subscription | Drug Comparison Charts (15th edition, July 2025), app, Q&As, patient handouts | A model for a Prescribing section that links out rather than copying. |
| [Firstline: Canadian Antibiotic Treatment Guidance](https://firstline.org/canada/) | AMMI Canada, supported by PHAC | Primary care prescribers; free app and web | National antibiotic guidance, starting with respiratory infections | Cite on every infection page. |
| [Thrombosis Canada app](https://krs.libguides.com/mobile/thrombosiscanada) | Thrombosis Canada | Canadian health care providers; no ads, works offline | Clinical guides and calculators, e.g. perioperative anticoagulation | Shows the value of offline access and built-in calculators, which NPPR plans: it installs as an app today, and offline use comes with a service worker in stage C. |
| Centre for Effective Practice | CEP, co-lead of [Evidence2Practice Ontario](https://digitalhealthcanada.com/?p=33928) | Ontario primary care | Point-of-care tools, including Ontario Health quality standards built into EMRs | Structured tools fit into clinical workflow. |
| [CMA CPG Infobase](https://lists.koumbit.net/pipermail/canmedlib-chlaabsc.koumbit.org/2023-September/001674.html) | Canadian Medical Association | All clinicians | Database of Canadian clinical practice guidelines | Shut down December 1, 2023; there is no national guideline index now. |
| [NNPBC NP Portal](https://www.nnpbc.com/np-portal/) | Nurses and Nurse Practitioners of BC | BC NPs; some resources members-only | Practice supports and a searchable content library | Link to it for NP practice and scope topics. |

## Strengths and gaps

NPPR has the strongest publishing model of the group but the thinnest coverage and the weakest signals of currency. As of 2026-10-09 the site has 35 pages and 246 unique external links. 23 pages have frontmatter, and 9 have a last-reviewed date.

**What NPPR already does better than its peers**

- Free and open, with no login. Pathways, RxFiles' app and parts of NNPBC are gated.
- BC-first and written for NPs, where most peers are written for physicians or are national.
- Every change is versioned in Git, and readers can suggest edits through GitHub.
- Installs as an app; offline use, like the Thrombosis Canada app, needs a service worker (planned for stage C).

**Gaps the comparison exposes**

- **Coverage.** There are 8 condition pages, against the much larger list of topics BC Guidelines alone covers.
- **Inconsistent pages.** Resource pages range from a single bare link (Pediatrics) to a full summary (Trans Care), and 12 pages have no frontmatter at all.
- **No visible currency.** Last-reviewed dates sit in frontmatter but are not shown on the page. The git-revision-date plugin is listed in requirements.txt but not turned on in mkdocs.yml.
- **No source metadata.** Links don't record a publisher, version or jurisdiction, so neither a reader nor an AI tool can tell a 2018 guideline from its 2025 replacement.
- **Missing layers.** There is no prescribing layer (RxFiles, Firstline, PharmaCare Special Authority), no advice and referral layer (RACE, Pathways), and no NP scope and regulation content (BCCNM standards).
- **One way in.** Conditions are reached only by body system. There is no entry by population (children, pregnancy, older adults, rural practice) or by presenting symptom.

## Recommended structure

NPPR has nine top-level sections. Four keep their original names and five are new. Population, prescribing and practice content moved out of Resources into sections of its own, so Resources holds only general directories; Procedures became the ninth on 2026-11-11 (Joe's "Go" on the [Procedures tab outline](https://claude.ai/artifact/6U9pYUmPmSA19Z9T1Jcaah)), between Populations and Prescribing, so the tabs still run in the order of a visit. The folder numbers set the tab order and are not part of any address, so a new tab renumbers the folders after it without moving their pages.

| # | Section | Holds | Moves in from today |
| --- | --- | --- | --- |
| 1 | Approaches | Indexes of published "approach to" articles, diagnostic schemes and primary care pathways, by body system; NPPR writes no approaches of its own (documentation lives in Practice, safe use of AI tools in Tools: AI Tools) | A Systematic Approach, UCalgary Black Books |
| 2 | Assessments | Exams by system, point-of-care ultrasound (POCUS), decision rules, screening, lab and imaging interpretation | Physical exam by system, Clinical decision rules, Screening questionnaires and scales (Assessment Resources retired 2026-10-30); POCUS (from Tools, 2026-10-27) |
| 3 | Conditions | One page per condition, grouped by body system | All 8 condition pages |
| 4 | Populations (new) | Pediatrics, pregnancy and perinatal, older adults, women's health, trans and gender-affirming care, Indigenous health and cultural safety, rural and remote | Pediatrics folder, Trans Care, Woman's Health, BC Rural Health |
| 5 | Procedures (new, 2026-11-11) | How to do the hands-on procedures of primary and urgent care (step-by-step guides, videos, aftercare handouts), what applies before any procedure (consent, infection control, local anesthesia), and which procedures NPs may do (scope, privileging, training) | Procedures: Scope, Training and Privileging and Procedures: How-To Guides and Videos, both from Practice |
| 6 | Prescribing (new) | Drug references, antimicrobials, PharmaCare and Special Authority, immunization, deprescribing, controlled drugs | Bugs & Drugs, BC Immunization Manual |
| 7 | Practice (new) | NP scope and BCCNM standards, advice and referral (RACE, Pathways), forms | Associations (removed 2026-10-29, Joe) |
| 8 | Tools (new) | Sub-sections: Evidence Packs (one pack per condition for loading into AI tools, plus how-to guides), Templates (peer-written charting templates and AI templates, such as scribe note templates and prompts, contributed through the nppr-templates repository), AI Tools. POCUS moved to Assessments on 2026-10-27 | none |
| 9 | Resources | Guideline directories, libraries, evidence summaries, CPD | BC Guidelines, Guidelines folder, Library Guides, Peerevidence.ca, Clinical Tools |

About stays as it is, as a separate tab after Resources.

**Body systems under Conditions.** Use one fixed list so the folders, tags and Evidence Packs all line up: Cardiovascular; Respiratory; Endocrine and Metabolic; Renal and Genitourinary; Gastrointestinal and Liver; Musculoskeletal; Neurology; Mental Health and Substance Use; Infectious Disease; Dermatology; Hematology and Oncology; Eyes, Ears, Nose and Throat; Sexual and Reproductive Health. Electrolyte disorders stay under Endocrine and Metabolic. Infections go under Infectious Disease (respiratory tract infections, cellulitis, herpes zoster) except ear and eye infections, which go under Eyes, Ears, Nose and Throat. Urgent care conditions go under their body system and carry the `urgent-care` tag. Chronic pain goes under Musculoskeletal.

**Second ways in.** Tags give each condition page a population and a presenting symptom, such as `pediatrics` or `chest-pain`. The Material tags plugin is already enabled, so readers can browse by those tags without duplicating any pages.

## Page standard

Every page carries the same frontmatter. Each document's details are recorded once in `docs/sources.csv`, the sources registry (below), and the page's sheet names the document by id, so a source updated once is updated everywhere; pages carry no `sources` list (retired 2026-11-05, Joe's decision from the links-storage assessment, https://claude.ai/artifact/JbraZJX3cdgRvnbNQtWKKp).

```yaml
---
title: Hypertension
type: condition            # approach | assessment | condition | population | procedure | prescribing | practice | evidence-pack | resource
system: cardiovascular     # condition pages only, from the fixed list
tags: [condition, cardiovascular, htn, adults]
jurisdiction: [BC, CA]
status: published          # draft | review | published
last-reviewed: 2026-04-16
review-due: 2027-04-16
reviewers: [joegrafe]
---
```

The page's documents are rows of `docs/sources.csv`, the sources registry, named by id in its sheet's `source` column (Sources registry, below), for example:

```csv
id,title,publisher,url,pdf,year,version,region,kind,checked,supersedes,keywords
htn-canada-2025,Hypertension Canada 2025 Primary Care Guidelines,Hypertension Canada,https://hypertension.ca/guidelines/,,2025,,CA,guideline,2026-04-16,,
bc-htn-algorithm,"BC Guidelines: Hypertension, Appendix A algorithm",BC GPAC,,https://www2.gov.bc.ca/assets/gov/health/practitioner-pro/bc-guidelines/htn-appendix-a.pdf,,,BC,algorithm,2026-04-16,,
```

**List sheets.** Approaches and condition pages keep their links in a CSV list sheet beside the page; the site build writes them in (scripts/lists.py in nppr-website-config). Add, change or remove a link in the sheet, never in the page. Every other page type moves to list sheets too (Joe, 2026-10-29), so each source it lists is a search result with its year, region and PDF: new pages in every tab are built from a sheet, and the published Assessments, Prescribing and Practice pages are converted in their own wave, with the list style added to scripts/lists.py and scripts/search_data.py in the same change.

**Sources registry** (`docs/sources.csv`, since 2026-11-05). One sheet of documents, shared by every page: `id`, `title`, `publisher`, `url`, `pdf`, `year`, `version`, `region`, `kind`, `checked`, `supersedes`, `keywords` (fields: FRONTMATTER.md). A document's facts are typed once; where it sits on a page stays in the page's sheet, whose row names the document in its `source` column and leaves url, pdf and year blank. A document that is on more than one page (RACE, eConsult, a BC Guideline, the Exceptional Access Program) is one registry row, so a GPAC update is one row change and years and PDFs cannot drift between pages. The registry replaced the frontmatter `sources` lists (2,207 entries on 92 pages, seeded into 2,013 rows on 2026-11-05; the four drifted years and PDFs found by the links-storage assessment were fixed at the same time). scripts/lists.py and scripts/search_data.py in nppr-website-config fill each row from the registry, so a page and its search records read the same facts, and scripts/check_pages.py checks the registry (unique slug ids, a title, a region, a url or a pdf, dates) and each row's `source` (an unknown id is an error; a row that repeats the registry's url, pdf or year, or links a document that is in the registry without naming it, gets a warning). The build also writes `assets/all-links.csv`, every linked row on the site in one file (page, section, title, url, year, region, only, source, sheet), to open in a spreadsheet and filter; it is read-only, and edits go to the page sheet or the registry through a draft PR. Section anchors, appendix sub-links and a page's own cross-references stay on page sheets with their own url; only documents go in the registry.

**The page standard, as the rule** (Joe, 2026-11-05). A page is its frontmatter plus one sheet: every link, intro line, step, table and contact line is a sheet row (the `md` kind holds prose), and every row that is a source carries a `region`. Section index pages keep their intro line and their In This Section list in the page (step 2.5 keeps the list current) and need no sheet, and every one is built from the same blocks, in this order (Joe, 2026-11-17; proposal https://claude.ai/artifact/TEB8owzB5bxcJpKDoztz2j): an intro line (one italic sentence, or the frontmatter `description`); the section search box (`<div class="nppr-filter nppr-filter--pages" data-section="<tab name>" data-placeholder="...">`, on tabs with five or more content pages); an optional Start Here block (Resources' Not on NPPR Yet?, About's prose); `## In This Section`, a plain list the build turns into cards (`- [Title](Page.md) — *note*`, sub-pages indented beneath as a row of links in the card; the card shows the page's `logo` or `card-icon`, then the note or the page's `description`); and `## Also See`, a short list of pages that live in another tab, which the build puts in a box. Cards are never written by hand, the "index" tag chip is not shown, and scripts/check_pages.py checks the blocks (`index-blocks`); Home and About are hand-written; an Approaches page keeps its intro line in the page, because the page is one publisher's index, and has no More Approaches list, since the sidebar links the other Approaches pages (Joe, 2026-11-08). Every template in 03 Resources/Templates is a Markdown file of frontmatter, comments and the marker, with a sheet beside it that starts with the intro row (`kind=md`, no heading) and the `region` column, and the nppr-add-condition skill follows the same shape. scripts/check_pages.py warns (`page-body`) when a sheet-backed page holds a heading or a link line of its own; on 2026-11-05 only Tools: Checking AI Output does, to be moved into its sheet in the switch wave. The reason is the province switch (plan: https://claude.ai/artifact/XgvoiA9gDjherkaGVdL2dG, the simplest design): once every source row says whose it is, a new province, territory or state is only ever rows in sheets, never a code or page change. Pages built before this rule keep their intro line in the page until the switch wave moves it into the sheet; a page built after it puts the intro line in the sheet's first row.

**Regions** (`docs/regions.csv`, since 2026-11-05). One small sheet lists every region code the site uses: `code`, `name`, `country`, `kind` (province, territory, state, national, international) and `live` (`yes` when the region has swept content and belongs in the Province menu; BC, CA and INTL on 2026-11-05, Ontario from the switch wave the same day). Frontmatter `jurisdiction`, each source's `jurisdiction` and each sheet row's `region` use these codes, and scripts/check_pages.py fails any other value. A row's region is the jurisdiction its content is written for, not where its publisher sits: the UCalgary Black Book, PedsCases and McGill articles are `CA`; Alberta's Pathway Hub is `AB`; Centre for Effective Practice tools are `ON`. American sources stay `INTL` until a US region is live. Sort order on a page and in search, when a region is picked: that region, then its country's national sources, then the other regions of that country, then other countries, then international. Nothing is hidden except rows marked `only` (List sheets): a row for its region alone (RACE, eConsult, drug coverage, a regulator's standards, a province's own quality standards, forms, contacts) shows only in its region's view, so BC readers never see Ontario's quality standards and Ontario readers never see RACE (Joe, 2026-11-05); a row marked `other` shows in every view but its own region's, which is how a BC guideline leads Key Sources in the BC view and sits under Further Resources in Ontario's. The build marks such a line `data-only-region=<code>` (scripts/lists.py), extra.css hides every region's marked lines but BC's, and extra.js (`?region=ON` picks a region and remembers it; nothing picked is BC) shows the reader's region's lines and leaves other regions' `only` rows out of search unless the Region filter picks them. The region drop-down in the header (extra.js, since 2026-11-05; it shows the region code, such as BC or ON, with the place name as the option tooltip; no "Province" label until states are added (Joe, 2026-11-05)) lists the live provinces and territories in `docs/regions.csv` (hooks/regions.py writes them to the page as `window.npprRegions`); a pick is remembered and applies on every page, and the search's Region filter offers the same regions. No re-sort yet: a region's rows sit after their BC mirrors in the sheet, and with the BC-only rows hidden that is already the picked region's order, so the sort stays a later step if a page ever needs it. A page that is one region from top to bottom (since 2026-11-06: Pathways BC Enhanced Care Pathways, Ontario Health Quality Standards) carries that code as frontmatter `region`, and extra.js takes it out of the menus, the section lists and cards and the search in every other region's view (hooks/regions.py writes the page addresses as `window.npprPageRegions`; a reader who opens it anyway sees a note saying which region it is for). The rest of the site keeps both regions' rows on one sheet, so a page is renamed rather than marked once its second region's rows exist: Starting NP Practice in BC became Starting NP Practice and BC Library Guides became Library Guides on 2026-11-06, each with `redirect_from` holding its old address. Markdown copies for AI assistants (llms.txt) label each marked line `[BC only]` or `[all but BC]`, and the page filter's count skips the lines the region hides.

*Approaches pages.* An Approaches page keeps its item list in a CSV file beside the page with the same name (`AAFP Approach To and Evaluation Of Articles.csv` beside `AAFP Approach To and Evaluation Of Articles.md`), one row per item, in the order the page shows them. The page holds an `<!-- nppr-list: <file>.csv counts -->` marker under its filter box, and the site build writes the list in there (scripts/lists.py in nppr-website-config). Every sheet has the same columns:

| Column | What goes in it |
| --- | --- |
| `heading` | A `##` heading (only for pages grouped at that level, such as McGill) |
| `subheading` | The `###` body-system heading the item sits under |
| `title`, `url` | The item and the publisher's web page for it |
| `year` | Year of the current version |
| `pdf` | The publisher's own PDF of the same item |
| `links` | Any other links on the same line, as Markdown (`[2024 update](url) (AAFP members)`, a BC Guideline beside an older article); several are separated by ` · ` |
| `note` | A short italic note (author and citation, *Calgary Zone*) |
| `keywords` | Extra search words (synonyms, abbreviations); used by search only, not shown |
| `sub` | `yes` makes the row a sub-link under the row above |
| `region` | Whose source the row is: a code from `docs/regions.csv` (a province or territory by its two letters, `BC`, `AB`, `ON`; `CA` for a national Canadian source; a US state as `US-WA`; `US` for a national American source; `INTL` for the rest). Every top-level row with a link has one; a sub-row with none takes its box's region; a note or `md` row with none is not region-specific. Since 2026-11-05 (build step 1 of the province switch) |
| `only` | `yes` when the row is for its region alone and belongs on the page only when that region is picked: a referral or advice line (RACE, Ontario eConsult), drug coverage (Special Authority, the Exceptional Access Program), a regulator's standard (BCCNM, CNO), a province's own quality standard (Ontario Health), a province's forms, contacts and "How to do it" steps. Blank for guidance that is useful anywhere, whatever its region (BC Guidelines, CEP tools, Alberta pathways). `other` is the reverse: the row shows in every region's view but its own. On a condition page the BC Key Sources rows are `yes` and each has a one-line copy at the top of Further Resources marked `other`; the Centre for Effective Practice tool, when there is one, is the Ontario key source (a Key Sources row marked `yes`, its row elsewhere on the page marked `other`), and the Ontario Health quality standard sits under Further Resources marked `yes`, so the Ontario view leads with the CEP tool and lists the BC guideline and the quality standard under Further Resources (Joe, 2026-11-05: on Ontario pages the BC guidelines don't automatically need to be a key source; the quality standards are a further resource, Ontario only; CEP is the priority Ontario key source when available). Set it on the top-level row; its sub-rows hide with it, and a heading whose rows are all for one region hides with them. Needs a `region`. Since 2026-11-05 (Joe: Ontario's quality standards and eConsult don't belong on the BC view, nor RACE on Ontario's) |
| `source` | The id of a document in `docs/sources.csv`, the sources registry (since 2026-11-05). The row's blank `title`, `url`, `pdf`, `year` and `region` cells take the registry's values; a filled cell wins (a page's own title or note for it). A cell holding `-` stays blank on purpose: a box whose PDF is a sub-row beneath it writes `pdf` `-`. Placement stays on the page row: heading, kind, level, note, only and order. |

Marker options: `counts` adds the number of items to each heading; `notes=dash` ends a line with ` — *note*` instead of ` · *note*`. To add, change or remove an item, edit the sheet, not the page; the page's intro stays in the page. The build also puts every sheet row into the site's search file (assets/search.json, written by scripts/search_data.py), so each guideline and approach article is a search result of its own, with its year, region, type and PDF. The items themselves are recorded in the sheet; pages carry no frontmatter `sources` list (retired 2026-11-05, Sources registry above).

*Condition pages* (since 2026-10-29, Joe). The sheet holds every section of the page, from Key Sources to Patient Resources, one row per line, in page order; the page keeps only its frontmatter, its HTML comments (status, unconfirmed sources, what was left out) and one marker, `<!-- nppr-list: <file>.csv style=condition -->`. A condition sheet uses the columns above (`heading` is the section: Key Sources, Further Resources, Algorithms and Pathways, Assessment Tools and Calculators, Prescribing, Advice and Referral, Patient Resources); imaging guidance (BC Appropriate Imaging sections, CT and MRI criteria, CAR referral guidelines) goes under Assessment Tools and Calculators, even when it is the page's only BC guideline, and Choosing Wisely patient leaflets on imaging stay in Patient Resources (Joe, 2026-11-06; checked by `imaging-section`) plus two more:

| Column | What goes in it |
| --- | --- |
| `kind` | Blank for a link line. `box` for a collapsible entry (a guideline with its PDF, algorithm and chapters): its `title`, `url` and `year` make the box heading, its `note` the first line inside. `note` for an italic line on its own (with `pdf`, it ends ` · [PDF](pdf)`). `md` writes the `title` cell exactly as given, for anything the other kinds can't express. |
| `level` | Blank or 0 for a top-level line; 1 for a line inside the box above or under the line above; 2 for a line under that |

The build writes each line as `[Title (year)](url) · [PDF](pdf) · links — *note*`, so put the year in `year`, not in `title`. Each guideline is one box or one line, with its PDF, appendices and algorithm on `level` 1 rows under it. The sources registry is the record of every guideline, algorithm and tool the page cites (with version, checked date and `supersedes`), and step 3.1 builds the Evidence Pack from the page's sheet and the registry: when a document changes, update its registry row in the same change. Condition sheets are not in the Approaches search file. Start a new page from the NPPR - Condition template and its NPPR - Condition.csv sheet.

*Population pages* (since 2026-10-29, Populations wave 1) use the same `style=condition` sheet with their own sections, in this order: Key Sources (1 to 3: the BC source first, then national, then one high-yield review), the group's preventive section (Well-Child Care, Prenatal Care), Urgent Care and Red Flags where it applies, Medication in Pregnancy and Lactation (Pregnancy and Perinatal), Conditions with Population Notes, any group section the plan adds (Adolescents), Services and Referral, and Patient Resources. Conditions with Population Notes uses the `subheading` column for its `###` condition headings. Preventive schedules, immunization and developmental screening stay on their Assessments and Prescribing pages, and the population page links them. A new population heading gets its search type in `CONDITION_KINDS` in scripts/search_data.py in the same change.

*AI Tools pages* (since 2026-10-30, Tools wave 1) use the same `style=condition` sheet with their own sections, Key Sources first where the page has them. A physician-focused source's note starts `Physician-focused:`, and another province's source says which province it is from. AI Tools pages are reviewed every 6 months, because the tools and the scribe programs change fast. New AI Tools headings get their search type in `CONDITION_KINDS`, as population and Resources headings do; scripts/check_pages.py warns (`search-kind`) when a Population, Resources or AI Tools sheet has a heading with none.

*Resources pages* (since 2026-10-30, Resources wave 1) use the same `style=condition` sheet, with sections by jurisdiction: BC, then Canadian, then specialty-society libraries, then International, each international row's note starting `International source:`. A directory row has no year unless the directory itself is dated. A topic owned by another tab (pathways in Approaches, Therapeutics Letter in Prescribing) gets one `kind=md` line pointing there. New Resources headings get their search type in `CONDITION_KINDS`.

*Assessments, Prescribing and Practice pages* (since 2026-10-30, wave 6) use the same `style=condition` sheet. A page built before 2026-11-05 keeps its frontmatter, comments, intro line and filter box in the page, with every section from the first `##` heading down in the sheet; a page built since then keeps only its frontmatter, comments, filter box and marker, and its intro line is the sheet's first row (`kind=md`, no heading), as the NPPR - Assessment, Practice, Prescribing and Resource templates and their sheets show. Links to NPPR pages, contact lines, numbered how-to steps and tables are `kind=md` rows (an `md` cell that is not a list line, such as a paragraph or table, is written as its own block). A version dated by month ("May 2026") stays in the title, since the `year` column starts with the year. A sheet heading not in `CONDITION_KINDS` takes its page's kind: `prescribing` on Prescribing pages, `guideline` elsewhere. Every page from now on is built this way.

*Team sheet* (since 2026-11-02, approved by Joe). The About > Team page keeps its people in `docs/About/Team.csv`, written in by `<!-- nppr-list: Team.csv style=team -->`. It has its own columns, one row per person: `id` (the team id that page frontmatter `reviewers` uses; Joe is `joegrafe`), `name`, `credentials`, `level` (Editor, Reviewer or Contributor), `areas`, `setting`, `affiliation` (shown with "views are their own"), `bio` (two sentences at most), `links` (Markdown, separated by ` · `), `photo` (a file in `docs/assets/team/`; blank shows initials), `coi`, `github` (optional, not shown), `since`, `until` (filled in when someone steps back: the row moves to Past team) and `consent` (the date written consent was given). A row goes in only after that person's written consent, through the "Join the NPPR team" Tally form or an email reply; the consent record stays outside the repository. Photos come only from the person, are cropped to a 400 by 400 square, saved as WebP of about 30 KB with their metadata (including GPS location) removed, and are not covered by the CC BY licence. Reviewers' cards list the published pages that name them, with the year; Editors' cards don't (Joe, 2026-11-02). Under each page title, the build names the page's `reviewers` from this sheet ("Reviewed Nov 1, 2026 by Joe Grafe"), each linked to their card. A removal request takes the card, photo and names off the live site within 7 days. The sheet is people, not sources, so it adds no search rows: the Team page is searched by its card text.

**Search.** Search is the main way NPs use an index site, so every page is built to be found, and no change ships that makes search worse (Joe, 2026-10-29). NPPR owns its search (Joe, 2026-10-29), so it works the same on any site generator. The build writes one search file, assets/search.json (scripts/search_data.py in nppr-website-config): every page, its headings and text, every list-sheet row with its year, region, type and PDF, and each page's aliases, with synonyms.js groups added at build time. One NPPR search box (site_assets/nppr-search.js, using MiniSearch) searches it: from the header Search button on every page (or the `/` key), and inline on each tab's index page that has a section search box, limited to that tab. It shows a best-bet page with jump links to its sections, other topic pages, then guidelines and sources with year, region and PDF, with Filters for type, region, year, section and body system. Long list pages keep their own filter box. Each new or changed page:

- Gets its other names as search aliases: abbreviations, drug and brand names, and plain words a reader might type (*htn*, *Ozempic*, *puffer*). Put them in `hooks/search_aliases.yml` in nppr-website-config, one line per page, or in the page's `aliases:` frontmatter. In a list sheet, use the `keywords` column.
- Gets a group in `site_assets/synonyms.js` for any symptom or presentation term the site doesn't already cover (*sob*, *tummy pain*). Group only words that mean the same thing: a group is searched as one term, so grouping *eczema* with *psoriasis* sends one to the other.
- Gets lines in `scripts/search-checks.txt` in nppr-website-config: its name, its main abbreviation and one plain other name, each with the page that must come up in the top 3.
- Is checked before its PR: run `scripts/test-build.sh`, then `node scripts/search-check.js`, and report the result in the PR. A failing check is fixed in the same PR, with an alias, a synonym group or a ranking fix. It is never dropped from the checks file.

Each page's aliases are also written into the page as a hidden line (`<p hidden data-aliases>`), so search engines and any other generator's search find them too. Text that repeats on every page, such as navigation, buttons and banners, is marked `data-search-exclude`, so it isn't searched. The search check fails if the section buttons reach the search file. It runs in the PR checks of both repositories. When a reader's search misses, add the missing word as an alias or synonym and add the search to the checks file.

**Keeping the search structure** (Joe, 2026-10-29). Every PR, in either repository, keeps what the search reads from the pages accurate, and changes the search code in the same PR when it changes what the search reads:

- Frontmatter drives the filters and badges: `type` puts a page in a section index search (`condition` pages are what the Conditions index searches), `system` fills the Body system filter, `jurisdiction` sets a page's region badges and each sheet row's `region` column sets its own (the link's domain only as a fallback for a row without one), and `tags` and `aliases` are searched. Keep them accurate on every new or changed page.
- A page's `##` headings become the jump links on its best-bet card, so keep them short, plain and in the standard order for the page type.
- Each list-sheet row is a search result of its own, with its year, PDF and region shown, so a row needs its `year` and `pdf` columns filled, not the title. A new sheet column, `kind`, `level` or list style is read by `scripts/search_data.py` in the same change.
- A new top-level section is added to `SECTIONS` in `scripts/search_data.py` and to the Section filter in `site_assets/nppr-search.js`; it also needs its button in `overrides/partials/nppr-sections.html`, its sentence in `hooks/search_seo.py`, its place in `SECTION_ORDER` in `scripts/llms_txt.py`, and, when it renumbers the folders after it, their old folder names in `LEGACY_FOLDERS` in `hooks/short_urls.py` (the Procedures tab, 2026-11-11, is the worked example). A page type whose sections are named by the page gets its default row kind in `PAGE_DEFAULT_KINDS` in `search_data.py`. A new section index with its own search uses `<div class="nppr-filter nppr-filter--pages">` and gets a preset in `nppr-search.js`. A BC or Canadian source shown with the wrong badge has its domain added to `BC_SITES` or `CA_SITES` in `search_data.py`.
- A page that shouldn't come up in search (a stub, a redirect) gets `search: {exclude: true}` in its frontmatter.
- No generator search plugin, and no second search box: a new search feature (the home page box, the missed-search log, offline search, AI search) builds on `assets/search.json` and `nppr-search.js`.
- `assets/search.json` is fetched on a reader's first search, so keep it small: about 135 KB gzipped on 2026-10-29. A change that adds more than 50 KB says so in its PR, and page text stays capped by `SECTION_TEXT`.

The same rule applies to every page type: provincial sources first, then national, then other sources, each labelled with its publisher and year.

| Page type | Sections, in order |
| --- | --- |
| Condition | (Every section lives in a CSV list sheet beside the page, see List sheets below) Key sources (1 to 3, see below) · Further resources · Algorithms and pathways · Assessment tools and calculators · Prescribing · Advice and referral · Patient resources · Evidence Pack link (added by step 3.1 once the pack exists; no placeholder heading before then) · Review notes |
| Assessment | (Every section lives in the list sheet) Intro line · Key sources (1 to 3) · Sections by system or topic, in the order of the page's plan, with `###` subheadings · Learning resources |
| Approach | Publisher logo title bar · One-line intro naming the publisher and jurisdiction · Link to the publisher's index · Items by body system, each with its year, under a filter box (the list lives in a CSV list sheet beside the page, see List sheets below) · No More Approaches list: the sidebar links the other Approaches pages (Joe, 2026-11-08) |
| Population | Key sources · Screening and preventive care · Conditions with population notes (links) · Services and referral · Patient resources |
| Procedure | (Every section lives in the list sheet) Intro line, pointing to Scope, Training and Privileging and Before Any Procedure · One section per group of procedures, a step-by-step guide or video per procedure: a Canadian step-by-step source first, such as the procedure's Saskatchewan Polytechnic textbook chapter (one registry row per chapter), then high-yield reviews and videos · Patient resources (aftercare handouts). No Key Sources section: every source sits in the section for its procedure, and a whole textbook or video library goes under Procedure Textbooks and Video Libraries on Before Any Procedure (Joe, 2026-11-16; `key-sources` in scripts/check_pages.py checks it). No clinical indications: when a procedure is indicated stays on the condition page |
| Prescribing | (Every section lives in the list sheet) Intro line · Key sources (1 to 3, RxFiles when it fits) · Topic sections, access labelled in the note · NP prescribing notes, one `md` row to Practice: Prescribing Authority |
| Practice | (Every section lives in the list sheet) Intro line · Key sources (1 to 3) · One section per standard or rule, linked to its source · How to do it in <region> (numbered steps, one `md` row) · Contacts (`md` rows) |
| Evidence Pack | Generated from frontmatter: the source manifest table · Download links · Superseded versions · Changelog |
| Resource | (Every section lives in the list sheet) Intro line · Sections by jurisdiction: BC · Canadian · Specialty-society libraries · International, access in each note |

**Key sources on condition pages.** Key sources holds only the 1 to 3 most relevant, high-yield, primary care sources for broad diagnosis and management, in this order: the BC Guideline (or another BC source where there is no BC Guideline); then a more recent or broader national guideline; then one high-yield "approach to" or "management of" review (for example AAFP, Canadian Family Physician or McGill). When RxFiles (rxfiles.ca) has an appropriate resource for the condition, always link it in the page's Prescribing section (not Key sources), and say in its note when the documents need a subscription (Joe, 2026-11-01). Every other source the page cites goes under Further resources, in the usual order: BC, then Canadian, then international, labelled as such. Agreed by Joe on 2026-10-27. Every condition page's Advice and referral section links the Pathways BC directory (registry id `pathways-bc`, pathwaysbc.ca, *login*), BC only (`only=yes`), beside RACE, its `url` the condition's Pathways specialty page (`https://pathwaysbc.ca/specialties/<id>`, for example Cardiology 4; the ids are listed in /mnt/project-files/pathways/pathways-specialties-2026-11-10.csv) and a second specialty, if any, in `links`; a condition's Enhanced Care Pathway stays in Algorithms and pathways. scripts/check_pages.py checks it (`pathways-referral`) (Joe, 2026-11-09).

The templates in 03 Resources/Templates map onto these types, one Markdown template and one sheet each: NPPR - Approach, Assessment, Condition, Exam System (a body system's page under Physical Exam by System, 2026-11-16), Population, Practice, Prescribing, Procedure and Resource (each with its `.csv`), plus NPPR - Section Index and NPPR - About Page, which have no sheet. A new page is the template's frontmatter and comments, the sheet copied beside it with the page's name, and the marker; nothing else goes in the Markdown.

## Source map

Before writing or reviewing any page, check every site in the "All topics" row and in the row for that page's system or population. A site on the map, or any other promising source, that will not open from the build environment goes on `UNOPENED-SOURCES.csv` (Before every pull request, item 3) rather than being skipped. Search in the order the columns run: BC, then Canadian, then calculators, then patient resources. Use American or international sources only where no BC or Canadian source covers the question, and label them as such. For approaches and condition pages, AAFP (aafp.org) is the first international source to check, using only articles that are free to read; then USPSTF, NICE, Cochrane and TRIP. Where Alberta's Pathway Hub (primarycarealberta.ca) has a pathway for a condition, link it and leave out Specialist Link's Calgary pathway for the same condition, which repeats it. Add a site to this table whenever a new one proves useful. The BC column is the default region's; when a page is swept for another region (Ontario first, per the province switch plan), that region's sources go on the same sheet with their own `region` code, and the region's sites get their own column in this table or the wave plan that opens it. From build wave 17 on, a new page is swept for Ontario sources too, from the [Ontario source map](https://claude.ai/artifact/BTnDWXvMS8aEHuDWR2JzQb) (Joe, 2026-11-05).

| System or topic | BC | Canadian | Calculators and tools | Patient resources |
| --- | --- | --- | --- | --- |
| All topics | BC Guidelines and PharmaCare (gov.bc.ca), BCCDC (bccdc.ca), RACE (raceconnect.ca), Pathways (pathwaysbc.ca), BC Medical Journal (bcmj.org) | Canadian Task Force on Preventive Health Care (canadiantaskforce.ca), Choosing Wisely Canada, PEER and Tools for Practice (peerevidence.ca, cfpclearn.ca), Canadian Family Physician (cfp.ca), CMAJ guidelines and "Five things to know about" (cmaj.ca) | A BC or Canadian calculator first where one exists (BC Guidelines appendices, Thrombosis Canada clinical tools, Osteoporosis Canada, QxMD's Canadian guideline tools), then MDCalc (mdcalc.com, international) (Joe, 2026-11-08) | HealthLinkBC (healthlinkbc.ca) |
| Approaches (and "approach to" reviews on condition pages) | Pathways BC Enhanced Care Pathways (pathwaysbc.ca/ci/<id>, open without login), Child Health BC clinician resources (childhealthbc.ca, pediatric emergency and urgent care; Emergency Care BC is retiring) | McGill Journal of Medicine "Approach to" articles (mjm.mcgill.ca), UCalgary Black Book (blackbook.ucalgary.ca), PedsCases Notes (pedscases.com), Alberta's Pathway Hub (primarycarealberta.ca), Canadian Family Physician "Approach to" and "Management of" clinical reviews (cfp.ca), Centre for Effective Practice clinical tools (cep.health, Ontario), TREKK (trekk.ca, pediatric emergency), CMAJ "Five things to know about" (cmaj.ca), MCC Examination Objectives (mcc.ca, complaint headings for Presentations A to Z); AAFP (aafp.org, free "approach to", "evaluation" and "management of" articles only) as the first international source, then NICE Clinical Knowledge Summaries (cks.nice.org.uk) and Royal Children's Hospital Melbourne guidelines (rch.org.au) | none listed yet | none listed yet |
| Assessments | BC Guidelines (lab, imaging and screening guidelines), BCCDC Public Health Laboratory eLab Handbook, BC Lifetime Prevention Schedule (gov.bc.ca), BC Cancer screening programs | Canadian Task Force, Canadian Association of Radiologists referral guidelines (car.ca), Ottawa and other Canadian decision rules (derivation papers, e.g. Canadian Syncope Risk Score), CPS Greig Health Record, CFPC Preventive Care Checklist, exam videos from Stethopedia (McMaster), the U of T MD Program Clinical Skills Hub and PedsCases; for exam technique, Stanford Medicine 25 (stanfordmedicine25.stanford.edu) is the first international source and is linked skill by skill (Joe, 2026-10-31), then UCSD Practical Guide to Clinical Medicine, Geeky Medics and TheNNT (international) | MDCalc, LITFL ECG Library (litfl.com), Radiopaedia (radiopaedia.org), C-SSRS, STOP-Bang | HealthLinkBC |
| Cardiovascular | Cardiac Services BC (cardiacbc.ca) | Hypertension Canada, Canadian Cardiovascular Society (ccs.ca, onlinecjc.ca), Canadian Heart Failure Society (heartfailure.ca), Canadian Heart Rhythm Society (chrsonline.ca), Thrombosis Canada | Framingham: BC Guidelines CVD Appendix B and McCormack's Absolute CVD Risk/Benefit Calculator (cvdcalculator.com), both listed in the BC CVD guideline; the CCS FRS calculator (ccs.ca/frs) and PEER's decision aid (decisionaid.ca/cvd) once they open. Not MDCalc's Framingham, which is the hard coronary model and doesn't match BC's or the CCS's total-CVD risk levels (2026-11-08). Thrombosis Canada clinical tools: CHA2DS2-VASc, HAS-BLED | Heart & Stroke (heartandstroke.ca) |
| Respiratory | BC Guidelines (asthma, COPD) | Canadian Thoracic Society (cts-sct.ca), Lung Association (lung.ca); GOLD and GINA (international) | Thrombosis Canada clinical tools: Wells and PERC for PE; GOLD COPD tools | Lung Association |
| Endocrine and Metabolic | BC Guidelines | Diabetes Canada (diabetes.ca), Obesity Canada, Osteoporosis Canada (osteoporosis.ca) | MDCalc: BMI; FRAX (frax.shef.ac.uk) | Diabetes Canada, Obesity Canada |
| Renal and Genitourinary | BC Renal (bcrenal.ca) | KDIGO (international), Canadian Urological Association (cua.org) | MDCalc: CKD-EPI eGFR, Kidney Failure Risk Equation | BC Renal |
| Gastrointestinal and Liver | BC Guidelines | Canadian Association of Gastroenterology (cag-acg.org) | MDCalc: FIB-4, Child-Pugh | HealthLinkBC |
| Musculoskeletal | BC Guidelines | Canadian Rheumatology Association (rheum.ca), RheumInfo, RheumGuide | MDCalc: Ottawa ankle and knee rules; OrthoBullets, Physiopedia | RheumInfo |
| Neurology | BC Guidelines | Alzheimer Society (alzheimer.ca), Heart & Stroke for stroke, Canadian Headache Society (headachesociety.ca) | MoCA (mocacognition.com); MDCalc: NIHSS, ABCD2 | Alzheimer Society |
| Mental Health and Substance Use | BCCSU (bccsu.ca), HeretoHelp (heretohelp.bc.ca), BC Eating Disorders Toolkit (gov.bc.ca) | CANMAT, CAMH, CADDRA, META:PHI (metaphi.ca), Canadian Psychiatric Association | MDCalc: PHQ-9, GAD-7 | HeretoHelp, CAMH |
| Infectious Disease | BCCDC, BC Centre for Excellence in HIV/AIDS (bccfe.ca), BC Immunization Manual (BCCDC) | AMMI Canada, Firstline Canadian Antibiotic Treatment Guidance (firstline.org/canada, AMMI Canada and PHAC), NACI and STI guidelines (canada.ca), Bugs & Drugs | MDCalc: Centor (McIsaac) | HealthLinkBC (incl. Immunizations, formerly ImmunizeBC), Smart Sex Resource |
| Dermatology | BC Guidelines | Canadian Dermatology Association (dermatology.ca) | DermNet (dermnetnz.org): check every topic, image, treatment and drug page for the condition | DermNet NZ |
| Hematology and Oncology | BC Cancer (bccancer.bc.ca) | Thrombosis Canada (thrombosiscanada.ca) | Thrombosis Canada clinical tools: Wells for DVT and PE, PERC, sPESI, Khorana | BC Cancer |
| Eyes, Ears, Nose and Throat | BC Guidelines | Canadian Paediatric Society for children | EyeGuru (eyeguru.org) | HealthLinkBC |
| Sexual and Reproductive Health | Perinatal Services BC, BC Women's (bcwomens.ca: clinics, Sexual Assault Service, Pregnancy Options), Smart Sex Resource, Options for Sexual Health | SOGC (sogc.org, jogc.com; find current guidelines through PubMed, since jogc.com blocks automated checks), CAPS-CPCA abortion provider support (caps.sogc.org), VEGA family violence resources (vegaproject.mcmaster.ca), Sex & U (sexandu.ca) | none listed yet | Sex & U, Smart Sex Resource, VictimLinkBC |
| Pediatrics | BC Children's (bcchildrens.ca), Child Health BC (childhealthbc.ca), Perinatal Services BC | Canadian Paediatric Society (cps.ca), Rourke Baby Record, TREKK, Pediatric Palliative Care | PedsCases | Caring for Kids (cps.ca) |
| Older adults | BC Guidelines (frailty, dementia, fall prevention), Seniors First BC, Office of the Seniors Advocate | Canadian Coalition for Seniors' Mental Health (ccsmh.ca: delirium, depression, anxiety, loneliness), Geri-RxFiles, Canadian Geriatrics Society, deprescribing.org, Canadian Deprescribing Network | MoCA | deprescribing.org handouts, BC Seniors' Guide |
| Indigenous health | First Nations Health Authority (fnha.ca), BCCNM Indigenous cultural safety standard, In Plain Sight (engage.gov.bc.ca), San'yas (PHSA), Métis Nation BC (mnbc.ca), health authority Indigenous health programs | National Collaborating Centre for Indigenous Health (nccih.ca), Diabetes Canada chapter 38, CPS Indigenous health resources, SOGC No. 293, Thunderbird Partnership Foundation, Indigenous Services Canada (NIHB, Jordan's Principle) | none listed yet | FNHA, Hope for Wellness |
| Newcomers and refugees | BCCDC (Immunization of Individuals New to Canada, TB Manual), PHSA Provincial Language Services, health authority refugee clinics (Fraser Health New Canadian Clinics, VCH), MSP eligibility (gov.bc.ca) | CCIRH guidelines (CMAJ 2011, ccirhken.ca), Caring for Kids New to Canada (kidsnewtocanada.ca, CPS), Interim Federal Health Program (canada.ca) | none listed yet | WelcomeBC, HealthLink BC translated resources |
| Adults with intellectual and developmental disabilities | Community Living BC, health authority Health Services for Community Living and Developmental Disabilities Mental Health Services, Provincial Assessment Centre (bcmhsus.ca), Nidus | Surrey Place Developmental Disabilities Primary Care Program (ddprimarycare.surreyplace.ca: 2018 Canadian consensus guidelines, Health Check, health watch tables), CanFASD | none listed yet | Inclusion BC, DDPCP patient tools |
| Trans and gender-affirming care | Trans Care BC (transcarebc.ca: Primary Care Toolkit, Clinical Handbook, forms), Gender Surgery Program BC (vch.ca), BC Children's Gender Clinic | Sherbourne Health guidelines (rainbowhealthontario.ca), Canadian Paediatric Society; WPATH and Endocrine Society (international) | none listed yet | Trans Care BC |
| Rural and remote | BC Rural Health Network (bcruralhealth.org), RACE, Pathways, RCCbc Real-Time Virtual Support (rccbc.ca/rtvs: RUDi, ROCCi, CHARLiE, MaBAL, VERRa, Quick Reply), BCEHS Patient Transfer Services, Travel Assistance Program (TAP BC), Northern Health Connections, BCCDC (rabies, wildfire smoke), BC DPIC | Indigenous Services Canada Clinical Practice Guidelines for Nurses in Primary Care (OneHealth portal, access by request), Society of Rural Physicians of Canada and Canadian Journal of Rural Medicine (cjrm.srpc.ca), Hope Air | none listed yet | RTVS for Patients, HealthLink BC |
| Pain | Pain BC (painbc.ca), BC Guidelines (chronic pain) | Pain Canada, PEER simplified chronic pain guideline | none listed yet | Pain BC |
| Procedures | BCCNM (scope standards and advanced procedures, consent), BC Medical Quality Initiative NP privileging dictionary (bcmqi.ca), BC Ministry of Health reprocessing best practice, BCCDC (Immunization Manual Appendix B, TB Manual), PHSA LearningHub courses; BC Provincial Nursing Skin and Wound Committee (clwk.ca) and BCcampus Clinical Procedures for Safer Patient Care (opentextbc.ca) once they open | Saskatchewan Polytechnic Advanced Procedural Skills textbook (pressbooks.saskoer.ca, chapter by chapter), Canadian Family Physician minor surgery videos (cfp.ca), CMAJ, SOGC, CPS and TREKK (procedural pain), Tools for Practice, Public Health Ontario (IPAC for clinical office practice); AAFP procedure reviews as the first international source, then Merck Manual Professional "How To" pages and videos, DermNet (skin surgery) and Geeky Medics | none listed yet | HealthLinkBC (procedure and aftercare topics), Caring for Kids (cps.ca) |
| Prescribing | PharmaCare and Special Authority (gov.bc.ca), BCCNM prescribing standards, Therapeutics Initiative (ti.ubc.ca), Provincial Academic Detailing (gov.bc.ca), BCCSU, BCCDC (Immunization Manual, PACE antimicrobial stewardship), FNHA | RxFiles, CPS (pharmacists.ca), Health Canada (Drug Product Database, MedEffect, drug shortages), ISMP Canada, CDA-AMC, Bugs & Drugs, Firstline (Canadian Antibiotic Treatment Guidance), Canadian Immunization Guide and NACI (canada.ca), Choosing Wisely Canada, deprescribing.org, Canadian Deprescribing Network; WHO Guide to Good Prescribing (international) | Thrombosis Canada (Cockcroft-Gault, in µmol/L); MDCalc (PEN-FAST) | PharmaCare information sheets, Ottawa Patient Decision Aids, HealthLinkBC Immunizations (formerly ImmunizeBC), Antibiotic Wise |
| NP practice and scope | BCCNM (bccnm.ca), NNPBC (nnpbc.com), Ministry of Health (PRIME, PharmaNet, MSP), RoadSafetyBC, WorkSafeBC, ICBC (partners.icbc.com, NP report), OIPC BC (oipc.bc.ca), BCCDC reportable diseases, BC Coroners Service and Vital Statistics, RACE, RCCbc RTVS, Compass, BC Drug and Poison Information Centre (dpic.org), BCCSU and Pain BC ECHO communities of practice | Nurse Practitioner Association of Canada (npac-aiipc.org), CNPS (cnps.ca), NP Circle (npcircle.ca) | none listed yet | none listed yet |
| AI tools | BCCNM (Using artificial intelligence in practice), BC Ministry of Health Responsible AI Policy Framework (gov.bc.ca), OIPC BC (AI scribes under PIPA), health authority medical staff AI scribe pages (Northern Health, Island Health, Interior Health), Doctors of BC Doctors Technology Office (physician-focused) | CNPS (cnps.ca), Canada Health Infoway AI Scribe Program, CMPA (physician-focused), Health Canada AI4H principles, CDA-AMC; nursing colleges in other provinces (CRNA, CNO), labelled by province | none listed yet | Health authority AI scribe patient handouts |

## Loading guidelines into AI tools

Heidi Evidence answers from the documents an NP uploads, so NPPR's job is to tell NPs exactly which current BC and Canadian documents to upload and to flag when one is replaced. Its own national coverage is thin: the only Canadian-specific source Heidi names is BMJ Best Practice (CA), a paid partner source.

**Evidence Pack flow (diagram in the doc, described here).** One source list feeds the page, the Evidence Pack and the AI files:

1. Source list (each page's frontmatter: publisher and version, PDF link, date checked) feeds the site build (Evidence Pack and llms.txt build scripts).
2. The build produces three outputs: the condition page (what the clinician reads at the bedside); llms.txt and Markdown copies (clean text for any AI assistant); and the Evidence Pack (manifest, CSV, links to publisher PDFs, superseded list, changelog and RSS feed).
3. From the Evidence Pack, the NP downloads the PDFs from the publisher sites, named by publisher and version.
4. The NP adds them to Heidi My Library, one collection per topic group, with superseded files removed.
5. Heidi gives an answer with citations; the NP checks each citation against the current version.

The NP only handles the Evidence Pack. The page and the AI text files update themselves from the same source list.

**What Heidi Evidence supports today** (from Heidi's help pages):

- **My Library.** NPs upload guidelines, protocols or reference PDFs, which become sources Evidence can search. Documents are grouped into collections, and each search can be limited to chosen collections.
- **Contextual notes.** A specific guideline can be attached to a single consult.
- **Practice plan controls.** Admins can share collections across the team and set a source to "Always search", which members cannot turn off.
- **Limits.** Uploads and collections are part of the paid per-user Evidence product. On iOS, Library filtering is not available yet and Evidence takes no attachments.
- **Citations.** Key statements link to the passage they came from, and a References list shows every source used.

**What NPPR adds: an Evidence Pack for each condition.** The pack is generated from the page's sheet and the sources registry and contains:

1. A manifest table listing each document's title, publisher, jurisdiction, kind, version, date checked and direct PDF link. The same table is available as a downloadable CSV.
2. Download links that point to each publisher's own copy. NPPR does not re-host third-party PDFs for now, so every download comes from the publisher's current copy.
3. A Superseded list, so an NP knows which older file to delete from their library.
4. A short changelog with the date of each change, also published as an RSS feed so NPs can follow updates.

**Suggested My Library collections,** each one built from a group of packs: BC Guidelines core (or the full ZIP), Chronic disease, Infections and antimicrobials (with the AMMI Canada guidance), Pediatrics and perinatal, Mental health and substance use, and Prescribing.

**For other AI tools.** A post-build script (modelled on the [mkdocs-llmstxt](https://github.com/pawamoy/mkdocs-llmstxt) plugin) publishes `/llms.txt`, a clean Markdown copy of each page, and an `llms-full.txt` of the whole site. That lets an NP paste or point any assistant at NPPR's index without scraping HTML.

**Safe use, stated on every pack:**

- **Name files with the publisher, title and version,** for example `BC-GPAC_Hypertension-AppA_<year>.pdf`, so current and superseded copies are easy to tell apart.
- **Check the citation, not just the library.** A document being in the library does not prove that a particular answer used it.
- **Use Heidi's Canadian region setting.** Northern Health's setup guide says the Canadian version must be used for data to stay in Canada.

## Governance

An index is only as trustworthy as its dates. Each rule below can be shown on the page or enforced by the build, so NPs and AI tools can see how current each source is.

| Area | Standard |
| --- | --- |
| Source order | BC (GPAC, BCCDC, PharmaCare, BCCNM), then national bodies (Canadian Task Force on Preventive Health Care, specialty societies, AMMI Canada), then Canadian evidence summaries (PEER), then international guidance only where no Canadian source exists, labelled as such |
| Review cycle | Every clinical page is reviewed within 12 months, and sooner when a listed source publishes a new version. `review-due` drives an "overdue" banner on the page |
| Publishing workflow | Clinical pages go draft, then review, then published. Each change goes through a GitHub pull request with one reviewer other than the author |
| Shown on each page | Last reviewed, review due, and git last-updated date (turn on the git-revision-date plugin already in requirements.txt) |
| Link health | A weekly GitHub Action checks every external link and opens an issue for each broken or redirected link |
| Licensing | NPPR's own text under an open licence such as CC BY 4.0. Third-party documents are linked to the publisher's own copy and not hosted on NPPR |
| Disclaimer | Keep the home page disclaimer and repeat a one-line version on every Evidence Pack: AI answers must be checked against the cited source |
| Search | Search is the main feature of an index site: every page has aliases for its abbreviations, drug names and plain words, every site or page change passes `scripts/search-check.js` before it ships, and keeps what the search reads (frontmatter, headings, sheet columns) accurate, with the search code updated in the same change (Page standard, Search and Keeping the search structure) |
| Build stability | Pin `mkdocs<2` in requirements.txt. Material's maintainers say MkDocs 2.0 removes the plugin and theme-override systems this site relies on |

## Roadmap

Build in four phases, each finished before the next starts: first the foundation, then coverage, then the AI layer, then community. No dates are set yet.

Each phase opens only when its gate is met (diagram in the doc, described here):

| Phase | Work | Gate to the next phase |
| --- | --- | --- |
| 1 Foundation | Frontmatter schema · New section folders · Review dates on pages · Link checks, pin MkDocs | 8 pages migrated |
| 2 Coverage | 20 priority conditions · Populations section · Prescribing section · Practice section | 20 pages published |
| 3 AI layer | Evidence Pack build script · Manifest CSV and RSS · llms.txt build script · Heidi how-to guide | Packs tested in Heidi |
| 4 Community | Contributor guide · Reviewer roster · NP student projects · Yearly review sweep | — |

**Priority conditions for phase 2.** These are high-volume primary care topics with BC or national guidance. The ticked items already have a page; tick the rest as their pages are published:

- [x] Hypertension
- [x] Type 2 diabetes
- [x] Chronic kidney disease (Renal and Genitourinary)
- [x] Acute kidney injury (Renal and Genitourinary)
- [x] Cardiovascular risk and lipids
- [x] Heart failure
- [x] Atrial fibrillation and anticoagulation
- [x] Asthma
- [x] COPD
- [x] Depression and anxiety (Mental Health and Substance Use)
- [x] Opioid use disorder (Mental Health and Substance Use)
- [x] Chronic pain (Musculoskeletal)
- [x] Urinary tract infection
- [x] Respiratory tract infections (Infectious Disease)
- [x] Thyroid disease
- [x] Osteoporosis (Endocrine and Metabolic)
- [x] Dementia and frailty (Neurology)
- [x] Prenatal care (build as a section of Populations > Pregnancy and Perinatal, not a condition page)
- [x] Well-child care (Rourke) (build as a section of Populations > Pediatrics, not a condition page)
- [x] Contraception and STI care

**Build order.** From the [Conditions section plan](https://claude.ai/artifact/5UM4RnW9PTP8De8FtSLmQm), agreed by Joe on 2026-10-27. Build in waves, taking the first unticked item each time: wave 1 is the unticked priority conditions above in this order (depression and anxiety, respiratory tract infections, opioid use disorder, osteoporosis, chronic pain, dementia and frailty, chronic kidney disease, acute kidney injury), then the wave 1 conditions below; waves 2 and 3 follow top to bottom. The folder for each page is in brackets. Urgent care conditions also carry the `urgent-care` tag, and their decision rules go on Assessments > Clinical decision rules.

**Next conditions.** Added after the phase 2 list, as Joe asks for them, in build order:

- [x] Psoriasis
- Wave 1 (rebuild): these pages, and the CKD and AKI pages above, were older pages removed on 2026-10-29 to be rebuilt to the current standard. The research notes are in the [wave 0 plan](https://claude.ai/artifact/NEYRhd487FAhC9ZS6kGUcV). When a page is rebuilt at its old path, remove its redirect from `mkdocs.yml` in nppr-website-config.
    - [x] Low back pain (Musculoskeletal)
    - [x] Calcium disorders (Endocrine and Metabolic, Electrolyte Imbalances)
    - [x] Potassium disorders (Endocrine and Metabolic, Electrolyte Imbalances)
    - [x] Sodium disorders (Endocrine and Metabolic, Electrolyte Imbalances)
- Wave 1 (urgent care):
    - [x] Chest pain (Cardiovascular)
    - [x] Sprains and minor fractures (Musculoskeletal)
- Wave 2:
    - [x] Alcohol use disorder (Mental Health and Substance Use)
    - [x] Tobacco use disorder (Mental Health and Substance Use)
    - [x] Lacerations and minor wounds (Dermatology; urgent care)
    - [x] Venous thromboembolism (Hematology and Oncology)
    - [x] Obesity (Endocrine and Metabolic)
    - [x] Anemia (Hematology and Oncology). Joe removed the 2026-11-02 "Anemia and Iron" draft from wave 15: it covered iron deficiency anemia only, not an accurate approach to anemias. Built 2026-11-09 (wave 22) as Iron Deficiency Anemia, titled and scoped to that condition only, at Joe's ask.
    - [x] Burns (Dermatology; urgent care)
    - [x] GERD and H. pylori (Gastrointestinal and Liver): built as "Dyspepsia, GERD and H. pylori"
    - [x] Migraine and headache (Neurology): built as "Headache and Migraine"
    - [x] Osteoarthritis (Musculoskeletal)
    - [x] Insomnia (Mental Health and Substance Use)
- Wave 3:
    - [x] Irritable bowel syndrome (Gastrointestinal and Liver)
    - [x] Abnormal liver tests and MASLD (Gastrointestinal and Liver)
    - [x] Stroke and TIA (Neurology)
    - [x] Menopause (Sexual and Reproductive Health)
    - [x] Obstructive sleep apnea (Respiratory)
    - [x] Cellulitis and skin infections (Infectious Disease; sweep DermNet too)
    - [x] Herpes zoster (Infectious Disease): built as "Herpes Zoster (Shingles)"
    - [x] Acute otitis media and otitis externa (Eyes, Ears, Nose and Throat): short address /conditions/otitis/
    - [x] Red eye (Eyes, Ears, Nose and Throat)
    - [x] Palliative care (build as a Populations page, listed in the Conditions index, not a condition page)
    - [x] Gout (Musculoskeletal)
    - [x] Atopic dermatitis and acne (Dermatology; sweep DermNet too): built as two pages, "Atopic Dermatitis (Eczema)" and "Acne"
    - [x] Suspected cancer in primary care (breast, lung, prostate, endometrial and ovarian BC Guidelines) (Hematology and Oncology): built as "Suspected Cancer in Primary Care"
    - [x] Eating disorders (Mental Health and Substance Use)
- Later:
    - [x] Allergic rhinitis and anaphylaxis (Eyes, Ears, Nose and Throat; urgent care). Built 2026-11-09 (wave 22) as two pages: Allergic Rhinitis and Anaphylaxis.
    - [x] Post COVID-19 condition (Infectious Disease). Built 2026-11-09 (wave 22) as Post COVID-19 Condition (Long COVID).
    - [x] Abnormal uterine bleeding (Sexual and Reproductive Health). Built 2026-12-01.

## Section page lists

Agreed by Joe on 2026-10-26 from the [NPPR.ca master plan](https://claude.ai/artifact/8pVpBPZ5hLjistCczBVaow). Read this before planning or building a page in any tab. The detailed section plans are [Practice](https://claude.ai/artifact/Fsisf7tmgnWJ9xwcKp2bHc), [Prescribing](https://claude.ai/artifact/GJeAP8SPPZrsk4G8ihftgU) and [Assessments](https://claude.ai/artifact/1XYYoWApRRZt5SydEACouE); their own open decisions still need Joe's answers before those pages are built.

**Purpose.** NPPR.ca gives primary care and urgent care NPs point-of-care access to high-yield BC and Canadian sources for each step of an appointment, so they can double-check AI diagnostic tools as the human in the loop. Pages lead with the one or two sources an NP would open mid-visit; completeness comes after.

| Step of the visit | Tab | What the NP checks against the AI's output |
| --- | --- | --- |
| Presenting complaint and differential | 1 Approaches | Has the differential missed something an "approach to" source lists? |
| History, exam and tests | 2 Assessments | Is the decision rule, score or test the right one, applied as published? Is the bedside scan (POCUS) within my training and scope? |
| Diagnosis and management | 3 Conditions | Does the plan match the current BC or Canadian guideline and its year? |
| Who the patient is | 4 Populations | Does anything change for this patient group? |
| Treatment: something you do | 5 Procedures | Is the procedure within my scope, privileges and training, and are the steps and aftercare the published ones? |
| Treatment: something you prescribe | 6 Prescribing | Is the drug appropriate, covered, and checked against an independent reference? |
| Referral, forms, documentation | 7 Practice | Is it within NP scope, and what must be reported, filed or referred? |
| Using AI tools | 8 Tools | Is the AI tool used safely and working from the current documents? |
| Background reading | 9 Resources | Where to look when the topic isn't on NPPR yet |

**Pages by tab.** *(new)* marks a page not built yet; the number is its build wave within the tab.

- **1 Approaches** ([plan](https://claude.ai/artifact/4ryGRHfoVhvEURcuPSk1E9), decisions settled 2026-10-27; every page's list is a list sheet beside the page since 2026-10-29, see Page standard): AAFP, McGill, UCalgary Black Books, PedsCases, Alberta Primary Care Pathways (built); Pathways BC Enhanced Care Pathways, all 53 in Pathways category 1 (built 2026-10-29 from Joe's Pathways index); Centre for Effective Practice clinical tools, all clinical tools with an Ontario label (built 2026-10-29: 36 of 41 tools, linked to each tool's CEP page because the tools open behind a reCAPTCHA); Canadian Family Physician "Approach to", "Management of" and "Diagnosis and management" articles, clinical topics, 2010 onward (built 2026-10-29: 114 articles; the last two added at Joe's request); AAFP "Management of" and "Diagnosis and Management" feature reviews added to the AAFP page (2026-10-29, 89 free articles, incl. obesity 2016 with its members-only 2024 update; 182 in all); Presentations A to Z (under Home since 2026-11-03), generated at build time from the Approaches pages' lists (built 2026-10-29 by scripts/presentations.py in nppr-website-config, complaints in scripts/presentations.yml); TREKK pediatric emergency topics (built 2026-11-08 in wave 18: 40 clinical topics, each with its Bottom Line Recommendations, algorithm, medication table and evidence repository; video-only and parent-only topics left out); CMAJ "Five things to know about" articles, clinical topics with year (built 2026-11-08 in wave 18: 481 articles from 2010 onward, listed from PubMed Central because cmaj.ca blocks the build network; four non-clinical practice topics and one French translation left out). Presentations A to Z should use the MCC Examination Objectives for its complaint headings; mcc.ca is blocked in cloud sessions, so the first version uses its own list of 68 complaints until mcc.ca can be reached. Condition pages link their matching Approaches items as the daily routine touches them.
- **2 Assessments:** Lab and imaging *(new, 1, published 2026-10-27)*; Preventive care and cancer screening *(new, 2)*; Physical exam by system, including heart and lung sounds *(new, 3, built 2026-10-30; the two auscultation pages folded in at Joe's ask the same day; head-to-toe sections with Stanford Medicine 25 first among international sources added 2026-10-31; since 2026-11-16 a folder index, with Skin Exam, Musculoskeletal Exam and a new Abdominal Exam page beside it on the NPPR - Exam System template ([plan](https://claude.ai/artifact/ULf8Y8ikpxTsovq4GaywcZ), its recommended answers taken on Joe's "start the next wave"): a system gets its own page at about 15 links, exam-step headings follow IPPA (one heading per joint on Musculoskeletal, since each joint source covers every step), each page has a Children section, and no Red Flags section, since exam pages stay exam technique only (Joe, 2026-11-01); Cardiovascular and Respiratory split next once a sweep brings each to about 15 links)*; Clinical decision rules *(new, 4, built 2026-10-30)*; Screening questionnaires and scales *(new, 5, built 2026-10-30 with a dermatology deep dive in Physical exam's Skin section, at Joe's ask)* (order changed by Joe 2026-10-29); POCUS: Scope and training, Protocols and references *(new, 6, built in stage E; moved from Tools 2026-10-27, placeholder at assessments/pocus)*; Assessment Resources retired 2026-10-30 (its rows moved to Physical exam and Clinical decision rules; CDAI, PHQ-9, GAD-7 and MoCA stay on their condition pages, Rourke on Pediatrics, PedsCases on Approaches). Added 2026-10-27 from the [resource gap audit](https://claude.ai/artifact/XoVNcRWTM1yEeBH6mz7MWr): Lab and imaging gets the BCCDC eLab Handbook, an ECG heading (LITFL ECG Library) and Radiopaedia; Clinical decision rules adds the Canadian Syncope Risk Score, Ottawa SAH Rule, Canadian TIA Score and TheNNT; Screening adds C-SSRS, STOP-Bang and HEADSSS; Preventive care leads with the BC Lifetime Prevention Schedule, then the Task Force, CPS Greig Health Record and CFPC Preventive Care Checklist; Physical exam adds Geeky Medics.
- **3 Conditions:** the Roadmap checklists above are the to-do list, in the build order given there. Every condition page's sections live in a list sheet beside the page since 2026-10-29 (Page standard, List sheets). The older CKD, AKI, low back pain, calcium, potassium and sodium disorders pages were removed on 2026-10-29 and are rebuilt in wave 1 instead of updated in place. Infection pages link Firstline's Canadian Antibiotic Treatment Guidance (UTI first), and urgent care pages link RCCbc RTVS beside RACE.
- **4 Populations** ([plan](https://claude.ai/artifact/Smz8FYnzW34EFU3K96MKTV), decisions settled 2026-10-27; one PR per wave)**:** Pediatrics (fold in the Canadian Paediatric Society and Rourke stubs; add well-child care and an adolescents section, 1; pediatric acute care pages for croup and bronchiolitis, fever and gastroenteritis from Child Health BC, TREKK and CPS, wave set in the Populations plan); Pregnancy and Perinatal (add prenatal care and medication in pregnancy and lactation, 1); Older adults *(new, 2, built 2026-11-01)*; Women's Health (rebuild, 2, built 2026-11-01, with gynecology guidelines, abortion care and intimate partner violence until those topics get condition pages); Trans Care (rebuild, with gender-affirming hormone sources, 2, built 2026-11-01); Rural and remote (rebuild BC Rural Health, 3, built 2026-11-02); Indigenous Health (review, 3, moved into a list sheet 2026-11-02); Newcomers and refugees *(new, 3, built 2026-11-02)*; Adults with intellectual and developmental disabilities *(new, 3, built 2026-11-02)*.
- **5 Procedures** ([outline](https://claude.ai/artifact/6U9pYUmPmSA19Z9T1Jcaah), Joe's "Go" 2026-11-11)**:** Scope, Training and Privileging (moved from Practice, with a For NP Students section); Before Any Procedure (consent, infection control and reprocessing, local anesthesia and nerve blocks, pain and distress in children, and the whole textbooks and video libraries); Skin and Nail Procedures; Wounds and Foreign Bodies; Joint Injections, Splints and Reductions; Ear, Nose and Eye Procedures; Sexual and Reproductive Health Procedures; Injections, Lines and Tests *(wave P1, built 2026-11-11 by splitting Practice's Procedures: How-To Guides and Videos, no new sources)*. Wave P2 *(when Joe asks)* adds sources: the BC Provincial Nursing Skin and Wound Committee (clwk.ca), Canadian Family Physician's minor surgery videos, BCcampus Clinical Procedures for Safer Patient Care, Geeky Medics, an Ontario sweep, and the BC MQI dictionary's procedures with no how-to yet. Nails are paired with skin and joint injections with splints until either list outgrows its page. POCUS stays in Assessments and laceration repair on its condition page. Since 2026-11-16 (Joe) no Procedures page has a Key Sources section: each source sits in the section for its procedure, and each Saskatchewan Polytechnic chapter is its own registry row.
- **6 Prescribing:** Rational prescribing, Drug coverage (PharmaCare and Special Authority), Drug references *(new, 1)*; Antimicrobials, Immunization *(new, 2; replace the Bugs & Drugs and BC Immunization Manual pages)*; Opioids, controlled drugs and substance use prescribing, Deprescribing *(new, 3, built 2026-11-01)*.
- **7 Practice** ([plan](https://claude.ai/artifact/Fsisf7tmgnWJ9xwcKp2bHc), decisions settled 2026-10-27; one PR per wave, wave 1 waits for Joe's go-ahead)**:** Scope of practice and standards, Prescribing authority *(new, 1)*; Registration and licensure, Practice models and compensation, Documentation privacy and records, Starting NP practice in BC, Community of practice (NP Circle, NNPBC NP-PIP Community of Practice, BC ECHO series) *(new, 2)*; Consultation referral and advice, Forms and duty to report *(new, 3, built 2026-11-01)*. Associations page removed for now (Joe, 2026-10-29); don't rebuild it unless Joe asks. Members-only sources are linked with an access label.
- **8 Tools** ([plan](https://claude.ai/artifact/2XqfqicaaAKEQUksHFCVtX), decisions settled 2026-10-27)**:** AI tools and what is loaded into them (POCUS moved to Assessments, 2026-10-27). AI Tools: Checking AI output, Safe use and accountability, AI scribes consent and privacy, AI tools NPs use (only tools approved by a BC health authority or funded by Infoway, with data residency and no rankings) *(new, 1, with step 3.3 llms.txt)*; Templates (peer-written charting templates and AI templates, a community project in the nppr-templates repository; a template is listed only when it is structure only, cites its sources, names its author and has one NP reviewer's approval); Evidence Packs (phase 3, steps 3.1, 3.2 and 3.4, 2).
- **9 Resources** ([plan](https://claude.ai/artifact/ACLq44znFt6SHSx3t176aX), decisions settled 2026-10-27)**:** a landing page with a "not on NPPR yet" search order (BC Guidelines, Canadian Task Force, specialty-society library, PEER and Tools for Practice, TRIP) and Guideline directories (with specialty-society guideline libraries; NICE and USPSTF labelled; Guideline Central and the Alberta Medical Association page dropped) and Evidence summaries and journals *(1, stage B; built 2026-10-30)*; Libraries and databases (with UpToDate, DynaMed and BMJ Best Practice, labelled subscription with free routes; replaces Library Guides, whose addresses redirect to it) and CPD and learning *(new, 2, stage D; built 2026-11-08 in build wave 17)*. Flatten the section's `Guidelines/` folder with redirects (done 2026-10-30). Clinical Tools moves to Assessments: Clinical decision rules.
- **About:** has About NPPR, Contact, Disclaimer, Licence and Privacy, Install as an App and Submit a Link (since 2026-10-27), and Team (step 4.2, 2026-11-02: Editors, Reviewers and Contributors as cards, with the reviewer roster; [plan](https://claude.ai/artifact/3of6AuyLefVjgBoxJw3dVo)). How NPPR Is Kept Current added in build wave 17 (2026-11-08). Still to add: a Contribute page (step 4.1).

**Topic ownership.** A topic has one home page that holds its links; other tabs link to that page. A diagnosis goes in Conditions, a tool or test in Assessments, how to do a hands-on procedure in Procedures, a drug or its coverage in Prescribing, a rule or form in Practice, a patient group in Populations, and an AI tool and what is loaded into it in Tools. Point-of-care ultrasound is an assessment, so it lives in Assessments. Specific cases:

| Topic | Home | Linked from |
| --- | --- | --- |
| BCCNM prescribing rules, controlled drugs, PharmaNet, PRIME | Practice: Prescribing authority | Every Prescribing page |
| PharmaCare, Special Authority, Limited Coverage programs | Prescribing: Drug coverage | Practice Forms; Indigenous Health (Plan W) |
| Drug-specific coverage criteria | The condition page's Prescribing section | — |
| Clinical OUD and AUD treatment | Conditions pages | Prescribing: Opioids and substance use |
| Antibiotic choice for an infection | The condition page | Prescribing: Antimicrobials (general references) |
| Deprescribing; immunization | Prescribing | Older adults; Pediatrics, Pregnancy, Preventive care |
| Drug-dosing calculators (CrCl, MME, PEN-FAST) | Prescribing | Assessments: Lab and imaging |
| Risk scores and calculators (eGFR, FIB-4, CHA2DS2-VASc) | Assessments, with "Used on:" links | Condition pages keep their own tools box |
| Preventive care and cancer screening; developmental screening | Assessments | Population pages, instead of their own screening lists |
| Prenatal care; well-child care | Populations pages | Conditions index |
| Pediatric versions of conditions (asthma, UTI, croup, bronchiolitis) | Populations: Pediatrics | Conditions index, under their system, marked (pediatric) |
| Menopause; frailty and dementia | Conditions | Women's Health; Older adults |
| Gender-affirming hormone therapy | Populations: Trans Care | Prescribing |
| Medication in pregnancy and lactation | Populations: Pregnancy and Perinatal | Prescribing |
| Driver fitness, WorkSafeBC and other reporting forms (no lab or imaging requisitions: sites supply their own, Joe 2026-10-27) | Practice: Forms | Assessments |
| RACE, Pathways, advice lines | Practice: Consultation, referral and advice | Condition pages' Advice and referral; Rural and remote |
| Documentation standards | Practice: Documentation | Tools: Templates |
| Safe use of AI tools, privacy, data residency | Tools: AI Tools | Practice: Documentation |
| How to do a procedure (steps, videos, aftercare handouts) | The Procedures page for its group | The condition page that calls for it, one line |
| When a procedure is indicated; laceration repair, closure choice and tetanus | The condition page (Conditions: Lacerations and Minor Wounds) | Procedures: Wounds and Foreign Bodies |
| Which procedures NPs may do, privileging, courses and workshops | Procedures: Scope, Training and Privileging | Practice: Scope of practice and standards; Resources: CPD and learning; every Procedures page's intro |
| Consent, infection control and reprocessing, local anesthesia, procedural pain in children | Procedures: Before Any Procedure | Every Procedures page's intro |
| Vaccine schedules and products | Prescribing: Immunization | Procedures: Injections, Lines and Tests (injection technique only) |
| Point-of-care ultrasound (scope, training, protocols) | Assessments: POCUS | Assessments: Physical exam by system; Tools index (one line) |
| Pathways BC Enhanced Care Pathways, Alberta Pathway Hub, Centre for Effective Practice tools | Approaches | Resources: Guideline directories (one line) |
| Specialty-society guideline libraries | Resources: Guideline directories | none (Practice: Associations removed 2026-10-29) |
| Therapeutics Initiative and Therapeutics Letter | Prescribing: Drug references | Resources: Evidence summaries (one line) |
| PEER, Tools for Practice, Choosing Wisely Canada | Resources: Evidence summaries | Condition pages cite single articles |
| "Approach to" articles | Approaches | Condition pages |

**Access labels.** Link members-only and subscription sources with a label so an NP knows before clicking: *members only* (NNPBC NP Portal, CNPS member pages), *login* (the Pathways BC directory; its Enhanced Care Pathway documents at pathwaysbc.ca/ci/<id> open without one and need no label), *subscription* (RxFiles app, CPS, Lexicomp, UpToDate, BMJ Best Practice; note when a health authority library gives free access). Label sources written for physicians *physician-focused* (for example Doctors of BC scribe resources, CAEP POCUS statements).

**Site platform** (decided 2026-10-27, Joe approved the [platform audit](https://claude.ai/artifact/EHYwiCpiTExS75Rubcfmog)). nppr.ca stays a static site on MkDocs Material, hosted on Cloudflare, with every change a draft PR; it does not move to WordPress.

- Write new generated features (Evidence Packs, Presentations A to Z, the calculators index, llms.txt) as stand-alone build scripts that read the frontmatter before or after the build, not as MkDocs hooks or plugins, so they carry over to Zensical unchanged.
- Search is NPPR's own (Joe, 2026-10-29): scripts/search_data.py writes assets/search.json and site_assets/nppr-search.js searches it, with no generator search plugin. Build new search features on these, not on a generator's search, so they carry over to Zensical unchanged. Searches that find nothing, or only some of their words, go to the missed-search log: `functions/api/missed-search.js` (a Cloudflare Pages Function) writes the words, date, search box and filters to the D1 database `nppr-search-log`, bound to the `nppr` Pages project as `DB`, with no IP address or other reader details. Check its most common searches each month in the D1 console, then add aliases, synonym groups or pages for them and add them to the checks file. The privacy page says what the log keeps. Later stages (search plan, 2026-10-29): a search box on the home page, offline search, then a decision on AI search.
- Search quality comes first (Joe, 2026-10-29). A platform change that touches the layout, partials, hooks, scripts or site assets runs `scripts/search-check.js` against a test build before its PR, as content changes do (Page standard, Search).
- List sheets (Joe, 2026-10-29): Approaches lists and condition page sections are CSV files beside each page, written in at build time by scripts/lists.py in nppr-website-config; every sheet row is also a record in the site's search file, assets/search.json (format: Page standard, List sheets). A stand-alone script with a thin MkDocs adapter, like Presentations A to Z, so it carries over to another generator. Condition pages moved over on 2026-10-29 at Joe's request. Every other page type follows (Joe, 2026-10-29): new pages are built from sheets, and the published Assessments, Prescribing and Practice pages are converted in their own wave.
- Re-check Zensical at its 1.0 release, or by February 2027 at the latest; Astro Starlight is the fallback if it stalls.
- A way to contribute without GitHub (a Tally form that Claude turns into a PR, or a git-based web editor such as Sveltia CMS) waits for Phase 4.
- Platform PRs by stage, in nppr-website-config: **B** a preview link for each content PR, draft-status and access badges, a build warning for incomplete source entries, llms.txt (step 3.3); **C** calculators index and "Used on:" links (one script, after Clinical decision rules), a service worker for offline use; **D** Presentations A to Z with Approaches wave 2, branch rule and PR template (4.1), reviewer roster check (4.2), monthly review-due issues as a scheduled GitHub Action; **E** Evidence Packs (3.1, 3.2).
- Reader features added 2026-11-17 (Joe's pick from the [MkDocs features plan](https://claude.ai/artifact/1yR3EbAMsgCATfCp7gkvVs), all in nppr-website-config): the site opens light or dark to match the device until the reader picks one; the installed app has shortcuts to Search, Conditions, Procedures and Prescribing; a printed page shows each outside link's address; a page with three to ten sections carries jump chips in a sticky bar on phones and small tablets, not on wider screens where On This Page shows (extra.js `jumpChips`; "Tools" for Assessment Tools and Calculators, "Referral" for Advice and Referral, "Algorithms" for Algorithms and Pathways), so a new section name that is long gets its short name there; and Home > What's New (`docs/What's New.md`, filled by scripts/whats_new.py, with /feed.xml) lists pages added (first commit) and pages reviewed (`last-reviewed`), so format-only changes never show: set `last-reviewed` only when a page's sources were opened. Published pages with a review date carry MedicalWebPage structured data (last reviewed, reviewers on the Team page). Per-page social cards wait for the Zensical re-check; section colour accents and an expand-all button wait for Joe's ask.

**Build order across tabs.** No more than two section PRs open at once, on top of the daily routine's limit of two condition pages awaiting review. Conditions continue through the routine throughout.

1. Stage A: settle each section plan's open decisions; add a Prescribing template to the templates. *(Prescribing template added 2026-10-27.)*
2. Stage B: Practice wave 1 · Prescribing wave 1 · Assessments wave 1 · Populations wave 1 · Resources wave 1 · Tools wave 1 (AI Tools and step 3.3 llms.txt). Then run step 2.4 on Populations and Resources.
3. Stage C: Prescribing wave 2 · Practice wave 2 · Assessments waves 2 and 3 · Populations wave 2 · Approaches wave 1.
4. Stage D: Prescribing wave 3 · Practice wave 3 · Assessments waves 4 and 5 · Populations wave 3 · Resources wave 2 · Approaches waves 2 and 3 · About pages. This completes the phase 2 gate.
5. Stage E: Assessments POCUS (wave 6), then Tools wave 2: phase 3 (Evidence Packs, steps 3.1, 3.2 and 3.4).

**Next waves** (from the [build waves audit](https://claude.ai/artifact/JjicgFNy2PymAqHjZzZBCK), agreed by Joe on 2026-10-29). Stage B was left unfinished while later waves went ahead, so build in this order: 1 tidy search (older pages get full frontmatter so they carry badges and filters; near-empty stubs whose topic has no other use carry `search: {exclude: true}` until rebuilt; stubs that are the only page on their topic stay searchable); 2 Conditions wave 1, starting with depression and anxiety, respiratory tract infections and chronic kidney disease; 3 Populations wave 1, built from sheets; 4 Tools wave 1, AI Tools with llms.txt (step 3.3; Joe kept it in on 2026-10-29); 5 Resources wave 1 (built 2026-10-30); 6 list sheets for the published Assessments, Prescribing and Practice pages (built 2026-10-30); 7 the rest of Conditions wave 1, in three batches (first batch, opioid use disorder, osteoporosis and chronic pain, second batch, dementia and frailty, acute kidney injury and low back pain, and third batch, calcium, potassium and sodium disorders, chest pain, and sprains and minor fractures, built 2026-10-30); 8 Assessments waves 3 and 4; 9 Practice and Prescribing wave 3 (built 2026-11-01); 10 Populations wave 2 (built 2026-11-01); 11 Populations wave 3 (built 2026-11-02). The daily "Add a condition" routine stays off, so condition pages are built on request. Once the missed-search log has data, its top missed searches set the order of Conditions waves 2 and 3.

**Next waves from wave 12** (from the [master plan update](https://claude.ai/artifact/8pVpBPZ5hLjistCczBVaow) of 2026-11-02, order agreed by Joe on 2026-11-02). Build each wave when Joe says start, as one draft PR pair:

12. Clean-up and gate check: clear the page-check warnings and move each clean rule out of `WARN_ONLY` in scripts/check_pages.py; fix the Alberta menopause pathway years on the Approaches sheet; run the Phase 2 gate check and step 2.5; read the missed-search log's top searches (built 2026-11-02; every page passes the page checks, and frontmatter, sources and source-order are errors now; the missed-search log still needs the Cloudflare connector).
13. Population and symptom tags (step 2.3) and a Tags page. Waits on Joe's OK on the tag list in the master plan. (Built 2026-11-02: tag list approved by Joe; tags on every condition and population page, listed in FRONTMATTER.md; Conditions > Browse by Tag; Presentations A to Z back on the site; both published on Joe's "publish" 2026-11-02, and moved under Home at Joe's ask on 2026-11-03. Joe asked that both pages stay out of search, so they carry `search: {exclude: true}`, which also keeps them out of llms.txt and web search engines.)
14. Urgent care batch: lacerations and minor wounds, burns (Dermatology); croup and bronchiolitis, fever in young children, gastroenteritis and dehydration (Populations > Pediatrics). (Built 2026-11-02: six pages, with croup and bronchiolitis as separate pages so each keeps 1 to 3 Key Sources; the pediatric pages are listed on the Respiratory and Infectious Disease indexes, and their decision rules on Clinical Decision Rules.)
15. Conditions wave 2, batch B: alcohol use disorder, tobacco use disorder, venous thromboembolism, anemia and iron. The Opioids page then drops its interim Alcohol and Tobacco sections. (Built 2026-11-02: three pages; Venous Thromboembolism (VTE) opens the Hematology and Oncology section; Anemia and Iron was removed at Joe's ask, see the checklist; and the Opioids page keeps one-line pointers in place of its Alcohol and Tobacco sections.)
16. Conditions wave 2, batch C: GERD and H. pylori, migraine and headache, osteoarthritis, insomnia. (Built 2026-11-03: four pages; Dyspepsia, GERD and H. pylori opens the Gastrointestinal and Liver section; the headache page covers the approach to headache as well as migraine; none of the four has a BC Guideline, so each leads with the closest BC source.)
17. Stage D wrap-up: Resources wave 2 (Libraries and databases, CPD and learning; retire the Clinical Tools and BC Library Guides stubs) and About: How NPPR is kept current. *(Built 2026-11-08 as draft PRs.)*
18. Approaches wave 3: TREKK and CMAJ "Five things to know about", only when Joe asks. *(Built 2026-11-08 as draft PRs, started by Joe alongside wave 17.)*
19 to 21. Conditions wave 3 in three batches, ordered by the missed-search log.
22. Conditions wave 4: the last checklist conditions (allergic rhinitis, anaphylaxis, post COVID-19 condition) and Iron Deficiency Anemia, at Joe's pick on 2026-11-09. *(Built 2026-11-09 as draft PRs.)*

**Next waves after ON-3 and ON-4** (from the [master plan update](https://claude.ai/artifact/8pVpBPZ5hLjistCczBVaow) of 2026-11-05, agreed by Joe on 2026-11-05). Waves 12 to 16 are built; the province switch and Ontario waves ON-1 and ON-2 shipped on 2026-11-05. From here, in this order, each when Joe says start:

1. ON-3: Ontario rows on the remaining condition and population pages (being built in the province switcher thread).
2. ON-4: the Ontario quality standards and CAMH Psychiatry in Primary Care as Approaches pages, and the Ontario library guides.
3. Province switch wrap-up (done 2026-11-06): the steps of the [switcher audit](https://claude.ai/artifact/LDzWau8pDLQ9C4YJujgzNV) not done in ON-3 or ON-4 (page-level `region` for Pathways BC and the Ontario quality standards, Starting NP Practice and Library Guides renamed; Ontario synonym groups; filter-box counts; llms.txt region labels; a province field on the Tally forms; template sample rows; two page-check rules; the nppr-conditions skill).
4. Page-by-page compliance audit ([plan](https://claude.ai/artifact/UGWGSG2zwAHtXarfPGpkrh), every decision agreed by Joe on 2026-11-05), nine PRs: batch 0 (done 2026-11-06) added the missing rules to scripts/check_pages.py as warnings (region-order, intro-in-page, section-order, key-sources, superseded, duplicate, pdf-alone, year, rxfiles, aafp-first, jurisdiction, bc-wording, md-links, search, index-list, registry-checked; `--audit DIR` writes the per-page scorecard, first run 719 warnings on 128 pages, 35 clean, in /mnt/project-files/page-audit/); then fixes by section (Practice and Prescribing; Assessments, AI Tools and Resources; Conditions in three batches; Populations; Approaches; section indexes, About and Home with step 2.5). It covers all 126 pages, opens every Key Sources link, and opens every link on the 25 pages last reviewed before 2026-10-29; a full Source map sweep stays step 2.4, when Joe asks. It moves the intro line into the sheet on the 48 older pages that still have it in the Markdown. A format-only fix leaves `status` and `last-reviewed` alone; a page whose sources were opened gets `last-reviewed` set to today and stays published. Each new rule moves out of `WARN_ONLY` once every page passes it. Done 2026-11-06 (batches 0 to 8): every audit rule, page-body and source are errors; registry-checked stays a warning for the 23 registry rows on sites that block the build network (blackbook.ucalgary.ca, cfp.ca, firstline.org), listed in UNOPENED-SOURCES.csv for a hand check.
5. Wave 17, the stage D wrap-up above, after the audit's Resources batch.
6. Wave 18, Approaches wave 3, only when Joe asks.
7. Waves 19 to 21, Conditions wave 3, ordered by the missed-search log.

From wave 17 on, every new page is swept for Ontario sources as it is built, from the [Ontario source map](https://claude.ai/artifact/BTnDWXvMS8aEHuDWR2JzQb), so no page needs its own Ontario wave later (Joe, 2026-11-05).

After that, each when Joe asks: Assessments per-system exam pages (Skin, Musculoskeletal and Abdominal built 2026-11-16; Cardiovascular, Respiratory, Neurology, Eyes and ENT split as they reach about 15 links) and POCUS; Evidence Packs (steps 3.1, 3.2 and 3.4); the calculators index with "Used on:" links, an offline service worker and monthly review-due issues; steps 4.1 and 4.2; the clinical updates feed was built as Home > What's New on 2026-11-17 (Joe's pick).

## Sources

All pages opened 2026-10-09.

- [BC Guidelines](https://www2.gov.bc.ca/gov/content/health/practitioner-professional-resources/bc-guidelines), Government of BC
- [Pathways](https://divisionsbc.ca/provincial/what-we-do/practice-support/pathways), Divisions of Family Practice
- [RACE: Rapid Access to Consultative Expertise](https://healthcareexcellence.ca/en/resources/race-rapid-access-to-consultative-expertise), Healthcare Excellence Canada
- [PEER resources](https://acfp.ca/research-and-tools/peer-resources/), Alberta College of Family Physicians
- [Tools for Practice library](https://cfpclearn.ca/tools-for-practice-library/), CFPCLearn
- [About RxFiles](https://www.rxfiles.ca/rxfiles/modules/aboutus/AboutUs.aspx), University of Saskatchewan
- [Canadian Antibiotic Treatment Guidance](https://firstline.org/canada/), AMMI Canada on Firstline
- [Thrombosis Canada app review](https://krs.libguides.com/mobile/thrombosiscanada), AHS Knowledge Resource Service
- [Evidence2Practice Ontario session](https://digitalhealthcanada.com/?p=33928), Digital Health Canada
- [CMA Infobase sunset notice](https://lists.koumbit.net/pipermail/canmedlib-chlaabsc.koumbit.org/2023-September/001674.html), CANMEDLIB list, September 2023
- [NP Portal](https://www.nnpbc.com/np-portal/), Nurses and Nurse Practitioners of BC
- [Heidi Evidence](https://support.heidihealth.com/en/articles/13191359-heidi-evidence), Heidi Health support
- [Managing your Evidence library and source control](https://support.heidihealth.com/en/articles/15595402-managing-your-evidence-library-and-source-control), Heidi Health support
- [Heidi Evidence library: adding local guidelines](https://www.iatrox.com/blog/heidi-evidence-library-how-to-add-local-guidelines-and-check-the-sources-behind-an-answer), iatroX, 6 September 2026
- [Setting up Heidi for use in Northern Health](https://physicians.northernhealth.ca/sites/physicians/files/physician-resources/ai-ambient-scribes/documents/setting-up-heidi-nh.pdf), Northern Health
- [mkdocs-llmstxt](https://github.com/pawamoy/mkdocs-llmstxt), GitHub
- NPPR vault and nppr-website-config repositories, read 2026-10-09

---

# Part 2: Build prompts

Run the framework one step at a time, in roadmap order. Each step says where to run it, what to do, the prompt to paste, and what to check before committing. Every PR, whatever the step, goes through the Before every pull request list first. Step status is tracked in the doc, not here.

## Before every pull request

One list, in order, for every PR that changes the site, in either repository. The rules it points at stay where they are (the Page standard, Search, CLAUDE.md, the scripts); this is the order to check them in, and the PR template in np-practice-resource (`.github/pull_request_template.md`) repeats it as tick boxes. Since 2026-11-05.

What the checks run for you (they must be green, and a failing check is fixed in the same PR, never skipped or dropped):

1. **Page checks:** `python3 scripts/check_pages.py docs` in np-practice-resource, 0 errors (frontmatter, review dates, sheet columns, region codes, the sources registry and `source` ids).
2. **Test build and search check:** `scripts/test-build.sh` then `node scripts/search-check.js` in nppr-website-config, every line passing. Show the result in the PR.
3. **New links:** `scripts/check_links.py --added` in the PR checks; a site that blocks automated checks is opened by hand and said so in the PR. A promising source the build environment could not open at all (proxy denial, site-side block, 403 or 503, empty page, unreadable PDF, page not found) gets a row in `UNOPENED-SOURCES.csv` at the vault root (date, site, url, the page it was wanted for, what happened, the action to take) and is named in the PR, never dropped silently (Joe, 2026-11-05); each new row gets the action `allowlist: core` (so its domain goes into the Core environment list when `scripts/environment_lists.py` regenerates it) and the thread reply that delivers the work also links each one, with the page it was wanted for, so Joe can check it from the thread (Joe, 2026-11-16). The list is the queue for Joe's hand checks and for domains to add to the cloud environment's allowed list, which holds about 400 entries; a row is marked `done` once the source is linked or ruled out.

What only the builder can check:

4. **Sources opened.** Every linked source was opened from the publisher's own page on the day it was added; the year beside it is the one on that page; the document's row in `docs/sources.csv` carries its `checked` date, and the sheet row names it in `source` (the registry fills `url`, `pdf` and `year`). A document already in the registry is pointed at, never added again. A replaced guideline is changed in its registry row, with the old version in `supersedes`, not on a page.
5. **Region rank and marks.** Rows sit in region order (BC, other provinces, `CA`, `US`, `INTL`) within each section, every linked top-level row has a `region` code from `docs/regions.csv`, rows for one region alone are `only=yes`, and a BC key source has its `only=other` copy under Further Resources. `"ON"` is quoted in frontmatter.
6. **Page standard.** The page is its frontmatter plus one sheet; links, intro lines and headings went into the sheet, not the Markdown; the sections are in the order for the page type; Key Sources holds 1 to 3 rows; RxFiles is in Prescribing where it has a resource; AAFP is the first international source on approaches and condition pages; no clinical recommendation is written in our own words.
7. **Search.** A new or renamed page has its aliases (frontmatter `aliases` or `hooks/search_aliases.yml`), its lines in `scripts/search-checks.txt`, and a synonym group for any term the site missed; frontmatter `type`, `system`, `jurisdiction` and `tags` match the page; a change to a section, sheet column or list style changes `scripts/search_data.py` and `site_assets/nppr-search.js` in the same PR.
8. **Section index.** A page added, moved or removed is reflected in the In This Section list on its section's `index.md`, a new page has a `card-icon` for its card, and a moved page has a redirect in nppr-website-config's `mkdocs.yml`.
9. **Review state.** New pages are `status: draft` with `reviewers: []`; `last-reviewed` is today and `review-due` a year on (6 months for AI Tools pages). A review issue ("Review: <page>") is opened for a new condition page.
10. **PR.** A draft PR with a screenshot or preview of each changed page (saved under /mnt/project-files/ when the thread's attachment limit is reached), the Before/After/How summary, and the paired PR in the other repository named, with the merge order (content first, then config). Paired PRs use the same branch name in both repositories: each repository's Site build check then builds with the other's paired branch merged in, so neither PR waits on the other to merge or needs a re-run (since 2026-11-08). Joe's "merge" or "publish" comes before anything is merged or a page's status changes.

A PR that adds or changes a rule in NPPR-FRAMEWORK.md or CLAUDE.md adds its check to scripts/check_pages.py in the same PR, as a warning until every page passes it, or, where a script can't judge it, a line in the builder checks above, so pages never need a full audit again to catch up with a rule (Joe, 2026-11-05).

## Cloud environments

The cloud environment's Allowed domains setting holds about 400 entries, so the sites NPPR links are kept as three lists in `environments/` (`environment-core.txt`, `environment-1.txt`, `environment-2.txt`, `domains.csv` with every domain's environment, regenerated by `scripts/environment_lists.py`). Before a wave or thread starts, name the environment it needs so Joe can switch to it:

- **Core (the default):** the journal sites, the `UNOPENED-SOURCES.csv` rows whose action is `allowlist` or `allowlist: core`, then every linked domain in order of link count, whatever its region, then the other unopened-source candidates, filled to the cap. Stay on Core unless a wave needs a site it lacks.
- **Top sites on every list (Joe, 2026-11-09):** Environments 1 and 2 both carry Core's top sites (the journal sites, the allowlist requests and the 150 most-linked sites, every site with 3 or more links), so switching away from Core never loses them.
- **Environment 1 (BC, Alberta, Canada):** BC and national waves on existing pages, link checks and audits, site and config work.
- **Environment 2 (Ontario, international, pediatric):** new condition pages from wave 17 on (Ontario and AAFP sweep), Ontario waves, international and pediatric sweeps, re-checks of `UNOPENED-SOURCES.csv` rows.

A site missing from the active environment goes in `UNOPENED-SOURCES.csv` with action `allowlist: environment N`; the build does not switch mid-wave. Rerun the script after a wave that adds sources and say in the PR when a list changed.

## Library and memory

The project's own rules for the project-library-cleanup skill (Joe, 2026-11-23). They win over the skill's general rules. Two rules never change: ask Joe before deleting anything not covered here, and back up the memory index before rewriting it.

What every thread pays for, and its target:

- `MEMORY.md` (project memory index): 8 KB or less. Pointers only, one short line per note, grouped by heading. No PR numbers, merge hashes or wave-by-wave status: those go in the build waves log note or stay in git.
- Memory notes: under 4 KB each (only the first 4 KB is recalled), one subject per file. When a plan is fully built, cut its note to the decisions a later thread still needs and a link.
- This file: read by section, from the What to read table. A new section gets a row in that table in the same PR.
- CLAUDE.md: rules only, one line each; the explanation goes in this file.

Project files (`/mnt/project-files/`):

- Preview screenshots are for the open PR. Once a PR merges, delete its screenshots (Joe, 2026-11-23, "Delete them"); no approval is needed for this each time. Keep a screenshot only when no page or PR shows the same thing.
- Never delete or archive without asking: `environment/`, `pathways/`, `npcircle/`, `status-check/`, `triage/`, `tally-checks/`, `resource-audit/`, `page-audit/` (summaries and scorecards), `zotero/`, `promotion/`, `uploads/`, and Joe's personal documents (`hp-reference/`, `heidi-template/`, `upcc-np-reference/`).
- Anything set aside goes in `archive/` at the root, which also holds the memory index backups (`archive/memory/`) and the lists of deleted files.
- Keep the folder under about 150 entries at its top two levels.

Where each kind of thing lives:

- A rule, format or checklist for site work: this file or CLAUDE.md, by draft PR, never memory alone.
- Site data (sources, sheets, unopened sources, environment lists): the repositories.
- Joe's preferences, decisions awaiting him, and facts with no other home: project memory.
- Joe's personal reference notes that are not site pages: his Obsidian vault, the repository joegrafe/obsidian-vault, by draft PR, with a one-line pointer in memory.
- Plans and reports for Joe to read: Claude Docs, linked from memory.

Run log:

- 2026-11-23: first run. 1,013 screenshots deleted (625 MB to 22 MB); memory index 23.6 KB to 4.8 KB; What to read table and this section added.

## Where to run each step

Almost every step runs in Claude Code, because it edits files, builds the site and commits. Only two steps need Claude with your computer linked: one reads the doc, the other sets up a scheduled task. No step needs a plain chat.

- **Claude Code** runs in the Code tab of the Claude desktop app, or in a terminal, opened on the nppr-website-config folder with the vault added. Use it for every step that changes files or runs git.
- **Claude, computer linked** is a chat in the Claude app with your folders attached. Use it to read or edit the doc and to create scheduled tasks.
- **You** means a step done outside Claude: reviewing in Obsidian or testing a pack in Heidi.

| Step | What it does | Run in | Model and effort |
| --- | --- | --- | --- |
| 0.1 | Save this framework into the vault | Claude, computer linked | Default |
| 0.2 | Set up Claude Code (cloud or local) | Claude Code | Opus 5.5, medium |
| 1.1 | Housekeeping in the website config | Claude Code | Opus 5.5, medium |
| 1.2 | Frontmatter schema and templates | Claude Code | Opus 5.5, medium |
| 1.3 | New sections and page moves | Claude Code | Opus 5.5, high, plan mode |
| 1.4 | Migrate the condition pages | Claude Code | Opus 5.5, high |
| 1.5 | Review dates and overdue banner | Claude Code | Opus 5.5, medium |
| 1.6 | Weekly link check | Claude Code | Opus 5.5, medium |
| 1 gate | Phase 1 check | Claude Code | Opus 5.5, medium |
| 2.1 | New condition page (repeat per condition) | Claude Code | Opus 5.5, high |
| 2.2 | Populations, Prescribing and Practice pages | Claude Code | Opus 5.5, high |
| 2.3 | Population and symptom tags | Claude Code | Opus 5.5, medium |
| 2.4 | Review and update existing pages (repeat per section) | Claude Code | Opus 5.5, high |
| 2.5 | Update section index pages (repeat after pages change) | Claude Code | Opus 5.5, medium |
| 2 gate | Phase 2 check | Claude Code | Opus 5.5, medium |
| 3.1 | Evidence Pack generator | Claude Code | Opus 5.5, high (Fable if stuck) |
| 3.2 | Manifest CSV and RSS feed | Claude Code | Opus 5.5, medium |
| 3.3 | llms.txt for other AI tools | Claude Code | Opus 5.5, medium |
| 3.4 | Heidi how-to page | Claude Code | Opus 5.5, high |
| 3 gate | Test a pack in Heidi | You | Not needed |
| 4.1 | Contributor guide and review workflow | Claude Code | Opus 5.5, medium |
| 4.2 | Reviewer roster | Claude Code | Opus 5.5, medium |
| 4.3 | Monthly review sweep | Claude, computer linked | Default |
| 4 gate | Phase 4 check | Claude Code | Opus 5.5, medium |

**Model and effort.** Use Opus 5.5 throughout. Medium is Claude Code's default effort, so you only change it for the steps marked high, where checking sources or a risky change matters. "Default" means whatever the Claude chat already uses.

- **Set effort:** type `/effort high` before a high step, and `/effort auto` afterwards to go back to the default.
- **Plan mode for step 1.3:** press Shift+Tab (in a cloud session, choose Plan from the mode menu) to switch into plan mode, so Claude plans the moves and waits for your OK. Or use `/model opusplan`, which plans with Opus and does the work with Sonnet.
- **Fable for step 3.1:** switch with `/model fable` only if Opus gets stuck. It's meant for work longer than one sitting and may use paid usage credits.
- **Skip:** Haiku, because speed is the wrong trade when checking clinical source versions; and max effort, which [Anthropic's docs](https://code.claude.com/docs/en/model-config) say is prone to overthinking. Sonnet 5.5 is fine for medium steps if you want to save usage.

**Cloud or local Claude Code.** Claude Code can run in the cloud with your two GitHub repos connected, or on your computer. The cloud is the better fit for most steps.

- **What the cloud gives you:** no Python or MkDocs install on Windows. Every step lands as a pull request you merge on GitHub, so nothing reaches the live site without your approval. It also runs from any device, with your computer off.
- **What it costs you:** no live preview in your own browser. You check screenshots instead, or a preview link if your Cloudflare Pages project builds one for each branch. Obsidian only sees the changes after you pull them.
- **Use the cloud for website and code work:** 1.1, 1.3, 1.5, 1.6, all of Phase 3, and 4.1 and 4.2. Review step 1.3 carefully as a pull request, since it moves many files.
- **Use either for content:** 1.2, 1.4 and Phase 2. Choose local to watch pages appear in Obsidian as they're written, or the cloud if you're happy reviewing a pull request.
- **The one rule:** push your Obsidian changes before you start a cloud session, and pull them back after you merge its pull request. Editing a page in Obsidian while a cloud session edits the same page causes a conflict.

## Step 0: Setup

Do this once. It gives Claude Code a copy of this plan and a live preview of the site on your computer.

**0.1 Save this framework into the vault** · Run in: Claude, computer linked

1. Open a Claude chat with your np-practice-resource folder linked.
2. Paste:

```text
Export my NPPR Framework doc (https://claude.ai/code/artifact/5e9d248a-789d-4815-8f25-a3c965081661), both tabs, to NPPR-FRAMEWORK.md at the root of my np-practice-resource vault, outside docs/. Then add a section to the vault's CLAUDE.md telling Claude to read NPPR-FRAMEWORK.md before any NPPR build step and to follow its rules: BC sources first, link to publishers' PDFs only, no clinical recommendations in our own words, and test-build before committing.
```

3. Check that NPPR-FRAMEWORK.md opens in Obsidian.
4. Re-run this prompt whenever you change the doc, so Claude Code always has the latest plan.

**0.2 Set up Claude Code (cloud or local)** · Run in: Claude Code · Opus 5.5, medium

**Option A: Claude Code in the cloud (recommended).**

1. Push both repos' uncommitted changes first: the section buttons, templates, NPPR-FRAMEWORK.md and CLAUDE.md. A cloud session only sees what is on GitHub.
2. Go to [claude.ai/code](https://claude.ai/code), or choose Cloud instead of Local in the desktop app's Code tab. The first time, connect GitHub by authorizing the Claude GitHub App, and install it on np-practice-resource and nppr-website-config.
3. Start a session with both repos selected and paste:

```text
Read NPPR-FRAMEWORK.md in np-practice-resource. Set up a test build for nppr-website-config that uses np-practice-resource's docs folder instead of the content submodule, with mkdocs below 2.0 and the social and offline plugins turned off. Build the site, screenshot the Conditions page so I can check the section buttons, and open a pull request for the setup.
```

4. Check the screenshot, then merge the pull request on GitHub.

If a session lets you pick only one repo, start it on nppr-website-config and ask Claude to update the content submodule to the latest np-practice-resource commit before building.

**Option B: Claude Code on your computer.** Use this for content steps if you'd rather watch pages appear in Obsidian as they're written.

1. Open the Code tab in the Claude desktop app, or Claude Code in a terminal, on `C:\Users\josep\Documents\GitHub\nppr-website-config`.
2. Add the vault so Claude Code can edit both repos: `/add-dir C:\Users\josep\Documents\Obsidian\np-practice-resource`
3. Paste:

```text
Read NPPR-FRAMEWORK.md in my vault. Then set up a local preview: create a Python virtual environment in nppr-website-config, install requirements.txt with mkdocs below 2.0, and create mkdocs.local.yml that inherits mkdocs.yml but uses my vault's docs folder as docs_dir and turns off the social and offline plugins. Keep it out of git if it holds my local path. Start mkdocs serve with it and give me the local address. Then show me the uncommitted changes in both repos (the section buttons work from before) and commit them once I approve.
```

4. Open the local address in your browser and check that the section buttons show on the Conditions page.

The local preview reads your vault directly. The `content` folder inside nppr-website-config is an older copy that GitHub updates on its own, so it isn't used for previews.

**After every local Claude Code step**

1. Look at the change in the local preview, or in Obsidian for vault-only changes.
2. If it looks right, paste:

```text
Commit the changes from this step with a clear message. Push nppr-website-config first, then np-practice-resource.
```

3. If something is wrong, paste:

```text
Show me exactly what changed in this step and undo the parts I name: [list them].
```

4. Set the step's Status to Done in the doc.

**After every cloud step**

1. Check the screenshots or the diff in the session.
2. If it looks right, paste:

```text
Open a pull request for this step's changes, one per repo, with a clear title and a short summary of what changed and what I should check.
```

3. Review and merge the pull request on GitHub: nppr-website-config first, then np-practice-resource.
4. Pull the changes into your vault before editing in Obsidian again.
5. Set the step's Status to Done in the doc.

## Phase 1: Foundation

All seven steps run in Claude Code, in order, before any new pages are written. Open Claude Code on nppr-website-config with the vault added (step 0.2), paste the prompt, check the result, then commit.

**1.1 Housekeeping in the website config** · Run in: Claude Code · Opus 5.5, medium

```text
In nppr-website-config: pin mkdocs below 2.0 in requirements.txt, turn on the git-revision-date-localized plugin so each page shows when it was last updated, and change overrides/partials/comments.html so pages with "hide: comments" show no Comments heading. Fix any missing asset files the build reports (logo, favicon, extra.css, extra.js). Show me the result in the local preview.
```

Check: a page shows its last-updated date, and the home page has no Comments heading.

**1.2 Frontmatter schema and templates** · Run in: Claude Code · Opus 5.5, medium

```text
Using the Page standard section of NPPR-FRAMEWORK.md, write the frontmatter schema as FRONTMATTER.md at the root of my vault (outside docs/). Update the six NPPR templates in 03 Resources/Templates to use it, and add Population and Practice templates. Keep Templater syntax.
```

Check: in Obsidian, create a test note from the new Condition template, look it over, then delete it.

**1.3 New sections and page moves** · Run in: Claude Code · Opus 5.5, high, plan mode

```text
Restructure docs/ to the eight sections in the Recommended structure section of NPPR-FRAMEWORK.md. First show me the old-to-new URL list and wait for my OK. Then create the new section folders with index pages from the Section Index template, move the pages as the table says, add the mkdocs-redirects plugin with a redirect for every moved page, update the buttons in overrides/partials/section-nav.html, and fix internal links.
```

Check: approve the URL list before anything moves, then click through every top tab in the local preview and try one old URL.

**1.4 Migrate the condition pages** · Run in: Claude Code · Opus 5.5, high

```text
Migrate the 8 condition pages to the new frontmatter. Move every guideline and algorithm link into the sources list with publisher, jurisdiction, kind and URL. (Done; since 2026-11-05 those lists live in docs/sources.csv, the sources registry.) Fill version and checked dates only where you confirm them by opening the source page, and list the ones you couldn't confirm. Leave the page text as it is.
```

Check: the list of unconfirmed versions. Fill them in yourself or ask Claude Code to look each one up.

**1.5 Review dates and overdue banner** · Run in: Claude Code · Opus 5.5, medium

```text
Show "Last reviewed" and "Review due" under the title of every page that has last-reviewed, and a warning banner when review-due has passed. Use a hook like hooks/section_nav.py if that is simpler than a theme override. Set one page overdue temporarily so I can see the banner, then set it back.
```

Check: the dates and the banner in the local preview.

**1.6 Weekly link check** · Run in: Claude Code · Opus 5.5, medium

```text
Add a GitHub Action to np-practice-resource that checks every external link in docs/ every week and opens or updates one GitHub issue listing broken and redirected links. Run the same check locally now and show me what it finds.
```

Check: the list of broken links. Ask Claude Code to fix the ones you agree with.

**Phase 1 gate** · Run in: Claude Code · Opus 5.5, medium

```text
Run the Phase 1 gate check from NPPR-FRAMEWORK.md: all 8 condition pages use the new frontmatter, the build has no warnings, redirects work, and dates show on pages. Report anything that fails.
```

## Phase 2: Coverage

All steps run in Claude Code. Step 2.1 repeats once per condition on the Roadmap checklist in Part 1; do one condition per session so each gets a careful source check.

**2.1 New condition page** · Run in: Claude Code · Opus 5.5, high · repeat per condition

1. Replace the bracketed parts and paste:

```text
Create a condition page for [Heart failure] under 3 Conditions/[Cardiovascular] using the NPPR Condition template, its NPPR - Condition.csv list sheet (copied beside the page with the page's name) and the Page standard in NPPR-FRAMEWORK.md. Put every link in the sheet (List sheets in the Page standard), not the page, and give every linked top-level row its region code from docs/regions.csv (the jurisdiction the content is written for). Record each document once in docs/sources.csv (the sources registry) and name it in the sheet row's source column. Check every site in the Source map rows for this page's system and the All topics row. Find the current BC Guidelines page first, then national Canadian guidance ([Canadian Cardiovascular Society]), PEER or Tools for Practice summaries, RxFiles or Firstline where prescribing applies, relevant clinical calculators, scores and decision aids (a BC or Canadian tool first where one exists, for example BC Guidelines' Framingham table or Thrombosis Canada's CHA2DS2-VASc; MDCalc after them, for example BMI), and patient resources. Record each calculator in sources with kind: tool. Open every source you cite, record publisher, version and the date checked in its docs/sources.csv row, run the Before every pull request list in NPPR-FRAMEWORK.md, and set status to review. List anything where you found no BC or Canadian source. Add the page's search aliases and its lines in scripts/search-checks.txt (Search in the Page standard).
```

2. Test-build the site, open every link on the new page in the local preview and confirm the versions. Run `node scripts/search-check.js` in nppr-website-config and confirm every search passes.
3. Set `status: published` yourself in Obsidian, then commit.
4. Tick the condition off in the Roadmap checklist in the doc.

**2.2 Populations, Prescribing and Practice pages** · Run in: Claude Code · Opus 5.5, high · once per section

```text
Build out the [Populations] section from the Recommended structure in NPPR-FRAMEWORK.md. Write its index page, then create one page per topic listed there from the matching template and its sheet (03 Resources/Templates): the page is its frontmatter, comments and marker, and every line, from the intro row down, is a row in the sheet beside it, with a region code from docs/regions.csv on every linked top-level row and BC rows first. Keep pages to links and short descriptions; no clinical recommendations in our own words.
```

Check: each page's links in the local preview.

**2.3 Population and symptom tags** · Run in: Claude Code · Opus 5.5, medium

```text
Add population and presenting-symptom tags to every condition page (for example pediatrics, older-adults, chest-pain), and add a Tags page so readers can browse by them. Show me the tag list and wait for my OK before applying it.
```

Check: approve the tag list, then browse the Tags page.

*Built in wave 13 (2026-11-02).* The Tags page is Browse by Tag, under Home since 2026-11-03 (with Presentations A to Z; pages at the top of docs/ sit under Home in the nav), drawn by Material's tags plugin (already on) from each page's `tags`; its `include` lists name the tags it shows, and only those tags link from a page's tag pills. The tag list and its rules are in FRONTMATTER.md (Tags). Recheck the tags listing at the Zensical review.

**2.4 Review and update existing pages** · Run in: Claude Code, cloud or local · Opus 5.5, high · repeat per section

This brings the pages written before the framework up to the current standard and checks that their sources are still current. Start with 3 Conditions, then do the other sections one at a time.

1. Replace the bracketed section and paste:

```text
Review and update the existing pages in [3 Conditions], one page at a time, against NPPR-FRAMEWORK.md. For each page, open every link and check that it still works and points to the current version. Replace superseded guidelines and record the old version in that source's supersedes field. Check every site in the Source map rows for that page's system or population and the All topics row, and add missing sources in this order: BC first, then Canadian, then American or other international sources labelled as such. Reorder the page to the section order in the Page standard for its type, fill any missing frontmatter, move any link, heading or intro line still in the page into its sheet, and give every linked top-level sheet row its region code from docs/regions.csv. Under Assessment tools and calculators, add links to the clinical calculators, scores and decision aids relevant to the condition: a BC or Canadian tool first where one exists (for example Thrombosis Canada's CHA2DS2-VASc for atrial fibrillation), then MDCalc (for example BMI). Open each calculator link to confirm it is the right tool, and record it in sources with kind: tool. Set status to review and last-reviewed to today. Don't add clinical recommendations in our own words. Before changing anything, show me a table of each page with what is out of date and what you plan to change, and wait for my OK.
```

2. Approve the plan table, or tell Claude which changes to drop.
3. Check the updated pages in the preview or the pull request, opening any link whose version changed.
4. Set `status: published` yourself on each page you're happy with, then commit or merge.

Re-run this step for any section the monthly review sweep (4.3) flags.

**2.5 Update the section index pages** · Run in: Claude Code, cloud or local · Opus 5.5, medium · repeat after pages are added, moved or removed

This keeps each section's index page listing every page in that section. Run it after a batch of 2.1 to 2.4 work, and whenever pages are added, moved or removed.

1. Paste:

```text
Update every index.md in docs/ (the home page, each top-level section and each sub-folder index) so its In This Section list matches the pages actually in that folder and its sub-folders. Add missing pages with a one-line description taken from the page itself, remove links to pages that were moved or deleted, and group condition pages under their body-system headings in the same order as the fixed list in NPPR-FRAMEWORK.md. Use relative links. Don't change the section buttons, which come from overrides/partials/section-nav.html. Show me the changes for each index page and wait for my OK before saving.
```

2. Approve the changes, or tell Claude what to drop.
3. Click through each index page in the preview or the pull request to check every link opens.
4. Commit or merge.

**Phase 2 gate** · Run in: Claude Code · Opus 5.5, medium

```text
Run the Phase 2 gate check from NPPR-FRAMEWORK.md: how many condition pages are published, which roadmap conditions are missing, which pages have sources with no version or checked date, which existing pages haven't been through step 2.4, and which index pages are missing pages from their section.
```

## Phase 3: AI layer

Steps 3.1 to 3.4 run in Claude Code. The gate is yours: test a pack in your own Heidi account, then bring what you find back to Claude Code.

**3.1 Evidence Pack generator** · Run in: Claude Code · Opus 5.5, high (Fable if stuck)

```text
In nppr-website-config, write a stand-alone build script (run before the site build, not an MkDocs hook; see Site platform) that creates an Evidence Pack page for every condition page from its sheet and the sources registry (docs/sources.csv), as described in the Loading guidelines into AI tools section of NPPR-FRAMEWORK.md: a manifest table, direct links to each publisher's PDF (link only, no hosted copies), a Superseded list, and a changelog from git history. Put the packs under the Evidence Packs section and link each condition page to its pack. Show me the Hypertension pack in the local preview.
```

Check: every PDF link in the Hypertension pack opens the publisher's current file.

**3.2 Manifest CSV and RSS feed** · Run in: Claude Code · Opus 5.5, medium

```text
Extend the Evidence Pack build script to publish each pack's manifest as a downloadable CSV, plus one combined CSV of all packs, and an RSS feed of pack changes so NPs can follow updates.
```

Check: open one CSV in Excel and add the RSS feed to a reader.

**3.3 llms.txt for other AI tools** · Run in: Claude Code · Opus 5.5, medium

Runs early, with Tools wave 1 in stage B (decided 2026-10-27), since it needs no Evidence Packs. Built 2026-10-30 as scripts/llms_txt.py in nppr-website-config (run after the build by hooks/llms_txt.py): /llms.txt, an index.md beside every page, and /llms-full.txt.

```text
Write a post-build script in nppr-website-config (not an MkDocs plugin or hook; see Site platform) so the site publishes /llms.txt, Markdown copies of each page and llms-full.txt. Group the sections by the eight top-level sections and leave out About. Show me llms.txt from the local preview.
```

**3.4 Heidi how-to page** · Run in: Claude Code · Opus 5.5, high

```text
Write a page in the Evidence Packs section explaining how an NP loads a pack into Heidi Evidence's My Library: downloading the PDFs, naming files, the suggested collections, removing superseded files, the Canadian region setting, and checking citations. Use only what Heidi's current help pages say, and cite them.
```

**Phase 3 gate** · Run in: You, then Claude Code

1. Follow the how-to page to load the Hypertension pack into your own Heidi My Library.
2. Ask Evidence three questions the guideline answers, and check that each answer cites the current PDF.
3. Paste what didn't work into Claude Code:

```text
I tested the [Hypertension] pack in Heidi. Here is what didn't work: [notes]. Fix the pack format or the how-to page.
```

## Phase 4: Community

Steps 4.1 and 4.2 run in Claude Code. Step 4.3 runs in a Claude chat with your computer linked, because that is where scheduled tasks are created.

**4.1 Contributor guide and review workflow** · Run in: Claude Code · Opus 5.5, medium

```text
Write a CONTRIBUTING.md for np-practice-resource and an About page version of it: how to suggest a link, how to write a page from the templates, the frontmatter rules, and the source order from NPPR-FRAMEWORK.md. Add a GitHub pull request template with a reviewer checklist (sources opened, versions recorded, every row in the sheet with its region and provinces first, no original clinical recommendations), and set main to require one approving review before merging.
```

Check: open a test pull request and confirm the checklist appears.

**4.2 Reviewer roster** · Run in: Claude Code · Opus 5.5, medium

```text
Add a reviewers list to the vault (name, GitHub username, areas) and an About page showing who reviews each section. Make the build warn when a page's reviewers field names someone not on the list.
```

Done 2026-11-02 as the About > Team page (Joe approved the [Team page plan](https://claude.ai/artifact/3of6AuyLefVjgBoxJw3dVo)): the list is the Team sheet (Page standard, List sheets), `reviewers` holds team ids rather than GitHub usernames, and scripts/check_pages.py warns on an id that isn't on the sheet. Add a reviewer by adding their row after their written consent.

**4.3 Monthly review sweep** · Run in: Claude, computer linked

1. Open a Claude chat with both folders linked.
2. Paste:

```text
Set up a scheduled task that runs on the first of each month: read the frontmatter in my np-practice-resource vault, list pages whose review-due date passes in the next 60 days, open one GitHub issue per page assigned to its reviewer, and send me a summary.
```

3. Check the first summary when it arrives.

**Phase 4 gate** · Run in: Claude Code · Opus 5.5, medium

```text
Run the Phase 4 gate check from NPPR-FRAMEWORK.md: a test pull request shows the checklist and can't merge without a review, and the reviewer list matches every page's reviewers field.
```
