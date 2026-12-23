# Druto starter page — reverse-engineering teardown

- **Source:** https://druto.in/buy/starter/
- **Retrieved:** 2026-12-23
- **What it is:** the paid-acquisition landing page for Druto, a QR-based digital loyalty
  product (stamp cards for cafés, salons, gyms and similar local businesses). Starter plan,
  ₹999/year.
- **Why it is kept here:** it is the closest thing in the Indian market to the page this
  repository builds for local businesses — one product, three tiers, a WhatsApp-or-call
  close. The conversion structure is worth copying; several parts are worth deliberately
  not copying.

## What this teardown is based on

| Read | Not read |
| --- | --- |
| The full rendered page text, section by section, in document order | The HTML source, CSS, JS bundle or network requests |
| The pricing cards, their numbers, struck-through prices and badges | Lighthouse or Core Web Vitals numbers |
| All seven FAQ questions and answers | Whether the FAQ is an accordion, a `<details>` block or a scripted component |
| The two contact paths and the phone number placement | Analytics, A/B tests, the signup and checkout flow after the CTA |

The site was not reachable from the build environment, so everything in the technical
section is **inference from the extracted text**, and is labelled as such. Nothing below
claims to be a measurement that was not taken.

---

## 1. Section-by-section anatomy

In the order a visitor meets them.

| # | Section | What it says | Job it does |
|---|---|---|---|
| 1 | Hero | "Turn first visits into regulars." + three chips: 3-day free trial · no payment details · live in 2 minutes | States a business outcome, not a feature, and removes the three cheapest objections before the fold |
| 2 | Product visual | A phone mockup showing a live stamp card ("Borcella Café — Coffee card — 1 more visit to a free cappuccino") | Shows the thing itself, with a named fake business, so the visitor can imagine their own shop in it |
| 3 | Category ticker | Cafés ✺ Salons ✺ Gyms ✺ Restaurants ✺ Car washes ✺ Bakeries ✺ Spas ✺ Retail… | Self-recognition. The visitor finds their own category and stops scrolling |
| 4 | One-line promise | "From first visit to regular" / "Go live today. Your customers need nothing but their phone camera." | Kills the biggest objection — "my customers won't install an app" — in the customer's own words |
| 5 | Feature umbrella | "One QR code. Everything you need." / "Every plan includes stamp cards, scratch cards, rewards, the AI menu and analytics." | Removes feature-comparison anxiety before pricing appears |
| 6 | Demo | "Watch a quick demo" | Lets a sceptic verify the product without signing up |
| 7 | Stats band | 500+ active businesses · 50K+ stamps · 40% avg repeat rate boost · 2 min to set up | Borrowed credibility, placed immediately above the price |
| 8 | Pricing | Basic ₹999/yr (₹1,999) · Growth ₹2,499/yr (₹4,999) — *Most popular* · Pro ₹4,999/yr (₹9,999) · Enterprise: call or message | The decision |
| 9 | Reassurance | "All plans start with a 3-day free trial. No payment required to start." | The same risk reversal again, this time directly under the price |
| 10 | FAQ | 7 questions: what it is → how it works → app? → multiple branches? → free QR stand? → free for customers? → which businesses? | Objection handling in the order objections actually arise |
| 11 | Closing CTA | "Ready to bring your customers back?" + phone + email | Catches the reader who scrolled past pricing without deciding |
| 12 | Footer | © 2025-2026 Druto | Nothing |

The order is the lesson. **Outcome → product → self-recognition → objection → features →
proof → price → reassurance → objections → close.** The price sits at roughly the 65%
mark, after every objection that can be answered for free has been answered.

---

## 2. The seven conversion mechanisms

1. **The headline sells the result, not the product.** "Turn first visits into regulars" is
   what a café owner wants; "QR-based digital stamp cards" is what Druto sells. The product
   name appears in the subhead, one line later.
