# PRD: LinkedIn Company Hiring Tracker

## 1. Metadata

- **Actor name:** LinkedIn Company Hiring Tracker
- **Short description:** Tracks open LinkedIn jobs for a list of companies and returns one hiring-signal row per company.
- **Main goal:** Help users identify company hiring momentum without exporting thousands of job rows manually.
- **Target users:** B2B sales teams, recruiters, staffing agencies, market researchers, PE/equity analysts, competitive intelligence teams.
- **Primary use cases:**
  - Identify companies actively hiring and likely growing.
  - Monitor hiring changes across a watchlist of target accounts.
  - Compare hiring focus by function, seniority, location, and remote/hybrid status.
  - Build sales/recruiting triggers from company-level hiring activity.
- **V1 positioning:** A company-level hiring signal actor, not a generic LinkedIn jobs scraper.
- **Pricing model recommendation:** Pay Per Event / pay-per-company-result. Charge only for valid saved company rows.
- **Core differentiator:** Returns one clean company-level hiring summary per company, including total open roles, newest job date, top functions, top locations, seniority mix, remote mix, and optional change since previous tracked run.

## 2. V1 Scope

### In Scope

- Accept LinkedIn company URLs as the primary input.
- Accept company names as a secondary convenience input, but only when a reliable public company URL can be resolved.
- Resolve each company to a stable LinkedIn company identifier where available.
- Discover public LinkedIn jobs associated with each company.
- Return one flat dataset row per company.
- Count total open jobs visible during the run.
- Aggregate jobs by:
  - function/category using lightweight keyword rules
  - seniority using title keywords
  - location
  - remote/hybrid/on-site signal where visible
- Capture the newest visible posting date and oldest visible posting date when available.
- Store a simple previous snapshot in a named Apify key-value store when change tracking is enabled.
- Compare current open-role count against the previous stored snapshot.
- Support basic filters:
  - maximum companies
  - maximum jobs checked per company
  - include/exclude remote jobs in aggregation
  - minimum open jobs for saving a company row
  - posted date filter where publicly available
- Deduplicate companies and job URLs.
- Push valid company-level rows progressively.
- Charge only after successful dataset push.
- Produce a run summary in key-value store.
- Support Apify proxy configuration.
- Avoid login, cookies, user sessions, DMs, private profiles, or account automation.

### Out of Scope

- Full generic job feed scraping as the main output.
- One dataset row per job as the default output.
- Login/cookie-based LinkedIn scraping.
- Scraping private profile data.
- Recruiter/contact extraction.
- Email discovery or website crawling.
- AI scoring or AI classification.
- Deep company enrichment beyond publicly visible company/job signals.
- Historical time-series charting beyond previous-run comparison.
- CRM integrations.
- Webhook delivery.
- Media/logo downloading.
- Multi-platform hiring comparison across Indeed, Glassdoor, Wellfound, etc.
- Complex boolean job search support.

## 3. Input Schema

