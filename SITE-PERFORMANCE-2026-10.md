# Site performance deep dive, lorinczi.com

**Date:** 12 October 2026
**Sources:** Search Console (Jan 1 to Oct 10), GA4 (Jun 1 to Oct 11, with San Francisco and Tel Aviv excluded unless noted), Clarity (last 3 days), a full crawl of the 230 sitemap URLs, and live endpoint checks.
**Baseline:** [TRAFFIC-TREND-2026-08.md](TRAFFIC-TREND-2026-08.md)

---

## Verdict

**Growth was real but has stalled. It is not falling.** Search clicks went from 12 a month in May to 147 in August. Since mid-August they have held flat at about 35 a week. Ranking *quality* is still improving, but *breadth* is shrinking. Over half of all search clicks now come from one page. We can't yet say whether leads are growing. GA4's lead counts are mostly our own tests, and the lead log is empty (see §4).

The crawl found no breakage. All 230 URLs return 200, there are no broken internal links, and the contact form's scripts and photo endpoint respond. The lead path has **not** been tested end to end (submit, photo, captcha, Stacey's notification email); that is in the plan.

---

## 1. Trajectory

**Search Console by month**

| Month | Clicks | Impressions | Avg position |
|---|---|---|---|
| May | 12 | 1,109 | 36.5 |
| Jun | 31 | 2,372 | 24.4 |
| Jul | 57 | 6,553 | 26.3 |
| Aug | 147 | 11,503 | 22.2 |
| Sep | 162 | 9,646 | 18.0 |
| Oct (1 to 10) | 47 | 2,962 | 16.9 |

**Weekly since August:** clicks have stayed between 26 and 41 every week. Impressions peaked at 3,141 in the week of 24 Aug and were 1,757 in the week of 5 Oct, down 44%.

**Last 28 days vs the 28 before (Sep 13 to Oct 10 vs Aug 16 to Sep 12)**

| | Before | Now |
|---|---|---|
| Queries in the top 3 | 200 | **230** |
| Queries in the top 10 | 281 | **338** |
| Queries in the top 20 | 358 | **396** |
| Distinct queries | 850 | 725 |

**How to read this (a hypothesis, not a known cause):** the lost impressions are concentrated in head terms ranking 45 to 70. One explanation is that Google stopped testing the site for terms it was never going to win. Seasonality, SERP feature changes and anonymised queries could produce the same pattern, and the position-bucket counts are noisy because most queries have very few impressions. Examples are `custom wedding rings` (pos 65 to 72), `jewelry redesign` (53 to 56) and `heirloom jewelry redesign` (57 to 65). Meanwhile more queries are moving onto page one. The August "authority ceiling" finding still holds: the head terms haven't moved, and the specific transformation terms keep climbing.

**GA4 sessions (San Francisco and Tel Aviv excluded)**

| Month | Sessions | Engaged |
|---|---|---|
| Jun | 140 | 77 |
| Jul | 286 | 175 |
| Aug | 726 | 401 |
| Sep | 575 | 348 |
| Oct (1 to 11) | 206 | 108 (on pace for about 580) |

August was inflated by a one-off Instagram spike (186 sessions, against 34 in Sep and 18 so far in Oct). Organic search sessions have been flat at 38 to 60 a week since August.

---

## 2. Where it comes from: concentration risk

| Page (last 28 days) | Clicks | Impressions | Position |
|---|---|---|---|
| `/pages/turn-ring-into-necklace` | **82** | 2,218 | 6.4 |
| `/pages/jewelry-redesign-san-francisco` | 12 | 551 (was 1,226) | 32 |
| Homepage (brand) | 17 | 315 | about 3 |
| `/pages/ring-resizing-cost` | 9 | 1,951 | 8.6 (was 14.3) |
| `/pages/jewelry-redesign-cost` | 4 | 600 | 6.8 |
| `/pages/what-to-do-with-wedding-rings-after-your-spouse-dies` | 3 (was 8) | 210 | 9.3 |
| `/pages/what-to-do-with-wedding-ring-after-divorce` | **0 (was 4)** | 60 (was 156) | 10.2 |

