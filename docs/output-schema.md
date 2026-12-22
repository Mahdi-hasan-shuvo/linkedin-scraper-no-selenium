# Output Schema

Field reference for every data file in this repository.

| File | Produced by | Format |
|---|---|---|
| [`leads.csv`](#leadscsv) | Free script, `Leade_generation.py` | CSV |
| [`user_scrap/*.json`](#profile-json) | Premium build (sample output) | JSON |
| [`output/companee_important_person.json`](#company-and-key-people-json) | Premium build (sample output) | JSON |
| [`output/linkedin_jobs_output.json`](#job-search-json) | Premium build (sample output) | JSON |
| [`location_geoId.json`](#location-geo-ids) | Reference data | JSON |

Only `leads.csv` can be produced with the code in this repository. The JSON files are samples of what Premium builds return; see [Free vs Premium](../README.md#-free-vs-premium).

Field names below are written exactly as they appear in the files, including spelling and capitalisation, so you can use them directly in code.

Back to the [README](../README.md).

---

## `leads.csv`

Output of the free script.

- **Encoding:** UTF-8 with a byte-order mark (`utf-8-sig`), which Excel and Google Sheets read correctly.
- **Delimiter:** comma. Values containing commas are wrapped in double quotes.
- **Header:** written once, when the file is empty.
- **Write mode:** append. One row per person, written as soon as it is parsed.

| Column | Type | Description |
|---|---|---|
| `Profile Link` | string (URL) | Profile URL from the search result. LinkedIn may append `?miniProfileUrn=...`; the part before `?` is the clean URL. |
| `Name` | string | Name as displayed in search results |
| `Designation` | string | Headline or current job title |
| `Location` | string | Location as displayed in search results |

Reading it in Python:

```python
import csv

with open("leads.csv", encoding="utf-8-sig", newline="") as f:
    for row in csv.DictReader(f):
        print(row["Name"], "-", row["Designation"])
```

---

## Profile JSON

**Files:** `user_scrap/<public-id>.json`, one file per profile. Sample Premium output.

Top-level keys: `basic_info` (object) and `experience` (array).

### `basic_info`

| Field | Type | Description |
|---|---|---|
| `fullname` | string | Full display name |
| `first_name`, `last_name` | string | Name parts |
| `headline` | string | Profile headline |
| `public_identifier` | string | The ID in the profile URL |
| `profile_url` | string | Full profile URL |
| `profile_ID` | string | Internal profile identifier |
| `urn` | string | Internal profile URN |
| `about` | string | "About" section text |
| `location` | object | `country`, `city`, `full`, `country_code` |
| `is_creator`, `is_influencer`, `is_premium` | boolean | Account flags |
| `open_to_work` | boolean | Whether the member shows the open-to-work signal |
| `show_follower_count` | boolean | Whether follower count is displayed |
| `follower_count`, `connection_count` | integer or null | Counts when available |
| `email` | string or null | Email when available; `null` in all four samples |
| `websites` | array of strings | Websites listed on the profile; may be empty |
| `created_timestamp` | integer | Unix time in milliseconds |
| `profile_picture_url` | string or null | Present in some samples only |
| `background_picture_url` | string | Present in some samples only |

### `experience[]`

| Field | Type | Description |
|---|---|---|
| `title` | string | Job title |
| `company` | string | Company name |
| `duration` | string | Readable range, for example `Oct 2022 - Present · 3 yrs 5 mos` |
| `is_current` | boolean | Whether the role is ongoing |
| `start_date` | object | `year`, `month`. Missing from some entries |
| `end_date` | object | `year`, `month`. Present for past roles |
| `company_linkedin_url` | string | Company page URL. Missing from some entries |
| `company_id` | string | Numeric company ID. Missing from some entries |
| `location` | string | Optional |
| `employment_type` | string | Optional |
| `work_type` | string | Optional |

---

## Company and key people JSON

**File:** `output/companee_important_person.json`. Sample Premium output: an array with one object per company.

Each object has two keys: `Commpany_info` (object) and `employee_info` (array, may be empty).

### `Commpany_info`

| Field | Type | Description |
|---|---|---|
| `company_ID` | string | Numeric LinkedIn company ID |
| `company Name` | string | Company name |
| `description` | string | Company description |
| `website` | string | Company website |
| `number` | string | Phone number listed on the company page |
| `Location` | string | Headquarters location |
| `Specialties` | string | Listed specialties |
| `foundedOn` | string | Founding year |
| `Industry` | string | Industry |
| `followers` | string | Follower count |
| `employeeCountRange` | array of two strings | Lower and upper bound of the size band, for example `["501", "1000"]` |
| `Company url` | string | LinkedIn company page URL |

### `employee_info[]`

| Field | Type | Description |
|---|---|---|
| `name` | string | Person's name |
| `link` | string | Profile URL |
| `headline` | string | Profile headline |
| `location` | string | Location |
| `current_position` | string | Current role |

---

## Job search JSON

**File:** `output/linkedin_jobs_output.json`. Sample Premium output for one job search.

### `search_metadata`

| Field | Type | Description |
|---|---|---|
| `keywords` | string | Search keywords |
| `location` | string | Search location text |
| `total_results` | string | Result count as text, for example `9 results` |
| `search_date` | string | `YYYY-MM-DD HH:MM:SS` |

### `jobs[]`

| Field | Type | Description |
|---|---|---|
| `job_id` | string | LinkedIn job ID |
| `title` | string | Job title |
| `company` | string | Hiring company |
| `location` | string | Job location text |
| `work_type` | string | `Remote`, `Hybrid` or `On-site` |
| `listed_date` | string | `YYYY-MM-DD HH:MM:SS` |
| `apply_type` | string | For example `Easy Apply` |
| `applicant_status` | string or null | Applicant status when shown |
| `verification_status` | boolean | Whether the posting is marked verified |
| `actively_reviewing` | boolean | Whether the poster is actively reviewing applicants |
| `post_url` | string | Job posting URL |
| `company_logo` | string | Logo image URL |

### `summary`

Integer counts: `total_jobs_found`, `remote_jobs`, `hybrid_jobs`, `onsite_jobs`, `verified_jobs`, `easy_apply_jobs`.

---

## Location geo IDs

**File:** `location_geoId.json`. An array of 520 entries mapping a place name to the geo identifier LinkedIn uses in location filters.

```json
{ "Country": "United States", "Country_ID": "urn:li:geo:103644278" }
```

| Field | Type | Description |
|---|---|---|
| `Country` | string | Place name. Despite the field name, entries include regions (for example `EMEA`, `APAC`) and metropolitan areas as well as countries. |
| `Country_ID` | string | Geo URN in the form `urn:li:geo:<digits>` |

The free script does not read this file. It is included as reference data for location-filtered searches.

Looking up an ID in Python:

```python
import json

with open("location_geoId.json", encoding="utf-8-sig") as f:
    geo = {row["Country"]: row["Country_ID"] for row in json.load(f)}

print(geo["United States"])  # urn:li:geo:103644278
```
