[Handelsregister Unternehmensregister](https://apify.com/harvestedge/handelsregister-unternehmensregister?fpr=data)

🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🚜

🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽🌽

# Harvest Edge / German Handelsregister Scraper

🌱🌱🌱🌱🌱🌱🌱🌱🌱🌱🌱🌱🌱🌱🌱🌱🌱🌱🌱🌱🌱🌱🌱

🌽🌽🌽🌽🍆🌽🌽🌽🌽🌽🌽🌽🚜🌱🌱🌱🌱🌱🌱🌱🌱🌱🌱

Harvest Edge makes business information available to everyone!

## Overview

The 🇩🇪 **German Handelsregister Scraper** is an Apify Actor that extracts official company data from the German business register website:

👉 [https://www.unternehmensregister.de](https://www.unternehmensregister.de)

This scraper allows you to search for companies by name and collect structured registry data including court, registration number (HRB/HRA), EUID, company status, and last update date.

It provides a reliable, scalable, and automation-friendly way to extract company data from the German Handelsregister.

If you're working with German business data, this saves hours of manual lookup.

Ideal for **lead generation, company verification, compliance checks, and market research**.

Feel free to contact us at [combineharvesterdata@gmail.com](mailto:combineharvesterdata@gmail.com) with any product or feature requests!

---

## Features

- 🔍 Search companies by name (e.g. “McDonalds”, “Siemens”, “Startup GmbH”)
- 📄 Extracts official Handelsregister data directly from the source
- 🧠 Handles modern frontend quirks (React re-renders, dynamic DOM)
- 📑 Automatically paginates through search results
- 🔁 Deduplicates results across pages
- 🛠 Robust fallback logic for missing “Last update” fields
- ⚡ Fast and reliable Playwright-based scraping
- 🎯 Configurable number of pages to scrape

---

## SEO Keywords

German Handelsregister Scraper, Chamber of Commerce, Unternehmensregister API, Germany company database, HRB HRA lookup, German business registry scraper, company search Germany, EUID lookup, firm registry Germany, Apify scraper Germany, business intelligence Germany.

---

## Input

The actor accepts the following input:

| Key | Type | Description | Default | Required |
| --- | --- | --- | --- | --- |
| `search_term` | String | Company name or keyword to search | `"Hyatt"` | Yes |
| `max_pages` | Integer | Maximum number of result pages to scrape | `5` | No |

### Example Input

```
{
  "search_term": "McDonalds",
  "max_pages": 5
}
```

### Example Output

```
{
  "name": "McDonald's GmbH",
  "court": "District Court München",
  "hrb": "HRB 83869",
  "euid": "EUID: DED2601V.HRB83869",
  "status": "Status: Currently registered",
  "last_update": "09/03/2025"
}
```