# Visamundi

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

Visamundi (VISAMUNDI SAS, Nantes, France) is a travel-tech company that files visa, e-visa, ETA and arrival-card applications for travellers and travel professionals. Its developer platform at visamundi.io publishes the same travel and visa data layer it uses internally: visa requirements by nationality and destination, normalized travel advisories from several foreign ministries, vaccines, customs allowances, embassies and consulates, countries and currencies. It is offered as a Bearer-token REST API under connect.visamundi.io/v3, embeddable widgets, and an MCP server for AI tools, free in most cases for travel professionals who also offer the Visamundi visa service.

**Areas:** Company · Travel · Visas · Travel Advisories · Immigration · Customs · Vaccines · Embassies · MCP

## Visamundi on APIs.io

Everything profiled for Visamundi is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/visamundi-io/](https://apis.io/providers/visamundi-io/)** — or go straight to one of the APIs or properties below.

### APIs (9)

- [Visamundi MCP Server](https://apis.io/apis/visamundi-io/visamundi-mcp/) — Public remote MCP server (serverInfo visamundi-public-mcp 2.0.0, Streamable HTTP) documented on the Visamundi developer site, exposing visa, vaccine,…
- [Visamundi Countries API](https://apis.io/apis/visamundi-io/visamundi-io-countries-api/) — Country reference data.
- [Visamundi Currencies API](https://apis.io/apis/visamundi-io/visamundi-io-currencies-api/) — Currency reference data and exchange rates.
- [Visamundi Customs API](https://apis.io/apis/visamundi-io/visamundi-io-customs-api/) — Customs allowances for a destination.
- [Visamundi Representations API](https://apis.io/apis/visamundi-io/visamundi-io-representations-api/) — Diplomatic representations (embassies, consulates, visa centres).
- [Visamundi Travel advisories API](https://apis.io/apis/visamundi-io/visamundi-io-travel-advisories-api/) — Official travel advisories from 5 foreign ministries (US, CA, DE, GB, FR), normalised to a common 1–4 risk scale, with a cross-ministry consensus.
- [Visamundi Utility API](https://apis.io/apis/visamundi-io/visamundi-io-utility-api/) — Service health and API-key checks.
- [Visamundi Vaccines API](https://apis.io/apis/visamundi-io/visamundi-io-vaccines-api/) — Mandatory and recommended vaccines for a destination.
- [Visamundi Visa requirements API](https://apis.io/apis/visamundi-io/visamundi-io-visa-requirements-api/) — Visa requirements for a nationality and destination.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Visamundi Agentic Access](https://apis.io/agentic-access/visamundi-io/visamundi-io-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [AdvisoryDetail](https://apis.io/schemas/visamundi-io/visamundi-io-advisory-detail/)
- [Country](https://apis.io/schemas/visamundi-io/visamundi-io-country/)
- [CountrySummary](https://apis.io/schemas/visamundi-io/visamundi-io-country-summary/)
- [Currency](https://apis.io/schemas/visamundi-io/visamundi-io-currency/)
- [ErrorEnvelope](https://apis.io/schemas/visamundi-io/visamundi-io-error-envelope/)
- [Representation](https://apis.io/schemas/visamundi-io/visamundi-io-representation/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Visamundi Io Context](https://apis.io/jsonld/visamundi-io/visamundi-io-context/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Visamundi Openapi Overlay](https://apis.io/overlays/visamundi-io/visamundi-io-openapi-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Visamundi API Rules](https://apis.io/rules/visamundi-io/visamundi-io-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Visamundi Authentication](https://apis.io/security/visamundi-io/visamundi-io-authentication/)
- [Visamundi Domain Security](https://apis.io/security/visamundi-io/visamundi-io-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Visamundi Plans Pricing](https://apis.io/plans/visamundi-io/visamundi-io-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Visamundi Rate Limits](https://apis.io/rate-limits/visamundi-io/visamundi-io-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.visamundi.io/)
- [Documentation](https://www.visamundi.io/getting-started/introduction/)
- [Getting started](https://www.visamundi.io/getting-started/quickstart/)
- [API reference](https://www.visamundi.io/reference/)
- [Sign up](https://www.visamundi.io/getting-started/trial-key/)
- [Support](https://www.visamundi.co/contact/)
- [Blog](https://www.visamundi.co/blog/)
- [Terms of service](https://www.visamundi.co/cgv-mentions-legales/)
- [Privacy policy](https://www.visamundi.co/rgpd/)
- [Status](https://uptime.visamundi.app/status/corpo)

## API Evangelist rating

**Kin Score 61.5** — strong · rubric 0.42.1 · scored 2026-12-31

| Facet | Score |
|---|---|
| Discoverability | 65.0 |
| Contract quality | 70.6 |
| Contract governance | 79.1 |
| Operational transparency | 38.6 |
| Developer ergonomics | 66.7 |
| Access clarity | 43.0 |

**Agent readiness 43.2** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | documented (partial credit) |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | na |
| Oss License Coverage | na |
| Usage API | na |
| MCP Registry Listing | na |
| Model Metadata | na |

**Regulatory alignment 20.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/visamundi-io/](https://apis.io/providers/visamundi-io/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Visamundi: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/visamundi-io/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
