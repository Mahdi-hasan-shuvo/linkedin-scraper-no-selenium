<div align="center">

<!-- HEADER BANNER -->
<img src="https://github.com/user-attachments/assets/08ae80f8-3a13-4652-9a32-a8153b4b7127" width="100%" alt="LinkedIn Scraper banner: All-Info Extractor, Lead Generation, Automation" />

<h1>LinkedIn Scraper for Python — No Selenium, No Browser</h1>

<p>
  <b>A lightweight LinkedIn data extraction script built on plain HTTP requests.</b><br/>
  Turn any company page into an employee lead list (CSV). Free, open source, one dependency.
</p>

<!-- BADGES -->
<p>
  <img alt="Python 3.x" src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white"/>
  <img alt="No Selenium" src="https://img.shields.io/badge/No-Selenium-red?style=for-the-badge&logo=selenium&logoColor=white"/>
  <img alt="Unofficial LinkedIn API" src="https://img.shields.io/badge/LinkedIn-Unofficial%20API-0a66c2?style=for-the-badge"/>
  <a href="LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/License-BSD--3-green?style=for-the-badge"/></a>
  <a href="https://github.com/Mahdi-hasan-shuvo/linkedin-scraper-no-selenium/commits/main"><img alt="Last commit" src="https://img.shields.io/github/last-commit/Mahdi-hasan-shuvo/linkedin-scraper-no-selenium?style=for-the-badge"/></a>
  <a href="https://github.com/Mahdi-hasan-shuvo/linkedin-scraper-no-selenium"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Mahdi-hasan-shuvo/linkedin-scraper-no-selenium?style=for-the-badge&color=ffd43b"/></a>
</p>

<!-- CALLS TO ACTION -->
<p>
  <a href="#-quick-start"><img alt="Get the free script" src="https://img.shields.io/badge/%E2%9A%A1%20Get%20the%20free%20script-0a66c2?style=for-the-badge"/></a>
  &nbsp;
  <a href="https://mahdi-hasan-shuvo.github.io/"><img alt="Request Premium or API access" src="https://img.shields.io/badge/%F0%9F%92%8E%20Request%20Premium%20%2F%20API%20access-7b2ff7?style=for-the-badge"/></a>
</p>

<p>
  <a href="#-demo">Demo</a> •
  <a href="#-free-vs-premium">Free vs Premium</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-configuration">Configuration</a> •
  <a href="#-how-it-works">How It Works</a> •
  <a href="#-premium--custom-development">Premium</a> •
  <a href="#-troubleshooting">Troubleshooting</a> •
  <a href="#-faq">FAQ</a> •
  <a href="#-contact--hire-me">Contact</a>
</p>

</div>

---

## ⚡ What is this?

**LinkedIn Scraper (No Selenium)** is a small Python LinkedIn scraper that calls LinkedIn's own web endpoints with the `requests` library instead of driving a browser. Give it a company page URL and your LinkedIn session cookie, and it writes that company's people to a CSV lead list: profile link, name, headline and location.

```
Company page URL  ──►  Leade_generation.py (requests)  ──►  leads.csv
```

- **No Selenium, no Playwright, no headless Chrome.** One dependency (`requests`), one file.
- **Easy to audit.** The whole scraper is under 120 lines of Python.
- **Two ways to use it.** Run the free script in this repository yourself, or ask the author for a Premium build or paid API when you need more data.

It is built for recruiters, sales teams, marketers and researchers who need a quick list of who works at a company.

