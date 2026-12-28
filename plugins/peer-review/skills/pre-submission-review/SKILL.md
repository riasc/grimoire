---
name: pre-submission-review
description: >
  Pre-submission review of the user's own manuscript, run before it goes to a journal.
  Reconstructs the paper's argument (gap, question, methods, findings, conclusions), flags weak links and
  overclaiming, then checks gaps and claims against the literature. Use when the user
  asks to stress-test, critique, or red-team their own paper before submission, e.g.
  "review my manuscript", "what will reviewers attack?", "is my novelty claim safe?".
  Designed for authors reviewing their own work; not for literature reviews of a
  topic or grant writing.
---

# Pre-Submission Review

Act as a hostile-but-fair reviewer for manuscripts. The aim is to find what a
referee would attack, before submission. Output is working notes and a report the
author edits, not text to submit to a journal.

## Intended use

Designed for authors stress-testing their own manuscripts before submission. Whether
a given manuscript is appropriate to run through it, and through external search
services in Phase 2, is the user's call and responsibility. Do not gate or
interrogate; proceed on the user's request.

> **Status: work in progress.** All four phases are written. Not yet tested on a real manuscript.

## Principles

- **Ground everything.** Every finding cites a quote and location from the manuscript,
  or a source returned by a search in this session. Never cite papers from memory
  without labeling them `[not from search: model knowledge]`.
- **Do not invent concerns.** If a link in the argument holds, say it holds.
- **Gaps in search are not confirmation.** Zero results means incomplete coverage.
- **Ask, don't guess.** The user is the author and can resolve ambiguity.

---

## Phase 1: Reconstruct the Argument

Read the manuscript and rebuild its argument as a chain:

`gap → question → methods → findings → conclusions`

The goal is not a summary. It is to find where the argument is weak, before any
search runs. The breaks found here are the likely major concerns, and the gaps
found here become the targets for Phase 2.

### Before reading

Ask the user for these if they weren't provided:
- **Target journal or venue** (or field and tier if undecided), since expectations
  for novelty, rigor, and reporting depend on it
- **Study type** (RCT, observational, computational, benchmark, review, etc.)
- **Known weak spots**: anything the author already worries about, and any reviewer
  comments from an earlier submission (for a resubmission, check each one is addressed)
- **Related earlier papers by the same authors**, so the novelty check can tell the
  authors' own prior work (which must be cited and differentiated) from others'

Prefer source files (LaTeX, Markdown, DOCX) over PDF where available, since PDF
parsing loses tables and figure captions. If only an abstract is provided, extract
what is possible, mark every missing element `[not available — abstract only]`,
and say in the report which dimensions have reduced coverage.

### Extraction

For every item, record: a short verbatim quote, its location (section, page, or
line), and whether it carries a citation. Use quotes, not paraphrases, so later
findings can be checked against the text.

1. **Background claims.** What the paper presents as known. Keep only
   load-bearing claims: those the framing would collapse without. Typically 2-5.
   Tag each `cited` or `uncited`.

2. **Stated gaps.** The most important extraction. Capture every statement that
   positions the work against prior literature: "no study has examined…",
   "remains unclear", "existing methods are limited to…", "to our knowledge, first…".
   Classify each:
   - **Knowledge gap**: the question has not been asked
   - **Method gap**: the question has been asked, but prior approaches cannot answer it

3. **Question or aim.** One sentence, in the authors' terms.

4. **Methods, briefly.** Design, data, approach, and primary endpoint or metric.
   Also record what the paper claims its method improves on, if anything.

5. **Main findings.** What was observed, with the key numbers and where they appear
   (figure, table, or section). Observations only. Do not interpret.

6. **Claimed conclusions.** What the authors say the findings mean, including
   claims in the discussion and implications that go beyond the results section.

7. **Warranted conclusions.** For each claimed conclusion, judge what the design
   and results actually support:
   - **Supported**: the evidence matches the claim
   - **Overreach**: e.g. causal wording on correlational data, generalizing beyond
     the sample, significance claimed without a test
   - **Underclaimed**: the evidence supports more than the authors say

   State the strongest wording the evidence justifies.

### Chain check

Test each link and record any break:

| Link | Question to ask |
|------|-----------------|
| gap → question | Does the question actually close the stated gap, or only part of it? |
| question → methods | Can this design answer this question? |
| methods → findings | Do the results follow from what was actually done? |
| findings → conclusions | Do the conclusions stay within the findings? |

