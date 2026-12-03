# Gov App Graveyard

![Refresh workflow](https://github.com/azuriru3/gov-app-graveyard/actions/workflows/refresh.yml/badge.svg)

The Malaysian government has a [list of official apps](https://data.gov.my/data-catalogue/government_apps), more than 500 of them. I made a small dashboard to see how many are still being updated.

**[Open the dashboard](https://azuriru3.github.io/gov-app-graveyard/)**

## What it shows

- How many apps have not been updated in 1 year, and in 3 years or more
- A short list of important apps (health, disaster, food safety) that look abandoned
- For iPhone apps, a check of the update date in the list against what the App Store says

## How it works

Once a week, GitHub Actions downloads the official CSV, works out which apps look old, checks the iPhone ones with the iTunes Search API, and updates the page. The [design notes](docs/superpowers/specs/2026-07-05-gov-app-graveyard-design.md) explain the details.

Think I got an app wrong? [Tell me here](../../issues/new?template=correction.md). This is my own look at public data. It is not an official statement.

## Run it yourself

```bash
npm test          # run the tests
npm run generate  # download fresh data and rebuild data.json
npm run dev       # open the dashboard at http://localhost:8080
```
