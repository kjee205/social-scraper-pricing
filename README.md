# Best social media scraper: real cost per 1,000 results, what a 6,500-page test showed, and which plan fits a one-off job (full pricing table)

Look at two things before you compare success rates: what the provider counts as one billable unit, and whether the credits you buy survive past the month. Bright Data charges $1.50 per 1,000 records. Apify bills compute time and shows the cost after the run finishes. ScrapeCreators sells 25,000 credits for $47 and they never expire. Social Fetch, the API this guide is built around, sells a 1,000-credit pack for $14 and drops to $1.35 per 1,000 credits on its Scale annual plan, with 100 free credits on signup and no card required.

Below are all seven Social Fetch pricing options, the methodology behind the only public cross-provider test from late 2026 worth citing, and three billing rules that routinely double an invoice.

## Quick picks: which option to open first

- **Testing one endpoint with 200 URLs:** Social Fetch's 100 free credits plus the 250 you get for saving a card (nothing is charged) will usually finish the job. If not, the $14 pack.
- **Buying data once and using it over several months:** non-expiring credits. Social Fetch's pay-as-you-go packs never expire, and neither do ScrapeCreators'. Supadata's monthly credits do not roll over, and SnipBob's monthly allowance expires while its purchased packs don't.
- **Steady load above roughly 18,000 credits a month:** a Social Fetch annual plan works out to $1.44 per 1,000 on Starter, $1.42 on Growth and $1.35 on Scale, cheaper per credit than any pack, provided you actually burn them.
- **Enterprise volume with a procurement story:** Bright Data, which returned JSON for 98.9% of 6,500 test pages in October 2026.

