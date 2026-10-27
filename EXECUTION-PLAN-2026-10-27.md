# Execution plan: traffic, from 27 Oct 2026

Built from TRAFFIC-PLAN-2026-10.md, the plans retrospective (every plan since May shipped its
on-site half and never its off-site half), the off-site kit (`content-drafts/offsite-kit-2026-10.md`),
the five-pillar audit and Codex's review of it (27 Oct). Targets are in clients and in the
leading indicators below, not dollars.

**Rule for this plan:** one change at a time on the site, so we can tell what worked. Nothing
touches `/pages/turn-ring-into-necklace` (55% of organic clicks) without Hadar's explicit yes.

---

## 1. What we need before we start

| # | Who | What | Unlocks | Time |
|---|---|---|---|---|
| N1 | Hadar | `SHOPIFY_CLIENT_SECRET` in this session's env (or `/mcp` re-auth of Shopify), **or** create the redirect by hand: Online Store > Navigation > URL Redirects, `/Lorinczi.html` to `/` | T1 redirect, T5 homepage title | 2 min |
| N2 | Hadar | Search Console > Security & Manual Actions: report both results | Decides whether the 2,600 spam domains need any action (default: none) | 5 min |
| N3 | Hadar | Business Profile: screenshot Performance (6 months) and review count; send the short review link; confirm the primary category | Baseline for December; the review link for every ask | 15 min |
| N4 | Hadar | Bing Webmaster (import from GSC), Bing Places (import from GBP), Apple Business Connect | T8 listings | 45 min |
| N5 | Stacey | Fill 8 rows of `.context/review-asks.csv` (what was made, how to reach them) | T7 review asks | 20 min |
| N6 | Stacey | Three answers: roughly how many clients start in Instagram DMs? What is the Inspired Antiquity blogger's name (a past client)? Which suppliers/photographers would she happily email? | Whether social goes back in; T10 drafts | 5 min |
| N7 | Hadar + Stacey | **Decision, not before January:** does the studio receive clients at the address (storefront/hybrid) or not (service-area)? | T13 | n/a |

---

## 2. Tasks

Status: `todo` / `doing` / `done` / `blocked (Nx)`.

### Week of 27 Oct