| Field name | Type | Required | Default | Allowed values | Purpose | Validation logic | Scraping behaviour |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `companyUrls` | array of strings | Optional if `companyNames` is provided | `[]` | LinkedIn company URLs | Primary input list of companies to track | Must be valid LinkedIn company URLs, e.g. `https://www.linkedin.com/company/example/` | Each URL becomes one company tracking target |
| `companyNames` | array of strings | Optional if `companyUrls` is provided | `[]` | Plain company names | Convenience input when user does not have URLs | Trim whitespace; ignore blank values; cap length at 150 chars | Actor attempts public lookup/resolution; unresolved names are reported as failed inputs |
| `maxCompanies` | integer | Optional | `100` | `1–1000` | Limits number of companies processed per run | Clamp to max 1000; reject values below 1 | Stops processing new companies when limit is reached |
| `maxJobsPerCompany` | integer | Optional | `250` | `1–1000` | Controls cost and runtime per company | Clamp to max 1000; reject values below 1 | Stops scanning jobs for a company when limit is reached |
| `postedDate` | string enum | Optional | `any` | `any`, `past24h`, `past7d`, `past30d` | Limits jobs considered by recency where public LinkedIn filters allow it | Reject unsupported values | Applied during jobs discovery where possible; otherwise apply after extraction when date is visible |
| `includeJobSamples` | boolean | Optional | `true` | `true`, `false` | Include up to 5 sample job titles/URLs in flat fields | Boolean only | Adds sample fields without switching to per-job output |
| `includeChangeTracking` | boolean | Optional | `true` | `true`, `false` | Compare current company row with previous saved snapshot | Boolean only | Reads/writes company snapshot in named KV store |
| `stateStoreName` | string | Optional | `linkedin-company-hiring-tracker-state` | Valid Apify named KV store name | Stores previous company snapshots for scheduled runs | Trim; allow alphanumeric, dash, underscore; fallback to default if blank | Used only when `includeChangeTracking=true` |
| `minOpenJobs` | integer | Optional | `0` | `0–10000` | Save only companies with at least this many open jobs | Reject negative values | Filter applies after company aggregation |
| `deduplicateCompanies` | boolean | Optional | `true` | `true`, `false` | Avoid processing the same company more than once | Boolean only | Uses company ID, canonical URL, then normalized company name |
| `proxyConfiguration` | object | Optional | Apify default proxy | Apify proxy object | Controls proxy use | Must match Apify proxy config shape | Used for LinkedIn public requests |

Keep the input UI simple. Avoid adding filters that require extra page visits or login-only LinkedIn features.

## 4. Input Logic

1. Read `companyUrls` and `companyNames`.
2. Require at least one valid company URL or company name.
3. Normalize all URLs:
   - force HTTPS
   - remove tracking query parameters
   - remove trailing slashes except canonical company slug
   - normalize `/company/{slug}` URLs
4. Normalize company names:
   - trim whitespace
   - collapse repeated spaces
   - remove empty values
5. If both URLs and names are provided, process URLs first.
6. Apply `maxCompanies` after normalization and deduplication.
7. For each company:
   - resolve company slug and company ID where possible
   - discover public jobs associated with the company
   - scan up to `maxJobsPerCompany`
   - aggregate job-level facts into one company-level row
8. If one company fails, continue with the next company.
9. If a company name cannot be resolved to a LinkedIn company URL, mark it as a failed input in run summary.
10. Stop processing new companies once `maxCompanies` is reached.
11. Stop scanning jobs for a company once `maxJobsPerCompany` is reached.
12. Push partial successful results progressively so users receive usable output even if later companies fail.

## 5. Output Schema

One dataset item represents one company per run.

