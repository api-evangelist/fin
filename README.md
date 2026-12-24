# Fin.com

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Fin.com is a New York-based cross-border payments company that gives businesses one API to collect, hold, convert and pay out money, with stablecoins such as USDC on one side of every flow. It issues named virtual accounts, pays out by bank and local rails, converts stablecoins and accepts crypto payments from exchanges. Fin.com was co-founded by Nabeel Alamgir and Mustafa Dar and announced a $20 million seed round on September 15, 2026, led by Expa and Garrett Camp with participation from Coinbase Ventures. Its regulated entity is FIN.COM Payments Inc., registered with FINTRAC and the Bank of Canada. It documents an Orchestration API at developer.fin.com and a version 4 API at docs.fin.com. Fin.com is a separate company from Fin (formerly TipLink, fin.tech) and Fin (formerly Intercom, fin.ai).

**Areas:** Company · Payments · Cross-Border Payments · Stablecoins · Fintech · Money Movement · Foreign Exchange · Virtual Accounts · Cryptocurrency

## Fin.com on APIs.io

Everything profiled for Fin.com is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/fin/](https://apis.io/providers/fin/)** — or go straight to one of the APIs or properties below.

### APIs (21)

- [Fin.com Authentication API (Orchestration)](https://apis.io/apis/fin/fin-authentication-api/) — Issue and refresh the bearer tokens the Orchestration API uses, from a client_id and client_secret.
- [Fin.com Balances API (Orchestration)](https://apis.io/apis/fin/fin-balances-api/) — Retrieve wallet balance information
- [Fin.com Beneficiaries API (v4)](https://apis.io/apis/fin/fin-beneficiaries-api/) — Where a customer's money can be sent: a bank account or a USDC wallet.
- [Fin.com Catalogue API (Orchestration)](https://apis.io/apis/fin/fin-catalogue-api/) — Reference data for building requests to the Orchestration API: countries, subdivisions, occupations, purposes and sources of funds.
- [Fin.com Customers API (v4)](https://apis.io/apis/fin/fin-customers-api/) — The people and businesses an organisation serves: adding them, their verification links, their statuses, Start again and Delete.
- [Fin.com Transactions API (Orchestration)](https://apis.io/apis/fin/fin-transactions-api/) — Transaction history and management for beneficiaries
- [Fin.com Virtual Accounts API (Orchestration)](https://apis.io/apis/fin/fin-virtual-accounts-api/) — Create and manage virtual accounts for USD to USDC conversions
- [Fin.com Webhooks API (Orchestration)](https://apis.io/apis/fin/fin-webhooks-api/) — Webhook events the Orchestration API sends for customers, beneficiaries, virtual accounts, transactions, batches and crypto payments.
- [Fin.com Accounts API (v4)](https://apis.io/apis/fin/fin-accounts-api/) — Customers' accounts, each in one currency.
- [Fin.com Audit log API (v4)](https://apis.io/apis/fin/fin-audit-log-api/) — What was done in this environment, by whom and when.
- [Fin.com Crypto Orchestration API](https://apis.io/apis/fin/fin-crypto-orchestration-api/) — Accept crypto deposits from exchange and external wallets and settle them to a destination wallet
- [Fin.com Events API (v4)](https://apis.io/apis/fin/fin-events-api/) — Every event in the environment from the last 30 days, with each delivery of it.
- [Fin.com Fees & FX Rates API (Orchestration)](https://apis.io/apis/fin/fin-fees-fx-rates-api/) — Retrieve fees and foreign exchange rates
- [Fin.com Funding wallets and withdrawals API (v4)](https://apis.io/apis/fin/fin-funding-wallets-and-withdrawals-api/) — The organisation's own wallets elsewhere, and withdrawing its USDC to them.
- [Fin.com Organisation API (v4)](https://apis.io/apis/fin/fin-organisation-api/) — The organisation a key belongs to, and what it can use in the key's environment.
- [Fin.com Requests for information API (v4)](https://apis.io/apis/fin/fin-requests-for-information-api/) — What Fin has asked a customer for, and whether they've answered.
- [Fin.com Sandbox money API (v4)](https://apis.io/apis/fin/fin-sandbox-money-api/) — Pretend deposits, and choosing how a transfer ends. Sandbox only.
- [Fin.com Transfers API (v4)](https://apis.io/apis/fin/fin-transfers-api/) — Money arriving, sent and moved, and how each transfer ended.
- [Fin.com USDC wallets and balances API (v4)](https://apis.io/apis/fin/fin-usdc-wallets-and-balances-api/) — The organisation's USDC wallet, its own balance and each customer's, and customers' deposit wallets.
- [Fin.com Verification API (v4)](https://apis.io/apis/fin/fin-verification-api/) — Sending a customer's verification from your own app: their details, answers, documents, selfie and people, and submit with their consent.
- [Fin.com Webhook endpoints API (v4)](https://apis.io/apis/fin/fin-webhook-endpoints-api/) — Where Fin sends an environment's events: adding, changing, pausing and deleting endpoints, and sending to one by hand.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Fin Webhooks](https://apis.io/asyncapis/fin/fin-webhooks/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [fin](https://apis.io/servers/fin/fin/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Fin.com Agentic Access](https://apis.io/agentic-access/fin/fin-agentic-access/)

#### JSON Schema (21)

The data models the API reads and writes.

- [Account](https://apis.io/schemas/fin/fin-account/)
- [AccountList](https://apis.io/schemas/fin/fin-account-list/)
- [AttachDocumentsToBusinessCustomerV2Input](https://apis.io/schemas/fin/fin-attach-documents-to-business-customer-v2-input/)
- [Beneficiary](https://apis.io/schemas/fin/fin-beneficiary/)
- [BeneficiaryList](https://apis.io/schemas/fin/fin-beneficiary-list/)
- [Business](https://apis.io/schemas/fin/fin-business-customer-detail-v2/)
- [CreateBusinessCustomerV2Input](https://apis.io/schemas/fin/fin-create-business-customer-v2-input/)
- [CreateIndividualCustomerV2Input](https://apis.io/schemas/fin/fin-create-individual-customer-v2-input/)
- [Customer](https://apis.io/schemas/fin/fin-customer/)
- [CustomerList](https://apis.io/schemas/fin/fin-customer-list/)
- [Event](https://apis.io/schemas/fin/fin-event/)
- [EventList](https://apis.io/schemas/fin/fin-event-list/)
- [Individual](https://apis.io/schemas/fin/fin-individual-customer-detail-v2/)
- [Pagination](https://apis.io/schemas/fin/fin-pagination/)
- [RequiredDocumentGroup](https://apis.io/schemas/fin/fin-required-document-group/)
- [TokenResponse](https://apis.io/schemas/fin/fin-token-response/)
- [Transfer](https://apis.io/schemas/fin/fin-transfer/)
- [TransferList](https://apis.io/schemas/fin/fin-transfer-list/)
- [VirtualAccountV3](https://apis.io/schemas/fin/fin-virtual-account-v3/)
- [WebhookEndpoint](https://apis.io/schemas/fin/fin-webhook-endpoint/)
- [WebhookEndpointList](https://apis.io/schemas/fin/fin-webhook-endpoint-list/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Fin Context](https://apis.io/jsonld/fin/fin-context/)

#### Collections (9)

Postman and Open Collection request collections.

- [Fin.com Authentication API](https://apis.io/collections/fin/open-fin-authentication-api/)
- [Fin.com Authentication Balances API](https://apis.io/collections/fin/open-fin-balances-api/)
- [Fin.com Authentication Beneficiaries API](https://apis.io/collections/fin/open-fin-beneficiaries-api/)
- [Fin.com Authentication Catalogue API](https://apis.io/collections/fin/open-fin-catalogue-api/)
- [Fin.com Authentication Crypto Orchestration API](https://apis.io/collections/fin/open-fin-crypto-orchestration-api/)
- [Fin.com Authentication Customers API](https://apis.io/collections/fin/open-fin-customers-api/)
- [Fin.com Authentication Fees & FX Rates API](https://apis.io/collections/fin/open-fin-fees-fx-rates-api/)
- [Fin.com Authentication Transactions API](https://apis.io/collections/fin/open-fin-transactions-api/)
- [Fin.com Authentication Virtual Accounts API](https://apis.io/collections/fin/open-fin-virtual-accounts-api/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Fin.com Openapi Overlay](https://apis.io/overlays/fin/fin-openapi-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Fin.com API Rules](https://apis.io/rules/fin/fin-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Fin.com Authentication](https://apis.io/security/fin/fin-authentication/)
- [Fin.com Domain Security](https://apis.io/security/fin/fin-domain-security/)
- [Fin.com Vulnerability Disclosure](https://apis.io/security/fin/fin-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Fin.com Scopes](https://apis.io/scopes/fin/fin-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Fin.com Plans Pricing](https://apis.io/plans/fin/fin-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Fin.com Rate Limits](https://apis.io/rate-limits/fin/fin-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.fin.com)
- [Documentation](https://docs.fin.com/)
- [Getting started](https://docs.fin.com/get-started/quickstart)
- [API reference](https://docs.fin.com/reference)
- [Support](https://docs.fin.com/get-started/get-help)
- [Blog](https://www.fin.com/blog)
- [Security](https://docs.fin.com/get-started/security)
- [Terms of service](https://legal.fin.com/account-terms)
- [Privacy policy](https://legal.fin.com/privacy-policy)
- [Status](https://fin.instatus.com)

## API Evangelist rating

**Kin Score 41.2** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 62.9 |
| Contract governance | 18.2 |
| Operational transparency | 38.1 |
| Developer ergonomics | 66.1 |
| Access clarity | 0.0 |

**Agent readiness 34.3** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | — |
| Event Surface Described | verified |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 9.8** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/fin/](https://apis.io/providers/fin/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Fin.com: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/fin/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
