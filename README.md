# Find public business emails and US phone numbers with n8n

Paste a list of business websites. Review the matches in Google Sheets, with the source of each email and phone beside it. Run the same list again and existing hosts are skipped during export.

**[Download the n8n workflow](./website-contacts.json)** · [See example rows](./example.csv)

The template is free. It uses two paid Apify Actors maintained by ActuallyWorks. A full batch of 100 matches and 100 new rows costs **$0.07505** at the rates below, excluding n8n hosting. No AI model or separate proxy account is required.

## Get your first sheet

1. In n8n, create a workflow. Open the three-dot menu, choose **Import from File** and select `website-contacts.json`. If viewing the file on GitHub, use **Download raw file** first.
2. In [Apify](https://console.apify.com/settings/integrations), create an API token for your own account. Create one **Header Auth** credential in n8n. Set **Name** to `Authorization`. Set **Value** to the word `Bearer`, one space and your token. Select that credential in **Start website search**, **Wait for this run** and **Append new contacts**. Never paste the token into a URL, a node's code or this JSON file.
3. Create a new, empty [Google spreadsheet](https://sheets.new). Share **only that file** as Editor with the export service account below. It can read and edit the entire spreadsheet. Do not use a workbook with sensitive tabs. Keep general link access restricted.

   `sheets-export@sheets-export-517421.iam.gserviceaccount.com`

4. In **Paste websites and sheet**, paste the sheet URL into `spreadsheet`. Replace the examples under `websites` with 10–100 distinct public business websites, one per line. Only hostnames are submitted. Paths, case, leading www and duplicates are removed. Use ordinary ASCII domains without ports.
5. Click **Execute workflow** promptly after sharing. The first export binds the file to your Apify account through a hidden **Apify access** tab. Keep that tab intact. Open **Contacts** for results. Remove Editor access once you are done.

## What you get

| Column | Meaning |
|---|---|
| host | Website used to detect duplicates |
| email, phone | First public email or US phone available. A missing value stays blank. |
| emailSource, phoneSource | Source of each contact |
| directoryFields | Fields supplied by a directory. Review these for accuracy and branch location. |
| pages | Number of pages read |

[Example CSV](./example.csv) contains fictional contacts. The final node reports submitted, matched, added, already present and unmatched counts. A site with no match adds no row. The workflow sends no messages. Check source links, use data only for permitted purposes and respect contact preferences.

## Cost and repeat runs

| Actor | Charge | Per-run cap in this workflow |
|---|---|---|
| [Website Email & Phone Scraper](https://apify.com/actuallyworks/aw-site-test-d408211ef7) | $0.00065 per matched website, including phone-only matches | $0.065 |
| [Google Sheets Import & Export](https://apify.com/actuallyworks/google-sheets-import-export) | $0.00010 per new row plus $0.00005 per start at default memory | $0.01005 |

For 10 matches and 10 new rows the listed cost is $0.00755. Repeating the same search with 10 matches and no new rows costs $0.00655. An empty export can still incur the start fee. The caps apply separately to each run. Check both Actor pages for price changes before use.

The workflow starts manually. It checks the same search run until complete and starts one append operation. It won't replace existing rows or refresh older contact values. Run one batch at a time. Renaming the host header, removing it or changing host values can break duplicate detection.

## If something goes wrong

- **Bad input** — Fix the sheet URL or website count before running. The workflow checks the format locally. Google permissions are checked during export, after the paid search.
- **Access denied** — Check the same Header Auth credential is selected on all three requests and the spreadsheet is shared with the service account as Editor.
- **Timeout or write failure** — Inspect [Apify runs](https://console.apify.com/actors/runs) before retrying. If the search completed, open the Sheets Actor and select the existing search dataset. Choose Add rows, tab `Contacts`, skip by `host`, and the columns listed above. This avoids repeating a paid search.
- **Few matches** — A blocked website, a missing public contact, a JavaScript-only page or a non-US phone may leave gaps. This does not verify inboxes or call phone numbers.

## How it was checked

The n8n SDK validated the JSON. The n8n expression library resolved the request bodies and both status routes. The Sheets exporter was tested locally with saved scraper datasets of 10, 8 and 3 rows plus an empty batch. All four repeats added zero rows in the simulated sheet. These checks did not run a live n8n-to-Google transaction.

[Importing workflows](https://docs.n8n.io/workflows/export-import/) · [Apify API authentication](https://docs.apify.com/api/v2)
