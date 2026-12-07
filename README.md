# Best social media MCP server: do you need to read public data or publish to your own accounts?

There is no single best social media MCP server, because the category covers two jobs that barely overlap. If your agent's job is to read public profiles, posts, comments and transcripts across many networks, Social Fetch is the one to start with: 57 platforms behind one hosted endpoint, OAuth sign-in, about 1 credit per completed lookup, and 100 free credits on signup with no card. If your agent has to publish, schedule, or answer comments on your own accounts, it cannot do that, and the publishing tools further down are where your shortlist starts.

> **Quick pick:** Social Fetch suits agents that read public social data at scale — research, competitor tracking, transcript pulls, cross-platform search — and it returns every platform in one response shape. It starts free with 100 credits.
> 👉 [Claim the 100 free Social Fetch credits, no card needed](https://socialfetch.dev/r/cash20)

## Two kinds of server, and why the list ranking hides it

Reading and publishing are separate products with separate meters, separate sign-in methods and separate failure modes. Most comparison tables put them in one list anyway, which is why the "best" pick in one article can't post and the "best" pick in another can't read a public comment thread.

| Kind | What the agent can do | Whose accounts | Examples |
| --- | --- | --- | --- |
| Public data | Look up profiles, posts, comments, follower counts, transcripts, search results | Any public account | Social Fetch, Apify Actors, Bright Data |
| Publishing and inbox | Create, schedule and publish posts; sometimes reply to comments, read DMs, pull analytics | Your own connected accounts | Buffer, Zernio, Ayrshare, Blotato, Postiz |

Decide which column you're in before you compare prices. An agent that monitors what competitors post on TikTok and an agent that queues your LinkedIn posts are not shopping for the same thing.

## What Social Fetch actually does

It's a hosted MCP server for public social data, reached by URL and signed in with OAuth 2.1 in the browser. There's also a local stdio version for clients that can't handle a remote endpoint, which authenticates with an API key instead.

Coverage is the selling point: 57 platforms, including LinkedIn, Instagram, TikTok, X, YouTube, Reddit, Facebook, Threads and Spotify, plus a tool that turns any web page into clean markdown. Every platform returns the same response shape, so an agent that learns one profile lookup can handle the equivalent call on a different network without new schema work. The objects are public profiles, posts, comments, follower metrics, video transcripts, search results and platform ad libraries.

Billing mirrors the REST API exactly. Each tool maps to one route, and a completed standard lookup usually costs 1 credit. Every response carries `meta.creditsCharged`, so an agent can log what each step of a workflow spent rather than estimating afterwards. Four tools are free and stay free: `docs_search`, `docs_read`, `auth_whoami` and `billing_balance_get`. `nl_ask_post` lets the model ask in plain language; the routing costs nothing, and the lookup it picks bills at that operation's normal rate.

Tool count is where context becomes a problem. The full server exposes one tool per API endpoint, and every tool description consumes room in the model's context window. You can shrink the list with a scoped URL: add `?platforms=` with one or more tool-name prefixes, name individual tools with `?tools=`, or use a preset. Every scoped list still includes the four free tools plus `nl_ask_post`, and a tool that isn't listed still works if it's called by name. Connect with the plain address first, since one-click installs and the OAuth flow use it, then switch the app to the scoped URL.

There's also a route for agents with no account at all: a separate endpoint that charges per call in USDC on Base over x402. Account-level tools like identity, balance, natural-language routing, monitors and webhooks still need OAuth or an API key.

**The limit to be clear about:** Social Fetch is public data only. No publishing, no scheduling, no replying to comments or DMs, no analytics on your own accounts. If your agent's next step is "post this", this is the wrong product and no plan tier changes that.

## Full pricing: credit packs and monthly plans

Free to start: 100 credits on signup with no card, plus 250 more if you save a card (nothing is charged).

**One-time credit packs.** Pay-as-you-go credits never expire.

| Credit pack | Credits | Price | Per 1,000 credits |  |
| --- | --- | --- | --- | --- |
| Starter | 1,000 | $14 | $14.00 | [Get the Starter pack](https://socialfetch.dev/r/cash20) |
| Project | 5,000 | $29 | $5.80 | [Get the Project pack](https://socialfetch.dev/r/cash20) |
| Growth | 25,000 | $59 | $2.36 | [Get the Growth pack](https://socialfetch.dev/r/cash20) |
| Scale | 230,000 | $379 | $1.64 | [Get the Scale pack](https://socialfetch.dev/r/cash20) |

**Monthly plans.** Included credits reset each billing period.

| Plan | Credits / month | Monthly | Annual |  |
| --- | --- | --- | --- | --- |
| Starter | 18,000 | $29 | $310 | [Start the Starter plan](https://socialfetch.dev/r/cash20) |
| Growth | 50,000 | $79 | $850 | [Start the Growth plan](https://socialfetch.dev/r/cash20) |
| Scale | 150,000 | $225 | $2,430 | [Start the Scale plan](https://socialfetch.dev/r/cash20) |

Seats come with the plan: 1 on Starter, 5 on Growth, 25 on Scale, with extra seats on the two larger plans at $5 each per month. Workspaces share one balance and one bill. For volume above a million credits, invoicing or custom terms, there's an enterprise route.

Three details change how you should buy:

- Monthly plan credits do not roll over. Annual plans carry unused credits into the next month, up to one month's allowance.
- A lookup that ends as `not_found`, `private` or `restricted` still costs credits. That's a 200 response, not an error, so a badly targeted search burns balance. Point the agent at real handles before you run a batch.
- There is no contractual SLA. Uptime is published separately, and an empty balance returns a 402 rather than degrading quietly.

Run the arithmetic on your own volume. Starter at $29 for 18,000 credits works out to $1.61 per 1,000 lookups, and 2,000 lookups a month fits inside it with room to spare. If you're prototyping and expect to burn a few thousand credits total and then stop, the Project pack is the better buy: 5,000 credits for $29, versus $56 for four Starter packs at 4,000 credits.

## What the cost difference between ten and twenty brands really is

Prices across this category look like they differ by 10x. Most of that is the meter, not the markup.

- **Per credit:** Social Fetch, roughly 1 credit per completed lookup.
- **Per channel:** Buffer at $6 per channel per month ($5 billed yearly).
- **Per connected account:** Zernio, first 2 accounts free, then $6 per account for accounts 3 to 10, then $3 (third-party write-ups disagree about the final tier).
- **Per profile or brand:** Ayrshare at $149 a month for one profile; Upload-Post at $24 a month for 5 profiles; Metricool at $25 a month, or $20 billed yearly, for up to 5 brands.
- **Per post:** Outstand at $19 a month for 3,000 posts with unlimited accounts; Post for Me at $10 a month for 1,000 posts, also unlimited accounts.

Take one job: publishing to 10 channels. Buffer's meter gives $60 a month at list price, and its free plan covers 3 channels with 10 scheduled posts each. Postiz charges $29 a month for 5 channels, $23 billed yearly, or free if you self-host the AGPL build. Zernio at 10 accounts is 8 paid accounts at $6, so $48. Outstand covers unlimited accounts for $19 as long as you stay under 3,000 posts. Ayrshare starts at $149 for a single profile, and its X integration needs your own X developer app on top.

None of those numbers is wrong. They're answering different questions: how many posts, how many accounts, how many separate client profiles, how many API calls. Price the shape you'll have in twelve months, not the shape you have on day one.

## The gates that stop a connection before price matters

- **Ayrshare** takes a static `Authorization: Bearer` key and publishes no OAuth metadata. Personal claude.ai, Claude Desktop and Claude mobile therefore can't authenticate against it; Claude Team and Enterprise have a single organisation-level key in beta. Claude Code, Cursor and VS Code work fine.
- **Agorapulse** has an OAuth connector on every paid tier, but it requires a paid Claude, ChatGPT or Copilot Studio plan, and is limited to 1,000 requests per 30 minutes.
- **ChatGPT's custom MCP support** only allows servers with write tools on Business, Enterprise and Edu, on the web. Pro can connect read-only servers only, and Free, Go and Plus aren't listed at all. A read-only server like Social Fetch sidesteps that restriction, which is one reason it works on plans where publishing servers don't.
- **Blotato's** 7-day trial excludes the MCP server, and generating an API key during a trial ends the trial and starts billing. Its MCP repository is new (created 11 November 2026, 4 stars, no releases at the time of writing), which is worth knowing before you build a workflow on it.
- **Hootsuite's** developer servers have their own limits: Perch saves drafts but does not publish, and Nest cannot send replies.
- **Metricool's** FAQ states that inbox messages, comments and Google Business Profile reviews are not available through its MCP server. **Postiz** answers the inbox question with "Not today."

## Tool counts are a moving number

Don't shortlist on tool count. Postiz's docs say 13 tools while a table on the same official page lists 14 (read 14 November 2026). Buffer listed 17 tools and one prompt in November, down from 20 in September. Blotato was 35 in one read and 36 in another. These numbers drift with every release, and a server with 90 tools that lacks the one you need is worse than a server with 12 that has it.

Check the specific capability instead. Ask whether the server can read comments and reply to them, whether it can send a DM, whether it can answer Google Business Profile reviews, and whether the MCP tool exists or only the underlying REST endpoint does.

## Who shouldn't buy Social Fetch

If you need to publish, schedule, reply to comments or automate DMs, skip it entirely. It reads public data; the publishing tools in the table above are your list.

If you work on a single platform at low volume, a smaller dedicated server may be simpler. A TikTok-only scraper or a LinkedIn-only connector will have a shorter tool list and less to configure. Social Fetch's value is breadth under one response shape and one bill, and that value shrinks as your coverage shrinks.

If you need analytics for your own connected accounts, that's a publishing-suite feature, not a public-data one.

## FAQ

**Can Social Fetch post or reply to comments?**
No. Its own capability table lists public data only: profiles, posts, comments, followers, transcripts and search results on public accounts. There is no publish tool, and the x402 endpoint doesn't add one.

**Will it work in Claude and ChatGPT on the web?**
Yes, in any client that accepts a remote HTTP server URL and an OAuth sign-in: Claude, ChatGPT, Cursor, VS Code, Claude Code. Clients that only run local stdio servers use the local build with an API key.

**How are credits charged?**
Same as the matching REST route, usually 1 credit on a completed standard lookup, with the amount returned in `meta.creditsCharged` on each response. Docs tools and account tools are free. Lookups that finish as not found, private or restricted still cost credits.

**Is 100 free credits enough to evaluate it?**
For about 100 standard lookups, which is enough to inspect real JSON, check that the response shape fits your parser, and run one workflow end to end. It isn't enough for a monitoring job; save the card for the extra 250 credits once you know you're keeping it.

**Do credits expire?**
Pay-as-you-go packs never expire. Monthly plan credits reset and don't roll over. Annual plans carry unused credits into the next month, up to one month's allowance.

**Can an agent use it without an account?**
There's an x402 endpoint that bills per call in USDC on Base. Account-level tools, monitors and webhooks still require OAuth or an API key.

## How to decide

Reading public data across several networks: start with the free credits, then choose between the Project pack and the Starter monthly plan based on whether your volume is a one-off project or a recurring job. Recurring at 2,000 lookups a month, Starter at $29 covers it. One-off at 3,000 credits total, Project at $29 leaves you 5,000 credits that never expire.

Publishing to your own accounts: filter by sign-in method first, because a static API key locks out personal claude.ai, Claude Desktop and Claude mobile. Then check the networks you need on the plan you'd actually buy, since free tiers routinely exclude TikTok, LinkedIn or X. Then compare meters.

Two things to confirm before you pay for anything: that your client supports remote HTTP with OAuth, and that your monthly lookup or post volume, multiplied by the vendor's unit, lands inside the tier you picked.

👉 [Start with Social Fetch's 100 free credits and see the current plan prices](https://socialfetch.dev/r/cash20)
