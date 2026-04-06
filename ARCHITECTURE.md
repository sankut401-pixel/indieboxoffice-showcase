# IndieBox Office Architecture

## Product Shape

IndieBox Office is organized as a lightweight full-stack analytics product:

- Public web frontend for readers and visitors
- Backend API layer for movie, people, chart, release, and news data
- Relational data storage for structured movie and box office records
- Admin workflows for publishing updates and correcting records

## High-Level Flow

```mermaid
flowchart LR
  A["Admin Workflows"] --> B["FastAPI Backend"]
  C["Structured Movie + Box Office Data"] --> B
  B --> D["Public Website"]
  B --> E["News Pages + SEO Metadata"]
  B --> F["Charts, Search, Release Schedule"]
  D --> G["Visitors / Recruiters / Movie Audience"]
```

## Core Modules

- **Movie Layer**: title, release date, industry, language, poster, budget, totals
- **Daily Collections Layer**: date-wise domestic and overseas performance data
- **People Layer**: actors, actresses, directors, and connected filmographies
- **Charts Layer**: yearly, worldwide, and all-time ranking views
- **Release Schedule Layer**: future theatrical releases only
- **News Layer**: homepage news, article pages, trailer embeds, SEO metadata
- **Admin Layer**: movie updates, totals, credits, dates, and article publishing

## Frontend Notes

- Built using custom HTML, CSS, and JavaScript
- Responsive layouts for homepage, charts, movie pages, person pages, and news
- Lightweight rendering approach prioritizing speed and clarity

## Backend Notes

- FastAPI powers the REST endpoints and SEO-friendly content responses
- SQLAlchemy models store the structured records
- Admin endpoints support controlled live data updates

## SEO Notes

- News pages are designed with structured metadata and article-oriented rendering
- Public sitemap and internal linking improve discoverability
- Search Console and analytics are used to monitor indexing and engagement
