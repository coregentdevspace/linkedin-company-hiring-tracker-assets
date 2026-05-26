<!-- =============================================================
     USER-FILL — only "Clone From" must be populated by you.
     The new-scraper-setup skill fills the other three lines from
     the slug (folder name) if they are left as <slug>/<repo-name>
     placeholders. Any line you populate with a real URL is
     preserved as-is — your value wins over the slug-derived one.

     Convention: GitHub repo name == slug == folder name.
     Override only when the new repo's name actually differs.
     ============================================================= -->

- Username/Actor:    coregent/linkedin-company-hiring-tracker
- Repository:        https://github.com/coregentdevspace/linkedin-company-hiring-tracker.git
- Clone From:        https://github.com/coregentdevspace/linkedin-jobs-hiring-signals-scraper.git
- Assets Repository: https://github.com/coregentdevspace/linkedin-company-hiring-tracker-assets.git

<!-- =============================================================
     SKILL-FILL — populated from the PRD by the new-scraper-setup skill.
     ============================================================= -->

# LinkedIn Company Hiring Tracker - Project Metadata

## Overview

An Apify actor that tracks open LinkedIn jobs for a list of companies and returns **one clean hiring-signal row per company** — total open roles, newest job date, top functions/locations, seniority and remote/hybrid mix, a 0–100 hiring-signal score, and optional change since the previous tracked run. It's a company-level hiring-intelligence tool (not a generic per-job scraper), with no LinkedIn login or cookies.

---

## Actor Information

### Actor Name
LinkedIn Company Hiring Tracker

### Description
Tracks open LinkedIn jobs for a watchlist of companies and returns one company-level hiring-signal row each — built so users can read hiring momentum without exporting thousands of individual job rows. A company-level signal actor, not a generic LinkedIn jobs scraper.

### Apify Actor ID
- **Username/Actor**: `coregent/linkedin-company-hiring-tracker`
- **Slug**: `linkedin-company-hiring-tracker`
- **Actor URL**: *(not yet created)*

### Owner
**Coregent / Coregent Digital Studio**

### Primary Data Source
Public LinkedIn company pages and the public LinkedIn jobs associated with each company. No login, cookies, user sessions, or private-profile data.

### Current Version
**1.0**

### SEO Actor Name
LinkedIn Company Hiring Tracker · Apify

### SEO Description
Monitor LinkedIn hiring for target companies — one row each: open roles, hiring change, top functions, seniority mix, locations, and sample jobs.

### Tagline
One clean hiring-signal row per company — a watchlist, not a raw job feed.

---

## Project Information

- **Project Name**: LinkedIn Company Hiring Tracker
- **Repository**: https://github.com/coregentdevspace/linkedin-company-hiring-tracker.git
- **Cloned From**: https://github.com/coregentdevspace/linkedin-jobs-hiring-signals-scraper.git
- **Assets Repository**: https://github.com/coregentdevspace/linkedin-company-hiring-tracker-assets.git

## Project Locations

### Local Development Paths
- **Primary**: `C:\coregent-devspace\linkedin-company-hiring-tracker`
- **Support**: `C:\coregent-devspace-support\linkedin-company-hiring-tracker`

### Documentation Paths
- **Docs**: `C:\coregent-devspace\docs\ai_projects\linkedin-scraper\linkedin-company-hiring-tracker`

---

## Technology Stack

| Layer | Choice |
|---|---|
| Runtime | Node.js 22 |
| Framework | Apify SDK + Crawlee |
| Fetching | HTTP-first on public LinkedIn company/jobs surfaces; browser only if HTTP extraction is blocked/insufficient |
| State | Apify named key-value store (per-company snapshots for change tracking) + default KV store for `RUN_SUMMARY` |
| Proxy | Apify Proxy (default); custom `proxyConfiguration` supported; rotate on 429/403/CAPTCHA |
| Output | Apify Dataset — one flat row per company (CSV-friendly, no nested objects) |
| Monetization | Pay Per Event — `company-result` (charged only after a valid company row is pushed) |

