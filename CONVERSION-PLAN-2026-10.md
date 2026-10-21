# Lead conversion: diagnosis and plan (21 Oct 2026)

Goal: more real enquiries from the visitors the site already gets. Window: 23 Jul to 20 Oct 2026 (90 days), GA4 with San Francisco, Tel Aviv and `variant=` landings excluded.

## 1. The denominator is wrong, and it hides the real rate

GA4 shows 1,842 sessions. About 620 of them are crawlers, not people:

| Segment | Sessions | Evidence |
|---|---|---|
| desktop, (direct)/(none) | 522 | 80% bounce, 22 s average |
| desktop, source (not set) | 104 | 0.9 s average, 97% bounce |
| /pages/faq desktop landings | 84 | 0 engaged, 0 s, scattered countries |
| Singapore, Ashburn, Santa Clara, Council Bluffs | 116 | data-centre cities |
| "spike" week of 12 Oct (276 sessions) | ~150 | one desktop crawler walking product pages, 0 engagement |

People: roughly 1,200 sessions, 80% on phones. 21 of the 22 lead sessions were on a phone. Desktop humans are about 200 sessions and produced 1 lead.

Any lead rate quoted against 1,842 is understated by a third. The weekly readout has to use a human denominator (see §5).

## 2. The funnel, people only

| Step | Sessions | Share |
|---|---|---|
| Human sessions | ~1,200 | 100% |
| Clicked a button-style CTA | 145 | 12% |
| Reached /pages/contact | 73 | 6% |
| Started typing in the form | 31 | 2.6% |
| `generate_lead` | 22 | 1.8% |
| ...of which 14 to 16 Sep test burst | 8 | |
| **Real contact enquiries** | **14 to 16** | **1.2 to 1.3%** |

Two more lead paths GA4 does not count as leads:

- **$0 "free consultation" checkouts:** 6 `purchase` events (5 people: Austin, Fort Lauderdale, Secaucus, Edmonton x2, Los Angeles). These are bookings that went through Shopify checkout as a $0 order. 18 `begin_checkout`, of which 5 are a Dutch bot.
- **Bloom booking widget** on the same product page. No data here at all.

So the true rate is about 1.7% including checkouts, unknown with Bloom.

## 3. The form is not the leak

- 26 `contact_form_abandon` events, 12 with every field filled and a message written. These looked like lost enquiries. They are not: nearly every one pairs with a `generate_lead` from the same city on the same day (Black Hawk, Novato, Indio, Cape Coral, Elkins, San Ramon, Oakland, Oyster Bay, Las Vegas, Townsville). The event fires on `visibilitychange: hidden`, which is exactly what happens when the photo picker opens on a phone. It is counting the upload step, not abandonment.
- The remaining abandons without a lead cluster on 1 Oct (8 form starts from 8 scattered US cities on a 14-session day) plus Amsterdam, Kazan, Tampa, Orlando, Georgetown with `form_submit` but no lead. Those are form-fill bots stopped by Shopify's captcha.
- The 7 `bloom_submit_failed` events are the Bloom side copy failing; Shopify still delivered the enquiry (same sessions show the thank-you render).

Conclusion: people who start the form finish it. Fixing the form will not move the number. Getting people to the ask will.

## 4. Where the ask is lost

### 4a. The cost page is a cul-de-sac for the highest-intent traffic
- Ring-to-necklace is the top organic page (282 sessions). Its hero CTA is "What does it cost?". On phones, 57 visitors went from it to the cost page; 3 went to contact.
- On the cost page, 68 people used the instant estimator, 64 abandoned it, 6 clicked "Get My Exact Quote, Free" (9%). 4 form starts, 1 lead from 198 sessions.
- The estimator sits at 11% of the page; the embedded form at 64%, behind the "Give your old jewelry a new story" block, 13 FAQ rows and the related links. The result panel shows a range and a comparison to buying new, then one button. There is no "send me a photo and I'll confirm this" step at the moment the visitor has just told us what they want made, in what metal, with what stones.

### 4b. The homepage sends people shopping
- 566 sessions, 6% CTA rate (the lowest of the content pages). Hero CTA "Book a free consultation" goes to the $0 product page.
- Next page from the homepage on phones: necklaces 65, all collections 37, rings 24, cost 23, custom gallery 16, contact 14, free consultation 14. The header has 9 shop links and 1 "Contact Me" deep in a menu, for a business that lives on commissions.

### 4c. The contact page does not reassure at the moment of the ask
- 73 people reached it, 31 typed anything (42%). The only recent Clarity recording: a visitor clicked "Send me your photos" on the San Francisco page, spent 29 s on the contact page clicking around the form, left for the before-and-after page for 95 s, came back for 1 s and left. She went looking for proof the form did not give her.
- The page is a heading ("Not sure where to start? I'm here to answer your questions.") and the form. No example of a finished piece, no price anchor, no "here is what happens after you press send", no sign that photos are optional.

### 4d. Two booking paths on one product page
- /products/free-consultation carries a Bloom scheduler iframe and, judging by the `add_to_cart` and `purchase` events, a Shopify buy path for a $0 item ("Pay $0.00" at checkout). Visitors pick one at random; neither is counted as a lead; 12 non-bot `begin_checkout`s did not complete.

