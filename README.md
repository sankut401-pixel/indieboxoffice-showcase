# IndieBox Office Showcase

Built and deployed a production-style analytics platform for real-time Indian box office tracking.

## At A Glance

- Product: Real-time Indian box office analytics platform
- Platform: Public web product with admin-managed data workflows
- Focus Areas: Collections, charts, filmographies, comparisons, editorial news
- Stack: FastAPI, SQLite, SQLAlchemy, JavaScript, Render

## Demo

- Live product: [indieboxoffice.in](https://indieboxoffice.in)

## Overview

IndieBox Office is a real-time box office tracking platform focused on Indian cinema. It surfaces daily collections, weekend performance, worldwide totals, actor-linked filmographies, release schedules, comparison views, and editorial news in a clean public interface designed for fast browsing and repeat use.

This repository is a **public-facing showcase** for the product. It highlights the live experience, architecture, feature design, and UI while keeping the production source code private.

## Why This Project Stands Out

Designed as a production-ready analytics platform rather than a demo project, IndieBox Office combines structured data workflows, admin-driven content management, SEO-ready news publishing, and a lightweight frontend built for performance.

## Features

- Real-time daily box office tracking for running films
- Weekend collection tracking and year-wise performance charts
- Domestic, overseas, worldwide, and all-time records
- Movie pages with box office totals and day-wise runs
- Actor, actress, and director discovery through connected filmographies
- Release schedule for upcoming theatrical titles
- Showdown pages for side-by-side movie performance comparisons
- Editorial news system with article pages and trailer embeds
- Search for movies and people
- Admin-controlled workflows for managing movies, collections, credits, and news

## Tech Stack

### Frontend

- HTML5
- CSS3
- JavaScript (optimized for performance without heavy frameworks)

### Backend

- Python
- FastAPI
- Pydantic

### Data Layer

- SQLite
- SQLAlchemy ORM

### Deployment And Product Tooling

- Render
- GitHub
- Google Analytics 4
- Google Search Console

## Screenshots

### Homepage

![Homepage](./screenshot/home-mobile.jpg)

### Charts

![Charts](./screenshot/charts-mobile.jpg)

### Showdowns

![Showdowns](./screenshot/showdowns-mobile.jpg)

### All-Time Records

![All-Time Records](./screenshot/all-time-mobile.jpg)

## How It Works

1. Movie metadata, box office totals, daily collections, credits, and release schedules are stored in a structured database.
2. A FastAPI backend exposes APIs for the homepage, charts, movie pages, people pages, release schedule, search, comparisons, and news.
3. The frontend consumes these APIs and renders a lightweight public interface focused on speed and clarity.
4. Admin workflows are used to update collections, credits, release changes, posters, and editorial content without directly editing raw records.
5. News pages are published with SEO-friendly metadata and article structure to improve discoverability on search engines.

## Challenges Solved

- Structuring frequently changing entertainment data into a reliable public product
- Managing movies, people, schedules, totals, and editorial content under one system
- Supporting SEO-friendly article publishing inside a custom lightweight stack
- Building a searchable analytics experience without relying on a heavy frontend framework
- Designing a product that feels operational and public-facing rather than static or portfolio-only

## Future Scope

- Richer interactive collection charts and visual analytics
- User watchlists, alerts, and saved comparisons
- Deeper historical data coverage across more industries and eras
- Automated reporting and social-content workflows
- Broader editorial tooling for faster newsroom-style publishing

## Architecture

See [ARCHITECTURE.md](./ARCHITECTURE.md) for a concise product and system overview.

## Security And Repository Scope

- This repository is intentionally limited to showcase material only.
- Production source code, database files, admin internals, and operational credentials are not included.
- The live product can be explored through the public demo, while implementation details remain private.

## Portfolio Note

Private source code is available selectively on request where appropriate, but this repository is designed to showcase the product without exposing the operational codebase.