| Field name | Data type | Description | Source | Extraction / mapping logic | Fallback |
| --- | --- | --- | --- | --- | --- |
| `input_company_url` | string | Original company URL input | User input | Preserve cleaned input URL | `null` |
| `input_company_name` | string | Original company name input | User input | Preserve cleaned input name | `null` |
| `company_name` | string | LinkedIn company name | Company page or job result company label | Prefer company page title/name; fallback to job result company name | input name or `null` |
| `company_linkedin_url` | string | Canonical LinkedIn company URL | Company page / resolved URL | Normalize to canonical `/company/{slug}/` format | cleaned input URL |
| `company_slug` | string | LinkedIn company slug | Company URL | Extract from `/company/{slug}` | `null` |
| `company_id` | string | LinkedIn organization/company ID where visible | Public page/job search metadata | Extract numeric organization ID if exposed in public data/URLs | `null` |
| `company_industry` | string | Company industry if visible without extra login | Company page public data | Extract only if available in same company request | `null` |
| `company_size` | string | Company size if visible without extra login | Company page public data | Extract only if available in same company request | `null` |
| `company_headquarters` | string | HQ location if visible | Company page public data | Extract only if available in same company request | `null` |
| `open_jobs_total` | integer | Count of open jobs found/visible for company | Public LinkedIn jobs result count and/or collected job listings | Prefer displayed count if reliable; otherwise count collected unique jobs | `0` |
| `jobs_scanned` | integer | Number of job cards/details checked | Runtime counter | Count unique job records fetched for aggregation | `0` |
| `jobs_scan_limited` | boolean | Whether scan stopped due to `maxJobsPerCompany` | Runtime counter | True if more jobs appear available than scanned limit | `false` |
| `newest_job_posted_at` | string | Newest visible job posting date | Job card/detail | Normalize to ISO date when possible | `null` |
| `oldest_job_posted_at` | string | Oldest visible job posting date within scan | Job card/detail | Normalize to ISO date when possible | `null` |
| `top_function_1` | string | Most common inferred hiring function | Derived from job titles | Keyword-based classification | `null` |
| `top_function_1_count` | integer | Count for top function | Derived | Count classified jobs | `0` |
| `top_function_2` | string | Second most common inferred hiring function | Derived | Keyword-based classification | `null` |
| `top_function_2_count` | integer | Count for second function | Derived | Count classified jobs | `0` |
| `top_function_3` | string | Third most common inferred hiring function | Derived | Keyword-based classification | `null` |
| `top_function_3_count` | integer | Count for third function | Derived | Count classified jobs | `0` |
| `top_location_1` | string | Most common job location | Job card/detail | Normalize location text | `null` |
| `top_location_1_count` | integer | Count for top location | Derived | Count jobs by normalized location | `0` |
| `top_location_2` | string | Second most common job location | Job card/detail | Normalize location text | `null` |
| `top_location_2_count` | integer | Count for second location | Derived | Count jobs by normalized location | `0` |
| `remote_jobs_count` | integer | Count of jobs inferred as remote | Job title/location/workplace type | Keyword/location/workplace matching | `0` |
| `hybrid_jobs_count` | integer | Count of jobs inferred as hybrid | Job title/location/workplace type | Keyword/location/workplace matching | `0` |
| `onsite_jobs_count` | integer | Count of jobs inferred as on-site | Job title/location/workplace type | Explicit workplace type or default if location present and not remote/hybrid | `0` |
| `seniority_entry_count` | integer | Count of entry/junior jobs | Job title | Keyword rules | `0` |
| `seniority_mid_count` | integer | Count of mid-level jobs | Job title | Default classification when no senior/lead/manager keyword | `0` |
| `seniority_senior_count` | integer | Count of senior/staff/principal/lead jobs | Job title | Keyword rules | `0` |
| `seniority_manager_count` | integer | Count of manager/director/head roles | Job title | Keyword rules | `0` |
| `sample_job_title_1` | string | Sample current job title | Job result | Include only if `includeJobSamples=true` | `null` |
| `sample_job_url_1` | string | Sample job URL | Job result | Canonical job URL | `null` |
| `sample_job_title_2` | string | Sample current job title | Job result | Include only if available | `null` |
| `sample_job_url_2` | string | Sample job URL | Job result | Canonical job URL | `null` |
| `sample_job_title_3` | string | Sample current job title | Job result | Include only if available | `null` |
| `sample_job_url_3` | string | Sample job URL | Job result | Canonical job URL | `null` |
| `previous_open_jobs_total` | integer | Previous tracked open job count | Named KV snapshot | Read before writing current snapshot | `null` |
| `open_jobs_change` | integer | Current minus previous open jobs | Derived | `open_jobs_total - previous_open_jobs_total` | `null` |
| `open_jobs_change_label` | string | Simple change label | Derived | `increased`, `decreased`, `unchanged`, `first_seen` | `first_seen` |
| `hiring_signal_score` | integer | Simple 0–100 signal score | Derived | See scoring section | `0` |
| `hiring_signal_label` | string | Human-readable signal label | Derived | `Very strong`, `Strong`, `Moderate`, `Weak`, `No visible hiring` | `No visible hiring` |
| `reason_tags` | string | Pipe-separated reason tags | Derived | Flat string, e.g. `many_open_roles|hiring_increased|engineering_heavy` | `""` |
| `source_type` | string | Input mode used | Runtime | `company_url` or `company_name` | `company_url` |
| `scrape_status` | string | Result status for this company | Runtime | `success`, `partial`, `no_jobs_found`, `failed` | `failed` |
| `error_message` | string | Error details for partial/failed company | Runtime | Short safe error text | `null` |
| `scraped_at` | string | ISO timestamp of scrape | Runtime | Current UTC timestamp | current timestamp |

