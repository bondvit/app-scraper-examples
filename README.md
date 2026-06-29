# App Scraper — examples

Runnable examples for the **[App Update Tracker — iOS Version & Changelog via iTunes | $2/1K](https://apify.com/bovi/app-update-tracker)** on Apify.

Snapshot iOS app version, changelog, ratings and metadata from the Apple iTunes lookup API. No key required. Use with scheduled runs to detect new releases. Pay per result.

## What you get per record
`app_id` · `artwork_url` · `bundle_id` · `content_rating` · `country` · `currency` · `description` · `developer` · `file_size_bytes` · `first_release_date` · `formatted_price` · `genres` · `minimum_os_version` · `name` · `parse_confidence` · `price` · `primary_genre` · `rating` · `rating_count` · `rating_count_current_version` · `rating_current_version` · `release_date` · `release_notes` · `scraped_at` · `seller_name` · `store_url` · `version` · `warnings`

## Quickstart
1. Get your Apify token: <https://console.apify.com/account/integrations>
2. Run a language example below. Both call the actor and print the results.

| Example | File |
|---|---|
| Python (`apify-client`) | [`examples/python/run.py`](examples/python/run.py) |
| JavaScript (`apify-client`) | [`examples/javascript/run.js`](examples/javascript/run.js) |
| Sample output (real records) | [`examples/sample_output.json`](examples/sample_output.json) |

## Example input
```json
{
  "appIds": [
    "284882215",
    "544007664"
  ],
  "country": "us"
}
```

## Links
- **Actor on Apify Store:** <https://apify.com/bovi/app-update-tracker>
- **Apify client docs:** [Python](https://docs.apify.com/api/client/python/) · [JavaScript](https://docs.apify.com/api/client/js/)

---
_MIT-licensed examples. The actor runs on the caller's Apify account (you pay platform compute + per-result)._