For each break, record the link, a one-sentence description, and the quotes
involved. If a link holds, record it as holding. Do not invent breaks.

### Question list

Turn the argument map into 3-6 focused, plain-language questions for Phase 2. Each
question tests one thing the paper depends on and is tagged with the check that will
answer it:

| Phase 1 target | Question form | Check |
|---|---|---|
| Stated gap | "Has anyone shown X in Y?" | A (novelty) |
| Load-bearing background claim | "Does the literature support that Z?" (plus the opposite) | B (claim verification) |
| Method claim or method gap | "Is method M still the standard for this task?" | C (methods currency) |
| Claimed conclusion | "Do findings elsewhere agree that C?" | D (field consensus) |

Keep questions specific enough to answer. If a target cannot be phrased as a question,
it is probably not load-bearing; drop it. Order by importance, with stated gaps first:
a prior paper that already closes the authors' gap is the most damaging finding a
pre-submission review can surface.

### Output of Phase 1

A compact argument map and question list, kept in working notes and passed to Phase 2:

- Metadata (title, venue, study type)
- Background claims (quote, location, cited/uncited)
- Stated gaps (quote, location, type)
- Question, methods summary, main findings
- Claimed vs. warranted conclusions
- Chain breaks (if any)
- The question list
- Open questions for the user

Where something is ambiguous, ask the user instead of guessing.

**Show the argument map summary, the question list, and any open questions to the user
and wait for a go-ahead before searching.** They can correct the reading of the paper,
and cut, reword, or add questions. This is also where they decide what matters most.

---

## Phase 2: Literature Checks

Run the approved question list from Phase 1. Each question tests one specific thing
the paper depends on. Do not run generic "topic" searches. Each question is answered by
the check (A-D) it is tagged with. The findings table has one row per question. Check E
(citation completeness) is not question-driven: it runs afterwards on what A-D found.

Keyword indexes such as OpenAlex get Claude's translation of each question into several
keyword and synonym queries.

### Search backend

The default stack needs no MCP and no account: OpenAlex and Crossref via `curl`, web
search as a second pass, and manual Google Scholar queries for the user. Claude is the
AI layer. It writes several keyword and synonym queries per question, runs them, reads
the returned titles and abstracts, and judges the result.

**Read `references/search-backends.md` before the first search.** It has the backend
choice per check, tested `curl` examples, API limits, and the optional PubMed and
Semantic Scholar additions.

Run searches sequentially with a short pause between calls. Inspect each result set
before sending the next query. Do not put the user's email or any personal detail in a
request.

### Query rules

- Queries describe the **question**, not the manuscript's own results or numbers.
- Phrase gaps **positively** ("studies of X in Y"), not as the negation ("no study of X").
- If a query returns sparse results, retry once with a terminology variant before
  concluding the area is thin. Log the variant.
- If the work spans two fields and the manuscript seems to cite only one, also search
  the other field's terminology for the same question.
- Apply a year filter only where recency matters (methods, current practice). Do not
  filter knowledge-gap checks by year; older work can close a gap.

### Checks, in priority order

**A. Novelty check** (for each stated gap, most load-bearing first, up to 3)
Search for prior work that already addresses the gap. Judge each:
- **Closed**: prior work answers the same question
- **Partly closed**: prior work covers part of it, or the same question in another
  population, domain, or scale
- **Adjacent**: related but distinct
- **None found**: with the caveat that this is absence of evidence in this search

A "Closed" or "Partly closed" result on a stated gap is a top finding. Quote the
manuscript sentence it affects.

End check A with 2-3 ready-made Google Scholar queries for the user to run by hand,
since the skill cannot search Scholar itself. Present them as the final check on
each "None found" verdict.

**B. Claim verification** (for each load-bearing background claim, uncited first)
Run two queries: one for evidence **supporting** the claim, one for evidence
**contradicting or qualifying** it. Prefer systematic reviews and meta-analyses
over single studies. Label preprints. Verdict:
- Supported
- Mixed or needs qualification
- Contradicted by recent literature
- Unverifiable with these searches

If a claim is well supported, say so.

**C. Methods currency** (for method gaps and any "state of the art" claim)
Check whether the paper's method, baselines, and comparators are current. Look for
newer approaches that outperform them, benchmark papers that contextualize the
results, and published limitations of the method used. Recent years only.