## 6. Output Mapping Logic

- `company_linkedin_url`, `company_slug`, and `company_id` should be resolved before jobs are scanned.
- Prefer stable numeric company/organization ID for job search when available.
- If company ID is not visible, use public jobs/company association available from company page or company jobs URL.
- `open_jobs_total` should prefer the public result count only if it appears reliable and tied to the specific company. If not, use the count of unique collected jobs.
- Job dates often appear as relative strings such as “1 day ago” or “2 weeks ago”. Convert obvious relative dates into ISO dates using the run date. If ambiguous, leave date fields as `null`.
- Function classification should be simple keyword matching against job titles:
  - engineering: engineer, developer, software, devops, platform, backend, frontend, full stack, data engineer
  - data_ai: data scientist, analyst, machine learning, AI, analytics, BI
  - sales: sales, account executive, business development, SDR, BDR
  - marketing: marketing, growth, content, SEO, brand, demand generation
  - product: product manager, product owner, product designer
  - customer_success: customer success, support, implementation, solutions consultant
  - operations: operations, supply chain, logistics, procurement
  - finance: finance, accountant, controller, FP&A
  - hr_recruiting: HR, people, recruiter, talent acquisition
  - legal: legal, counsel, compliance
  - other: no rule matched
- Seniority classification should be keyword-based from job title:
  - entry: intern, graduate, junior, associate
  - senior: senior, sr, staff, principal, lead
  - manager: manager, director, head of, VP, vice president
  - mid: default when no seniority keyword matches
- Remote/hybrid/on-site classification:
  - remote if workplace type says remote or title/location contains remote
  - hybrid if workplace type says hybrid or title/location contains hybrid
  - on-site if explicitly on-site or if location is present and not remote/hybrid
- Keep `reason_tags` flat and pipe-separated for CSV friendliness.
- Update the previous snapshot only after the current company row is successfully pushed and charged.

## 7. Optional Scoring / Quality Logic

Use a simple non-AI `hiring_signal_score` because this actor’s commercial value is the signal, not just raw job counts.

### Score range

`0–100`

### Formula

Start at `0`.

Add:

- `+40` if `open_jobs_total >= 50`
- `+30` if `open_jobs_total` is `20–49`
- `+20` if `open_jobs_total` is `5–19`
- `+10` if `open_jobs_total` is `1–4`
- `+20` if `open_jobs_change >= 10`
- `+10` if `open_jobs_change` is `1–9`
- `+10` if `newest_job_posted_at` is within last 7 days
- `+10` if at least 3 functions have open roles
- `+10` if manager/senior roles are present and count >= 5
- `+5` if remote or hybrid roles are present

Cap at `100`.

If no previous snapshot exists, ignore the change component and add reason tag `first_seen`.

### Label mapping

- `80–100`: `Very strong`
- `60–79`: `Strong`
- `35–59`: `Moderate`
- `1–34`: `Weak`
- `0`: `No visible hiring`

### Reason tag examples

- `many_open_roles`
- `moderate_open_roles`
- `few_open_roles`
- `hiring_increased`
- `hiring_decreased`
- `first_seen`
- `fresh_jobs`
- `multi_function_hiring`
- `engineering_heavy`
- `sales_heavy`
- `senior_hiring`
- `remote_or_hybrid_roles`
- `scan_limited`

## 8. Filtering Logic

Filters apply after company aggregation unless the source supports a cheap pre-filter.

- `postedDate`
  - Apply at source search level where LinkedIn public filters allow it.
  - If not available, collect visible dates and apply after extraction where possible.
  - Jobs with missing posted dates should remain included when `postedDate=any`; for date-specific filters, include them only if they came from a source-filtered result page.