> [!NOTE]
> This is an unofficial tool. It is not affiliated with, endorsed by, or supported by LinkedIn. Read [Responsible Use & Disclaimer](#-responsible-use--disclaimer) before you run it.

---

## 🎬 Demo

The free script running against a company page. Results print to the terminal and are appended to `leads.csv` as each page loads:

https://github.com/user-attachments/assets/fda17645-0905-4f99-8d16-4a663792f00c

---

## 📊 Free vs Premium

| | 🆓 **Free / Open Source** | 💎 **Premium / Custom** |
|---|---|---|
| **What it is** | The self-hosted script in this repository | Private builds, paid API access and custom projects from the author |
| **Price** | Free under the [BSD-3-Clause license](LICENSE) | Quoted per project |
| **How you get it** | `git clone` this repo | [Contact the author](#-contact--hire-me) |
| **Support** | Community, through [GitHub issues](https://github.com/Mahdi-hasan-shuvo/linkedin-scraper-no-selenium/issues) | Direct from the author |

### Feature comparison

**Legend:** ✅ included &nbsp;·&nbsp; 📄 sample output in this repo &nbsp;·&nbsp; 💬 offered on request (ask for a demo and scope) &nbsp;·&nbsp; ❌ not included

| Capability | 🆓 Free | 💎 Premium |
|---|:---:|:---:|
| Company employee search → lead list | ✅ | ✅ |
| Profile link, name, headline, location | ✅ | ✅ |
| CSV export | ✅ | ✅ |
| JSON output | ❌ | 📄 |
| Full profile data: about, experience, websites, follower and connection counts | ❌ | 📄 [`user_scrap/`](user_scrap) |
| Company details plus key people | ❌ | 📄 [`output/companee_important_person.json`](output/companee_important_person.json) |
| Job search with remote / hybrid / on-site summary | ❌ | 📄 [`output/linkedin_jobs_output.json`](output/linkedin_jobs_output.json) |
| Filter by keyword, location or industry | ❌ | 💬 |
| Contact details a member or company has made visible (email, phone) | ❌ | 💬 |
| Posts and activity | ❌ | 💬 |
| Outreach automation: connection requests, messages, inbox | ❌ | 💬 |
| Excel export | ❌ | 💬 |
| Paid API access | ❌ | 💬 |
| Custom integrations and data pipelines | ❌ | 💬 |

> [!IMPORTANT]
> Premium code is **not** in this repository. The sample files show the shape of the data a Premium build returns. Scope, pricing and delivery are agreed with the author for each project.

---

## 🆓 Free Version

> 📂 File: **`Leade_generation.py`**

The free script lists the people LinkedIn shows for one company and saves four fields per person:

| Field | Description |
|---|---|
| 🔗 **Profile Link** | URL of the LinkedIn profile |
| 👤 **Name** | Name as shown in search results |
| 💼 **Designation** | Headline or current job title |
| 📍 **Location** | Location as shown in search results |

### Limitations of the free version

- **One company per run.** Settings are edited at the top of the file; there is no command-line interface.
- **Needs your own LinkedIn session cookie.** Cookies expire, so you will need to refresh it from time to time.
- **Four fields, CSV only.** No emails, phone numbers, full profiles, posts or jobs.
- **Up to 1,000 results per company.** The script requests result offsets 0 to 990, ten people per request, which matches LinkedIn's usual ceiling for one people search.
- **No resume, retries, de-duplication or proxy support.** Each run appends to the output file.
- **It does not stop on its own when results run out.** Press `Ctrl+C` once new rows stop appearing.
- **It depends on an undocumented LinkedIn endpoint.** LinkedIn can change it at any time; see [Troubleshooting](#-troubleshooting).

---

## 🚀 Quick Start

**You need:** Python 3.8 or newer, a LinkedIn account you can log in to, and a desktop browser to copy your cookie once.

### Step 1 — Clone the repository

```bash
git clone https://github.com/Mahdi-hasan-shuvo/linkedin-scraper-no-selenium.git
cd linkedin-scraper-no-selenium
```

### Step 2 — Install the dependency

```bash
pip install -r requirements.txt
```

### Step 3 — Add your settings

Open `Leade_generation.py` and edit the four values at the top:

```python
company_link = "https://www.linkedin.com/company/unilever/"  # target company link
output_file_name = "my_leads.csv"  # output CSV file name
pagination_delay = 5  # delay in seconds before going to the next page
cookies = 'li_at=...; JSESSIONID="ajax:1234567890"; ...'  # your LinkedIn cookie
```

To get the cookie:

1. Log in to [linkedin.com](https://www.linkedin.com/) in Chrome, Edge or Firefox.
2. Open DevTools (`F12`) and go to the **Network** tab, then reload the page.
3. Click any request to `www.linkedin.com` and find **Request Headers → cookie**.
4. Copy the whole value and paste it between the **single quotes** of `cookies = '...'`.

The value must include `li_at` and `JSESSIONID="ajax:..."`. Keep the double quotes around the `JSESSIONID` value; the script reads its CSRF token from there. The full walkthrough is in [docs/configuration.md](docs/configuration.md).

> [!WARNING]
> Your cookie works like a password for your LinkedIn account. Never commit it, share it, or paste it into an issue. See [SECURITY.md](SECURITY.md).

### Step 4 — Run the scraper

```bash
python Leade_generation.py
```

You will see output in this format (placeholder data shown):

```text
Checking facet: 0/990
Profile Link: https://www.linkedin.com/in/jane-doe-example
Name: Jane Doe
Designation: Supply Chain Analyst at Example Corp
Location: Dhaka, Bangladesh

Waiting for 5 seconds
```

> [!TIP]
> The repository ships with a sample `leads.csv`, and the script **appends** to its output file. Set `output_file_name` to a new name, or delete the sample file, before your first run.

---

## 🔧 Configuration

All settings live at the top of `Leade_generation.py`.

| Setting | Default | What it does |
|---|---|---|
| `company_link` | `https://www.linkedin.com/company/unilever/` | The LinkedIn company page whose people you want |
| `output_file_name` | `leads.csv` | CSV file that results are appended to |
| `pagination_delay` | `5` | Seconds to wait between result pages |
| `cookies` | empty | Your LinkedIn `Cookie` header, used to authenticate the search requests |

A full pass over 1,000 results makes 100 requests. With the default 5-second delay that takes roughly 8 to 10 minutes. Raising the delay is slower and gentler on your account.

📖 More detail: [docs/configuration.md](docs/configuration.md) covers cookie setup, the requests the script sends, and every error message.

---

## 📦 Output

The free script writes one CSV file, encoded as UTF-8 with a byte-order mark so it opens cleanly in Excel and Google Sheets.

| Profile Link | Name | Designation | Location |
|---|---|---|---|
| `https://www.linkedin.com/in/jane-doe-example` | Jane Doe | Supply Chain Analyst at Example Corp | Dhaka, Bangladesh |
| `https://www.linkedin.com/in/john-roe-example` | John Roe | IT Business Partner | London, United Kingdom |

The rows above are placeholders. A real sample is in [`leads.csv`](leads.csv).

- The header row is written once, when the file is empty. Later runs append rows.
- LinkedIn may add a `?miniProfileUrn=...` suffix to profile links. The part before the `?` is the clean profile URL.

📖 Column and field reference for every data file in this repo: [docs/output-schema.md](docs/output-schema.md)

---

## 🧠 How It Works

```mermaid
flowchart LR
    A["Company page URL"] --> B["GET the public company page"]
    B --> C["Extract the company ID"]
    C --> D["GET LinkedIn people search<br/>authenticated with your cookie"]
    D --> E["Parse name, headline,<br/>location, profile link"]
    E --> F[("leads.csv")]
    E -->|"wait, then next 10 results"| D
```

1. **Find the company ID.** The script downloads the public company page (no login needed) and reads the numeric organization ID from it.
2. **Search that company's people.** It calls the same internal search endpoint the LinkedIn website uses (often called the Voyager API), sending your cookie and a CSRF token taken from `JSESSIONID`.
3. **Parse and save.** Each person in the JSON response becomes one CSV row.
4. **Paginate.** It waits `pagination_delay` seconds, then asks for the next ten results.

**Why no browser?**

- ✅ No Selenium, Playwright or browser driver to install and keep updated
- ✅ No headless Chrome using memory in the background
- ✅ Runs anywhere Python runs, including small servers
- ✅ Each page of results is a single HTTP request

---

## 💎 Premium & Custom Development

<div align="center">

<img src="assets/logo.svg" width="84" alt="LinkedIn Scraper (No Selenium) logo" />

**Need more than four fields? The author builds Premium versions, paid API access and custom LinkedIn data projects.**

<a href="https://mahdi-hasan-shuvo.github.io/"><img alt="Get pricing and a demo" src="https://img.shields.io/badge/%F0%9F%92%8E%20Get%20pricing%20%26%20a%20demo-7b2ff7?style=for-the-badge"/></a>
&nbsp;
<a href="https://github.com/Mahdi-hasan-shuvo"><img alt="Contact on GitHub" src="https://img.shields.io/badge/Contact%20on%20GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/></a>

</div>

### What Premium covers

| Option | What you get |
|---|---|
| **Premium scraper build** | A private version with the wider data set shown in the comparison table, delivered as code you run yourself |
| **Paid API access** | LinkedIn data returned over an API, so your app does not have to run the scraper |
| **Custom development** | A scraper, automation or data pipeline built to your requirements and connected to your own tools |
| **Business inquiries** | Volume work, ongoing data delivery and maintenance agreements |

Tell the author what data you need, how much of it, and how you want it delivered. Pricing is quoted for each project.

### Sample Premium outputs

These samples are in the repository. The snippets below show the structure with placeholder values.

<details>
<summary><b>Full profile</b> — <code>user_scrap/&lt;public-id&gt;.json</code></summary>

```json
{
  "basic_info": {
    "fullname": "Jane Doe",
    "headline": "Supply Chain Analyst at Example Corp",
    "public_identifier": "jane-doe-example",
    "profile_url": "https://www.linkedin.com/in/jane-doe-example",
    "location": { "country": "Bangladesh", "city": "Dhaka", "full": "Dhaka, Bangladesh", "country_code": "BD" },
    "about": "...",
    "is_premium": false,
    "open_to_work": false,
    "follower_count": 1250,
    "connection_count": 500,
    "email": null,
    "websites": []
  },
  "experience": [
    {
      "title": "Supply Chain Analyst",
      "company": "Example Corp",
      "duration": "Oct 2022 - Present · 3 yrs 5 mos",
      "start_date": { "year": 2022, "month": 10 },
      "is_current": true,
      "company_linkedin_url": "https://www.linkedin.com/company/example-corp/",
      "company_id": "0000000"
    }
  ]
}
```

</details>

<details>
<summary><b>Company details plus key people</b> — <code>output/companee_important_person.json</code></summary>

```json
{
  "Commpany_info": {
    "company_ID": "0000000",
    "company Name": "Example Manufacturing Ltd",
    "description": "...",
    "website": "https://www.example.com",
    "number": "...",
    "Location": "London England",
    "Specialties": "...",
    "foundedOn": "2011",
    "Industry": "Mechanical Or Industrial Engineering",
    "followers": "1694",
    "employeeCountRange": ["501", "1000"],
    "Company url": "https://www.linkedin.com/company/example"
  },
  "employee_info": [
    {
      "name": "John Roe",
      "link": "https://www.linkedin.com/in/john-roe-example",
      "headline": "Managing Director",
      "location": "London, United Kingdom",
      "current_position": "Managing Director at Example Manufacturing Ltd"
    }
  ]
}
```

</details>

<details>
<summary><b>Job search</b> — <code>output/linkedin_jobs_output.json</code></summary>

```json
{
  "search_metadata": {
    "keywords": "digital marketer",
    "location": "United Kingdom",
    "total_results": "9 results",
    "search_date": "2025-09-30 14:41:31"
  },
  "jobs": [
    {
      "job_id": "0000000000",
      "title": "Digital Marketing Manager",
      "company": "Example Corp",
      "location": "London Area, United Kingdom (Remote)",
      "work_type": "Remote",
      "listed_date": "2025-09-11 14:20:37",
      "apply_type": "Easy Apply",
      "verification_status": false,
      "post_url": "https://www.linkedin.com/jobs/view/0000000000",
      "actively_reviewing": true
    }
  ],
  "summary": {
    "total_jobs_found": 9,
    "remote_jobs": 6,
    "hybrid_jobs": 2,
    "onsite_jobs": 1,
    "verified_jobs": 0,
    "easy_apply_jobs": 6
  }
}
```

</details>

`location_geoId.json` is also included: 520 location names mapped to LinkedIn geo IDs, the identifiers LinkedIn uses for location filters.

---

## 📸 Gallery

<div align="center">

<img width="1255" height="929" alt="Infographic: 10 reasons to use LinkedIn Scraper" src="https://github.com/user-attachments/assets/f1c822cc-2a84-42ff-bd0e-d787950a5a53" />

<sub>The author's overview of the whole product family. The export formats beyond CSV and the items under "Pro Features" belong to Premium; the <a href="#-free-vs-premium">comparison table</a> shows what the free script includes.</sub>

</div>

---

## 🎯 Use Cases

| Who | How they use it |
|---|---|
| 🎯 **Sales teams** | List the people at a target account before outreach |
| 🔍 **Recruiters** | See who works at a company and in which roles |
| 📈 **Marketers** | Research prospects for B2B and account-based campaigns |
| 🎓 **Researchers** | Collect professional data for studies, within ethical and legal limits |
| 🤖 **Automation engineers** | Feed the CSV into a CRM, spreadsheet or data pipeline |

---

## 🔍 Troubleshooting

| What you see | Likely cause | What to do |
|---|---|---|
| `IndexError: list index out of range` as soon as the search starts | `cookies` is empty, or `JSESSIONID` is missing or has lost its double quotes | Paste the full cookie between single quotes and keep `JSESSIONID="ajax:..."` intact |
| `Company ID not found` | `company_link` is not a company page, or LinkedIn returned a login or block page | Use a URL like `https://www.linkedin.com/company/<name>/` and try again later |
| `Failed to open https://www.linkedin.com/...` | Network problem, or LinkedIn answered with something other than JSON, usually because the cookie has expired | Copy a fresh cookie from your browser |
| `TypeError: 'NoneType' object is not iterable` | The response had no results block: expired session, or LinkedIn changed its internal query ID | Refresh the cookie; if it still fails, [open an issue](https://github.com/Mahdi-hasan-shuvo/linkedin-scraper-no-selenium/issues) |
| `AttributeError: 'NoneType' object has no attribute 'get'` | A result had no headline or location, for example a hidden "LinkedIn Member" | Rows saved before the error are kept; report it in an issue |
| It keeps running but adds no new rows | The company has no more visible results | Press `Ctrl+C` |
| Duplicate rows in the CSV | The script appends on every run | Use a new `output_file_name` for each run |
| `ModuleNotFoundError: No module named 'requests'` | The dependency is not installed | Run `pip install -r requirements.txt` |
| LinkedIn shows a warning or asks you to verify | Too many requests from your account | Stop, wait, and raise `pagination_delay` |

The complete error reference is in [docs/configuration.md](docs/configuration.md#error-reference).

---

## ❓ FAQ

<details>
<summary><b>Is this an official LinkedIn API for Python?</b></summary>

No. It is an unofficial tool that calls the internal endpoints the LinkedIn website itself uses. It is not affiliated with LinkedIn, and LinkedIn can change those endpoints without notice.

</details>

<details>
<summary><b>Does it really work without Selenium or a browser?</b></summary>

Yes. The script only uses the `requests` library. You need a browser once, to log in and copy your cookie.

</details>

<details>
<summary><b>Do I need a LinkedIn account?</b></summary>

Yes. Looking up the company ID works without logging in, but the people search needs the cookie of a logged-in session.

</details>

<details>
<summary><b>Can the free script scrape full LinkedIn profiles, emails or phone numbers?</b></summary>

No. It saves four fields from search results: profile link, name, headline and location. Full profile data is part of Premium, and the repo includes sample output in <code>user_scrap/</code>.

</details>

<details>
<summary><b>How many profiles can I extract?</b></summary>

Up to 1,000 per company, ten per request. LinkedIn only shows you people your account is allowed to see, so the real number is often lower.

</details>

<details>
<summary><b>Can my LinkedIn account be restricted?</b></summary>

Yes, that is possible. Automated access is against LinkedIn's User Agreement and LinkedIn may limit or restrict accounts that do it. Keep the delay sensible and use the tool at your own risk.

</details>

<details>
<summary><b>Is scraping LinkedIn legal?</b></summary>

It depends on your country, the data you collect and what you do with it. This is not legal advice. Names, job titles and profile links are personal data, so laws such as the GDPR and CCPA can apply to how you store and use them.

</details>

<details>
<summary><b>It worked before and now it fails. Why?</b></summary>

Most often your cookie has expired. Less often LinkedIn has changed the internal query the script relies on. Check <a href="#-troubleshooting">Troubleshooting</a>, then open an issue.

</details>

<details>
<summary><b>How does this compare with Selenium scrapers and paid LinkedIn data APIs?</b></summary>

<br/>

| | This free script | Browser-automation scrapers | Hosted LinkedIn data APIs |
|---|---|---|---|
| Runs a browser | No | Yes | No, the vendor handles it |
| What you install | `requests` | A browser, a driver and a framework | An HTTP client and an API key |
| Cost | Free | Free libraries, more compute | Paid per record or credit |
| Uses your LinkedIn session | Yes | Usually | Usually not |
| Who fixes it when LinkedIn changes | You and the community | You and the community | The vendor |

</details>

<details>
<summary><b>How do I get Premium or API access?</b></summary>

Contact the author through the <a href="https://mahdi-hasan-shuvo.github.io/">portfolio</a> or <a href="https://github.com/Mahdi-hasan-shuvo">GitHub profile</a> and describe the data you need. See <a href="#-premium--custom-development">Premium & Custom Development</a>.

</details>

---

## 📁 Project Structure

```
linkedin-scraper-no-selenium/
│
├── 📄 Leade_generation.py     ← Free scraper script: company → employee lead list
├── 📄 requirements.txt        ← Python dependency (requests)
├── 📄 leads.csv               ← Sample output of the free script
├── 📄 location_geoId.json     ← 520 LinkedIn location → geo ID mappings
├── 📂 output/                 ← Sample Premium outputs: company + people, job search
├── 📂 user_scrap/             ← Sample Premium outputs: full profile JSON
├── 📂 docs/                   ← Configuration guide and output schema
├── 📂 assets/                 ← Logo and social preview image
├── 📂 .github/                ← Issue and pull request templates
├── 📄 CHANGELOG.md
├── 📄 CONTRIBUTING.md
├── 📄 SECURITY.md
├── 📄 LICENSE
└── 📄 README.md
```

---

## 🔒 Responsible Use & Disclaimer

> ⚠️ **For Educational & Research Purposes Only**
>
> This tool is intended for learning and research purposes.
> Scraping LinkedIn may violate their [Terms of Service](https://www.linkedin.com/legal/user-agreement).
> The author is **not responsible** for any misuse.
> **Use at your own risk and responsibility.**

If you use it:

- Use your own account and keep request rates low.
- Collect only the data you need, store it securely, and delete it when you are done.
- Respect privacy laws that apply to you, and honour requests from people who ask to be removed from your lists.
- Do not use the data for spam, harassment or discrimination.

---

## 🤝 Contributing

Bug reports, fixes and documentation improvements are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first; the short version is:

```bash
# 1. Fork the repository, then create a branch
git checkout -b feature/amazing-feature

# 2. Commit your changes
git commit -m "Add amazing feature"

# 3. Push and open a Pull Request 🎉
git push origin feature/amazing-feature
```

For major changes, please open an **Issue** first to discuss what you'd like to change. Security problems should be reported privately; see [SECURITY.md](SECURITY.md). Release history is in [CHANGELOG.md](CHANGELOG.md).

---

## 📜 License

Everything in this repository is released under the [BSD 3-Clause License](LICENSE). In short:

- ✅ You may use, modify and redistribute it, including commercially.
- 📌 You must keep the copyright notice and license text.
- 🚫 You may not use the author's name to endorse your own product without permission.
- ⚠️ It comes with no warranty.

Premium builds, API access and custom work are provided under separate terms agreed with the author.

---

## 📬 Contact & Hire Me

<div align="center">

Have a project in mind? Need custom scraping, automation, or data pipeline work?
I'm available for **freelance collaborations and paid projects**, and for pricing, API access and business inquiries about this tool.

<a href="https://mahdi-hasan-shuvo.github.io/"><img alt="Visit the portfolio" src="https://img.shields.io/badge/%F0%9F%8C%90%20Portfolio-mahdi--hasan--shuvo.github.io-0a66c2?style=for-the-badge"/></a>
&nbsp;
<a href="https://github.com/Mahdi-hasan-shuvo"><img alt="GitHub profile" src="https://img.shields.io/badge/GitHub-Mahdi--hasan--shuvo-181717?style=for-the-badge&logo=github&logoColor=white"/></a>

| Channel | Details |
|---------|---------|
| 🌐 **Portfolio** | [mahdi-hasan-shuvo.github.io](https://mahdi-hasan-shuvo.github.io/) |
| 💼 **GitHub** | [@Mahdi-hasan-shuvo](https://github.com/Mahdi-hasan-shuvo) |
| 📩 **Email** | [shuvobbhh@gmail.com](mailto:shuvobbhh@gmail.com) |
| 💬 **WhatsApp / Telegram** | [+8801616397082](https://wa.me/8801616397082) |

</div>

---

<div align="center">

> *"Quality work speaks louder than words. Let's build something remarkable together."*

**⭐ Star this repo if you found it useful — it means the world!**

Share it:
[X / Twitter](https://twitter.com/intent/tweet?text=LinkedIn%20Scraper%20for%20Python%20%E2%80%94%20no%20Selenium%2C%20no%20browser&url=https%3A%2F%2Fgithub.com%2FMahdi-hasan-shuvo%2Flinkedin-scraper-no-selenium) •
[LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2FMahdi-hasan-shuvo%2Flinkedin-scraper-no-selenium)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7b2ff7,50:00c8ff,100:0a66c2&height=120&section=footer&animation=fadeIn" width="100%" alt="" />

**Made with ❤️ and ☕ by [Mahdi Hasan Shuvo](https://mahdi-hasan-shuvo.github.io/)**

</div>
