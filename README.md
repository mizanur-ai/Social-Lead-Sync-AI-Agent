# Social Lead Sync

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![Apify](https://img.shields.io/badge/Apify-97D700?style=flat-square&logo=apify&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white) ![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=flat-square&logo=googlesheets&logoColor=white)

An n8n workflow that finds Instagram profiles for a niche and a location, cleans the results, and saves them as a lead list in Google Sheets.

## How it works

```mermaid
flowchart LR
  A[Form: keyword + location] --> B[Apify Google Search Scraper]
  B --> C[JavaScript: clean and structure]
  C --> D[(Google Sheets)]
```

1. You enter what you are looking for and where, for example `restaurant` and `Dhaka`.
2. Apify runs a Google search for matching Instagram pages.
3. A code node separates the name and handle, and turns follower counts such as `12.5K` into real numbers.
4. Each profile becomes one row in the sheet.

**Saved columns:** Name, InstagramHandle, ProfileURL, Description, Followers, ChannelName, PostType

## Setup

1. In n8n, open **Workflows → Import from File** and choose [`workflow.json`](workflow.json).
2. Replace `YOUR_APIFY_TOKEN` in the **HTTP Request** node with your own Apify token. Never commit it.
3. Connect Google Sheets and select a sheet that has the columns above.
4. Run the workflow and submit the form.

> Collect only public business information, and follow the terms of the platforms and the privacy rules that apply to you.

## Author

**Mizanur Rahman**, AI automation developer, Dhaka, Bangladesh
[mizanurai.com](https://mizanurai.com) · [LinkedIn](https://www.linkedin.com/in/mizanurai-automation/) · [More projects](https://github.com/mizanur-ai)