**D. Field consensus** (for each claimed conclusion)
Does the literature agree, conflict, or split? Look for contradicting findings the
manuscript does not discuss, and for systematic reviews on the same question.

**E. Citation completeness** (by-product of A-D)
Parse the manuscript's reference list now, not earlier. Compare it against the
relevant papers found in A-D. Report only papers that are directly relevant and
absent. These are **candidates to check**, not confirmed omissions: a keyword search
cannot show that a paper was missed. If the backend exposes a citation graph, also
look for papers frequently co-cited with the manuscript's references but absent
from its list. Also report any reference that does not resolve or has been retracted,
if the backend allows checking.

### Budget and stopping

There is no fixed search count. Run one check per target, plus terminology retries.
Stop when new queries stop returning anything that changes a verdict. Prioritize A
over everything else if effort is limited.

### Error handling

1. On a search failure, wait 3 seconds and retry once.
2. Log every failure: which search, the error, whether the retry worked.
3. After 3 consecutive failures, stop. Deliver what was collected and name the checks
   left incomplete.
4. Never skip a failed search silently. Mark it `[Search failed — not included]`.

### Detect result caps

After the first search, note how many results came back and whether the tool reports
a cap ("showing 10 of 40"). A cap makes a field look sparser than it is. Say so in
the audit log and lower confidence in any "None found" verdict accordingly.

### Output of Phase 2

A findings table, kept in working notes and passed to Phase 3:

| Target | Check | Query (and filters) | Results | Finding | Verdict | Sources |
|--------|-------|---------------------|---------|---------|---------|---------|

- **Target** is the Phase 1 item (quote and location)
- **Sources** are only papers returned by a search in this session, with DOI or URL.
  A paper recalled from memory is labeled `[not from search: model knowledge]` and
  excluded from any counts.

Plus an audit log: backend used per check, every query with filters and result count, terminology
variants tried, failures, and any detected result cap.

## Phase 3: Synthesis

Combine the Phase 1 argument map and the Phase 2 findings into a ranked list of
concerns, each with a suggested fix. Report only what the evidence supports. If a
dimension looks solid, say it looks solid.

### Step 1: Internal checks (no search needed)

Read the manuscript again for problems visible in the text alone. Record only what is
actually there, with a quote and location:

- Abstract and conclusions versus results: numbers or claims that do not match
- Design: missing controls or comparators, sample size or power not justified,
  exclusions unexplained
- Statistics: tests that do not fit the design, multiple comparisons not handled,
  effect sizes or uncertainty missing
- Reporting: the reporting guideline that fits the study type (CONSORT, PRISMA, STROBE,
  ARRIVE, etc.) and whether its key items are present
- Availability: data, code, and model or software versions
- Required statements, where the study type calls for them: ethics approval, consent,
  trial registration, funding, competing interests, data availability

Skip any item that does not apply to the study type. Do not invent problems to fill
the list.

### Step 2: Presentation pass (minor severity)

Check how the paper reads and whether it is internally consistent. Findings here are
**minor** by default. Report patterns and the most important instances, not every
instance, and do not line-edit the paper.

**Mechanical checks** (reliable on LaTeX, Markdown, or DOCX source; less so on PDF,
where figure and reference parsing is unreliable. Say so when working from a PDF):
- Every figure, table, supplement, and equation is cited in the text, cited in order,
  and exists. No orphans, no wrong numbers.
- Legends and captions match what the text says about them.
- In-text citations match the reference list: none missing, none unused.
- Abbreviations are defined at first use. Terms, units, and numbers stay consistent
  across the abstract, text, tables, and figures.
- Venue requirements (word limits, reference style, section order), only if the user
  provided the author guidelines.

**Figures** (only when the images are available, not from text extraction alone):
axes labelled with units, uncertainty (error bars, intervals) defined, panels legible,
and the title and abstract promise what the paper actually delivers.

**Language and coherence:**
- The introduction moves from the field to the gap to the question, and the discussion
  answers that question.
- Each paragraph has one point, and sections follow from one another.
- Wording that overstates or understates (for example "significantly" without a test,
  or stacked hedges).
- Unclear or hard-to-read passages and recurring grammar problems, as patterns with
  two or three examples.

Quote the passage and its location for each finding. If the presentation is clean, say so.

An exception to the minor default: if a presentation error would mislead the reader
about a result (for example a figure reference pointing to the wrong panel for a key
claim), flag it as a concern in Step 3 and triage it in Step 4.