👉 [See Social Fetch's current plans and the free-credit signup](https://socialfetch.dev/r/cash20)

## Social Fetch pricing: all seven options

| Type | Plan | Credits | Price (USD) | Per 1,000 credits | Get it |
| --- | --- | --- | --- | --- | --- |
| Pay-as-you-go pack | Starter | 1,000, never expire | $14 one-time | $14.00 | [1,000 credits for $14](https://socialfetch.dev/r/cash20) |
| Pay-as-you-go pack | Project | 5,000, never expire | $29 one-time | $5.80 | [5,000 credits for $29](https://socialfetch.dev/r/cash20) |
| Pay-as-you-go pack | Growth | 25,000, never expire | $59 one-time | $2.36 | [25,000 credits for $59](https://socialfetch.dev/r/cash20) |
| Pay-as-you-go pack | Scale | 230,000, never expire | $379 one-time | $1.64 | [230,000 credits for $379](https://socialfetch.dev/r/cash20) |
| Monthly plan | Starter | 18,000 / month, 1 seat | $29/month ($310/year) | $1.61 | [$29/month Starter plan](https://socialfetch.dev/r/cash20) |
| Monthly plan | Growth | 50,000 / month, 5 seats | $79/month ($850/year) | $1.58 | [$79/month Growth plan](https://socialfetch.dev/r/cash20) |
| Monthly plan | Scale | 150,000 / month, 25 seats | $225/month ($2,430/year) | $1.50 | [$225/month Scale plan](https://socialfetch.dev/r/cash20) |

What the table doesn't show, and what changes the arithmetic:

- **The free tier is 350 credits, not 100.** Signup gives 100 with no card; saving a card adds 250 and charges nothing.
- **Expiry differs by purchase type.** Pay-as-you-go credits never expire. Monthly plan credits reset each billing period with no rollover. Annual plans carry unused credits into the next month, capped at one month's allowance.
- **Seats come with the plan** (1, 5 and 25). Growth and Scale can add seats at $5 each per month.
- **Every endpoint has its own credit cost**, listed on its docs page and returned in `meta.creditsCharged`.
- **Failed lookups still cost credits.** A response with `lookupStatus` of `not_found`, `private` or `restricted` is a 200, and it bills. Only `/v1/whoami` and `/v1/balance` are free.
- **An empty balance returns 402** `insufficient_credits` on metered routes.
- **There is no contractual SLA.** Uptime is published on a separate reliability page.
- **The vendor's own comparison page lists 26 platforms and 270+ documented operations**, one JSON envelope, synchronous responses and a hosted MCP server.

## The pack-versus-plan math most buyers skip

The per-credit rate spans 10x across these seven options, and the cheapest headline is the worst deal for almost everyone.

The $14 Starter pack is $14.00 per 1,000 credits. The $29 Project pack is $5.80. Paying $15 more buys five times the credits. The small pack is a test purchase, not a budget option.

Now compare packs to plans at the top end. The Scale pack gives 230,000 credits for $379, or $1.64 per 1,000, and those credits sit in your account indefinitely. The $310 annual Starter plan gives 216,000 credits over a year at $1.44 per 1,000, but they arrive in 18,000-credit monthly slices with a one-month carryover, so 12 months of low usage wastes most of them.

A workable rule: if you will consume 18,000 credits or more every month, the annual Starter plan beats the $59 Growth pack on both unit price and total credits. If you need 200,000 credits for a single migration and then nothing for six months, buy the Scale pack and ignore the subscriptions.

👉 [Start with the $14 pack to price out one endpoint](https://socialfetch.dev/r/cash20)

## What the October 2026 6,500-page test actually measured

The most useful public benchmark is AIMultiple's, run 23–27 October 2026. It sent 30,500 requests to six scraping APIs across 6,500 pages from Facebook, Instagram, LinkedIn, TikTok and X, covering 13 page types at 500 URLs each.

The sample design matters more than the headline numbers. Profiles and company pages came from Wikidata, split evenly into three follower bands (over 1M, 10k–1M, under 10k). Posts and reels were pulled from those same accounts, at most two per account, published between three days and two years before the test, with URLs taken from the profile page's HTML so JSON providers couldn't return stale cached copies.

A response passed if three conditions held: a status between 200 and 399 (404 accepted for deleted pages), the account or author name plus the page type's key field plus at least one more field of the right type, and any counter within 10% of the cross-provider median (minimum 2). Timing ran from the first call to data arrival, including async job waits and excluding rate-limit backoff. "Metadata fields" counted distinct JSON fields only, so HTML responses scored 0. Cost came from the cheapest monthly plan covering the volume, divided by that volume, using vendor pricing pages on 2 November 2026.

| Provider | Result | Fields per page | Avg completion | Published cost |
| --- | --- | --- | --- | --- |
| Bright Data | 98.9% of 6,500 pages returned JSON | 32.5 | 58.0 s | $1.50 / 1,000 records |
| SerpApi | 100% Instagram profiles, 90.0% Facebook profiles | JSON | 2.9 s | From $25 / 1,000 searches |
| Nimble | X profiles 21.0%, LinkedIn company pages 92.2% | JSON + HTML | 4.2 s on Instagram posts | $1 / 1,000 requests (Extract API) |
| Apify | Per Actor | Per Actor | Async | $2.30 / 1,000 Instagram profiles on the $19 Starter plan |
| Decodo | HTML | 0 by design | Not published | $1.50 / 1,000 rendered requests |
| Zyte | Refused LinkedIn URLs with HTTP 451 | 0 by design | Not published | Five difficulty tiers |

Three results get misread constantly.

**58 seconds against 2.9 seconds is an architecture difference.** Bright Data runs each request as a collection job, so you wait for a queue. SerpApi makes one synchronous call and returns. If you're backfilling a dataset overnight, the queue costs you nothing. If you're serving a user-facing lookup, a synchronous API matters more than a two-second gap.

**Nimble's X numbers aren't a broken scraper.** X and LinkedIn sit behind a separate Social API that needs its own activation, and the test account didn't have it. LinkedIn company pages still hit 92.2%, the best HTML result in the test.

**Decodo and Zyte scoring 0 fields is a format artifact.** Both return rendered HTML; the testers parsed it with CSS selectors, so there was no JSON to count. Zyte's LinkedIn refusal is a deliberate policy block, not a failure rate.

The source page itself has an internal inconsistency, quoting three different request totals in its title, body and citation block. The body figure of 30,500 requests across 6,500 pages is the one to use.

## Three billing details that double the invoice

**1. Credits that expire cost more than credits that don't.** Supadata's Basic plan is about $5/month billed annually ($60) for 300 credits a month, and unused credits don't carry over. If your workload is seasonal, that's $60 for 3,600 credits you may never touch, against $47 for 25,000 ScrapeCreators credits that wait indefinitely. SnipBob draws the same line inside one product: monthly allowance expires, purchased packs don't.

**2. "One request" is rarely one credit.** ScrapeBadger bills X per item, so a call returning 20 tweets costs 21 credits (1 base plus 1 per tweet). Supadata charges 2 credits per minute for AI-generated transcripts, so a 30-minute video consumes 60 of your 300 monthly credits. SocialCrawl bills Facebook comments at 1 credit per 4 rows, up to 5,000 rows per call. Social Fetch bills lookups that come back empty or private. None of these rules live on the pricing page; they're in the endpoint docs.

**3. Apify's cost is invisible until the run ends.** A compute unit is 1 GB of RAM for one hour, priced at $0.20 on the free and Starter plans, $0.16 on Scale and $0.13 on Business. Residential proxies are a separate line at $8 per GB on free and Starter. Memory use, page speed and retries determine how many units a run burns, and the total appears afterward. Each platform is also a different Actor, often by a different author, with different input fields and output columns.

👉 [Buy non-expiring Social Fetch credits instead of a monthly allowance](https://socialfetch.dev/r/cash20)

## Which scraper fits which job

| Your job | Tool that fits | What to check first |
| --- | --- | --- |
| Instagram and Facebook profiles only, low latency | SerpApi | No engines for posts, reels, TikTok, X or LinkedIn; only successful searches are billed; plans from $25 per 1,000 |
| X and LinkedIn data | Nimble with the Social API activated | Without activation, X profile success was 21.0%; Zyte refuses LinkedIn outright (HTTP 451) |
| Video transcripts and summaries | Supadata or SocialKit | Supadata: 300 credits/month, 2 credits per minute of AI transcript. SocialKit: $29/month for 12,000 credits, 1 credit per transcript, failed requests free |
| A spreadsheet, no code | InsightSocial, Thunderbit or Octoparse | Row caps bite: InsightSocial free is 500 rows/month, Pro $9.99 for 10,000; Thunderbit $15/month for 500 credits; Octoparse free is local-only, Standard $69/month billed yearly ($83 month-to-month) |
| Enterprise volume | Bright Data | 5,000 records/month free, then $1.50 per 1,000; 98.9% JSON success in the October test |
| One key, many platforms, AI agents | Social Fetch | 26 platforms, 270+ documented operations, synchronous JSON, hosted MCP server, packs that don't expire |

Two pricing traps in the no-code column are worth spelling out. PhantomBuster runs on execution hours: Start is $56/month billed yearly ($672/year, 20 hours, 5 slots), while its own July 2026 guide still quotes $69 month-to-month, and the 14-day trial caps exports at 10 rows. Outscraper gives 500 YouTube comments free each month, then charges $3 per 1,000 up to 5,000 and $2 per 1,000 beyond that.

## The legal floor hasn't moved

hiQ Labs v. LinkedIn is still the reference point. The Ninth Circuit held that scraping publicly available data doesn't violate the Computer Fraud and Abuse Act. hiQ still ended up paying damages and destroying everything it had scraped, because it used fake accounts and breached LinkedIn's terms of service. Public posts, bios, follower counts and engagement numbers are generally fair game; private messages, anything behind a login, and minors' data are not. Platform terms bind you separately from the statute.

## What the Social Fetch page doesn't answer

No third-party benchmark of Social Fetch has been published, so the numbers in this article come from its own pricing page, not from a head-to-head test. The pricing page also states there's no contractual SLA, and it doesn't list a refund policy or a trial beyond the free credits. Per-endpoint credit costs are documented per endpoint rather than in one table.

That's an argument for the cheap test, not against the product: run 50 of your own URLs against the free credits, watch `meta.creditsCharged` on each response, and multiply. You'll know your real cost per 1,000 results before you spend anything.

## Pick by workload, then confirm two things

- A one-off backfill under 25,000 credits: the $29 Project pack, or the $14 pack if you're only validating URLs.
- A large single batch: the $379 Scale pack at $1.64 per 1,000, with credits that keep.
- Steady production traffic above 18,000 credits a month: the annual Starter plan at $310, or Scale at $2,430 if you need 150,000 a month.
- Transcripts, profiles from one platform, or spreadsheet exports: the specialist tools in the table above beat a general API on price.

Before you pay anyone, confirm two things: that the free tier covers enough of your own URLs to measure the real credit cost per result, and that unused credits don't vanish at the end of the billing period. Those two answers move the annual bill more than any success-rate difference in the October test.

👉 [Check Social Fetch's free credits and current pack prices](https://socialfetch.dev/r/cash20)
