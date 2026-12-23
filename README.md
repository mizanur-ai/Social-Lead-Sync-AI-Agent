<p align="center"><img src="banner.png" alt="Social Lead Sync" width="100%"></p>

# Social Lead Sync

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![Apify](https://img.shields.io/badge/Apify-97D700?style=flat-square&logo=apify&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white) ![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=flat-square&logo=googlesheets&logoColor=white)

An n8n workflow that finds Instagram profiles for a niche and a location, cleans the results, and saves them as a lead list in Google Sheets.

[বাংলায় পড়ুন](#bangla)

## Who it is for

Marketers and agencies that look for potential clients by hand. The search, the cleaning and the copying into a sheet happen in one run.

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

---

<h2 id="bangla">বাংলায়</h2>

**কী কাজের জন্য:** নতুন ক্লায়েন্ট খুঁজতে Instagram-এ একটা একটা করে প্রোফাইল দেখা আর তথ্য কপি করা সময়ের কাজ। এই workflow সেটা একবারে করে। মার্কেটার আর এজেন্সির জন্য উপযোগী।

**কীভাবে কাজ করে:**

1. ব্যবসার ধরন আর এলাকা লেখো, যেমন `restaurant` আর `Dhaka`।
2. Apify Google-এ খুঁজে মিলে যাওয়া Instagram পাতা বের করে।
3. JavaScript নাম আর handle আলাদা করে, `12.5K`-এর মতো follower সংখ্যাকে আসল সংখ্যায় বদলায়।
4. প্রতিটা প্রোফাইল Google Sheets-এ একটা সারি হয়ে জমা হয়।

**জেনে রাখো:** শুধু সবার জন্য খোলা ব্যবসায়িক তথ্য নাও, আর প্ল্যাটফর্মের নিয়ম মেনে চলো।

**চালাতে লাগবে:** n8n, Apify অ্যাকাউন্ট আর Google Sheets। ধাপগুলো উপরের [Setup](#setup) অংশে আছে।

---

**Mizanur Rahman**, AI automation developer, Dhaka, Bangladesh · [mizanurai.com](https://mizanurai.com) · [LinkedIn](https://www.linkedin.com/in/mizanurai-automation/) · [More projects](https://github.com/mizanur-ai)

If this project helps you, a ⭐ helps others find it. কাজে লাগলে একটা ⭐ দিতে পারো।
