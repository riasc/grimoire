# Search backends

The default stack needs no MCP and no account. Claude is the AI layer: it writes
several keyword and synonym queries per question, runs them, reads the returned
titles and abstracts, and judges the result.

## Default stack
- **OpenAlex** (REST API): topic search, citation counts, cited-by graph. Indexes
  PubMed records, so it covers biomedicine too.
- **Crossref** (REST API): confirms a reference exists and flags retractions and corrections.
- **Web search**: second pass for what the databases miss (preprints, conference
  papers, theses, code repositories, full-text mentions). Treat every hit as a
  candidate. Confirm through a DOI or the publisher or preprint page before using it,
  and label it lower confidence.
- **Manual Google Scholar queries**: the skill cannot use Scholar (no API). For
  check A it hands the user 2-3 ready-made queries to run by hand as a final check.

## Optional additions
- **PubMed** (biomedical manuscripts): its MeSH subject terms catch papers that use
  different words for the same concept. Use when an OpenAlex search comes back sparse
  or the terminology is slippery.
- **Semantic Scholar**: its recommendations endpoint (seed papers in, similar papers
  out) is an alternative way to find missing citations in check E. Citation context
  shows how a paper is typically cited.

## Preferred backend per check

| Check | Default | Optional |
|-------|---------|----------|
| A. Novelty | OpenAlex, then web search, then manual Scholar queries | PubMed (biomedical, sparse results) |
| B. Claim verification | OpenAlex (supporting and contradicting queries) | — |
| C. Methods currency | OpenAlex with a recency filter | — |
| D. Field consensus | OpenAlex | — |
| E. Citation completeness | OpenAlex cited-by graph and Crossref (DOIs, retractions) | Semantic Scholar recommendations |

If a backend is unavailable, use the next one down and lower confidence on A and F,
since absence claims depend on recall.

Run searches sequentially with a short pause between calls. Inspect each result set
before sending the next query.

## Calling the free backends

Tested live (Dec 2026). Use `curl` with a generic client name in the User-Agent. Do not
add the user's email or any personal detail to a request. URL-encode queries.

**OpenAlex: topic search**
```bash
curl -s -A "pre-submission-review/0.1" \
  "https://api.openalex.org/works?search=QUERY&per-page=10&select=id,doi,title,publication_year,cited_by_count,type,abstract_inverted_index"
```
- `search` matches title, abstract, and full text where available, ranked best match first.
- Add `filter=publication_year:%3E2022` (or `from_publication_date:`) only where recency matters.
- `abstract_inverted_index` is a word-to-positions map. Rebuild the abstract by sorting
  all (position, word) pairs and joining the words. Read abstracts before judging a paper.
- `meta.count` is the total number of matches; log it in the audit log.

**OpenAlex: papers that cite a given paper** (check E, co-citation)
```bash
curl -s -A "pre-submission-review/0.1" \
  "https://api.openalex.org/works?filter=cites:W2791466980&per-page=25&select=id,title,publication_year,cited_by_count"
```
Find a paper's `W…` id from a search result or from `https://api.openalex.org/works/doi:DOI`.
Fetch a paper's `referenced_works` and `related_works` with `select=` on the same endpoint.

**Crossref: does this reference exist, and was it retracted?** (check E)
```bash
curl -s -A "pre-submission-review/0.1" "https://api.crossref.org/works/DOI"
```
Check `message.title` (retracted papers are often prefixed "RETRACTED:") and
`message.updated-by`, whose entries have `type` (`retraction`, `correction`, ...) and
`source` (e.g. `retraction-watch`). A 404 means the DOI did not resolve.

**Limits.** Without an API key, OpenAlex shares a small free daily budget across
everyone on the same IP (about $0.001 per request). A free key gives each user their
own larger budget. Getting one needs the user's email, so tell the user and let them
get it themselves; never submit their email on their behalf. If requests start
failing with budget errors, report it as a search failure (see Error handling).

**Allowlist.** These calls need network permission for `api.openalex.org` and
`api.crossref.org`.