---

## Input UI Features

Company-first input (at least one of `companyUrls` / `companyNames` required). Key inputs:

| Field | Type | Default | Purpose |
|---|---|---|---|
| `companyUrls` | array<string> | `[]` | Primary input — LinkedIn company URLs (e.g. `https://www.linkedin.com/company/example/`). |
| `companyNames` | array<string> | `[]` | Convenience input — resolved to a public company URL where possible; unresolved names reported as failed inputs. |
| `maxCompanies` | integer | `100` | Cap companies processed per run (1–1000). |
| `maxJobsPerCompany` | integer | `250` | Cost/runtime cap on jobs scanned per company (1–1000); sets `jobs_scan_limited`. |
| `postedDate` | enum | `any` | `any` / `past24h` / `past7d` / `past30d` (source-side filter where available). |
| `includeJobSamples` | boolean | `true` | Add up to 3–5 sample job titles/URLs as flat fields (no per-job output). |
| `includeChangeTracking` | boolean | `true` | Compare to previous snapshot in a named KV store. |
| `stateStoreName` | string | `linkedin-company-hiring-tracker-state` | Named KV store holding per-company snapshots for scheduled runs. |
| `minOpenJobs` | integer | `0` | Save only companies with at least this many open jobs (post-aggregation filter). |
| `deduplicateCompanies` | boolean | `true` | Skip repeated companies (by ID → URL → slug → name). |
| `proxyConfiguration` | object | `{ useApifyProxy: true }` | Proxy settings. |

---

## Output Schema

**One flat dataset row per company** (see PRD §5 for full mapping/fallbacks). Fields:

- **Input echo**: `input_company_url`, `input_company_name`, `source_type`
- **Company identity**: `company_name`, `company_linkedin_url`, `company_slug`, `company_id`, `company_industry`, `company_size`, `company_headquarters`
- **Open-roles counts**: `open_jobs_total`, `jobs_scanned`, `jobs_scan_limited`, `newest_job_posted_at`, `oldest_job_posted_at`
- **Function mix**: `top_function_1..3` + `_count` (keyword-classified: engineering, data_ai, sales, marketing, product, customer_success, operations, finance, hr_recruiting, legal, other)
- **Location mix**: `top_location_1..2` + `_count`
- **Workplace mix**: `remote_jobs_count`, `hybrid_jobs_count`, `onsite_jobs_count`
- **Seniority mix**: `seniority_entry_count`, `seniority_mid_count`, `seniority_senior_count`, `seniority_manager_count`
- **Samples** (if enabled): `sample_job_title_1..3`, `sample_job_url_1..3`
- **Change tracking**: `previous_open_jobs_total`, `open_jobs_change`, `open_jobs_change_label` (increased/decreased/unchanged/first_seen)
- **Signal (derived, non-AI)**: `hiring_signal_score` (0–100), `hiring_signal_label` (Very strong/Strong/Moderate/Weak/No visible hiring), `reason_tags` (pipe-separated)
- **Status**: `scrape_status` (success/partial/no_jobs_found/failed), `error_message`, `scraped_at`

Run summary (`RUN_SUMMARY` in KV store) + `FAILED_INPUTS`: inputs_total, company_urls/names_total, companies_after_deduplication, successful/partial/failed_companies, raw_jobs_found, jobs_scanned, results_saved, duplicates_removed, filtered_out, charged_events, blocked_requests, retry_count, change_tracking_enabled, state_store_name, runtime_seconds, scraped_at.

---

## Setup Methods

### Clone from an existing Repository and Reconnect to New Repository

```bash
cd C:\coregent-devspace
git clone https://github.com/coregentdevspace/linkedin-jobs-hiring-signals-scraper.git linkedin-company-hiring-tracker
cd linkedin-company-hiring-tracker
git remote remove origin
git remote -v
git remote add origin https://github.com/coregentdevspace/linkedin-company-hiring-tracker.git
git remote -v
```

---

**Last Updated**: 2026-05-25
