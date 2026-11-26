# SAGARIS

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

SAGARIS is an agentic revenue operating system for B2B sales teams — CRM, dialer, inbox, SMS, social, an AI receptionist and an AI coach in one system, where AI agents act on the pipeline under approval gates and an audit trail rather than only reporting on it. Pricing is public at 499 USD per founding seat per month, with a custom Enterprise plan. SAGARIS describes a Model Context Protocol endpoint that lets an AI client read the CRM, sequences and workspace with a workspace API key, read-only and scoped to the workspace.

**Areas:** CRM · Sales · Revenue Operations · MCP · AI Agents

## SAGARIS on APIs.io

Everything profiled for SAGARIS is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/sagaris/](https://apis.io/providers/sagaris/)** — or go straight to one of the APIs or properties below.

### APIs (9)

- [SAGARIS MCP Server](https://apis.io/apis/sagaris/sagaris-mcp-server/) — Read-only MCP server over Streamable HTTP (stateless JSON mode), workspace-key bearer auth, exposing 5 GET-derived tools (list_contacts, list_sequences,…
- [SAGARIS Activities API](https://apis.io/apis/sagaris/sagaris-activities-api/) — Log manual activities on a contact.
- [SAGARIS Calls API](https://apis.io/apis/sagaris/sagaris-calls-api/) — Read calls, including those the AI receptionist answered, with transcripts.
- [SAGARIS Contacts API](https://apis.io/apis/sagaris/sagaris-contacts-api/) — Create, update, tag, and list contacts.
- [SAGARIS Deals API](https://apis.io/apis/sagaris/sagaris-deals-api/) — Create opportunities for workspace contacts.
- [SAGARIS Sequences API](https://apis.io/apis/sagaris/sagaris-sequences-api/) — List sequences and enroll contacts.
- [SAGARIS Social checklist API](https://apis.io/apis/sagaris/sagaris-social-checklist-api/) — Read the Social checklist and what is due, and hand an item's output to a person for approval. Nothing here publishes or sends.
- [SAGARIS Suppression API](https://apis.io/apis/sagaris/sagaris-suppression-api/) — Add emails to the workspace suppression list.
- [SAGARIS Linked In API](https://apis.io/apis/sagaris/sagaris-linked-in-api/) — The Linked In API from SAGARIS — 1 operation(s) for linked in.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Sagaris Webhooks](https://apis.io/asyncapis/sagaris/sagaris-webhooks/)

#### MCP servers (2)

Model Context Protocol servers that expose the API to agents.

- [mcp](https://apis.io/servers/sagaris/mcp/)
- [mcp](https://apis.io/servers/sagaris/mcp-2/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [SAGARIS Agentic Access](https://apis.io/agentic-access/sagaris/sagaris-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [Call](https://apis.io/schemas/sagaris/sagaris-call/)
- [CallDetail](https://apis.io/schemas/sagaris/sagaris-call-detail/)
- [Contact](https://apis.io/schemas/sagaris/sagaris-contact/)
- [SocialChecklistItem](https://apis.io/schemas/sagaris/sagaris-social-checklist-item/)
- [SocialChecklistItemContext](https://apis.io/schemas/sagaris/sagaris-social-checklist-item-context/)
- [SocialChecklistListMeta](https://apis.io/schemas/sagaris/sagaris-social-checklist-list-meta/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Sagaris Context](https://apis.io/jsonld/sagaris/sagaris-context/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [SAGARIS Openapi Overlay](https://apis.io/overlays/sagaris/sagaris-openapi-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [SAGARIS API Rules](https://apis.io/rules/sagaris/sagaris-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [SAGARIS Authentication](https://apis.io/security/sagaris/sagaris-authentication/)
- [SAGARIS Domain Security](https://apis.io/security/sagaris/sagaris-domain-security/)
- [SAGARIS Trust Center](https://apis.io/security/sagaris/sagaris-trust-center/)
- [SAGARIS Vulnerability Disclosure](https://apis.io/security/sagaris/sagaris-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [SAGARIS Plans Pricing](https://apis.io/plans/sagaris/sagaris-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [SAGARIS Rate Limits](https://apis.io/rate-limits/sagaris/sagaris-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.sagaris.ai/)
- [Documentation](https://www.sagaris.ai/docs)
- [Getting started](https://www.sagaris.ai/docs/quickstart)
- [Pricing](https://www.sagaris.ai/pricing)
- [Blog](https://www.sagaris.ai/blog)
- [Security](https://www.sagaris.ai/trust)
- [Compliance](https://www.sagaris.ai/trust)
- [Terms of service](https://www.sagaris.ai/terms)
- [Privacy policy](https://www.sagaris.ai/privacy)

## API Evangelist rating

**Kin Score 7.3** — minimal · rubric 0.25.0 · scored 2026-10-23

| Facet | Score |
|---|---|
| Discoverability | 71.7 |
| Contract quality | 0.0 |
| Contract governance | 0.0 |
| Operational transparency | 0.0 |
| Developer ergonomics | 11.9 |
| Access clarity | 0.0 |

**Agent readiness 8.6** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | — |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | — |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |

**Regulatory alignment 0.0** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/sagaris/](https://apis.io/providers/sagaris/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for SAGARIS: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/sagaris/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
