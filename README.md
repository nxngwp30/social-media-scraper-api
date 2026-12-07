# Best Social Media Scraper API: What One Credit Buys, Why Vendor Speed Numbers Mislead, and Which Plan Fits Your Volume (Full Plan Table Inside)

Social Fetch sells its first 1,000 credits for **$14**, gives you **100 credits without a card** to test it, and lets purchased pack credits sit unused without expiring. That is a small enough first payment to answer the question that decides every social media scraper API purchase: does it return the pages you actually scrape, in a shape you can store?

Below is the full plan table, then the four things a per-1,000 headline rate hides. What a credit buys at each vendor. Whose speed number you are reading. Which coverage gaps end an evaluation before price matters. What an idle month costs.

> **Quick pick.** Test with the 1,000-credit pack at $14; the credits do not expire. If you will clear 10,000 credits a month and need one login, the **$29/mo Starter** is the cheaper rate at roughly $2.50 per 1,000. Three people or more need Growth (5 seats); 25 seats means Scale. Extra seats cost $5 each per month.
> 👉 [See Social Fetch's current plans, credit allowances and seat counts](https://socialfetch.dev/r/cash20)

## Social Fetch plans and prices

| Plan | Price | What you get | Seats | Purchase |
| --- | --- | --- | --- | --- |
| Credit pack (entry) | $14 one-time | 1,000 credits, never expire | 1 | [Buy the $14 starter pack](https://socialfetch.dev/r/cash20) |
| Credit pack (largest published) | $379 one-time | Largest pack; works out to about $1.64–1.65 per 1,000 | 1 | [Buy a credit pack](https://socialfetch.dev/r/cash20) |
| Starter | $29/mo | 10,000 credits per month, all platform APIs | 1 | [Start on the $29 monthly plan](https://socialfetch.dev/r/cash20) |
| Growth | Listed on the pricing page | Monthly allowance above Starter's | 5 (+$5/seat) | [Compare Growth with Starter](https://socialfetch.dev/r/cash20) |
| Scale | $225/mo | 230,000 credits listed (200,000 plus a 30,000 buffer), advertised at $1.65 per 1,000 | 25 (+$5/seat) | [See the Scale plan](https://socialfetch.dev/r/cash20) |
| Enterprise | Custom | Custom credits, invoicing, SSO included | Custom | [Ask about Enterprise terms](https://socialfetch.dev/r/cash20) |

Two cautions on the numbers above, both worth two minutes before you pay. First, the credit count attached to each monthly tier changes the effective rate a lot, and published summaries disagree: one comparison site prices the $29 plan at $1.61 per 1,000, which only works out if the plan carries around 18,000 credits, while a pricing tracker that read the page on 3 December lists 10,000. Confirm the allowance on the plan card you click. Second, on the monthly tiers the advertised rate and the stated allowance do not always divide to the same total, so treat the checkout figure as the real price.

The pattern that does hold: bigger commitments lower the rate. The entry pack is $14 per 1,000. The top pack and the Scale tier land near $1.64–1.65 per 1,000, which is also the figure Social Fetch prints on its own worked example page.

## A credit is not a request: four vendors, four billing units

Every "per 1,000" number in a comparison table is priced against a different object, so the columns are not subtracting like from like.

ScrapeBadger bills X by the item: 1 base credit plus 1 per tweet, so 20 tweets cost 21 credits. Data365 prices by object: 1 credit for a post, 5 for a post with its comments, 9 for a profile with its info. EnsembleData counts units per endpoint: 1 for user info, 2 for post information, 10 for detailed Instagram user info. Supadata charges 1 credit for a transcript and 2 credits per minute of video when it has to generate the captions with AI.

Run a 5,000-profile job through those four units and you get four different totals from the same "per 1,000" sticker.

Social Fetch bills in credits and prices each route individually. Its review-monitoring example is the clearest illustration of what that means in practice: pulling the newest reviews for one brand from Trustpilot, Google Play and the App Store, 140 reviews in total, cost 3 credits because each of the three calls was 1 credit. Before you forecast, open the reference page for the two or three endpoints you will call most and write down their credit price. That multiplication is your monthly bill, not the rate on the pricing card.

## Speed: 3.2 seconds is a vendor average, 58 seconds is a measurement

Social Fetch quotes about **3.2 seconds** as its 90-day average. That figure comes from the vendor, measured across its own traffic mix.

The independent numbers available come from AIMultiple, which sent requests for 6,500 pages across Facebook, Instagram, LinkedIn, TikTok and X to six scraping APIs between 23 and 27 October 2026, covering 13 page types. In that test SerpApi averaged 2.9 seconds, Apify 10.9 seconds and Bright Data 58.0 seconds. Bright Data's figure reflects its collection-job model: each request runs as an asynchronous job, and 98.9% of pages came back as JSON with an average of 32.5 structured fields, the richest output in the test. Nimble returned Instagram posts in 4.2 seconds.

Putting a vendor's own rolling average next to a lab test's completion times produces a ranking that means nothing. A synchronous single call and an asynchronous job that finishes minutes later solve the same problem with different latency budgets. What you can use: a synchronous API is the right shape for interactive lookups and dashboards; an asynchronous collector is fine for nightly batch jobs where 58 seconds per page is irrelevant because nobody is waiting.

## The coverage gap that ends the evaluation

Platform count is the wrong metric. Platform list is the right one, because a tool that lacks your page type is unusable at any price.

Concrete gaps from the same sources: Data365 covers 8 networks and does not include YouTube. EnsembleData covers 8 platforms without Facebook or LinkedIn. SerpApi has Instagram Profile and Facebook Profile engines only, with nothing for posts, reels, TikTok, X or LinkedIn. Zyte refused LinkedIn URLs outright with HTTP 451. Nimble, working without its separate Social API activated, succeeded on 21.0% of X profiles and 26.2% of X posts.

Social Fetch lists **278 endpoints across 26 platforms** by its own count, and returns every platform in one normalized shape rather than 26 different JSON dialects. That is the useful claim for a team building one pipeline. Verify it against your own list: take the five URL types you scrape today, search the endpoint reference, and confirm each exists and what it costs in credits. If one is missing, the price comparison is over.

## Expiry, idle months and the case for packs

Subscription credits usually die at the end of the cycle, and a few vendors are stricter than that. EnsembleData resets its daily quota at 00:00 UTC, so days you do not use are paid for and gone. Supadata's credits do not roll over.

Social Fetch splits the two models: purchased packs keep their balance, while the monthly plan's allowance is a per-cycle allowance. If your workload is seasonal, a policy change at a retailer, a launch window, an election, packs are the correct purchase even at a worse per-credit rate, because an unused pack in January is still spendable in June. A subscription you stop using in a quiet month is money already gone.

Get the rollover rule for the specific plan you buy in writing. It is the single line most likely to change your annual cost, and it is the line least likely to appear in a comparison table.

## What the team features actually include

Seats are where Social Fetch separates itself from the single-key competition. Starter includes one login, Growth five, Scale twenty-five, and Growth or Scale can add seats at $5 per seat per month up to 100 extra. Enterprise covers custom seat counts.

Inside a workspace you get Owner, Admin, Member and Billing roles, per-key monthly limits, an activity log and two-factor authentication, all sharing one balance and one bill. Single sign-on and directory sync is a $149/month add-on, and custom roles are $49/month, both self-serve on Scale and included with Enterprise.

On throughput, paid metered routes carry no requests-per-second cap, with concurrency limited to 200 requests in flight per workspace. Hitting the ceiling returns a 503 with a Retry-After header instead of a 429, and that response is not charged, so a retry loop is safe. New posts can be pushed to a signed webhook rather than polled.

👉 [Check which seats, roles and add-ons each Social Fetch plan includes](https://socialfetch.dev/r/cash20)

## How Social Fetch compares on price and units

| Service | Entry price as published | What one unit covers | Coverage gap to check | Speed evidence |
| --- | --- | --- | --- | --- |
| Social Fetch | $14 for 1,000 credits; $29/mo Starter | Credits, priced per route | 26 platforms by its own count | ~3.2 s, its own 90-day average |
| ScrapeCreators | $1.88/1,000 on the $47 pack to $0.99 on the $497 pack | Credits; cache hits cost 0 | 38 APIs across 20+ platforms | 3.12 s average, its own last 30 days |
| Bright Data | $1.50/1,000 records pay-as-you-go; $1.30 above the $499 plan | One successful record | 10 platforms, 68 endpoints | 58.0 s average in AIMultiple's test |
| Apify | $19/mo Starter including $19 of usage; $5 of free usage monthly | Per Actor: per event, per usage, or both | Whatever the Actor you pick covers | 10.9 s average in AIMultiple's test |
| EnsembleData | $100/mo Wood; $2.22 (TikTok) to $6.67 (Instagram) per 1,000 | Units per endpoint: 1 / 2 / 10 | No Facebook, no LinkedIn; daily quota resets 00:00 UTC | Under 3 s by its own homepage |
| Data365 | €5.40 Basic (about $5.83); €300/mo per network | Credits per object: 1 / 5 / 9 | 8 networks, no YouTube; 1–5 minutes per task | Vendor-published |

Bright Data and Apify remain the right answers when the job is not really about social APIs: records landing in your own warehouse, or arbitrary sites you define yourself. For a fixed list of social page types behind one key and one schema, the per-call model is easier to forecast, because one multiplication covers the whole pipeline.

## Which plan to buy

- **Five page types, a few hundred calls, validating the output.** Take the 100 free credits. If the JSON shape works, buy the $14 pack. It is the smallest commitment here and the credits do not expire.
- **10,000+ credits a month, one person.** $29/mo Starter. Then compare its per-credit rate with a larger pack: if your usage is steady and you do not need the monthly refresh, a pack can come out cheaper per credit.
- **Seasonal or campaign-driven work.** Packs, always. You are paying a premium per credit for the right to stop.
- **Three to six people sharing a balance.** Growth, with its five seats and per-key limits.
- **A product team or an agency with client work.** Scale at 25 seats; add SSO for $149/month if your IT team requires it.
- **Handling procurement, invoicing or a data processing agreement.** Enterprise.

Two things to settle before you enter a card. Confirm the credit allowance on the exact plan card you click, along with whether unused monthly credits roll over, since published summaries of this page disagree and only the page itself is authoritative. Then run your five most common URLs through the free credits and check the credits charged on each response against the endpoint reference. A 20% miss on credit pricing compounds into a 20% miss on your annual budget.

👉 [Open Social Fetch's pricing page to confirm current credits, seats and plan terms](https://socialfetch.dev/r/cash20)

## FAQ

### Do Social Fetch credits expire?

Pack credits keep their balance. The monthly plan's allowance is tied to the billing cycle. Because third-party summaries of this page contradict each other on rollover, confirm it on the plan card before you buy credits you will not spend this month.

### Are failed calls charged?

A 503 with Retry-After is not charged, according to the vendor's documentation. A `not_found` or `private` response counts as a completed lookup rather than downtime, and the documentation I read does not state whether it consumes a credit. If you plan to run a list full of dead handles, ask support first.

### How many seats and how much concurrency?

One seat on Starter, five on Growth, twenty-five on Scale, with extra seats at $5 per seat per month up to 100 more. Concurrency is capped at 200 requests in flight per workspace, with no per-second request cap on paid metered routes. The practical limit is your credit balance.

### Is 278 endpoints across 26 platforms enough?

Only your URL list can answer that. The count beats several competitors on paper, but a single missing page type, LinkedIn company pages, TikTok Shop, Reddit comments, sinks the tool for your use case. Check the endpoint reference for your five most frequent page types and their credit prices before comparing anything else.