- **Ring-to-necklace carries the site.** It has about 57% of search clicks and 93 of the roughly 180 organic landings in GA4, with 80% engagement and 3 minutes on page. If that page slips, search traffic roughly halves.
- **The ring-resizing page ranks but doesn't hold readers.** It is now page one for a 6,600/mo term, but has 36% engagement and 33 seconds average. A plausible reading is that they got their price answer and left, but 33 seconds proves nothing about intent.
- **The divorce and widow pages are fading** in both impressions and clicks.
- **The SF landing page** lost half its impressions at an unchanged position of about 32. Its local head terms (`custom jewelry san francisco`, `custom jewelry bay area`) are among the terms that dropped away.
- **Brand demand is flat.** `lorinczi` shows 66 then 68 impressions at position 1.8.
- **AI referrals:** ChatGPT sent 32 sessions in Aug and 36 in Sep, but only 5 in the first 11 days of Oct. One October lead came via ChatGPT. Worth watching.

---

## 3. Anything broken?

**No breakage found.**

| Check | Result |
|---|---|
| Sitemap URLs | 230 of 230 return 200, with no redirect chains |
| Internal links (key pages, header, footer) | 88 of 89 return 200. The one exception is the normal Shopify login 302 |
| Canonicals | All self-referencing |
| JSON-LD | All blocks valid |
| Em-dashes in visible copy and JSON-LD | None on the key pages |
| `www` and `http` | 301 to `https://lorinczi.com/` |
| Contact form | Renders, and the Bloom script returns 200. Photos go to the new Cloudflare Worker, which responds |
| $0 bot orders | None since the 11 Sep fix. All 6 GA4 "purchases" since July were $0, and none was real revenue |
| Clarity, last 3 days | 0 rage clicks, 0 click errors. 5 Safari `Load failed` aborts on ring-to-necklace, which are harmless |

**Small things worth fixing**

1. **Two noindex URLs are in the sitemap:** `/pages/thank-you` and `/blogs/before-after`. Fix this through visibility settings in the admin, not the theme.
2. **No `<h1>` in the HTML** on `/pages/contact`, `/about-me`, `/faq`, `/press`, `/journal`, `/ring-sizing`, `/jewelry-care-instructions`, `/returns`, `/shipping` and three collections. This comes from a raw-HTML check, so confirm it in a browser.
3. **About 22 titles are over 70 characters,** mostly before-after blog posts and collections. **About 30 meta descriptions are over 160 characters,** including `/pages/ask-a-question` at 317.
4. **Page speed was not measured.** The PageSpeed API quota was exhausted, so this needs a key or a manual run.
5. **The repo is behind live.** The new photo-upload contact form (`sections/lorinczi-contact-form.liquid`) and `ShopifyImageUpload/` are live but uncommitted.

---

## 4. The real problem: we can't count leads

GA4 shows 21 leads in Aug, 11 in Sep and 6 in Oct. Most of these are not real.

- **Aug:** 9 were our own form tests (see the GA4 self-pollution memory). About 9 to 12 are real.
- **Sep:** 8 of the 10 fell on **14 to 16 Sep, all on iPhones, in two one-hour windows**: 5 leads from 11:00 to 13:00 on 14 Sep and 4 from 08:00 to 09:00 on 16 Sep. Those are exactly the days the contact form was being rebuilt and tested on iOS. The scattered cities (Warden, La Pine, Barstow, Sparks) look like mobile-carrier or Private Relay geolocation. These are **most likely tests**, which leaves about 2 real leads.
- **Oct:** 6 leads (Oyster Bay, Sebastian, Chicago via ChatGPT, Munford, Las Vegas). These look real, but the first two came in the same hour, so check them.

