# Amazon Review API Complete Guide: How to Scrape Amazon Reviews at Scale — Which Tool Is Actually Worth It, How Much Does It Really Cost, and Is ScraperAPI the Right Pick? (With Full Plan Comparison and Working Discount Tips)

There's a moment every e-commerce developer or data analyst hits at some point. You've got a product ASIN, you need its reviews, and you type "amazon review api" into Google expecting a neat, official solution waiting for you.

Then you discover the truth: Amazon's own Product Advertising API doesn't actually return review text or star ratings. It never really did. So now you're staring at a gap between what you need and what officially exists — and wondering who's filled it.

A lot of people have. That's where third-party Amazon review APIs come in, and it's a surprisingly active market with real differences between providers. Let's walk through it properly.

---

## Why Amazon Doesn't Have a "Review API" (And What This Actually Means for You)

Amazon's official Product Advertising API (PAAPI 5.0) has one core purpose: helping affiliates display product links and earn commissions. It gives you product titles, images, pricing, and availability. What it famously does *not* return is review data — no star ratings, no review counts, no review text.

This isn't a bug; it's deliberate. Amazon tightly controls its review ecosystem because it's one of the platform's most valuable assets. The result is that anyone who legitimately needs bulk Amazon review data — for sentiment analysis, competitor research, brand monitoring, or building a product intelligence tool — has to go through a scraping layer.

That scraping layer is what the Amazon review API market has built itself around.

The challenge is that Amazon is one of the most aggressively anti-scraping websites on the internet. It rotates page structures, fingerprints browser behavior, blocks data center IPs, and regularly updates its bot-detection logic. Building your own scraper that reliably handles this at scale is a serious engineering project. Most teams find it faster and cheaper to pay someone who's already solved it.

---

## What Data Can You Actually Get from an Amazon Review API?

Before choosing a tool, it's worth being precise about what "Amazon review API" actually covers, because different providers return different things:

- **Review text** — the written body of each customer review
- **Star rating** — 1 to 5 stars per review
- **Review title** — the headline text
- **Reviewer name and profile link**
- **Verified purchase status** — whether the reviewer actually bought the product
- **Review date** — when the review was posted
- **Helpful votes count** — how many users marked the review as helpful
- **Overall product rating** — aggregate star score and total review count (usually from the product page itself)
- **Review pagination** — whether you can pull beyond the first page of reviews

The nuance here matters: some APIs return review data as part of the product detail page (PDP) response — you call a product endpoint and reviews come along for the ride. Others have dedicated review endpoints. And as of Amazon's May 2026 update, which removed public review bodies from standard product page HTML, what's reliably accessible has narrowed — most providers now surface the featured review sample (roughly 8–13 reviews) that appears on the PDP, rather than the full paginated review archive.

If you need *all* reviews for a product with thousands of them, the realistic answer in 2026 is: the easily-accessible review corpus is the featured set. Deep pagination of all reviews is significantly harder and less reliably supported across providers.

---

## ScraperAPI's Amazon Review API: How It Works

ScraperAPI is one of the most widely-used web scraping infrastructure providers, and it has dedicated Amazon endpoints that include review data.

Their **Amazon Product API** endpoint (`/structured/amazon/product`) accepts an ASIN plus a country code and TLD parameter, and returns a structured JSON response that includes product information *and* all publicly available reviews from that product page. You don't need to build an HTML parser — the data comes back clean.

Here's how a basic call looks in Python:

python
import requests

payload = {
    'api_key': 'YOUR_API_KEY',
    'asin': 'B07FTKQ97Q',       # Replace with your target ASIN
    'tld': 'com',               # amazon.com
    'country_code': 'us'        # geo-targeting
}

r = requests.get(
    'https://api.scraperapi.com/structured/amazon/product',
    params=payload
)

print(r.json())


The JSON response includes `reviews`, `average_rating`, `total_reviews`, product specs, images, feature bullets, pricing, availability, and more. It supports all major Amazon marketplaces — `.com`, `.co.uk`, `.de`, `.co.jp`, `.com.au`, and over a dozen others — via the `tld` parameter.

