# Catalogue part 9: the aifastlaners carousel (10 ways to make money with AI agents in 2027)

Read slide by slide on 26 Dec 2026 from https://www.instagram.com/p/Dg2616IgOF3/ - four slides, posted about a week earlier. The caption names nothing. The slides name two things that exist as software (x402 and MPP) and quote sixteen organisations for their forecasts. The full guide is gated behind a comment ("Guide"), so nothing was commented: both protocols were opened at their own sources instead.

Rows 340 and 341 are the two things in this post that are software. The ten "ways" are not tools, so they are not numbered: they are in the table below, each with the lane it points at and what it would change there.

| # | Name | What it is | Licence / free / key | Checked |
|---|---|---|---|---|
| 340 | x402 | The HTTP 402 payment protocol for agent payments: an endpoint answers 402 with a price, the client pays and retries, so an agent buys an API call with no account and no key. Settles in USDC on Base by default, with other chains supported. Repo: https://github.com/x402-foundation/x402 (the old coinbase/x402 path now redirects there and holds a stub). Spec: https://x402.org | Apache-2.0. 6,887 stars as of 26 Dec 2026, created 21 Feb 2025, pushed 23 Dec 2026. Free and open; paying or receiving needs a wallet, and in the default setup the receiver pays gas. | 26 Dec repo and spec read. **Run: nothing**, because paying or receiving needs a wallet and that is money. The server side would issue a 402 without a wallet, so the evidence is obtainable without spending anything if we want it. Stars read again 27 Dec 2026: 6,889. |
| 341 | MPP (Machine Payments Protocol) | The same idea from the other camp: HTTP 402 with a formal authentication scheme, co-authored by Tempo and Stripe, so an agent, app or person pays per request over HTTP or MCP. Repo: https://github.com/tempoxyz/mpp (docs and service directory), with SDKs at tempoxyz/mpp-rs, tempoxyz/pympp, tempoxyz/mpp-go and wevm/mppx. Docs: https://mpp.dev | Apache-2.0 on the docs repo and the Rust, Python and Go SDKs; MIT on mppx. 101 stars as of 26 Dec 2026 on the docs repo, 197 on mppx. Free; accepting payments through Stripe needs a Stripe account. | 26 Dec repo, Stripe docs and Cloudflare's agent docs read. **Run 27 Dec, evidence named.** A local server with no Stripe key and no wallet: mppx installed, the charge handler on localhost, the paid route curled, and a real 402 returned with a WWW-Authenticate challenge (method tempo, intent charge, 0.1 OUSD on Tempo testnet, chain 42431), a challenge id, an expiry and a JSON problem body. The payment leg was not attempted. **Its own warning, kept in the row: without a shared store, replay protection is per-instance**, which matters if it ever runs more than one. Stars read again 27 Dec 2026: 102 on mpp, 197 on mppx. |

## The ten ways, and the lane each one points at

| # | The way | Who the slide cites | Lane here | What it would change | Verdict |
|---|---|---|---|---|---|
| 1 | Autonomous crypto payments | First Citizens | The product lane: anything we sell to another agent | A paid endpoint we host is a product with no sales call. Before that, 340 and 341 are what it would be built on. | Route to 340, 341 |
| 2 | Digital advertising management | Deloitte, eMarketer | The marketing lane: the ads and copy rows | We already sell analysis; this prices it as a monthly subscription or a performance fee instead of a one-off. | Route to rows 17, 119 |
| 3 | Procurement and supply chain | Oracle | None | Nothing we have touches a buying process, and no client has asked. | Park: no lane, no client |
| 4 | E-commerce and autonomous shopping | Salesforce, Goldman Sachs, Google | The shopping lane, but only as an agent that shops for him | An affiliate cut needs volume and an account; we have neither. | Park: no affiliate route |
| 5 | Sales and customer service | J.P. Morgan, PwC | The clinic assistant lane, and the outreach lane | The price ladder is monthly. This argues for a price per qualified lead or per resolved inquiry, which is the only shape a clinic can compare against a receptionist. | Route: the strongest fit in the post |
| 6 | Multi-agent systems infrastructure | Cisco Outshift (Vijay Pandey), IBM | The build lane | It is what our own lanes already are. Nothing to sell until a client asks for it. | Park: we are the customer |
| 7 | Accounting and financial automation | Salesforce, BDO USA via Microsoft | The clinic admin and BI lane | Invoice checking and reconciliation on a clinic export is rows 315, 318, 319 and 320 already. This says to sell it as a monthly service rather than a build. | Route to rows 315, 318-320 |
| 8 | Banking operations and fraud detection | Oracle | None | Enterprise banks, an investigator headcount and a procurement we cannot enter. | Park: no lane |
| 9 | AI agent security | Morgan Stanley | The build lane, and every client delivery | One scan of an agent setup before it goes public is row 333. This turns it from a habit into a line item. | Route to 333 |
| 10 | Automated software security testing | Amazon (Werner Vogels) | The build lane gate | The gate we already run (121, 333) is the small version of it. | Route to 121, 333 |

## What is real here, and what is a forecast

Every number on the slides - 500,000 agent payments a day, $1 trillion in ad spend, $33 billion of agent identity - is an analyst forecast attributed to the firm that made it, not a measurement. I did not verify them and did not import them as facts. The one thing I could check is the part that matters for us: x402 and MPP both exist, both are open, both use HTTP 402, and both are free to implement.

## The honest limit

Neither protocol is a business. Each needs a payment rail (a wallet, or a Stripe account) and a paying customer before it earns a pound, and the slides' ten ways are mostly other companies' markets described from the outside. What is usable here is narrower and real: if we ever sell an API call or a data lookup, 340 and 341 are how an agent pays for it without an account.

| 342 | jsonschema | https://github.com/python-jsonschema/jsonschema. Python implementation of the JSON Schema specification: check a file against a written schema and get back the field and the rule it broke, which is what the clinic onboarding form's output needs before the engine reads it. | MIT. 5,022 stars, pushed 26 Dec 2026, read from the GitHub API. `pip install jsonschema`; CPU, no key, no account. | 27 Dec. Repository metadata and README read. Not installed and not run. **USE**, clinics lane: write the schema for `the5vs.clinic.v1` and validate every submitted file, so a missing price is a validation error rather than a null that reaches a patient-facing answer. |

**End of part 9. Last row in this file: 342.**
