# The Global Daily Brief

A custom [Calibre](https://calibre-ebook.com/) news recipe that aggregates 50+ world-class sources into a single daily newspaper — delivered as an EPUB or MOBI to your e-reader.

## What it does

Fetches, cleans, and bundles articles from sources across:

- **Global headlines** — FT, NYT, The Economist, Reuters, BBC, Guardian, Al Jazeera
- **Business & finance** — Bloomberg, WSJ, Business Insider, Mint, Economic Times
- **Technology** — CNET, Wired, MIT Technology Review, The Verge
- **India** — Hindu, Hindustan Times, Indian Express, Times of India, Firstpost
- **Asia-Pacific** — SCMP, Nikkei, CNA, DW Asia
- **Magazines** — The Economist (weekly edition via GraphQL API), MIT Tech Review

Smart filtering removes duplicates, live-blogs, video stubs, puzzle answers, and other low-value content. Articles are truncated and capped per section to keep the output compact (~60 articles/day).

## Installation

1. Open Calibre
2. Go to **Fetch news → Add a custom news source**
3. Click **Load recipe from file**
4. Select `global_daily_brief.recipe`
5. Schedule or run manually

## Requirements

- [Calibre](https://calibre-ebook.com/) 6.0+
- Python 3 (bundled with Calibre)
- Internet connection

## Version

Current: **v12.0**

See the top of `global_daily_brief.recipe` for full changelog (v6 → v12).

## Notes

- FT articles require an FT subscription to render full text
- The Economist uses the Android GraphQL API bypass (from the official Calibre recipe by Kovid Goyal)
- Some sources (NYT, Wired) use RSS summaries only — full text extraction varies by site

## License

MIT
