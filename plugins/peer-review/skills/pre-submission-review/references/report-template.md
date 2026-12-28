# Report structure

Keep sections 1-8 tight. The audit log is an appendix and may be long. Do not pad
sections to look thorough; an empty section says "None found."

**Header**
- Manuscript title, review date, target venue, study type
- One line stating that this is an AI-assisted pre-submission review, which backends
  were searched, and that findings need the author's judgment

**1. Summary and readiness verdict**
The verdict from Phase 3 and its one-sentence justification, then 2-3 sentences: what
the paper claims, the strongest part, the biggest risk. This is what the author reads
first.

**2. Argument map**
A compact version of Phase 1: the stated gap, the question, the methods in a line, the
main findings, and claimed versus warranted conclusions. End with the chain check as a
table (link, holds or breaks, one-line note).

**3. Major concerns**
Numbered. For each:
- **Problem**: one sentence
- **Evidence**: `[Manuscript: "quote", location]` and/or `[Literature: source with link]`
- **Search confidence**: high, medium, or low, and why
- **How a referee would phrase it**: one sentence
- **Fix**: the fix type and effort estimate from Phase 3, and what specifically to do

**4. Minor concerns**
Numbered, the same fields in a shorter form. Candidate missing citations go here as
"candidates to check" unless Phase 3 rated one as major. Presentation findings (figure
and reference mismatches, terminology, language, coherence) go here as a short
grouped list at the end, with quotes and locations.

**5. Findings by question**
One row per question from the Phase 1 question list:

| # | Question | Check | Finding | Verdict | Sources |
|---|----------|-------|---------|---------|---------|

Sources are papers returned by a search in this session, as `[Title (Year)](DOI or URL)`.
A paper recalled from memory is marked `[not from search: model knowledge]` and is
never counted as a finding.

**6. What holds**
From Phase 3: sound links, supported claims, current methods, open gaps. Say so plainly.

**7. Fix checklist**
The concerns as a checkbox list, ordered by cost, cheapest first, each with its fix type:

- [ ] (Reframe, small) Reword the "first to show" claim in the abstract: see Major 1

**8. Check by hand**
Anything the skill could not do itself:
- The 2-3 Google Scholar queries for each "None found" novelty verdict
- Anything marked `[Needs author judgment]`
- Checks that were incomplete or low-confidence, and why

**Appendix: audit log**
- Backend used per check
- Every query: the question it served, the query text, filters, result count
- Terminology variants tried
- Failed searches and whether a retry worked (`[Search failed — not included]`)
- Any detected result cap
- The statement: "Papers cited here were drawn only from search results returned in
  this session. Papers not returned are not cited, whatever their relevance from prior
  knowledge."
