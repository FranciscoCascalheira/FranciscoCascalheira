## Francisco Cascalheira

Final-year Computer Engineering student at FEUP, in Porto. I write the software
behind Câmara Municipal do Porto's summer-internship programme — alone, from the
requirements meetings through to production.

**Most of what I build is private.** The platform belongs to my employer and lives
in a private repository, and it is the thing I have built that matters. So the
public evidence is in two places: the open work on agent authentication below, and
the dossier after it.

### Open work on agent authentication

- **[mcp-auth-census](https://github.com/FranciscoCascalheira/mcp-auth-census)**: how
  61,372 public MCP server entries ask agents to authenticate, using only what the
  protocol makes public. Method, scripts and limits are in the repository.
- **AAuth**: two failing tests showing that Hellō's HTTP signature library accepts
  a signature that does not cover method, host or path, with a fix that enforces
  those components and corrects `@query`
  ([hellocoop/packages-js#81](https://github.com/hellocoop/packages-js/pull/81)).
  Separately, a change so the AAuth agent library polls a `202` response with the
  request's own credential, within bounds
  ([aauth-dev/packages-js#47](https://github.com/aauth-dev/packages-js/pull/47)).
  Both pull requests are still open, not yet merged.

Also public: **[VETO](https://github.com/FranciscoCascalheira/veto)**, an LLM agent
that tests an investment thesis premise by premise, with server-side web search.

### → [franciscocascalheira.com](https://www.franciscocascalheira.com)

An engineering dossier. It makes one claim — the city runs its programme on
software I built alone — and then spends the rest of its length handing you the
means to doubt it:

- **The council's own signed minutes**, published on cm-porto.pt, which record the
  final placements as the result of *"o processo de matching realizado em
  plataforma digital própria do Programa"*. They do not mention my name. They are
  the council's account of its own programme, written without reference to me.
- **The platform**, which the city's TERA site links to, answering right now.
- **A real PostgreSQL**, compiled to WebAssembly and running in your browser,
  replaying a double-placement race against the actual guards from three points in
  the repository's history — including the part where the fix I shipped for it
  turned out not to work.
- **[The source of the dossier itself](https://github.com/FranciscoCascalheira/personal-website)**,
  including the script that fails my build when one of its numbers stops being
  true. It has caught me twice.

Nothing there asks you to take my word for it, which is the only reason it is
worth reading.