## 5. Measurement fixes needed for any of this to be judged

1. **Human denominator.** Define the lead-rate denominator as sessions with a known source/medium, excluding the data-centre cities above. Or register a GA4 "internal/bot" filter for desktop + (direct) + bounce. Without this the target in §7 cannot be read.
2. **Abandon event.** Do not fire `contact_form_abandon` within ~90 s of a click on the file input, or fire it on `pagehide` only. Today it mostly measures the photo picker.
3. **Count every lead path.** Mark `purchase` of the free-consultation product as a lead (or remove that path, §6.4), and get a monthly Bloom booking count from Stacey.
4. **Register the event parameters already being sent as GA4 custom dimensions:** `cta_label`, `cta_destination`, `cta_position`, `furthest_field`, `scroll_percent`, `bloom_fail_reason`. Only `fields_filled`, `wrote_message`, `seconds_on_form` and `message_length` are registered today, so we cannot see which button people click. Five minutes in the GA4 admin UI (Hadar), or enable the Analytics Admin API on GCP project 829030717997 and I do it.

## 6. What to change, in order of expected effect

| # | Change | Where | Why this first | Expected effect (90 days) |
|---|---|---|---|---|
| 1 | After the estimate, make the next step the enquiry: result panel followed directly by "Send me a photo of the piece and I'll confirm this range within two business days", with the form (or a prefilled link to it) right there, not 50% further down | /pages/jewelry-redesign-cost | 68 people per quarter tell us exactly what they want and then leave; the most qualified visitors on the site | estimator-to-enquiry 9% to 25%: +10 enquiries |
| 2 | Ring-to-necklace: primary CTA becomes the photo ask ("Send me a photo of your ring"), "What does it cost?" stays as the secondary; add a second ask after the transformations gallery, with the $150-$600 range stated inline so the cost detour is unnecessary | /pages/turn-ring-into-necklace | 57 of 216 phone visitors leave for the cost page; only 3 reach contact | direct enquiries from 3 to ~10 |
| 3 | Contact page: above the form, one before-and-after pair, the price range sentence, three lines on what happens after sending, "photos optional, send them later if easier" | /pages/contact | 58% who arrive never type; the one recording shows a visitor leaving to look for proof | arrive-to-start 42% to 60%: +5 enquiries |
| 4 | One booking path: the free-consultation page keeps the Bloom scheduler, loses the $0 buy button; homepage hero points to the photo ask on /pages/contact, "Book a consultation" becomes secondary | / and /products/free-consultation | Two competing paths, neither counted, 12 abandoned $0 checkouts | +3 to 5 counted leads, cleaner data |
| 5 | Measurement (§5) | theme + GA4 admin | Nothing above can be judged without it | none directly |
| 6 | Header: "Contact Me" or "Start a redesign" as a visible top-level item on phones, not inside a submenu | header | The business is commissions; the nav is a shop | small, cheap |

Not recommended now: form field changes (the form converts), desktop-specific work (200 human sessions a quarter), more content pages (traffic, not conversion).

Voice rules apply to every line of new copy: first person, no em-dashes, the cost-page body as the exemplar, ICP playbook for the grief and divorce pages.

## 7. Target and judge

- **Baseline (90 days):** 14 to 16 real contact enquiries + 5 checkout bookings on ~1,200 human sessions: 1.3% contact, ~1.7% all paths.
- **Target by end of February:** 3% of human sessions become a counted enquiry (all paths), ring-to-necklace at 3% on its own. At flat traffic that is 12 enquiries a month instead of 6 to 7.
- **Judge:** GA4 `generate_lead` + free-consultation `purchase` (or its replacement event), QA cities and test submissions excluded, over the human denominator, 8 weeks after vs the 8 weeks before, read with Poisson intervals (at these counts, 8 vs 16 in a window is a real difference; 6 vs 9 is not).
- **Leading indicators, weekly:** estimator-to-enquiry clicks, contact-page arrive-to-start, CTA click rate on ring-to-necklace, and `begin_checkout` on the consultation product going to zero.
- **Sequencing:** one page per week, dated in `seo-changelog.md`, so each change has its own before/after. Items 1 and 2 ship first, in that order.

## 8. Open items and access

- Shopify orders for the free-consultation product (to see who the 5 bookers were and whether Stacey replied): the Shopify MCP needs re-auth (`/mcp`), or `SHOPIFY_CLIENT_SECRET` in the environment.
- Bloom: monthly count of bookings made through the widget. Only Stacey can see this.
- Stacey's reply time to enquiries and what she sends first. A lead answered in three days is half a lead; this is outside the site but inside the goal.
- GA4 custom dimensions (§5.4): Hadar in the GA4 UI, or enable the Admin API.
- Screenshots at phone and desktop widths for the visual audit of each ask: the headless Chromium download for the browse tool stalled in the sandbox (1.5 MB after ten minutes). `npx playwright install chromium-headless-shell` from a normal terminal fixes it.