One important thing to know about the credit cost: Amazon is classified as an E-Commerce domain, so each request costs **5 credits** rather than the standard 1 credit. If you also need JavaScript rendering or premium proxies (which sometimes aren't necessary for the structured endpoint but may be for the raw HTML endpoint), costs stack up further. More on that in the pricing section.

👉 [Start your free ScraperAPI trial — 5,000 credits, no credit card required](https://www.scraperapi.com/?fp_ref=coupons)

---

## The Credit System Explained: What You're Actually Paying Per Review Pull

This is the part most people miss on their first read of the pricing page, and it's worth spending time on.

ScraperAPI's plans are priced in **API credits**. Every request you make burns some number of credits — but not all requests cost the same number of credits. The domain you're scraping and the parameters you use both multiply the base cost.

Here's the breakdown for the parameters you'll most likely use when scraping Amazon reviews:

| Request Type | Credits Per Request |
|---|---|
| Standard webpage (unprotected) | 1 |
| Amazon product page (E-Commerce) | 5 |
| Google/Bing/SERP | 25 |
| LinkedIn | 30 |
| +`render=true` (JS rendering) | +10 |
| +`premium=true` | +10 |
| +`ultra_premium=true` | +30 |
| +Cloudflare bypass | +10 |
| +`premium=true` + `render=true` combined | 25 total |
| +`ultra_premium=true` + `render=true` combined | 75 total |

What this means in practice: if you're pulling Amazon product data (including reviews) using the structured endpoint, you're spending 5 credits per request. On the Hobby plan's 100,000 credits, that's 20,000 Amazon product pulls — not 100,000.

The good news: ScraperAPI only charges for **successful requests** (HTTP 200 or 404 responses). If a request fails, you don't pay. That's genuinely fair, and it's one of the reasons developers stick with the service — you're paying for data you actually received.

ScraperAPI's dashboard also includes a **Domain Multiplier tool** where you can look up the credit cost for any specific URL before committing to a scraping run. Use it before planning large jobs.

---

## ScraperAPI Plans: Full Comparison Table

ScraperAPI currently offers the following tiers. All paid plans include JavaScript rendering, rotating proxies (40M+ IPs across 50+ countries), automatic CAPTCHA/anti-bot bypass, custom session management, retry logic, unlimited bandwidth, and a 99.9% uptime SLA.

| Plan | Monthly Price | Annual Price (10% off) | Credits / Month | Concurrent Threads | Geo-Targeting | Pay-As-You-Go | Get Started |
|---|---|---|---|---|---|---|---|
| **Free Trial** | $0 (7 days) | — | 5,000 (one-time) | 5 | Basic | No |  [Start Free Trial](https://www.scraperapi.com/?fp_ref=coupons) |
| **Hobby** | $49/mo | $44.10/mo | 100,000 | 20 | US & EU only | No |  [Get Hobby Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Startup** | $149/mo | $134.10/mo | 1,000,000 | 50 | US & EU only | No |  [Get Startup Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Business** | $299/mo | $269.10/mo | 3,000,000 | 100 | Global | No |  [Get Business Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Scaling** ⭐ Most Popular | $475/mo | $427.50/mo | 5,000,000 | 200 | Global | Yes |  [Get Scaling Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Professional** | $975/mo | $877.50/mo | 10,500,000 | 300 | Global | Yes |  [Get Professional Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Advanced** | $1,975/mo | $1,777.50/mo | 21,500,000 | 500 | Global | Yes |  [Get Advanced Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 22M+ | 500+ | Global | Yes |  [Contact Sales for Enterprise](https://www.scraperapi.com/?fp_ref=coupons) |

**A few details worth noting before you pick:**

- **Geotargeting is plan-gated.** The Hobby and Startup plans only provide US and EU proxy access. If you need to scrape Amazon.co.jp, Amazon.com.mx, Amazon.com.au, or any other non-US/EU marketplace with country-specific IP targeting, you need Business or higher.
- **Pay-As-You-Go starts at Scaling.** On Hobby, Startup, and Business, running out of credits mid-month means upgrading or contacting support. From Scaling upward, you can keep going on a fixed PAYG rate — with an optional monthly spending cap so there are no surprise bills.
- **Credits don't roll over.** Your balance resets at each renewal cycle. Size your plan to your actual usage rather than buying headroom you won't use.
- **Annual billing = 10% off, automatically.** No coupon code needed — just select annual billing at checkout and the discount applies immediately.
- **Unlimited analytics history** is available from Business and above. Hobby and Startup are capped at 30 days of dashboard data.

---

## Is There a Discount Code for ScraperAPI?

Yes and no, depending on what you're looking for.

The most reliable discount is the built-in **10% off on annual plans** — it applies automatically at checkout when you select annual billing, no code required. For a Scaling plan subscriber, that's nearly $570 in savings per year without doing anything special.

For promotional codes, there are third-party coupon aggregators listing codes like `DATALOVER` or `ANWAR10` for 10% off monthly subscriptions — though availability and validity change frequently, so it's worth checking before committing. The most dependable approach is to sign up through a current promotional link to catch any active introductory offer.

👉 [Check the current sign-up offer and start your free trial](https://www.scraperapi.com/?fp_ref=coupons)

---

## Which Plan Should You Choose for Amazon Review Scraping?

Since Amazon costs 5 credits per request on the structured endpoint, the math shifts considerably from the headline credit numbers. Here's a practical guide:

**Hobby ($49/mo → 100,000 credits):** At 5 credits per Amazon request, you're looking at roughly **20,000 Amazon product pulls per month** — enough for a small product monitoring tool, a research project, or a scraper you're building and testing. Good for personal projects or early-stage development.

**Startup ($149/mo → 1,000,000 credits):** Roughly **200,000 Amazon product pulls per month**. This is a solid tier for a small SaaS application, an agency scraping on behalf of a few clients, or a competitive intelligence tool used by a small team. Note: still limited to US/EU geotargeting.

**Business ($299/mo → 3,000,000 credits):** About **600,000 Amazon product pulls per month**, plus global geotargeting. This is the first tier where you can reach non-US/EU Amazon marketplaces with proper regional IP targeting — relevant if your use case involves international competitor analysis or multi-market price monitoring.

**Scaling ($475/mo → 5,000,000 credits):** Roughly **1,000,000 Amazon product pulls per month**, plus Pay-As-You-Go overflow so you're never hard-capped. This is where production-grade infrastructure starts — daily sweeps across large product catalogs, automated brand monitoring, or data products sold to clients.

**Professional and above:** If you're asking "is this the right tier for me?" you're probably not there yet. These plans are for teams with dedicated data pipelines, enterprise SLAs, and predictable high-volume workloads.

---

## How ScraperAPI Stacks Up Against Other Amazon Review API Tools

The Amazon scraping API market has a range of players worth knowing. Based on independent testing from March 2026:

| Provider | Success Rate | Response Time | Cost per 1K Amazon Requests | Starting Price |
|---|---|---|---|---|
| **ScraperAPI** | 100% | ~11,800ms | ~$0.49 (at 5 credits/req on Hobby) | $49/mo |
| **Scrape.do** | 100% | ~3,000ms | ~$0.12 | Freemium |
| **Decodo** | 100% | ~4,100ms | ~$1.00 | $19/mo |
| **ScrapingBee** | 99.37% | ~3,200ms | ~$0.20 | $49/mo |
| **Bright Data** | 97.83% | ~10,200ms | ~$1.50 | Pay-as-you-go |
| **Oxylabs** | 100% | ~13,500ms | ~$0.89 | $75/mo |
| **ScrapingDog** | 89.06% | ~2,500ms | ~$0.20 | $40/mo |

ScraperAPI sits at 100% success rate in benchmark testing — which is actually its strongest argument. Reliability on Amazon, a notoriously aggressive anti-bot target, is the hardest thing to maintain. Scrape.do is faster and cheaper per request; ScrapingBee is faster too; but ScraperAPI's consistency across diverse product types and its extensive structured data endpoint ecosystem make it a dependable default, especially for teams that need to integrate quickly and want clean JSON out of the box.

The structured Amazon Product endpoint is what really differentiates ScraperAPI for review use cases specifically. You send an ASIN, you get back a JSON object with product metadata and reviews pre-parsed — no HTML parsing logic on your end required. For teams without dedicated data engineering resources, this is a meaningful time-saver.

---

## Real User Feedback: What People Actually Say

ScraperAPI holds a **4.5 out of 5 rating on Trustpilot** with over 40 reviews. The pattern across positive reviews is consistent: clean documentation, easy integration (you can drop it into an existing requests setup as a proxy replacement), and responsive support.

One user with over four years on the platform noted it remains "the most reliable and professional HTML scraping service" they've used. Another described saving "thousands of dollars every month" for clients after switching, citing the pay-for-successful-requests model as a key differentiator.

The critical feedback is also worth knowing: the main complaint across negative reviews isn't about reliability — it's about the credit multiplier system being less intuitive than the headline credit numbers suggest, particularly once you start mixing parameters on harder targets. One enterprise-level user had a serious dispute over pricing terms for a non-standard bulk deal, which resulted in a public back-and-forth on Trustpilot. Standard plan users on documented pricing don't typically hit this issue, but it's worth reading the fine print on large custom deals.

The bottom line from independent aggregation: for developers doing standard Amazon scraping on published plan terms, ScraperAPI is well-regarded and consistently recommended.

---

## Getting Started: Five Minutes from Signup to First Amazon Review Pull

Here's the fastest path from zero to working Amazon review data:

**Step 1:** Sign up for the free trial — 5,000 credits, no credit card.

👉 [Create your ScraperAPI account here](https://www.scraperapi.com/?fp_ref=coupons)

**Step 2:** Grab your API key from the dashboard.

**Step 3:** Make your first Amazon product call:

python
import requests
import json

payload = {
    'api_key': 'YOUR_API_KEY',
    'asin': 'B07FTKQ97Q',
    'tld': 'com'
}

response = requests.get(
    'https://api.scraperapi.com/structured/amazon/product',
    params=payload
)

data = response.json()

# Pull basic info
print("Product:", data.get('name'))
print("Rating:", data.get('average_rating'))
print("Reviews:", data.get('total_reviews'))

# Reviews array
reviews = data.get('reviews', [])
for review in reviews:
    print(f"\n⭐ {review.get('rating')} — {review.get('title')}")
    print(review.get('body'))


**Step 4:** Check your dashboard's Domain Multiplier to confirm the credit cost before running at scale.

**Step 5:** Upgrade to a paid plan that matches your actual monthly Amazon pull volume.

---

## Common Questions About Amazon Review APIs

**Can I get all reviews for a product, not just the first page?**

As of Amazon's May 2026 update, the full paginated review archive is significantly harder to access reliably. Most providers — including ScraperAPI — return the featured review set visible on the product detail page, which is typically 8–13 reviews. For products with thousands of reviews, getting the complete corpus requires hitting the dedicated review pages with pagination, which costs additional requests and is less uniformly supported.

**Is scraping Amazon reviews legal?**

Collecting publicly visible data is generally considered lawful in most jurisdictions, and several court cases have upheld the legality of scraping publicly accessible web content. However, Amazon's Terms of Service prohibit scraping, and the legality is jurisdiction-dependent. For compliance-sensitive projects, consult legal counsel.

**How long does a free trial last?**

ScraperAPI's trial gives you 5,000 credits over a 7-day window. New accounts also get 1,000 free API credits per month that persist after the trial period, good for ongoing small-scale testing with up to 5 concurrent connections.

**What if I run out of credits mid-month?**

On Hobby, Startup, and Business plans, you can upgrade to the next tier or contact support. On Scaling and above, Pay-As-You-Go kicks in automatically (with an optional spending cap you set in the dashboard).

**Do credits roll over month to month?**

No. Credits reset at each billing cycle. Size your plan to your expected monthly volume.

---

## Final Take

If you typed "amazon review api" into a search engine, you're probably trying to solve a concrete problem: get review data from Amazon reliably, at a scale that manual methods can't handle, without spending months building proxy infrastructure.

ScraperAPI is one of the most practical answers to that problem. The structured Amazon Product endpoint returns clean JSON — reviews included — in a single API call. The 100% success rate benchmark speaks to reliability where it matters most. And the 5,000-credit free trial means you can test against your actual ASINs before spending anything.

The credit multiplier system requires some up-front math (5 credits per Amazon request, not 1), but once you've done that calculation for your specific use case, the pricing becomes predictable. Pick the plan that covers your monthly Amazon pull volume with a bit of headroom, opt for annual billing to pocket the 10% discount, and you're set.

👉 [Start your free ScraperAPI trial — no credit card required](https://www.scraperapi.com/?fp_ref=coupons)