`lead-source-log.csv` still contains only its example row, and GA4 still has no internal-traffic filter. Until both are fixed, nobody can say whether leads are growing.

---

## 5. What to change, in order

1. **Fix measurement (30 minutes).** Add a GA4 internal-traffic filter. Back-fill the lead log from Stacey's inbox for Aug to Oct, checking 14 to 16 Sep and 1 Oct in particular. Without this, every "did it work?" question stays unanswerable.
2. **Reduce dependence on one page.** *(Revised 12 Oct after a query-level review. Every pendant and wedding-ring query already ranks on ring-to-necklace, so separate pages for them would compete with it.)*
   - Do the additive edit first. Split ring-to-necklace's combined engagement/wedding-ring H2 into two sections, one for engagement rings and one for plain wedding bands, with matching FAQ rows. The queries this targets are `turn wedding ring into necklace` (70/mo, pos 12.5, 0 clicks) and `turn engagement ring into necklace` (170/mo, pos 9).
   - Then build new pages only for *different* transformations: `what to do with old wedding rings` (210/mo, $5 CPC) and `what to do with old brooches` (140/mo).
3. **Divorce page: chase its own title query.** *(Revised. The ring-to-necklace links already exist, but only as a footer block with vague anchor text.)*
   - The page's target query, `what to do with wedding ring after divorce`, gets 320/mo at a $9.47 CPC, and the page ranks 27.7 for it.
   - Answer that question at the top of the page.
   - Add exact-phrase contextual links from 3 to 4 pages. The resizing page is one of them: it already describes rings "from a marriage that ended" and links to neither guide.
   - The widow page only needs the light version: its traffic is too small to measure.
4. **Ring-resizing page: a resizing-specific next step.** *(Revised. Only about a third of its visitors are in California, so a purely local call to action misses most of them.)*
   - Add a short "Get your ring resized by me" box near the top: a starting price, turnaround, SF drop-off, and mail-in if Stacey offers it.
   - Keep "would you wear it if it fit?" as the redesign bridge.
   - Blocked on Stacey's answers.
5. **Stop optimising for head terms.** `jewelry redesign` and `custom jewelry san francisco` are an authority problem, not an on-page one. Earning links through the remembrance PR angle is the lever there.
6. **Tidy up:** the sitemap noindex entries, the missing h1s, the long titles and descriptions, a PageSpeed run with a key, and committing the contact form and Worker.

**Next check:** 1 November. Re-run this comparison. "Healthy" means weekly non-brand clicks above 40, clicks to pages other than ring-to-necklace rising in absolute terms (not as a share, which would also "improve" if ring-to-necklace collapsed), and a lead log with real rows in it.

---

## 6. Plan v3: assumptions tested, holiday calendar, Codex review (12 Oct 2026)

**Sources:** live Google results on mobile (via DataForSEO), Google Ads monthly volumes for Sep 2025 to Aug 2026, GSC weekly data for `/pages/turn-ring-into-necklace`, and the storefront.
**No holiday history exists.** The site had 18 to 46 sessions a month last Nov and Dec, so seasonality comes from market search data, not our own.

### Assumptions, tested

