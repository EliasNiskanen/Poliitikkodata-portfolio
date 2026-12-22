<div align="center">

<img src="docs/images/poliitikkodata-tunnus.svg" width="160" alt="Poliitikkodata mark: a dark silhouette on a paper-coloured background" />

# Poliitikkodata

### Public data on Finland's members of parliament in one place, every number with its source, and no political positions.

A neutral information site for voters: parliamentary work, attendance, election
funding, interests and gifts, and lobbying contacts for all 200 members of the
Finnish Parliament, plus pages for the Government, the registered parties and
election funding donors. Collected from official open data, shown the same way
for everyone and traceable back to the source.

**Status:** in development, running as a password-protected demo. Public launch
before advance voting in the parliamentary elections (7 April 2027).

[Features](#features) · [Data you can trust](#data-you-can-trust) · [Neutrality](#neutrality) · [Data requests and permissions](#data-requests-and-permissions) · [Architecture](#architecture) · [How it is built](#how-it-is-built-an-ai-software-factory) · [Tech stack](#tech-stack) · [Status](#status-and-roadmap) · [Source code](#source-code)

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic_v2-E92063?logo=pydantic&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy_2-D71F00?logo=sqlalchemy&logoColor=white)
![Alembic](https://img.shields.io/badge/Alembic-6BA81E)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite_(dev)-003B57?logo=sqlite&logoColor=white)
![React 19](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?logo=tailwindcss&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?logo=cloudflare&logoColor=white)
![Google Cloud Run](https://img.shields.io/badge/Cloud_Run-4285F4?logo=googlecloud&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

</div>

> **Lyhyesti suomeksi:** Poliitikkodata on äänestäjän tietolehti: suomalaisten
> kansanedustajien julkinen data yhdessä paikassa. Kortilla näkyvät
> eduskuntatyö (äänestykset, läsnäolo, puheenvuorot, aloitteet ja kysymykset),
> vaalirahoitus, sidonnaisuudet ja lahjat sekä avoimuusrekisterin
> lobbauskontaktit. Hallituksella, puolueilla ja tukijoilla on omat
> välilehtensä. Jokaisella luvulla on lähdelinkki ja hakupäivä, puuttuva
> tieto jätetään pois eikä sitä koskaan keksitä, ja kaikki edustajat lasketaan
> samalla julkisella kaavalla. Sivusto ei ota poliittisia kantoja eikä päättele
> mielipiteitä. Henkilötiedot minimoidaan jo keräysvaiheessa. Tietopyynnöt ja
> luvat (kuva-arkisto, VTV, Verohallinto, puolueiden logot, vaalikoneet,
> tietosuojavaltuutettu) on hakenut omistaja itse. Koodin kirjoittaa
> tekoälyagenttien "ohjelmistotehdas", ja ihminen hyväksyy jokaisen muutoksen.
> Sivusto julkaistaan ennen eduskuntavaalien ennakkoäänestystä 7.4.2027.

## Why

Finnish MPs' public data is scattered: votes and speeches in Parliament's open
data, election funding in CSV files from the National Audit Office (VTV),
interests in each member's own declaration, lobbying in the Transparency
Register. A voter who wants to know what their MP has done has to know where all
of it lives and how to read it.

Poliitikkodata puts it on one card per MP. The hard part is not collecting the
data but publishing it about real people right before an election: a wrong
number is public and can hurt someone. So the site never estimates, never fills
gaps, never interprets, and lets every number be checked against its source.

## Features

### The MP card

- **One card per member,** styled like a newspaper archive folder. Its pages are
  tabs: Front page, Parliamentary work, Election funding, Interests and gifts,
  Lobbying, and Background. On a phone the pages turn with a swipe, like a book.
- **Only what was found.** A missing value, row or section is left off the card
  entirely: no dash, no "not available", no empty section. The API keeps the
  reason it is missing.
- **Official photos on Parliament's terms.** Photos are shown from Parliament's
  own address with the credit visible, unedited and never stored.

### Parliamentary work

- **Plenary votes:** what was voted on in the source's own words, the result,
  and every member by choice. Each MP's voting history is on their card, newest
  first. The source link goes to the result page on eduskunta.fi, and the matter
  ID links to its handling record.
- **Attendance** from the "absent" marks in plenary votes, with one formula for
  everyone: present / (present + absent). A vote whose rows do not add up to the
  source's own totals is fetched again, and dropped and counted in the run log if
  it still does not match.
- **Speeches, initiatives and questions** for the 2023– term, plus the member's
  own and co-signed initiatives as rows. Rows and counts are built from the same
  source copy in the same step, so they always match. Each row shows the proposed
  resolution, and the full text opens on the card with personal names removed.

### Overall score 50/25/25

```
score = (50 × attendance + 25 × speeches percentile + 25 × initiatives and questions percentile) / 100
```

- Percentiles are computed among current MPs, per month as an MP. Only the first
  signer of an initiative gets weight, so the same document is not counted many
  times.
- **No score if any part is missing.** Nothing is estimated.
- The formula is versioned and published on the site's methods page.
- An earlier formula also measured "promises kept" and "visibility". Both were
  dropped because measuring them would have required the site's own
  interpretation, which could fairly be called partisan. The score now uses only
  Parliament's open data.

### Money and influence

- **Election funding 2023** from VTV's CSV files: declarations and funding rows,
  plus a Donors tab: a summary, a searchable list of company and organisation
  donors, and a page for each. Private donors' names are never stored.
- **Sole traders are hidden.** A sole trader's business name is often a person's
  name, so a donor or lobbyist is shown only when the business register or the
  name itself confirms it is an organisation.
- **Interests, income and gifts** from each member's own declaration, labelled
  "the member's own declaration, not officially verified". Text mentioning
  family members is removed at collection.
- **Lobbying contacts** from the Transparency Register's open API (115,550
  contacts to MPs), grouped by organisation. Civil servants are never stored, and
  personal names in the free-text topic descriptions are replaced with
  "[name removed]" before anything is saved.

### Government and parties

- **Government page:** current ministers, and the Government's proposals,
  reports and economic surveys since April 2023 (945 documents), newest first,
  with titles in the source's own words. No summaries and no claims about a
  proposal's status.
- **Parties page:** all 20 parties in the official party register in
  alphabetical order. Every party has the same page layout, label and colour:
  its current MPs, their combined election funding, and links to the party's own
  programmes.
- **Economic indicators** (GDP, employment, unemployment, earnings, inflation,
  Gini, public debt and deficit) from Statistics Finland since 2015, as charts
  and tables on the Government page. They are never attached to MPs and never
  used for cause-and-effect claims.
- **Goals entered by hand, checked by two people.** Government and party goals
  come from published documents. A row goes live only after two different people
  have checked it, and AI agents are not allowed to add or check rows. No goals
  have been entered yet, so those sections are not shown.

### Openness

- **Methods page:** every formula, the sources behind each page, and FAQ. The
  page and the technical method document are always changed in the same commit.
- **Correction requests:** a form and the API's only write route. Strict input
  validation, a limit of 5 requests per hour, and no IP address is stored (the
  key is a keyed hash that changes with every process). Requests are handled from
  the command line.
- **Privacy notice** page, and links to members' own websites and social media
  from Wikidata, matched only by Parliament's person number, never by name.

## Data you can trust

Traceability is built into the data model, not left to good habits.

- **Every fact carries its source.** Every fact table shares the same
  provenance columns through a `ProvenanceMixin`: source URL, fetch time, a link
  to the stored source copy and, when needed, the reason a value is missing.
- **A value type that cannot lie.** `Sourced` values cannot be empty on both
  sides: either there is a value or there is a reason it is missing. Missing is
  never shown as zero.
- **Source copy first, display data second.** Each source's response is saved
  after privacy filtering, and everything shown is derived from it
  deterministically. Data can be rebuilt without fetching again, and any error
  can be traced back to the source.
- **A data quality report** (`app.cli quality`) finds the provenance tables
  from the models and runs one SQL query per rule that returns only broken rows.
  It runs at the end of every collection run and exits with an error if anything
  is wrong.
- **A verification check** (`app.cli verify`) rebuilds the site's tables from
  the stored source copies in a temporary database and compares them row by row.
  Each source copy also has a checksum. It does not yet compare against the live
  source.
- **Gaps are looked for, not assumed away.** Parliament's old API pages through
  rows in an unstable order, so some rows repeated and others never arrived. The
  collectors now avoid paging or merge repeated fetches by row ID, and count
  missing document numbers. In the December 2026 demo data this brought back all
  62 votes that had been dropped as incomplete, and about 800 missing initiatives
  and questions.
- **Matching by ID, not by guessing.** Wikidata is matched by Parliament's
  person number. Sources that can only be matched by name (VTV, the Transparency
  Register) accept only unambiguous matches; the rest are skipped and counted.
- **No invented data.** No estimates, interpolation, example values or
  AI-generated numbers about real people. Test data is always clearly fictional.

## Neutrality

The site takes no political positions, and the rules for that are written into
the project as absolute:

1. **No invented data.** Anything missing is left off the card.
2. **The same metrics and formulas for every MP and every party,** published on
   the methods page.
3. **A source link and fetch date on every number.**
4. **No home addresses, family members, personal ID numbers or private donors'
   names,** removed already at collection.
5. **Political opinions are never inferred.** Only positions politicians have
   published themselves (votes, and election compass answers with a licence).
6. **Polite bots:** the API first, robots.txt, an honest User-Agent with contact
   details, delays and caching, never getting around logins.
7. **Photos and logos only with permission.** Party logos are shown only once
   every parliamentary party has agreed; until then every party gets the same
   text label.
8. **No tax data.** It is neither collected nor published.
9. **Nothing partisan is published anywhere,** on the site, on video or
   elsewhere. Titles are built from a fixed template and the source's own fields,
   with no loaded words, hooks or selection, checked by code and approved by a
   human.

**Goals and outcomes side by side.** The government and party pages do not judge
whether a goal was met. They are built to show separate things, each with its own
source: the goal in the actor's own words, the official forecast, and the actual
outcome from statistics. Independent assessments (for example VTV, the Economic
Policy Council, the Bank of Finland) are planned. No "met / not met" labels, traffic
lights or conclusions of our own, and no claims of cause and effect.

## Data requests and permissions

Not everything is available from an API. The owner has sent freedom-of-information
requests and permission questions in their own name; the code never sends
anything. Summarised by organisation and outcome:

| Organisation | Request | Outcome | What followed |
|---|---|---|---|
| Parliament's photo archive | Terms for MP photos | **Allowed with conditions** (2 Dec 2026) | Photos shown from Parliament's address with credit, unedited, not stored, no ads or election advertising next to them |
| National Audit Office (VTV) | Election funding as files | **Answered** (2 Dec 2026) | 2023 data is available as CSV, so no scraping needed. 2027 advance declarations (about 18 Mar – 17 Apr 2027) will be fetched nightly and every version kept |
| Finnish Tax Administration | May MPs' public tax data be published | **No position taken** | The controller must assess it alone; the owner decided tax data stays out |
| Parliament's registry | Expense allowances and travel costs | **Quote: 740 €** | Not ordered for now; a narrower request can be made later |
| Party offices | Permission to use party logos | **6 yes, 3 pending** | KD, Kokoomus, RKP, Vasemmistoliitto, Keskusta and Vihreät said yes; SDP, PS and Liike Nyt pending. No logos until all agree |
| Yle, HS, Iltalehti | Election compass 2027 data and licence | **Pending** | Compass answers are copyright-protected and used only with a licence |
| MTV Uutiset | Election compass 2027 data | **Declined** (16 Dec 2026) | Answers are not shared |
| Data Protection Ombudsman | Legal basis for processing | **No position taken** (18 Dec 2026) | General guidance only: the controller must choose and document the legal basis itself. A written risk assessment and a fuller privacy notice are needed before launch |

Every answer and its conditions are recorded in the project's docs and turned
into rules in code and design. Decisions that cost money are made by the owner,
not by automation.

## Architecture

```mermaid
flowchart LR
    GH[GitHub Actions<br/>collection run] --> ING[ingest<br/>own transaction and log row per source]
    ING --> SRC[sources/*.py<br/>one module per source]
    SRC -->|every request| HTTP[http.py<br/>the only fetcher]
    HTTP -->|robots.txt, User-Agent,<br/>delay, cache| WEB[(Open APIs<br/>Parliament, VTV, Transparency Register,<br/>Wikidata, Statistics Finland,<br/>business register, Valto)]
    SRC --> PRIV[privacy.minimize<br/>filter before saving]
    PRIV --> RAW[(source_records<br/>cleaned source copy)]
    RAW --> FACT[(fact tables<br/>source URL + fetch date)]
    FACT --> QC[quality report]
    FACT --> API[FastAPI on Cloud Run<br/>read-only + corrections]
    API --> WK[Cloudflare Worker<br/>React SPA, /api proxy]
    WK --> U[Voter's browser]
```

- **One fetcher for everything.** Every network request goes through one module,
  so the polite-bot rules cannot be forgotten in any source. It refuses to run
  without contact details, treats 403 and 429 as errors rather than reasons to
  retry, and allows POST only for read queries to an allow-listed set of APIs.
- **One module per source.** A new source is one file and one line in the
  registry. Each runs in its own transaction with its own log row, so one failing
  source does not stop the others.
- **Privacy at collection, not at display.** Data that is never stored cannot
  leak.
- **Read-only API.** The only write route is the correction request. Collection
  runs in GitHub Actions straight into the database.
- **Tests never touch the real services.** Development and CI use only saved
  samples. The first live fetch from any source needs the owner's permission, and
  every workflow is started by hand.

## How it is built: an AI software factory

Poliitikkodata is built by one developer and a pipeline of AI agents (Claude
Code). Each piece of work is a GitHub issue; the **software factory** turns it
into a pull request:

1. **Intake** decides whether the issue is worth building and at what scope, and
   rates its risk.
2. **Spec writer** turns it into testable acceptance criteria.
3. **Builder** implements it on its own branch in its own worktree, tests it
   and opens a draft PR.
4. **Gate** runs every check (below); a red gate goes back to the builder.
5. **Reviewers** read the change through separate lenses: code, security, UI and
   UX, for up to three rounds.
6. **Approver** decides whether the PR is ready or needs a human. A human merges
   every pull request; auto-merge is off.

The model and effort are picked by risk: low-risk specs use a lighter model, and
high-risk intakes are checked again by a heavier one. The privacy filter, the
fetcher, the source modules and the methods and privacy pages always get a
human review. A separate **refactor** mode audits the codebase for needless
complexity.

Every change also updates the Finnish code comments and docstrings, a change
list at the top of each file, the README and a running **development log**
(about 100 entries on what was done, decided and why) in the same commit.

## Testing and CI

| | |
|---|---|
| **Backend** | 1,370+ pytest tests, ruff (lint and format), required docstrings |
| **Database** | Alembic migrations applied to an empty database and `alembic check` (models and migrations match); CI also runs the migrations against real PostgreSQL |
| **Frontend** | ~290 Vitest tests, Oxlint, Prettier, TypeScript strict, production build |
| **Data** | Quality report and verification check: no fact without a source, and the site's tables match the source copies |
| **Privacy** | Tests that names, addresses and family mentions never reach stored rows or source copies |

## Tech stack

| | |
|---|---|
| **Backend** | Python 3.12+, uv, FastAPI, Pydantic v2, SQLAlchemy 2, Alembic, httpx |
| **Database** | SQLite locally, PostgreSQL in production |
| **Collection** | One polite fetcher, twelve source modules, GitHub Actions workflows |
| **Frontend** | React 19, TypeScript strict, Vite, Tailwind CSS 4, TanStack Query, Vitest, Oxlint, Prettier |
| **Hosting** | Google Cloud Run (API in Docker), Cloudflare Workers (site, `/api` proxy, www redirect, bot contact page) |
| **Data sources** | Parliament's open data, VTV election funding, Transparency Register, Wikidata, Statistics Finland (StatFin), Finnish Patent and Registration Office (PRH) business register, Government publication archive (Valto) |
| **Tooling** | Claude Code with a multi-agent software factory |

## Status and roadmap

**Done:** MPs, terms and ministerial posts; plenary votes, attendance and voting
history; speeches, initiatives and questions; the 50/25/25 score; election
funding 2023 and the Donors tab; interests and gifts; lobbying contacts; web and
social links; Government and Parties tabs; economic indicators; initiative texts;
methods, privacy and correction page; container, Worker, workflows, the data
quality report and the verification check. Running as a password-protected demo.

**Next, before launch on 7 April 2027:**

- First production deployment and the nightly collection schedule
- A written risk assessment and the legal basis in the privacy notice
- Moving the Parliament collectors to Parliament's new open data API (support for
  members and votes is built, not yet in use)
- Election promises from vaalilupaus.fi in the source's own words (built, not yet
  collected)
- Government and party goals, entered and checked by two people
- Election funding advance declarations 2027 (published from mid-March 2027)
- Ministers' interests from the Government

## Source code

The code is kept in a private repository while the site is in development. It is
available for review on request: reach me on
[LinkedIn](https://www.linkedin.com/in/elias-niskanen-a1337925a/).

In numbers (22 December 2026): 300+ commits, almost 60 merged pull requests, 20
database migrations, twelve source modules and a development log of about 100
entries, built in just over three weeks from the first commit (30 November 2026).

<p align="center">
  <img src="docs/images/poliitikkodata-logo.svg" width="420" alt="Poliitikkodata logo: the mark and the wordmark side by side" />
  <br />
  <sub>Preliminary logo. The visual identity is still a draft and may change.</sub>
</p>

<sub>Poliitikkodata is an independent project and is not affiliated with the
Parliament of Finland, any political party or Anthropic. Party names are used
only to describe who was asked for permission.</sub>
