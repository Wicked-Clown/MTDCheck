# MTD Checklist

Live site: [mtdchecklist.co.uk](https://mtdchecklist.co.uk)

A free checker that tells sole traders and landlords whether — and from when — they're required to use Making Tax Digital (MTD) for Income Tax, plus MTD-compatible software recommendations and an accountant referral option.

## What this is

From April 2026, HMRC is phasing in mandatory quarterly digital tax reporting for sole traders and landlords above set income thresholds (£50k → £30k → £20k across 2026–2028). HMRC doesn't provide software for this, and most affected people don't yet know whether the rules apply to them. This site answers that in three questions, then points people toward the software or accountant help they'll need next.

**This is not tax advice.** It's a plain-English summary of HMRC's published rules — every page carries a disclaimer pointing people to a qualified accountant or HMRC's own guidance for their specific situation.

## Structure

```
index.html                              → homepage: hero, threshold explainer, 3-question checker, software comparison, accountant lead form
style.css                               → shared styles for every page (dark navy/gold theme)
mtd-sole-trader-checklist.html          → guide: step-by-step for the self-employed
making-tax-digital-landlords-2026.html  → guide: landlord-specific rules (joint ownership, FHLs, non-residents)
do-i-need-mtd-if-i-earn-40000.html      → worked example page (template for future income-specific pages)
best-mtd-software-landlords.html        → landlord-focused software recommendations
mtd-software-comparison.html            → full feature matrix: FreeAgent vs Xero vs QuickBooks vs Hammock
sitemap.xml                             → submitted to Google Search Console
robots.txt                              → points crawlers to the sitemap
```

Static HTML/CSS/JS — no build step, no framework. Deploys straight to Netlify from this repo.

## Monetisation

1. **Affiliate software links** (Xero, QuickBooks, FreeAgent, Hammock) — currently placeholder `href="#"` links in `index.html` and the guide pages. **Replace these with real affiliate tracking links before relying on this for revenue.**
2. **Accountant lead form** — posts to Formspree (`index.html`, `#accountant-help` section). Form ID is live.
3. **Digital product** (planned, not built) — a paid MTD Starter Pack (checklist + templates), once there's traffic to sell it to.

## To do

- [ ] Swap placeholder affiliate `href="#"` links for real tracking links
- [ ] Set up email notifications on the Formspree accountant-lead form
- [ ] Google Analytics + Search Console verification
- [ ] Submit `sitemap.xml` via Search Console once the domain is live
- [ ] Expand SEO content: more income-specific worked examples (£35k, £42k landlord, etc.), trade-specific software pages (electricians, plumbers, consultants), "quarterly updates explained," "what counts toward the threshold"

## Deploy

Netlify, connected to this repo's main branch. No build command needed — publish directory is repo root.