- `minOpenJobs`
  - Apply after `open_jobs_total` is calculated.
  - Filtered-out company rows are not pushed to dataset and are not charged.
  - Count filtered rows in `filtered_out`.
- `maxJobsPerCompany`
  - Runtime limit, not a filter.
  - If reached, set `jobs_scan_limited=true` and add `scan_limited` reason tag.
- `includeJobSamples`
  - Controls whether sample job fields are populated.
  - Does not affect counts or scoring.

Missing values should not crash the run. Missing company metadata should produce `null`, not failed rows, if the company’s jobs can still be tracked.

## 9. Deduplication Logic

### Company deduplication priority

1. `company_id`
2. canonical `company_linkedin_url`
3. normalized `company_slug`
4. normalized `company_name`

### Job deduplication priority

1. LinkedIn job ID extracted from job URL
2. canonical job URL
3. normalized `job_title + company_id + location`

### Normalization rules

- Lowercase for comparison.
- Trim whitespace.
- Remove URL query strings.
- Remove trailing slashes.
- Collapse repeated spaces.
- Decode URL-encoded slugs where safe.
- Strip LinkedIn tracking parameters.

### Merge rules

- If duplicate companies are provided, process only once.
- Prefer the record with company URL over company-name-only input.
- For duplicate jobs, keep the version with more populated fields.
- Do not push duplicate company rows.
- Do not charge duplicates.
- Count skipped duplicates in `duplicates_removed`.

## 10. Scraping and Runtime Strategy

- V1 should prefer public LinkedIn pages/endpoints that do not require login.
- Do not use browser automation unless HTTP extraction is blocked or insufficient.
- Start with conservative concurrency:
  - 2–5 companies in parallel
  - low per-company job-page concurrency
- Avoid opening every job detail page by default.
- Use job search/card data for counts, title, location, company, workplace type, and date wherever possible.
- Visit job detail pages only if needed for missing fields and only within `maxJobsPerCompany`.
- Stop scanning once `maxJobsPerCompany` is reached.
- Push each company result as soon as aggregation is complete.
- Retry transient failures with exponential backoff.
- Do not retry indefinitely; cap retries per request.
- Preserve partial company rows when some pages fail but enough data was collected.
- Keep memory small by aggregating counts as jobs are processed instead of storing large job arrays.
- Avoid downloading images, logos, or media.
- Avoid expensive enrichment in V1.

## 11. Proxy and Blocking Strategy

- Use Apify proxy by default for LinkedIn requests.
- Allow user-provided `proxyConfiguration`.
- Rotate proxy after repeated 429, 403, CAPTCHA, or connection-block patterns.
- Use retries with backoff and jitter.
- Log blocked requests and increment `blocked_requests`.
- Do not require LinkedIn cookies or login.
- Do not automate user accounts.
- Use polite request pacing to reduce blocking.
- If one company is blocked, mark it partial/failed and continue with the next company.
- Return partial results where possible rather than failing the whole run.
- Surface blocking rate in run summary so pricing/proxy decisions can be adjusted.

## 12. Dataset Push and Event Charging Logic

- Push only valid, unique company-level rows.
- A valid row must contain at least one of:
  - `company_linkedin_url`
  - `company_id`
  - `company_name`
- Charge only after successful dataset push.
- Do not charge for failed inputs.
- Do not charge for duplicate companies.
- Do not charge for filtered-out rows.
- Do not charge for intermediate job rows because V1 output is company-level.
- Suggested event name: `company-result`
- `charged_events` must equal the number of successfully pushed and charged company rows.
- If a company row has `scrape_status=partial` but still provides useful company-level hiring data, it can be pushed and charged.
- If a row has `scrape_status=failed`, do not push it to the main dataset; include failure details in run summary.

## 13. Run Summary

Store the summary in the Apify key-value store under key:

```text
RUN_SUMMARY
```

Suggested summary object:

