# Configuration Guide

Everything you need to set up and run the free script, `Leade_generation.py`.

- [Settings](#settings)
- [Getting your LinkedIn cookie](#getting-your-linkedin-cookie)
- [How authentication works](#how-authentication-works)
- [Requests the script sends](#requests-the-script-sends)
- [Pagination and speed](#pagination-and-speed)
- [Error reference](#error-reference)

Back to the [README](../README.md).

---

## Settings

The script has no command-line options or config file. Open `Leade_generation.py` and edit the four variables at the top.

| Setting | Type | Default | Description |
|---|---|---|---|
| `company_link` | string | `"https://www.linkedin.com/company/unilever/"` | The company page to read people from. Use the public company URL, in the form `https://www.linkedin.com/company/<name>/`. |
| `output_file_name` | string | `"leads.csv"` | The CSV file to write. Rows are appended, so an existing file is extended and never overwritten. |
| `pagination_delay` | number | `5` | Seconds to pause after each page of ten results. |
| `cookies` | string | `''` (empty) | The `Cookie` header of your logged-in LinkedIn session. Required. |

Example:

```python
company_link = "https://www.linkedin.com/company/unilever/"
output_file_name = "unilever_leads.csv"
pagination_delay = 8
cookies = 'li_at=AQED...; JSESSIONID="ajax:1234567890123456789"; bcookie="v=2&..."'
```

Use **single quotes** around the cookie. The cookie itself contains double quotes, and the script needs them.

---

## Getting your LinkedIn cookie

You do this in a normal browser. It takes about a minute.

1. Log in to <https://www.linkedin.com/>.
2. Open DevTools: press `F12`, or right-click the page and choose **Inspect**.
3. Open the **Network** tab and reload the page.
4. Click any request whose domain is `www.linkedin.com`. Typing `voyager` in the filter box narrows the list.
5. In **Headers → Request Headers**, find the line that starts with `cookie:`.
6. Copy the whole value. It is long, often several thousand characters.
7. Paste it into the script between the single quotes of `cookies = '...'`.

Check that the pasted value contains both of these:

| Cookie | Looks like | Why it matters |
|---|---|---|
| `li_at` | `li_at=AQED...` | Identifies your logged-in session |
| `JSESSIONID` | `JSESSIONID="ajax:1234567890123456789"` | The script sends this value as the CSRF token |

### Keeping the cookie safe

- Treat it like your password. Anyone who has it can act as you on LinkedIn.
- Do not commit a copy of the script that contains your cookie. Check `git diff` before you push.
- Do not paste it into issues, chats or screenshots.
- To invalidate a cookie, sign out of LinkedIn in the browser you copied it from.

More in [SECURITY.md](../SECURITY.md).

### When to refresh it

Cookies expire, and they stop working when you sign out. If the script used to work and now fails with one of the errors below, copy a fresh cookie first.

---

## How authentication works

The search request is authenticated with two headers:

| Header | Value |
|---|---|
| `Cookie` | The full string from `cookies` |
| `Csrf-Token` | The `JSESSIONID` value without its quotes, for example `ajax:1234567890123456789` |

The script extracts the token with this pattern:

```python
re.findall(r'JSESSIONID="(.+?)"', cookies)[0]
```

That is why the double quotes around the `JSESSIONID` value must be present. Without them the pattern finds nothing and the script stops with an `IndexError`.

The company page lookup in step 1 sends no cookie at all.

---

## Requests the script sends

There are two kinds of request. Both go to `www.linkedin.com`. These are LinkedIn's internal, undocumented endpoints; LinkedIn does not support them for third-party use and can change them at any time.

### 1. Company ID lookup

```
GET https://www.linkedin.com/company/<name>/
```

- **Authentication:** none.
- **Purpose:** find the numeric organization ID.
- **How:** the script searches the returned HTML for `"objectUrn":"urn:li:organization:<digits>"` and keeps the digits.
- **Sent once** per run.

### 2. People search

```
GET https://www.linkedin.com/voyager/api/graphql
    ?variables=(start:<offset>,origin:COMPANY_PAGE_CANNED_SEARCH,
                query:(flagshipSearchIntent:SEARCH_SRP,
                       queryParameters:List(
                         (key:currentCompany,value:List(<companyID>)),
                         (key:resultType,value:List(PEOPLE))),
                       includeFiltersInResponse:false))
    &queryId=voyagerSearchDashClusters.<hash>
```

(Shown on several lines for reading. The script sends it as one line.)

- **Authentication:** `Cookie` and `Csrf-Token`, as described above.
- **Other headers:** `Accept: application/vnd.linkedin.normalized+json+2.1`, `X-Restli-Protocol-Version: 2.0.0`, plus browser-like headers.
- **`start`:** result offset. The script uses 0, 10, 20 … 990.
- **`queryId`:** an identifier for LinkedIn's internal search query. It is written into the script. If LinkedIn retires it, searches stop returning results until the script is updated.

**Response handling.** The script reads the `included` array of the JSON response and keeps every item whose `$type` is `com.linkedin.voyager.dash.search.EntityResultViewModel`:

| JSON field | CSV column |
|---|---|
| `navigationUrl` | Profile Link |
| `title.text` | Name |
| `primarySubtitle.text` | Designation |
| `secondarySubtitle.text` | Location |

---

## Pagination and speed

- Each request returns up to 10 people.
- The script always walks offsets 0 to 990, which is 100 requests and at most 1,000 people.
- After each request it sleeps for `pagination_delay` seconds.
- With the default of 5 seconds, a full pass takes roughly 8 to 10 minutes.
- The loop does not detect the end of the results. For a small company, stop it with `Ctrl+C` when no new rows appear.

To cover fewer pages, change the range in `paginateResults`:

```python
for page_no in range(0, 1000, 10):   # 0, 10, ... 990
```

For example, `range(0, 200, 10)` reads the first 200 results only.

A longer delay is slower and puts less load on your account. There is no built-in retry, proxy or rate-limit handling.

---

## Error reference

### Messages the script prints

| Message | Meaning | What to do |
|---|---|---|
| `Failed to open <company link>` | The company page request failed (network error) | Check your connection and the URL |
| `Company ID not found` | The page loaded but had no organization ID in it | Make sure the link is a `/company/` page; if LinkedIn returned a login or block page, wait and retry |
| `Checking facet: N/990` | Progress: the offset being requested | Informational |
| `Failed to open https://www.linkedin.com/voyager/api/graphql?...` | The search request failed or did not return JSON. The script moves on to the next offset | Usually an expired cookie. Copy a fresh one |
| `Waiting for N seconds` | Pause between pages | Informational |

If the script prints `Company ID not found` or `Failed to open <company link>`, it exits without writing anything.

### Python errors

| Error | Cause | What to do |
|---|---|---|
| `IndexError: list index out of range` | `cookies` is empty, or has no `JSESSIONID="..."` with double quotes | Paste the full cookie between single quotes |
| `TypeError: 'NoneType' object is not iterable` | The JSON response had no `included` array. The session is no longer valid, or the `queryId` has been retired | Refresh the cookie. If it still fails, open an issue |
| `AttributeError: 'NoneType' object has no attribute 'get'` | A result was missing its title, headline or location | Rows already written are kept. Open an issue and include the traceback |
| `ModuleNotFoundError: No module named 'requests'` | Dependency not installed | `pip install -r requirements.txt` |
| `PermissionError` on the CSV file | The output file is open in Excel or another program | Close it and run again |

When you report a problem, remove your cookie and any personal data from logs first. Use the [bug report form](https://github.com/Mahdi-hasan-shuvo/linkedin-scraper-no-selenium/issues/new/choose).
