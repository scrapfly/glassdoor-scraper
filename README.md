<p align="center">
  <a href="https://scrapfly.io/scrapers/glassdoor"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Glassdoor Scraper for Python. Jobs, salaries and reviews." width="100%">
  </picture></a>
</p>

# Glassdoor Scraper for Python

Find an employer with `find_companies`. Use the jobs, reviews or salaries URL for the specific section you want to read.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-glassdoor) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/glassdoor-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [glassdoor.py](glassdoor.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `find_companies` | `query` | None |
| `scrape_jobs` | `url` | `max_pages` |
| `scrape_reviews` | `url` | `max_pages` |
| `scrape_salaries` | `url` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py find_companies '{"query": "QUERY"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `find_companies`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "name": {"type": "string"},
      "id": {"type": "integer"},
      "shortName": {"type": "string"},
      "logoURL": {"type": ["string", "null"]},
      "websiteURL": {"type": ["string", "null"]}
    }
  }
}
```

<details>
<summary><code>scrape_jobs</code> · jobTitle, jobLink, job_location, jobSalary</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "jobTitle": {"type": ["string", "null"]},
      "jobLink": {"type": "string"},
      "job_location": {"type": ["string", "null"]},
      "jobSalary": {"type": ["string", "null"]},
      "jobDate": {"type": ["string", "null"]}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_reviews</code> · reviewId, ratingOverall, reviewDateTime, summary</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "reviewId": {"type": "integer"},
      "ratingOverall": {"type": "integer"},
      "reviewDateTime": {"type": "string"},
      "summary": {"type": "string"},
      "pros": {"type": ["string", "null"]},
      "cons": {"type": ["string", "null"]},
      "employer": {"type": "object"}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_salaries</code> · salaryCount, jobTitleCount, numPages, results</summary>

```json
{
  "type": "object",
  "properties": {
    "salaryCount": {"type": "integer"},
    "jobTitleCount": {"type": "integer"},
    "numPages": {"type": "integer"},
    "results": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "jobTitle": {
            "type": "object",
            "properties": {"text": {"type": "string"}}
          },
          "salaryCount": {"type": "integer"},
          "basePayStatistics": {
            "type": "object",
            "properties": {"percentiles": {"type": "array"}}
          }
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/glassdoor-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