2. **Risk is removed three times before the price.** Trial, no card, two minutes — in the
   hero. Then again under pricing. Repetition here is deliberate: the reader who skips to
   pricing still meets it.
3. **The customer's objection is answered in the customer's words.** "Do my customers need
   to download an app? No." appears in the hero, the feature block and the FAQ. One
   objection, three placements — because for a counter-top product, an app requirement
   kills the deal.
4. **Price is reframed as pocket change before the number lands.** "Less than ₹3 a day for
   a single store" precedes ₹999/year. The annual figure never has to be judged on its own.
5. **Anchoring is visual.** Every tier shows a struck-through price at exactly double the
   real one. The saving is legible at a glance and needs no arithmetic.
6. **Comparison cost is driven to near zero.** "Every plan includes stamp cards, scratch
   cards, rewards, the AI menu and analytics" — so the tiers differ only on locations,
   branch detection and support. The buyer is choosing a size, not a feature set.
7. **The middle tier is marked.** "Most popular" on Growth, between a ₹999 entry and a
   ₹4,999 Pro. The badge does the work that a recommendation would do in person.

Two smaller ones worth noting: the **free physical QR stand** turns a digital subscription
into something that arrives in a box, and the **phone number sits inside the pricing table**
— the highest-intent position on the page, where a hesitant buyer of a ₹4,999 plan wants a
human, not a form.

---

## 3. What is weak, and should not be copied

| Problem | Why it matters |
|---|---|
| "500+ active businesses", "50K+ stamps", "40% avg repeat rate boost" carry no basis, date or source | A careful buyer discounts all three, and the 40% claim is the one a competitor could challenge. State the basis ("as of Dec 2026, from our own dashboard") or drop it |
| No named testimonials, no logo wall, no case study | The single biggest gap. For a counter-top product, one café owner saying "we went from 200 to 340 repeat visits" outsells every number in the stats band |
| "Most popular" with no number behind it | Fine as a nudge; stronger as "chosen by 6 in 10 new businesses" |
| Annual-only billing, no monthly | Protects cash, costs trials. For a ₹999 product, a ₹99/month option usually converts more first-time buyers |
| Never says what happens when the trial ends | The exact moment of decision is the one the page is silent on. Say it plainly: no charge until day 4, cancel any time |
| Pro is 2× Growth for three more locations and a manager | The jump needs a story, not a feature delta. Either add a real Pro-only capability or move the tier up-market |
| "AI menu" is listed twice and explained nowhere | A feature that appears in a list and in no other sentence reads as filler |
| No refund or cancellation answer in the FAQ | After price, this is the most common unanswered objection |
| Demo video with no text summary | Anyone on a muted phone at a counter gets nothing from it |
| Enterprise has no price and no anchor | "Custom pricing" as the top tier works, but it should say what triggers it — number of outlets, or annual spend |

---

## 4. Technical read (inference, not measurement)

Everything here is deduced from how the page text was delivered. It is a starting
hypothesis for a real audit, not a substitute for one.

| Observation | Inference |
|---|---|
| The complete page text, including pricing and FAQ answers, was returned by a text extractor with no JavaScript execution | Server-rendered or statically generated. The content is not behind client-side rendering — good for SEO and for slow phones on 4G |
| A single long page with no navigation links in the extracted text | A focused landing page, deliberately stripped of site navigation so there is one path: the CTA |
| `og-image.jpg` and `favicon.png` are declared | Basic social and browser metadata is present; link previews will render |
| Pricing as four cards rather than a table | Mobile-first decision — cards stack, tables do not |
| FAQ as a flat list of question/answer pairs | Almost certainly an accordion in the browser; whether it also ships `FAQPage` structured data could not be confirmed |
| Category ticker repeats the same twelve categories | A CSS marquee loop rather than a static list — decorative, so it should be `aria-hidden` |

