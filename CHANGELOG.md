# Changelog

Updates to the [Google Trends Scraper](https://apify.com/data_xplorer/google-trends-fast-scraper?fpr=6vi1cs) Actor used by this repository. Click **Watch > Custom > Releases** at the top of the page to be notified of new ones.

## Actor v2.14 (2026-12-01)

- New: related queries for any keyword. Add `"fetchRelatedQueries": true` to the input and each result gets `related_queries`, with the top related searches and the rising ones, including Google's growth figure (`+3,050%`) and **Breakout** searches. Same result, same price.
- New: departments and metro areas. With a country selected, `"fetchRegionalData": true` now also returns `department_data`: departments in France, metro areas in the US, sub-regions elsewhere.
- More complete results: when Google refuses a request, the Actor retries it from a new IP. If one part still cannot be retrieved, the rest of the result is kept and the `error` field says which part is missing.
- This repository's scripts are unchanged and keep working.

## Actor v2.13 (2026-11-18)

- New Server mode: call the Actor over HTTP and get the results directly in the response, without starting a run or reading a dataset. `GET https://data-xplorer--google-trends-fast-scraper.apify.actor/keyword?keyword=bitcoin&geo=US` or `/trending?trendingSearchesCountry=FR`, with your Apify token in the `Authorization: Bearer` header. Same fields and same results as a run.
- Regular runs, and this repository's scripts, are unchanged.

## Actor v2.12 (2026-11-17)

- Trending searches: when Google answers slowly through one IP, the Actor now switches to another IP after 12 seconds instead of 30, so slow runs finish much sooner. No change to the input or the output.

## Actor v2.11 (2026-11-16)

- Keywords with too few searches now come back within seconds with a plain-words `error` field ("Not enough search volume on Google Trends for ..."), instead of retrying for over a minute and sometimes hitting the run timeout.
- When Google limits requests, the run stops cleanly before its timeout with an explanation in `error`.

## Actor v2.10 (2026-11-06)

- Trending searches work again after Google changed its Trending page on 2026-11-03.

## Actor v2.9 (2026-11-02)

- Interest by region also works worldwide: with no country set, `fetchRegionalData` returns interest by country.
- Countries with very low search volume are left out of the worldwide breakdown, as on the Google Trends website.