```json
{
  "actor_name": "LinkedIn Company Hiring Tracker",
  "inputs_total": 25,
  "company_urls_total": 20,
  "company_names_total": 5,
  "companies_after_deduplication": 23,
  "successful_companies": 20,
  "partial_companies": 2,
  "failed_companies": 1,
  "raw_jobs_found": 1840,
  "jobs_scanned": 950,
  "results_saved": 22,
  "duplicates_removed": 2,
  "filtered_out": 1,
  "charged_events": 22,
  "blocked_requests": 3,
  "retry_count": 8,
  "change_tracking_enabled": true,
  "state_store_name": "linkedin-company-hiring-tracker-state",
  "runtime_seconds": 312,
  "scraped_at": "2026-05-25T00:00:00.000Z"
}
```

Also include failed input details in a separate summary array or KV key if practical:

```text
FAILED_INPUTS
```

## 14. Example Input

```json
{
  "companyUrls": [
    "https://www.linkedin.com/company/atlassian/",
    "https://www.linkedin.com/company/canva/"
  ],
  "companyNames": [],
  "maxCompanies": 100,
  "maxJobsPerCompany": 250,
  "postedDate": "past30d",
  "includeJobSamples": true,
  "includeChangeTracking": true,
  "stateStoreName": "linkedin-company-hiring-tracker-state",
  "minOpenJobs": 1,
  "deduplicateCompanies": true,
  "proxyConfiguration": {
    "useApifyProxy": true
  }
}
```

## 15. Example Output

```json
{
  "input_company_url": "https://www.linkedin.com/company/atlassian/",
  "input_company_name": null,
  "company_name": "Atlassian",
  "company_linkedin_url": "https://www.linkedin.com/company/atlassian/",
  "company_slug": "atlassian",
  "company_id": "1679",
  "company_industry": "Software Development",
  "company_size": "10001+ employees",
  "company_headquarters": "Sydney, NSW",
  "open_jobs_total": 148,
  "jobs_scanned": 148,
  "jobs_scan_limited": false,
  "newest_job_posted_at": "2026-05-24",
  "oldest_job_posted_at": "2026-04-28",
  "top_function_1": "engineering",
  "top_function_1_count": 54,
  "top_function_2": "sales",
  "top_function_2_count": 22,
  "top_function_3": "product",
  "top_function_3_count": 16,
  "top_location_1": "Sydney, NSW",
  "top_location_1_count": 38,
  "top_location_2": "San Francisco, CA",
  "top_location_2_count": 21,
  "remote_jobs_count": 18,
  "hybrid_jobs_count": 42,
  "onsite_jobs_count": 88,
  "seniority_entry_count": 5,
  "seniority_mid_count": 76,
  "seniority_senior_count": 49,
  "seniority_manager_count": 18,
  "sample_job_title_1": "Senior Software Engineer",
  "sample_job_url_1": "https://www.linkedin.com/jobs/view/1234567890/",
  "sample_job_title_2": "Product Manager",
  "sample_job_url_2": "https://www.linkedin.com/jobs/view/1234567891/",
  "sample_job_title_3": "Enterprise Account Executive",
  "sample_job_url_3": "https://www.linkedin.com/jobs/view/1234567892/",
  "previous_open_jobs_total": 121,
  "open_jobs_change": 27,
  "open_jobs_change_label": "increased",
  "hiring_signal_score": 95,
  "hiring_signal_label": "Very strong",
  "reason_tags": "many_open_roles|hiring_increased|fresh_jobs|multi_function_hiring|engineering_heavy|senior_hiring|remote_or_hybrid_roles",
  "source_type": "company_url",
  "scrape_status": "success",
  "error_message": null,
  "scraped_at": "2026-05-25T00:00:00.000Z"
}
```

## 16. Development Phases

1. **Core input handling and company normalization**
   - Parse URLs/names.
   - Normalize and deduplicate companies.
   - Resolve company slug/ID where possible.

2. **Company jobs discovery**
   - Discover public LinkedIn jobs for each company.
   - Collect job cards/results up to `maxJobsPerCompany`.
   - Avoid login and cookies.

3. **Aggregation and output normalization**
   - Produce one flat company row.
   - Aggregate counts by function, seniority, location, and remote/hybrid/on-site.
   - Populate sample job fields.

