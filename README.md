# AI Scriptwriting Agent | Research-to-Script Pipeline

A content research and writing system with two intake paths: manual topic submissions and automated RSS-driven research.

## Problem

A content creator must research a topic, identify a useful angle, write a concise script and iterate on style. The workflow separates those stages into reusable operations.

## Build walkthrough

**[AI Writes All My Reels, TikToks, & YouTube Scripts—Here’s How](https://www.youtube.com/watch?v=4cL5GnMz6rc)** (2025-04-24)

The tutorial shows RSS-driven news intake and Google Forms for original content ideas. The RSS path extracts article content, handles unsuccessful scrapes via alternative Perplexity research, creates a summary, one-liner and audience relevance score, and lets the user choose which ideas become scripts.

### Video chapters

- [01:14 — Configure RSS sources](https://www.youtube.com/watch?v=4cL5GnMz6rc&t=74s)
- [03:00 — Add a manual topic-intake form](https://www.youtube.com/watch?v=4cL5GnMz6rc&t=180s)
- [06:50 — Generate scripts from selected topics](https://www.youtube.com/watch?v=4cL5GnMz6rc&t=410s)
- [15:37 — Handle unsuccessful article extraction](https://www.youtube.com/watch?v=4cL5GnMz6rc&t=937s)
- [25:00 — Build a one-liner assistant](https://www.youtube.com/watch?v=4cL5GnMz6rc&t=1500s)
- [29:35 — Score audience relevance](https://www.youtube.com/watch?v=4cL5GnMz6rc&t=1775s)
- [44:37 — Build the Google Forms path](https://www.youtube.com/watch?v=4cL5GnMz6rc&t=2677s)

## Architecture

**Stack:** Make.com, Google Forms, RSS, Perplexity, OpenAI, Airtable

```mermaid

flowchart LR
    F[Google Forms topic] --> R[Research and synthesis]
    S[RSS article] --> X[Extract article text]
    X --> R
    R --> D[(Airtable research records)]
    D --> H[User selects promising topics]
    H --> A[Specialized writing and revision steps]
    R --> A
    A --> O[(Generated script records)]

```

## Design choices

- Use both a user-initiated intake and a feed-driven path to support different content discovery modes.

- Break research and script generation into distinct model calls instead of relying on a single broad prompt.

- Store research and outputs in Airtable so a user can inspect intermediate results and rerun stages.

### Implementation details from the walkthrough

- Route successful and unsuccessful article scraping differently, selecting a different research strategy for each.
- The score is used to support the user’s decision about what content to create, not as a validated predictor of engagement.

## Repository contents and reproduction

- `workflow-templates/` contains redacted historical workflow exports with the original module topology preserved; private mappings, credentials and long prompt values have been stripped or replaced.
- `workflow-specs/` contains machine-readable module and connection inventory.
- The templates are **not guaranteed to import or run without reconfiguration**; use the exact build video to restore the necessary settings and test before connecting live services.

### Reproduction steps

1. Configure a test form, RSS feed and Airtable base.

2. Recreate or configure the three Make.com blueprint structures and reconnect Perplexity and OpenAI with your own assistants.

3. Run one topic through the manual path and compare it to the RSS path; review the result before publishing.

## Suggested verification cases

These are recommended tests for the sanitized demo, not historical measured evaluation results.

- Fact-check material claims and references to the source article.

- Check for duplicated topics, overly long scripts and inconsistent voice.

- Try missing article text and failed research requests; keep unverified statements out of the final draft.

## Related customer evidence

A [separate customer interview](https://www.youtube.com/watch?v=tNO_Nv0ZzDA) discusses a related custom real-estate scriptwriter and reduced drafting time. It is qualitative customer evidence for a related deployment, not a quantified result attributed to this exact demo.

## Status

Historical Digital Peak Strategy tutorial resources. The public copy separates demonstration logic from account credentials and private source materials. No quantified production outcomes or deployment scale are claimed for this individual demo. Public materials are redacted demonstration references; the full archived resource is retained privately.

The exact tutorial is verified by the recorded walkthrough; the underlying project files were recovered from a local extracted folder rather than independently checked against the original ZIP.