**Not established:** framework (Next.js, Astro, plain HTML — indistinguishable from text),
CSS approach, bundle size, image formats, LCP/CLS/INP, analytics or experiment tooling, and
the entire signup flow after the CTA. Anyone quoting those numbers from this file is making
them up.

---

## 5. Reusable template — twelve blocks for a local-business offer page

The Druto structure, rewritten as a fill-in skeleton for this repository's own tiers
(₹1,499 / ₹2,999 / ₹4,999). Every block is optional except 1, 2, 7 and 8.

| Block | Formula | Example for a Koppal bakery |
|---|---|---|
| 1. Outcome headline | *[What the customer gets]* — not what we build | "Be findable on Google before the morning rush." |
| 2. One-line mechanism | *We do X so that Y* | "One page, one WhatsApp button, correct hours — done in a week." |
| 3. Risk chips (×3) | No advance · No monthly fee · Live in *[n]* days | "No advance. No monthly fee. Live in 7 days." |
| 4. Product in context | Screenshot of *their* screen, with a named local business | A phone showing a bakery page with a "Message on WhatsApp" button |
| 5. Audience ticker | The categories you actually serve | Shops ✺ Bakeries ✺ Coaching centres ✺ Clinics ✺ Salons |
| 6. Parity block | What *every* tier includes | "Every package includes a mobile page, WhatsApp routing and Google Business setup." |
| 7. Proof band | Numbers with a basis, or one named customer | "12 businesses live in Koppal district, as of Dec 2026." |
| 8. Three tiers | Entry · middle marked · top | ₹1,499 · ₹2,999 *(most chosen)* · ₹4,999 |
| 9. Price reframe | Divide by the smallest honest unit | "₹4,999 once — about ₹96 a week in year one." |
| 10. Reassurance line | Directly under the price | "You see the page before you pay. If it is not right, we do not invoice." |
| 11. FAQ in objection order | What is it → how it works → will it work for *my* shop → what if I stop paying → refund | Six to eight questions, refund included |
| 12. Close | Restate the outcome + the fastest human path | "Send one WhatsApp message. We reply the same day." |

### Applying it to the existing ladder

| Tier | What the page must prove | The block that does it |
|---|---|---|
| Basic ₹1,499 | "Cheap does not mean broken" | Block 6 (parity) and block 3 (no monthly fee) |
| Standard ₹2,999 | "This is the one I actually need" | Block 8 badge, plus a one-line delta: "adds catalogue, hours and SEO" |
| Complete ₹4,999 | "Worth ₹2,000 more because of the domain and bookings" | Block 9 reframe, plus block 7 proof from a real Complete customer |

The one structural change I would make to the Druto order for this business: put the proof
band **after** the parity block and **before** the price, and make it a named customer with
a district, because a Koppal shop owner trusts a neighbour, not a percentage.

---

## 6. Pre-publish checklist for any page built from this template

- [ ] The headline names a result, and the product name appears no earlier than the subhead.
- [ ] Every number on the page has a basis, a date, or a named source. No exceptions.
- [ ] The biggest customer objection appears at least twice — hero and FAQ.
- [ ] The price is preceded by a per-day or per-week reframe and followed by a reassurance line.
- [ ] The tiers differ on size, not on features the buyer has to compare.
- [ ] One tier carries a badge; the badge has a number behind it.
- [ ] The FAQ answers refund and cancellation explicitly.
- [ ] The phone number or WhatsApp link appears at the pricing block, not only in the footer.
- [ ] Every image has alt text; the ticker is `aria-hidden`; the demo video has a text summary.
- [ ] Kannada parity holds — the template blocks exist in both languages, not just English.
- [ ] No claim is made that has not been delivered. If it has not shipped, it is not on the page.

---

## 7. One-line summary

Druto's page works because it sells a result, kills three objections before the fold,
flattens its feature list so the tiers only differ by size, and puts the price after the
proof. It loses because nothing on it is signed by a real customer, and three of its four
big numbers cannot be checked.