| # | Assumption | Verdict | Evidence |
|---|---|---|---|
| A1 | Ring-to-necklace is stable | **Partly false** | Clicks went 27 to 23 to 15 to 13 a week (14 Sep to 5 Oct) at a steady position of 6.1 to 6.9. Impressions went 667 to 447. Position is fine; fewer people are seeing it. The AI Overview now answers with DIY tips ("slide it on a chain") and ring-holder products. |
| A2 | A wedding-band section will lift those queries | **Plausible, modest** | Page one has 2 small jewelers (Hingham, Scott's) with exactly this content. The AI Overview's "permanent redesign" points (fuse bands, melt and recast, keep the patina) are missing from our page. But about 4 of 10 slots are TikTok, Reddit and Facebook. It's a 70/mo term, so realistically 5 to 8 clicks a month. |
| A3 | Editing the top page is low-risk | **Depends on timing** | `turn ring into necklace` peaks in Dec (260, against about 140 the rest of the year) and Nov (210). Edit by 20 Oct or wait until 5 Jan. |
| A4 | $9.47 CPC means the most valuable divorce searcher | **False as stated** | The CPC is sell-side: the AI Overview names Worthy and leads with "Sell or trade it". Organic results are forums (Reddit, Mumsnet, Facebook, Quora) plus Harper's, with one jeweler. Only a minority want to redesign. It's still winnable, because there are few commercial pages to beat. |
| A5 | Answering the question first moves the page from 28 to 20 | **Uncertain** | Google ranks first-hand perspectives (forums) here. Stacey's angle is "what my clients actually did", told in the first person, with honest resale numbers (the page already has a resale-value section). |
| A6 | "What to do with old wedding rings" is a clean new page | **Holds** | Jewelers rank (Ben Garelick, Springfield, Brides). The AI Overview asks "why: divorce, inheritance or upgrade?", so the page should route to all three. It peaks in Jan (260). |
| A7 | A brooch page is worth building now | **Weak** | Volume is flat at 140 with no seasonality. Only 2 portfolio pieces come from brooches. Move it to Q1. |
| A8 | A resizing box produces jobs | **Mixed** | The results are national price-shopping: $20 to $150 quotes, and Reddit threads asking whether $565 is reasonable. Demand peaks in Dec: the cost query hits 8,100 (base 5,400) and "near me" 33,100 (base 22,200), driven by holiday gifts and proposals (custom engagement rings triple in Dec). Whether to do it is Stacey's call on capacity. |
| A9 | The holidays bring more redesign leads | **False at search level** | `jewelry redesign` runs 320/mo from Oct to Dec, against 590 to 880 in Jul and Aug. Holiday demand is gift demand (`custom jewelry` Nov 74k, `custom necklace` Nov and Dec 22k), on head terms we can't rank for. |
| A10 | We'll know whether it worked | **False until measurement is fixed** | Seasonal swings will swamp before/after click comparisons, and there's no YoY baseline. Judge on query-level positions, not clicks. |
| A11 | December leads can be delivered by Christmas | **Mostly false** | Turnaround is 2 to 3 weeks simple and up to 6 to 8 intricate, plus design time. The gift certificate (`/products/giftcard`, $100 to $2,500, already linked from the homepage) is the right conversion for late shoppers. |

### Holiday calendar 2026 to 2027

| Date | Event | Implication |
|---|---|---|
| Now to early Nov | Last window for intricate Christmas commissions | Stacey to set a cutoff date |
| ~Mid to late Nov | Cutoff for simple pieces (2 to 3 weeks) | After this, sell the gift certificate |
| 26 to 30 Nov | Thanksgiving, Black Friday, Cyber Monday | Gift certificate prominent |
| 4 to 12 Dec | Hanukkah | Same cutoff logic, about 2 weeks earlier than Christmas |
| Dec | Peak for ring-to-necklace (+85%), resizing (+50%), engagement | Freeze the top pages |
| Jan to Mar | Divorce peak (`divorce ring` 5,400 in Jan against a 2,400 base), old wedding rings peak | Divorce and old-rings pages must be indexed by early Dec |
| Mid Jan | Valentine's cutoff for simple pieces | |

Ranking lag on this site is 4 to 8 weeks. The resizing page went live on 12 Aug, reached about 14 by early Sep and 8.6 by October. So anything meant for January must be live by about 10 Nov.

### Codex review (12 Oct)

An independent review by OpenAI Codex challenged the plan. Its points have been applied as follows.

**Accepted**
- **Holiday work moves to this week.** Hanukkah starts 4 Dec, so its order cutoff falls around mid-November, before the Black Friday window the v2 plan used.
- **A sales log, not just a GA4 filter.** A filter only fixes counts from now on. The log back-fills Aug to Oct from Stacey's inbox and records qualified or not, consultation, quote, won or lost, revenue, source field and landing page.
- **Test the lead path end to end** before calling it working, then commit the live contact-form and Worker code.
- **Hold the "old wedding rings" page** until Stacey supplies first-hand material and portfolio proof. Without them it is a thin routing page that overlaps four existing ones.
- **Hold the resizing box** until Stacey decides she wants $20 to $150 jobs. If she doesn't, leave the page as a bridge to redesign.
- **Narrow the freeze.** No structural rewrites of ring-to-necklace or the cost page in December. Date updates, conversion fixes and verified repairs are fine.
- **Success is measured in absolute clicks, qualified enquiries and won revenue,** not in ring-to-necklace's share of traffic.
- **Small samples are hypotheses, not trends.** That covers ChatGPT 36 to 5, brand impressions 66 to 68, three days of Clarity and the 33-second resizing visits.
- **The technical tidy-up is low priority.** The utility-page h1s and character counts must not displace measurement, holiday or lead-path work.
- **The gaps outside search are real:** past-client referrals and reviews, a small holiday email to the existing list, UTM-tagging Instagram and other social links (still unfinished per MEASUREMENT.md), and a lead-handling standard (response time, qualification questions, quote follow-up).

**Corrected**
- **The Google Business Profile already exists and is verified.** Codex read the out-of-date August note. The work is optimisation: categories, then services (including resizing), then description, plus a review-request routine.
- **The San Francisco exclusion is a stopgap, not an error.** Our QA browser geolocates to SF and produced about 1,043 of September's ~1,400 page views. The fix is a GA4 internal-traffic rule (IP address or a test URL parameter). Once that is in place, drop the city exclusion and report SF normally. SF leads were never discarded blindly; they were flagged for checking.

### Plan v3

**This week (13 to 19 Oct)**
1. **Lead path.** Send one real enquiry on a phone, with a photo, labelled TEST, and confirm Stacey's notification email arrives with the photo link and the Source field. Then commit the live contact form and `ShopifyImageUpload/`.
2. **Holiday dates and gift certificate.** Publish Stacey's order-by dates for Christmas and Hanukkah on ring-to-necklace and the contact page. Make the gift certificate visible from now, framed for anyone past the cutoff.
3. **Measurement.** Set up the GA4 internal-traffic rule. Start the sales log and back-fill Aug to Oct from Stacey's inbox, checking 14 to 16 Sep and 1 Oct.
4. **Ring-to-necklace, additive edit.** Add the plain wedding-band section and 2 FAQ rows (schema kept in sync). Pull fresh from live first.
5. **Questions for Stacey:**
   - Her order-by dates for Christmas and Hanukkah, and her capacity until then.
   - Whether the gift certificate can be pitched as "redesign her own ring".
   - Whether she wants resizing work at all, and if so the starting price, turnaround and mail-in policy.
   - Whether she has material for an old-wedding-rings page.

**20 Oct to 9 Nov**
6. **Divorce page.** Put the keep, sell or redesign answer in the first 100 words, in the first person ("what my clients actually did"). Add exact-phrase links from 3 to 4 pages. Live by about 1 Nov for the January peak.
7. **Google Business Profile.** Update categories and services, and start asking recent clients for reviews.
8. **Past clients and email.** Ask past clients personally for referrals and approved before/after stories. Send one holiday-capacity email to the existing list. No pressure sequences for grief or divorce enquiries (ICP playbook).
9. **UTM-tag the Instagram bio and other social links,** per MEASUREMENT.md.

**From 10 Nov, depending on Stacey's answers:** the old-wedding-rings page, the resizing box, and the gift-certificate push as cutoffs pass.

**26 Nov to 4 Jan:** no structural rewrites to ring-to-necklace or the cost page.

**From 5 Jan:** brooch page, Valentine's cutoff messaging, and review on absolute clicks, qualified enquiries and won revenue.

**Deferred:** sitemap noindex entries, utility-page h1s, title and description lengths, PageSpeed run.

---

## 7. Forecast: what Plan v3 should produce (12 Oct 2026)

**Built from this site's own data (90 days):**
- Click-through rate at each ranking position, excluding brand searches:

  | Position | 1 to 3 | 4 to 5 | 6 to 7 | 8 to 10 | 11 to 15 | 16+ |
  |---|---|---|---|---|---|---|
  | CTR | 0.8% | 1.8% | 3.6% | 1.1% | 0.3% | about 0% |

  **Page two is worth nothing here.** A move only counts if it reaches the top 8.
- **Content pages turn about 1% of visits into enquiries:** ring-to-necklace had 234 sessions and about 2 real leads. The redesign hub converts far better, about 4 leads from 44 sessions, mostly from ChatGPT and direct visits. Roughly, **100 extra search clicks to a content page is about 1 enquiry.**
- **Real enquiries today are about 5 to 7 a month,** and very noisy: about 9 in Aug, about 2 in Sep, and 5 in the first 11 days of Oct. The sales log will replace this estimate.

| Item | Mechanism | Extra by end of Feb | Extra enquiries a month |
|---|---|---|---|
| Ring-to-necklace wedding-band section | `turn wedding ring into necklace` from 12.5 into the 6 to 8 range | +3 to 8 clicks a month | about 0.05 |
| Holiday dates and gift certificate | 1.6 to 1.85 times seasonal traffic to ring-to-necklace in Nov and Dec, with late shoppers sent to the gift certificate | 0 to 2 certificates sold, about $250 to $1,500 | (sales, not enquiries) |
| Divorce page | Needs the 320/mo query to go from 28 into the top 8. About a 1-in-3 chance by January | +2 to 9 clicks a month, peaking in Jan | 0.05 to 0.2 |
| Old wedding rings page (if built) | New page, top 10 by Feb at best | +5 to 8 clicks a month | about 0.1 |
| Resizing box (if Stacey wants it) | 10 to 15 clicks a month, 3 to 5% take the box | 0.3 to 0.8 resizing jobs a month, $60 to $150 each | resizing only |
| Google Business Profile reviews | Ask 15 to 20 recent clients | 4 to 8 new reviews | 0 to 1, slow to show |
| Past clients, referrals and holiday email | Stacey personally contacts about 30 past clients, plus one email to the list | 1 to 3 referral enquiries and 0 to 2 repeat commissions over 8 weeks | **1 to 2** |
| Seasonality alone (no work) | Ring-to-necklace +85% and resizing +50% in Dec. Redesign searches *drop* in winter | Dec site clicks about 190 to 220 a month, against about 150 now | about +0.5 in Dec |

**Targets for end of February 2027**

| Metric | Now | Target | Notes |
|---|---|---|---|
| Non-brand search clicks a month | about 150 | 170 to 210 | The plan adds +10 to 30. The rest is season and drift |
| Clicks to pages other than ring-to-necklace | about 60 | 80+ | Absolute, not a share |
| Real enquiries a month | about 5 to 7 (estimated) | 7 to 10 | Most of the gain comes from outreach and the holidays, not SEO |
| Enquiries recorded in the sales log | 0% | 100% from 26 Oct | Without this none of the above can be checked |
| New Google reviews | 0 | 4 to 8 | |
| Gift certificate sales, Nov and Dec | unknown | 1 to 3 | |

**Revenue is a placeholder** until the sales log gives Stacey's close rate and average order. Illustration only: 2 extra enquiries a month × 25 to 35% close × about $2,500 is about **$1,250 to $1,750 a month**.

**What this says about the plan:** the SEO items add about 1 enquiry a month at best within this window. They are worth doing for the January to March divorce peak and to reduce dependence on one page. The money in the next three months is in holiday conversion and past-client outreach.
