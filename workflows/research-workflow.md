# Research Workflow

Use this workflow whenever the user asks for research on a topic.
Follow every step in order. Do not skip steps.

---

## Step 1 — Clarify Before Starting

Before doing any research, ask the user all questions below in a single message.
Do not ask questions the user has already answered in their initial message.

1. **Scope** — How broad or narrow should the research be? (e.g., global overview, US-only, specific industry, specific time period)
2. **Audience** — Who will read this report? (e.g., yourself, general audience, technical readers, executives, clients)
3. **Depth** — How detailed should it be? (e.g., quick summary ~500 words, standard report ~1,000 words, deep dive ~2,000+ words)
4. **Specific angle** — Is there a particular question, argument, or aspect you most want answered? (e.g., "focus on costs", "compare two approaches", "what should a beginner do first")
5. **Output file name** — What should the file be saved as? (default: `[topic-slug]-report-[YYYY-MM-DD].md`)

Wait for the user's answers before proceeding to Step 2.

---

## Step 2 — Show Your Research Plan

Before executing any searches, output a plan block in this exact format:

```
**Research plan for: [Topic]**
- Audience: [answer]
- Scope: [answer]
- Depth: [answer]
- Angle: [answer]
- Output file: output/[filename].md

Search angles I will cover:
1. [angle 1]
2. [angle 2]
3. [angle 3]
4. [angle 4]
5. [angle 5]
```

Then ask: "Does this look right? I'll proceed unless you want to adjust anything."

Wait for confirmation or a go-ahead before proceeding to Step 3.

---

## Step 3 — Execute Research (Web Search)

Run a minimum of 5 web searches, maximum 10. Cover these angles:

1. **Overview** — `[topic] overview [current year]` — establishes baseline facts and definitions
2. **Statistics** — `[topic] statistics data [current year]` — finds quantitative evidence
3. **Trends** — `[topic] trends [current year]` — identifies what is changing
4. **Expert analysis** — `[topic] analysis experts [current year]` — finds deeper interpretation
5. **Angle-specific** — A search tailored to the user's specific angle from Step 1

For topics spanning multiple subtopics, run additional searches per subtopic (up to the 10-search cap).

While searching, track:
- Key facts and statistics (with source URL)
- Trends and patterns
- Conflicting data points (note both sides)
- Source name and URL for every data point used

---

## Step 4 — Organize Findings Before Writing

Before drafting, output a brief findings summary in this format:

```
**Findings summary:**

Core facts:
- [fact] — [source name]
- [fact] — [source name]

Key trends:
- [trend]
- [trend]

Interesting angles / tensions:
- [anything surprising, conflicting, or worth highlighting]

Planned report sections:
1. [section name]
2. [section name]
3. [section name]
```

---

## Step 5 — Write the Report

Use the template at `resources/report-template.md` as the structure.

Rules:
- Replace every `[BRACKET_CAPS]` placeholder with real content
- Bold all key statistics inline (e.g., **52%**, **$4.2 billion**)
- Use bullet points as the default format; only use prose when a bullet would be incomplete
- Use a markdown table whenever comparing 3 or more items side by side
- Keep the executive summary to 3–5 bullet points maximum
- Every statistic must have a corresponding entry in the Sources section
- Tone: practical, jargon-free, data-driven — no filler phrases like "it's worth noting" or "in conclusion"

---

## Step 6 — Save and Confirm

Save the completed report to `output/[filename from Step 1].md`.

Then output this confirmation:

```
Done. Report saved to output/[filename].md
[N] sources cited. Sections: [list section names].
Let me know if you'd like any section expanded or revised.
```