| # | Task | Owner | Risk to current traffic | Status |
|---|---|---|---|---|
| T1 | Redirect `/Lorinczi.html` to `/` (revives JCK, Remodelista, Gem Gossip x2, Inspired Antiquity x4; C Social Front's article is gone); verify with `curl -sIL`; log in seo-changelog.md | Hadar or me | None (URL is a 404 today) | blocked (N1) |
| T2 | Baseline snapshot (section 5) | me | None (read-only) | done 27 Oct |
| T3 | Search Console query x landing page check: do the 16 redesign pages compete for the same queries? | me | None (read-only) | done 27 Oct: no real overlap (section 5) |
| T4 | Fix the `TESTIMONIALS` H1 on `/pages/where-to-start` and `/pages/custom-design-journey` | me | None (1 click in 90 days) | done 27 Oct: demoted to H2, looks identical (measured + screenshots). Pages now have no H1; promoting the banner heading needs the shared image-banner section, held with T15 |
| T5 | Homepage title: add "Jewelry Redesign" and "San Francisco", keep "Lorinczi". Ship with T4 | me (needs N1) | Low (home = 55 clicks, almost all brand) | blocked (N1) |
| T6 | Business Profile > Edit profile > Contact > Website, paste: `https://lorinczi.com/?utm_source=google&utm_medium=organic&utm_campaign=gbp-listing`. GA4 keeps it in Organic Search; the campaign `gbp-listing` separates map-pack visits and leads | me drafted, Hadar pastes | None | ready for Hadar |
| T7 | Review asks start: 4 this week, then 3 to 4 a week (templates in the kit) | Stacey | None | blocked (N3, N5) |
| T8 | Listings: Bing, Apple (Yelp exists: check NAP matches) | Hadar | Low (NAP must match exactly) | blocked (N4) |
| T9 | Gem Gossip email (drafted in the kit) | Stacey | None | todo |

### November

| # | Task | Owner | Status |
|---|---|---|---|
| T10 | One warm pitch a week, each with one follow-up: Gem Gossip, Inspired Antiquity, JCK, South of SF podcast, Keepsake Chronicles; then suppliers/photographers | me drafts, Stacey sends | Gem Gossip, Inspired Antiquity, JCK drafted 27 Oct (in the kit) |
| T11 | Register on Featured.com and Qwoted; answer only requests that fit redesign/heirloom | Hadar registers, I screen | todo |
| T12 | Mid-November check: review count, replies, GBP views/calls/clicks vs baseline, first effect of T1 and T5 | me | todo |

### December

| # | Task | Owner | Status |
|---|---|---|---|
| T13 | Valentine's and Mother's Day long-lead pitches (sent mid-Dec to mid-Jan; redesign season is Jan to May) | me drafts, Stacey sends | todo |
| T14 | Mid-December review against targets (below). Holiday cut-off is 11 Dec | me | todo |

### January (held until after the holidays)

| # | Task | Why held | Status |
|---|---|---|---|
| T15 | Schema cleanup: one homepage entity with a stable `@id`, referenced from Service nodes; remove the duplicate Organization/WebSite blocks and the blank `sameAs`. No invented hours, coordinates or listings. **Needs Hadar's yes**: the snippet renders on the frozen page | Touches every page incl. the frozen one; low ranking value | todo |
| T16 | Service-area vs storefront decision (N7), and the Business Profile change if any | Re-verification can drop the profile for days or weeks | todo |
| T17 | ~~Act on T3 overlap~~ | Closed 27 Oct: T3 found no overlap worth merging | closed |

---

## 3. Not doing (and why)

- **Google Ads:** est. $310 to $1,230 per client against a ~$1,500 job (26 Oct).
- **Growing Instagram:** 331 sessions, 1 lead since June. Revisit only if N6 says DMs bring clients.
- **Citation volume / "entity stacking" / black hat:** a few accurate listings beat hundreds; the link profile already carries ~2,600 spam domains.
- **FAQ schema work:** Google shows FAQ results only for government and health sites since 2023.
- **Exact-match domain:** never migrate an established brand.
- **Disavow:** only if N2 shows a manual action.

---

## 4. How we judge it (mid-December, Codex's numbers)

- 20 to 25 review asks sent, 7 to 12 new reviews.
- Every warm pitch sent with its follow-up; 0 to 2 placements is normal by then.
- GBP views, calls, website clicks vs the N3 baseline.
- Referral sessions above zero once T1 is live (today: 4 in five months).
- Organic clicks and Bloom enquiries by source vs the T2 baseline.

The off-site work is judged a failure only after ~25 asks, 30+ pitches and 8 to 12 weeks.
"Off-site is why traffic is flat" is a hypothesis; T1, T2 and T3 are how we test it.

---

## 5. Baseline, 27 Oct 2026 (T2) and overlap check (T3)

**Search Console, organic:** 129 clicks / 8,298 impressions (28 Sep to 25 Oct); 153 / 9,240 the
four weeks before; 440 clicks in 90 days, of which `/pages/turn-ring-into-necklace` 243 and the
homepage 55 (brand: "lorinczi" at position 2.2).

**GA4, human sessions, 28 Sep to 25 Oct (sessions / key events):** organic 173 / 7, direct 98 / 4,
social 45 / 0, AI assistants 32 / 2, referral 2 / 0.

**Google, mobile, located in San Francisco (DataForSEO, 27 Oct):** Lorinczi is not in the top 20
or the map pack for "jewelry redesign san francisco" or "custom jewelry designer san francisco".
Map pack holders: Design Jewelers (80 Google reviews), D&H Jewelers (32), La Bijouterie (101),
Robin Woolard Custom Designs (34), Nick Engel & Co. (101). The nearest comparable, a one-person
custom studio, holds a pack spot with 34 reviews: that is the review count to aim at. Reddit
r/AskSF threads rank on page one for both searches.

**T3, query x landing page, 90 days:** of 1,473 queries, 16 split across 2+ pages with 5+
impressions each, carrying 7 clicks. The splits are all broad head terms ("jewelry redesign",
"jewelry restyling", "redesign jewelry", "heirloom jewelry redesign") where every page sits at
position 40 to 90. That is the authority ceiling, not pages competing: merging them would not
lift a page from 50 to 10, and two past merges proved it. No consolidation.
