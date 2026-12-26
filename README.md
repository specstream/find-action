# SpecStream Find

SpecStream is the live web data engine: the Search API at $5 per 1,000 searches, the Extract API at $0.80 per 1,000 pages, and Deep Search for structured rows with a source URL on every value.

This GitHub Action runs a [SpecStream](https://specstream.ai) request and uploads the results as a CSV. It reads the request, gets the price, checks the price against the maximum you set, runs it, and writes `specstream-results.csv`.

```yaml
name: Weekly tenders
on:
  schedule:
    - cron: "0 6 * * 1"
jobs:
  find:
    runs-on: ubuntu-latest
    steps:
      - uses: specstream/find-action@v1
        with:
          request: >
            Open tenders on SAM.gov for translation services with a deadline after
            November 1. Include the buyer and the estimated value.
          api_key: ${{ secrets.SPECSTREAM_API_KEY }}
          confirm_max_usd: "10"
```

## Inputs

| Input | Required | |
| --- | --- | --- |
| `request` | yes | What you need, in your own words |
| `api_key` | yes | A SpecStream API key. Keep it in a repository secret |
| `confirm_max_usd` | yes | The most this step may spend, in US dollars. The step stops with exit code 2 if the price is higher. It is never filled in for you |
| `idempotency_key` | no | Stable identity for the run. Defaults to the workflow run ID and job, so re-running a job picks up the same work and never pays twice |
| `base_url` | no | Defaults to `https://api.specstream.ai` |
| `locale` | no | Defaults to `en-US` |

## Outputs

`find_id` is the run ID, for the workspace and the API. `csv_path` is the path to the CSV, which the action also uploads as the artifact `specstream-results`.

## Notes

- The step stops without spending if the quote is in euros, because `confirm_max_usd` is in dollars.
- The API key needs the execute permission and a spending limit at least as high as `confirm_max_usd`.
- A run that is still going after 30 minutes stops the step. The work is kept, and a re-run recovers it.

Support: support@specstream.ai. MIT license.

## Related data and plans

* Side by side: [SerpApi alternative](https://specstream.ai/alternatives/serpapi), [Exa alternative](https://specstream.ai/alternatives/exa), [Tavily alternative](https://specstream.ai/alternatives/tavily), [Firecrawl alternative](https://specstream.ai/alternatives/firecrawl)
* Open samples with DOIs: [SpecStream tools](https://zenodo.org/records/23904369) and [Open Web Authority 100K](https://zenodo.org/records/24798026)
* API reference, quickstarts and the MCP server: [specstream.ai/docs](https://specstream.ai/docs)
* Every request ready to run in Postman: [SpecStream API collection](https://www.postman.com/specstream-9463290/specstream/collection/b1o0cmn/specstream-api)
* Ready datasets searched in plain words: [dataset finder](https://specstream.ai/tools/dataset-finder)
* Current offers: [specstream.ai/deals](https://specstream.ai/deals)
* Monthly plans: Starter $49, Growth $199 and Scale $499, each fee paid back as API credit; Enterprise from $2,500 a month. Every new account starts with $2 of credit, no card: [specstream.ai/pricing](https://specstream.ai/pricing)

## Live Web Data Store and Market Reports

SpecStream publishes 58.9M+ ready CSV datasets ($29, $49, $99, and $249 USD, free 5 row sample CSV on every page, no account required):

* [SpecStream Data Store](https://specstream.ai/data)
* [Verified Market Reports](https://specstream.ai/reports)
* [Companies Using Vercel](https://specstream.ai/data/companies-using/vercel)
* [Companies Using Lovable](https://specstream.ai/data/companies-using/lovable)
* [Companies Using OpenAI as a Subprocessor](https://specstream.ai/data/subprocessors/vendor/openai)
* [US Gyms and Fitness Centers](https://specstream.ai/data/businesses/gyms/united-states)
