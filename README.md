# AustralianRoofers.com

> **Australia's editorial directory of roofers.** Verified profiles across 12 cities, refreshed monthly. **[Visit the directory →](https://www.australianroofers.com)**

## What this is

AustralianRoofers.com is an independent editorial directory of roofing contractors across Australia. We profile roofers in 12 major cities, refresh ratings and contact details monthly, and let homeowners contact multiple firms via a single quote-request form.

## Coverage

| | |
|---|---|
| Cities covered | 12 |
| Roofers profiled | ~220 |
| Hand-curated firm profiles | 9 |
| Individual roofer profiles | 6 |
| Editorial guide articles | 5 |
| Data refresh cadence | Monthly |

Cities: **Sydney, Melbourne, Brisbane, Perth, Adelaide, Canberra, Gold Coast, Hobart, Newcastle, Wollongong, Geelong, Sunshine Coast**.

## How profiles are built

Five steps for every firm in the directory:

1. **Discovery** — Google Places API search (`roofer in <city>`, `roofing contractor in <city>`, `roof repair in <city>`) returns the candidate set per city.
2. **Enrichment** — Apify-mined Google Business Profile data adds the firm's owner-written description (when present), service taxonomy (auto-extracted from real reviews), service options (online estimates, on-site visits), and 20 verbatim Google reviews.
3. **Website analysis** — Cloudflare Browser Rendering captures each firm's website for the screenshot and pulls about-page + team-page text.
4. **Synthesis** — top-rated firms get a hand-curated editorial profile with:
   - 2-paragraph summary
   - Who-they-are paragraph
   - Team cards with bios
   - 3 verbatim review quotes
   - "Who they're best for" / "Less suited for" sections
   - 5 questions to ask before engaging
5. **Refresh** — a monthly cron rebuilds the static site, picking up new ratings, new firms, and any operator edits submitted via the claim flow.

## Anti-misinformation rules

Every claim on a firm profile traces back to source data:

- ✅ **Review quotes** are verbatim from the firm's public Google reviews
- ✅ **"Established YYYY"** comes from the firm's own about page, always cited as such
- ✅ **Service tags** come from Google's NLP-extracted review taxonomy
- ✅ **Team members** are only listed if they appear on the firm's published team page or are repeatedly named in reviews (≥3 review mentions or ≥3 about-page mentions)
- ✅ **Bios** use the firm's own about-page text in third-person editorial voice — never invented facts
- ✅ **Photos of people** are never reproduced — every roofer gets an initial-letter avatar
- ✅ **Person profiles** are only created when both a surname is known AND a 200+ char editorial bio can be defensibly written

## What's in this repo

Project documentation only — the build pipeline (Python scripts + Cloudflare Worker code) is hosted privately.

- [`methodology.md`](methodology.md) — how we curate profiles, what data we use
- [`coverage.md`](coverage.md) — city + firm-count breakdown
- [`changelog.md`](changelog.md) — major site updates

## For roofers

If your firm appears on the directory and you'd like to claim, edit, or remove your listing:

- **Claim your listing** — find your profile and click "Claim this profile" at the bottom. We email a magic link to your firm's verified domain.
- **Email** [hello@australianroofers.com](mailto:hello@australianroofers.com) — manual verification if your work email is on Gmail/Hotmail/etc.
- **Opt out of lead emails** — every quote-request email we send includes a one-click opt-out link in the footer. Permanent and instant.

## For homeowners

The fastest path to quotes:

1. Open your city page — e.g. [/city/sydney/](https://www.australianroofers.com/city/sydney/)
2. Filter by service / region / rating
3. Tick the firms you want to hear from (up to 5)
4. Submit the form once — each firm replies directly to your email

## License

Documentation in this repo: MIT. The build pipeline is private.

---

🏠 **AustralianRoofers.com** — independent · editorial · refreshed monthly · Australia-wide
