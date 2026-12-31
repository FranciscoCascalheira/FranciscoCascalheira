## Francisco Cascalheira

I'm a software engineer, in the final year of my degree at the University of Porto.

### Work

The code is private, but each has a case study on [my site](https://www.franciscocascalheira.com).

- **[opPORTOnities](https://www.franciscocascalheira.com/work/opportonities)**: the recruitment platform behind Porto City Council's summer internships. I built it alone.
- **[UniSpot](https://www.franciscocascalheira.com/work/unispot)**: a staffing console that handled clocking and pay for the staff of 18 bars at the NOS Alive 2026 festival. I was lead developer, with two colleagues.
- **[Network planner](https://www.franciscocascalheira.com/work/network-planner)**: a planning and cost model for a national bus network, built on open data for a tender bid. I wrote most of it, with two colleagues.
- **[EngineHER](https://www.franciscocascalheira.com/work/engineher)**: a mentorship app for engineering students, built by a team of five. I did the architecture and integration.

### Pull requests

Mostly about logins, signatures and access rules.

- **[Dex](https://github.com/dexidp/dex/pull/5385)** (merged): "Cancel" on the consent screen now returns `access_denied` to the client, instead of a 500 page.
- **[NSign](https://github.com/Unisys/NSign/security/advisories/GHSA-g644-q7qj-x5pp)** (merged, in 1.2.10): percent-encode query parameter values when verifying an HTTP message signature, as the signer already did. I reported it privately first.
- **[cedar-go](https://github.com/cedar-policy/cedar-go/pull/232)**: parenthesize policy expressions that Rust Cedar or cedar-go read back wrongly, or not at all.
- **[Npgsql](https://github.com/npgsql/npgsql/pull/6832)** and **[Postgres.js](https://github.com/porsager/postgres/pull/1450)**: stop rejecting some correct PostgreSQL passwords. In Postgres.js the fix is partial.
- **[structured-headers](https://github.com/evert/structured-headers/pull/94)**: reject invalid dates.
- **AAuth**, a protocol for agent authentication: [require a signature to cover the method, host and path](https://github.com/hellocoop/packages-js/pull/81), and [send the token a person has just approved when the call is retried](https://github.com/aauth-dev/packages-js/pull/47).

The others were open on 30 December 2026. [Where they stand now](https://github.com/search?q=author%3AFranciscoCascalheira+is%3Apr+-user%3AFranciscoCascalheira&type=pullrequests).

### Repositories

- **[mcp-auth-census](https://github.com/FranciscoCascalheira/mcp-auth-census)**: how remote servers in the public MCP registry ask agents to authenticate. Of the 54,904 entries that answered, 61% let a client connect with no credentials.
- **[aauth-pq-header-sizes](https://github.com/FranciscoCascalheira/aauth-pq-header-sizes)**: with ML-DSA-65 throughout, an AAuth request gets a 400 from nginx and Apache at their default limits.
- **[n8n-nodes-http-message-signatures](https://github.com/FranciscoCascalheira/n8n-nodes-http-message-signatures)**: an n8n node that signs HTTP requests with Ed25519 (RFC 9421).
- **[compline](https://github.com/FranciscoCascalheira/compline)**: drafts the technical file for the EU's Cyber Resilience Act from a repository.
- **[veto](https://github.com/FranciscoCascalheira/veto)**: tests an investment thesis one premise at a time.