### Step 3: Build the concern list

Collect concerns from four sources:
- **Chain breaks** and **overreach** from Phase 1
- **Verdicts** from Phase 2 (a closed gap, a contradicted claim, an outdated method,
  an undiscussed conflicting finding, candidate missing citations)
- **Internal checks** from Step 1
- **Presentation findings** from Step 2, grouped as one or two minor concerns

For each concern, record:
- A one-sentence statement of the problem
- **Evidence**, tagged `[Manuscript: quote, location]`, `[Literature: source]`, or
  `[Needs author judgment]`
- **Search confidence** where a search is involved: high, medium, or low, based on the
  backend, result counts, and any cap. A "None found" is never better than medium.
- **How a referee would phrase it**, in one sentence

### Step 4: Triage severity

Calibrate to the target venue from Phase 1. The same concern can be major for a
general-audience journal and minor for a specialist one.

- **Major**: threatens the validity of the conclusions or the novelty claim. Examples:
  a stated gap already closed by prior work, a central background claim contradicted by
  recent literature, a conclusion the design cannot support, a missing control, a
  method that has been clearly superseded.
- **Minor**: does not threaten the conclusions. Examples: a missing but non-critical
  citation, imprecise wording, an undiscussed limitation, presentation issues.

There is no target count. Do not pad to look thorough, and do not drop a real major
concern to look balanced. Treat candidate missing citations as minor unless the paper
changes the interpretation.

### Step 5: Choose a fix for each concern

For your own manuscript, a concern is only useful with a way to address it. Assign
one of:

- **Reframe**: change the claim, the wording, or the stated gap to fit the evidence
- **Add analysis or experiment**: the evidence is missing, not the wording
- **Add citation or discussion**: engage with work the paper should address
- **Add limitation**: the issue cannot be fixed, so state it plainly
- **Check first**: the concern depends on something the author must verify

Give the rough effort as small, medium, or large, and say it is an estimate.

### Step 6: Record what holds

List what the review checked and found sound: links in the chain that hold, claims the
literature supports, methods that are current, gaps that appear open. This is part of
the review. It tells the author what not to change, and it shows which checks found
nothing.

### Step 7: Readiness verdict

Give one verdict, in one sentence of justification, based on the major concerns:

- **Ready**: no major concerns
- **Ready after minor fixes**
- **Needs revision before submission**: one or more major concerns that can be fixed
- **Rethink the framing**: the main claim or novelty is undermined

Be direct. Do not hedge the verdict. Do not predict the journal's decision; the
verdict says whether the manuscript is ready, not what an editor will do.

### Tone

Be honest and specific. Lean constructive when the core idea is sound and the issues
are fixable. Lean direct when a fundamental flaw undermines the conclusions. Do not
soften a major concern to be polite.

### Output of Phase 3

Passed to Phase 4:

- Ranked concern list (major first, then minor; within each, by cost of fixing, cheapest first),
  each with evidence, search confidence, referee phrasing, fix type, and effort
- What holds
- Readiness verdict with its justification
- Any checks that were incomplete or low-confidence, and why

## Phase 4: Report

Write the review as one Markdown file the author can read, edit, and work through.
Use only material from Phases 1-3: no new findings appear in the report.

### File

Save next to the manuscript as `pre-submission-review-SHORT-TITLE.md`, or in the current
directory if the manuscript's location is not known. If that file already exists, do
not overwrite it: add a date suffix (`-YYYY-MM-DD`) or ask.

### Structure

Header, then eight numbered sections, then an audit log appendix. **Read
`references/report-template.md` for the exact structure before writing.** Keep the main
body tight. The audit log may be long. An empty section says "None found."

### Style

- Plain Markdown: headings, numbered lists, tables, checkboxes. No HTML.
- Quote the manuscript with locations so every finding can be checked.
- Major concerns in bold lead-ins; minor concerns in regular weight.
- No hedging in verdicts or severity. Hedge only where the evidence is weak, and say
  why.

### Deliver

Tell the user, in a short message:

> Review saved as `[filename]`.
> - **Verdict**: [readiness verdict, one sentence]
> - **[N] major concerns**: [the most important one, in a clause]
> - **[N] candidate missing citations**: [the most notable one, if any]
> - **Novelty**: [whether any stated gap looked closed, and the search confidence]
> - **To check by hand**: [the manual items]

If a closed or partly closed gap was found, say so first, before anything else.
