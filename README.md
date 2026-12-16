# Broken Link Checker (site-wide)

This broken link checker crawls a whole website or reads its sitemap.xml, collects every link on the pages it visits and checks each one. You get one row per link with the result type (`ok`, `redirect` or `broken`), the HTTP status, the final URL after redirects, the page where the link was found and its anchor text, so you can fix 404s, dead downloads and redirect chains before visitors and search engines hit them.

It is built for SEO teams, content managers, agencies and documentation owners. On request it also checks images, scripts, stylesheets, iframes and media sources, and with `includeOk` switched off it saves and charges only the links that need attention. Every row carries `scrapedAt`, and a `SUMMARY` record with the run totals is written to the key-value store.

**Where it runs:** [https://apify.com/graphphd/broken-link-checker](https://apify.com/graphphd/broken-link-checker) on the Apify platform. **Price:** $0.50 per 1,000 links, plus $0.001 per run; the same on every Apify plan, and the free plan's monthly credit is enough for a first run. You pay for rows saved to the dataset, nothing else.

This repository holds ready-to-run examples for calling the Actor from Python, Node.js, curl and a schedule, plus example inputs and a redacted sample of the output. The Actor's own documentation (every field, FAQ, limits) is on the Store page.

## Quick start

1. Create a free Apify account and copy the API token from **Settings → API & Integrations**.
2. Put the token in the `APIFY_TOKEN` environment variable.
3. Run one of the examples. Each one reads [`input.example.json`](input.example.json), starts the Actor, waits for it to finish and prints the first rows.

**Python**

```bash
pip install apify-client
python examples/run.py
```

**Node.js**

```bash
cd examples && npm install
node run.mjs
```

**curl** (one call that runs the Actor and returns the dataset as CSV):

```bash
bash examples/run.sh
```

No code: open the [Store page](https://apify.com/graphphd/broken-link-checker), paste the same input into the form and press **Start**. The results appear under **Storage → Dataset**, downloadable as JSON, CSV or Excel.

## Example input

```json
{
  "startUrls": [
    "https://docs.apify.com/platform"
  ],
  "maxPagesToCrawl": 50,
  "checkExternal": true,
  "includeOk": false,
  "concurrency": 8,
  "maxResults": 500
}
```

### Input fields

| Field | Type | Default | What it does |
|---|---|---|---|
| `startUrls` (required) | list | prefilled: `["https://apify.com"]` | Homepage(s) to crawl, or sitemap.xml URLs (sitemap indexes are followed). |
| `maxPagesToCrawl` | integer | `200` | Internal HTML pages to scan for links. |
| `checkExternal` | boolean | `true` | Also check links that point to other domains. |
| `includeAssets` | boolean | `false` | Also check images, scripts and stylesheets, not only page links. |
| `includeOk` | boolean | `true` | Off: only broken links and redirects are saved (and charged). |
| `concurrency` | integer | `10` | How many requests run in parallel. Lower it if the source starts blocking. |
| `timeoutSecs` | integer | `20` | Seconds to wait for one response before giving up on it. |
| `maxResults` | integer | `5000` | You pay per saved link row. |

`proxyConfiguration` (Apify Proxy settings) is also accepted; the Store page says when it helps.

## Output

One row per link. Fields in the sample: `anchorText`, `contentType`, `element`, `error`, `finalUrl`, `foundOn`, `internal`, `ok`, `redirectCount`, `redirected`, `responseTimeMs`, `statusCode`, `type`, `url`.

[`output.sample.json`](output.sample.json) holds a few real rows from a recent run, with personal fields blanked and long texts shortened.

## Run it on a schedule

In Apify Console open the Actor, choose **Schedules**, pick the interval and save the input. Add a webhook or an integration (Slack, email, Google Sheets, Make, Zapier, n8n) under **Integrations** to get the new rows where you work. The [Apify integrations docs](https://docs.apify.com/platform/integrations) list the options.

## Notes

- Source: the pages of the site you point it at. Use the data in line with the source's terms and the law that applies to you.
- Questions and problems: open an issue in this repository or use the **Issues** tab on the Store page.
- More Actors by the same author: [github.com/graph-lgtm](https://github.com/graph-lgtm) and [apify.com/graphphd](https://apify.com/graphphd).

## License

The examples in this repository are MIT licensed. The Actor itself runs on Apify and is not part of this repository.