4. **Filtering, deduplication, and scoring**
   - Apply `minOpenJobs`.
   - Deduplicate jobs and companies.
   - Add signal score, labels, and reason tags.

5. **Change tracking**
   - Read previous snapshot from named KV store.
   - Calculate open-job change.
   - Write current snapshot after successful push.

6. **Runtime/proxy hardening**
   - Add retries, backoff, block detection, proxy rotation, and partial failure handling.

7. **Dataset charging and run summary**
   - Push only valid unique company rows.
   - Charge `company-result` only after push.
   - Write `RUN_SUMMARY`.

8. **Store listing / README polish**
   - Position as a company hiring signal tracker, not a generic jobs scraper.
   - Include examples for sales, recruiting, and analyst use cases.

## 17. Acceptance Criteria

- Actor accepts multiple LinkedIn company URLs.
- Actor accepts company names and attempts resolution without login.
- Actor processes at least 100 companies in one run under normal conditions.
- `maxCompanies` stops company processing correctly.
- `maxJobsPerCompany` stops job scanning per company correctly.
- Output produces one flat row per company.
- Output is CSV-friendly with no nested objects.
- Core fields populate where publicly available:
  - company name
  - company URL
  - open jobs total
  - jobs scanned
  - top functions
  - top locations
  - seniority counts
  - remote/hybrid/on-site counts
  - scraped timestamp
- `minOpenJobs` filter works and filtered rows are not pushed or charged.
- Company deduplication works across repeated URLs and repeated names.
- Job deduplication works across repeated job URLs/IDs.
- No LinkedIn login, cookies, user account automation, or private data scraping is required.
- Partial failures return usable successful company rows.
- Blocked requests are counted in run summary.
- `company-result` event count matches saved dataset rows.
- Duplicates, failed inputs, and filtered-out rows are not charged.
- Change tracking works across scheduled runs when `includeChangeTracking=true`.
- Actor is ready to reuse for future variants such as “LinkedIn Competitor Hiring Monitor” and “LinkedIn Hiring Growth Lead Finder”.

## 18. Future Features

- Per-job output mode as optional secondary dataset.
- Advanced company-name resolution using a search provider.
- More detailed company enrichment.
- Technology/skill extraction from job descriptions.
- Salary parsing.
- Department/function taxonomy customization.
- Scheduled trend reports.
- CSV-ready account scoring for B2B sales teams.
- Integration preset for CRM upload.
- Multi-platform hiring tracker using LinkedIn + Indeed + Greenhouse + Lever.
- AI-generated hiring summary.
- Slack/email alerting when a company’s open jobs increase above a threshold.
- Watchlist management through named KV store.
- MCP/API wrapper for agents and dashboards.

## 19. Apify Store Positioning Notes

- **Recommended store title:** LinkedIn Company Hiring Tracker
- **300-character Apify description:** Track hiring signals from LinkedIn company pages. Paste company URLs or names and get one clean row per company: open roles, newest job, top functions, locations, seniority mix, remote/hybrid count, and change since last run. Built for sales, recruiters, analysts, and competitor monitoring.
- **Suggested SEO title:** LinkedIn Company Hiring Tracker — Track Open Roles by Company
- **Suggested SEO description:** Monitor LinkedIn hiring activity for target companies. Export company-level hiring signals including open job count, hiring change, top functions, seniority mix, locations, and sample roles.
- **Main keywords:** LinkedIn company hiring tracker, LinkedIn jobs by company, hiring signals scraper, LinkedIn hiring monitor, company job tracker, B2B sales signals, recruiting intelligence, competitor hiring tracker.
- **Pricing recommendation:** Start around `$3–$6 per 1,000 company results` if runtime is low. If each company requires scanning many job pages, use a higher company-result price or add a separate high-volume tier. Do not charge per scanned job in V1 unless job-level rows are added later.
- **Why users choose this actor:** They do not want a raw job feed. They want a watchlist-ready company signal: who is hiring, where, in which functions, and whether hiring is increasing.
