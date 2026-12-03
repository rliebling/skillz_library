---

name: wiki-research
description: Use when the user wants to investigate a question about the current codebase and document findings in the wiki. The codebase is the source — explore it interactively, discuss findings, then write wiki pages grounded in specific files and functions.
tags: ["wiki"]
---

# Wiki Research

Investigate a codebase question through iterative exploration, discuss findings with the user, then write them into the wiki with file-level citations.

## Pre-condition

Find `SCHEMA.md` (search from cwd upward, or `~/wikis/`). If not found, tell the user to run `wiki-init` first. Read it to get wiki root path, conventions, and index categories.

## Process

### Locate wiki notes (Obsidian first)

When finding which wiki page covers a topic, or searching vault Markdown:

1. **MUST** use `obsidian search query="<term>"` and/or `obsidian outline file="<note>"` first.
2. Do **not** start with `rg` / `rtk rg` for vault content search — that overrides the global ripgrep-first habit for this repo.
3. Use `rg -n` only if Obsidian CLI fails, is unavailable, or you already know the file and need an exact line number outside what outline provides.


### 1. Clarify the research question

Restate the question in your own words and confirm scope with the user. Ask:
- Is this about a specific subsystem, or a cross-cutting concern?
- How deep should the investigation go? (surface-level overview vs. implementation details)
- Any areas of the codebase you already suspect are relevant?

If the user gives a clear, scoped question, skip straight to exploration. Do not over-clarify obvious requests.

### 2. Explore the codebase

Use grep, glob, file reads, and agent-based exploration to investigate. This phase is iterative — expect multiple rounds.

**For each round:**
- State what you're looking for and why
- Report what you found: key files, functions, data flows, design decisions
- Call out surprises, edge cases, or things that contradict expectations

**Between rounds, check in with the user:**
- "Here's what I've found so far — want me to go deeper on any of this?"
- "This raised a new question: [X]. Worth investigating?"
- "I think I have enough for [specific aspect]. Should I keep going or start writing?"

Do not write wiki pages until the user says the research is sufficient. The discussion IS the value — rushing to write defeats the purpose.

### 3. Surface findings — BEFORE writing

Present a structured summary:
- **Architecture/design:** How does this thing work? What are the key components?
- **Key files:** List the most important files with one-line descriptions of their role
- **Data/control flow:** How do requests/events/data move through the system?
- **Design decisions:** What tradeoffs were made? What alternatives exist?
- **Gaps and open questions:** What couldn't you determine from the code alone?

Ask: **"Anything to add, correct, or emphasize before I write this up?"**

Wait for the user's response before proceeding.

### 4. Generate the slug

Lowercase, hyphens, no special characters. Use a descriptive name that reflects the topic, not the question.
Example: "How does the Slack gateway handle concurrent sessions?" -> `slack-gateway-concurrency`

### 5. Write the research page

Write `wiki/pages/<slug>.md`:

```markdown
---
title: <descriptive title>
tags: [research, <subsystem or area>]
sources: []
codebase_refs:
  - file: <path/to/key/file.ext>
    sha: <blob sha>
  - file: <path/to/other/file.ext>
    sha: <blob sha>
updated: <today>
---

# <Title>

**Research question:** <the original question>
**Date:** <today>

## Summary

<2-4 paragraph synthesis of findings>

## Architecture

<how the subsystem/feature is structured — components, layers, key abstractions>

## Key Files

| File | SHA | Role |
|------|-----|------|
| `path/to/file.ext` | `abc1234` | <one-line description> |

## How It Works

<detailed walkthrough of the flow, referencing specific files and functions>

Cite specific locations as `path/to/file.ext:123@abc1234` (file:line@sha) when
grounding a claim in code. The sha is the git blob sha of the file at the time of
research — obtain it with `git hash-object <file>`. This lets readers check whether
the cited code has changed since the research was written: if `git hash-object <file>`
returns a different sha, the citation may be stale.

These are evidence, not decoration — every non-obvious claim should trace to a file.

## Design Decisions and Tradeoffs

<what tradeoffs were made and why, as far as the code reveals>

## Open Questions

<what remains unclear or would require further investigation>

## Related

<[[slug]] links to other wiki pages, if any exist>
```

Adapt sections to fit the topic. Not every research page needs an Architecture section (e.g., a config investigation). Not every page needs a How It Works walkthrough (e.g., a design decision analysis). Use the sections that serve the content.

### 6. Update entity and concept pages

For each entity or concept that this research clarifies:

- **Page exists:** Read it, update with new information from this research, add this page's slug to any relevant cross-references
- **Page doesn't exist and the concept is significant enough:** Create it per the wiki-ingest template, with `codebase_refs` instead of or in addition to `sources`

Do not create entity pages for trivial mentions. A page earns its existence when it has enough to say.

### 7. Backlink audit

Scan all existing pages in `wiki/pages/` for mentions of entities or concepts covered by this research that lack `[[slug]]` links to the new page. Add references where they would genuinely help a reader.

### 8. Update `wiki/index.md`

Add an entry under the correct category:
```
- [[<slug>]] — <one-line summary> _(researched <date>)_
```

For any new entity/concept pages, add those too.

### 9. Update `wiki/overview.md`

Re-read the current overview. If this research:
- Clarifies how a major subsystem works: update "Current Understanding"
- Resolves an open question: remove it from "Open Questions" (note that it was answered in [[slug]])
- Raises new questions: add them to "Open Questions"

### 10. Append to `wiki/log.md`

```
## [<today>] research | <research question summary>
Filed as: [[<slug>]]
Key files examined: <comma-separated list of most important files>
Pages created: <list>
Pages updated: <list>
```

### 11. Report to user

- Research page: `wiki/pages/<slug>.md`
- Entity/concept pages created or updated: list
- Pages that received backlinks: list
- Open questions worth investigating next: list

## What makes this different from wiki-ingest

- **No single source document.** The codebase is the source — findings are spread across many files.
- **Interactive exploration.** The user steers the investigation. Multiple rounds of searching and reading before any writing happens.
- **File-level citations with versioning.** Claims are grounded in `path/to/file.ext:line@sha` references, not document slugs. The per-file git blob SHA lets readers (and future lint runs) detect when cited code has changed since the research was written.
- **The discussion is the product.** The wiki page captures conclusions, but the back-and-forth exploration is where understanding is built. Do not shortcut it.

## Common Mistakes

- **Writing before the research is done** — The user will tell you when they've heard enough. Until then, keep exploring and discussing.
- **Citing files without line numbers or SHAs** — `run.py` is not a citation. `gateway/run.py:7373@a1b2c3d` is. Without the SHA, there's no way to know if the cited code has changed.
- **Inventing information** — If you can't find it in the code, say so. "The code doesn't reveal why this choice was made" is a valid finding.
- **Ignoring the user's leads** — If the user says "I think it's in X", look there first, even if your instinct says otherwise. They may know something you don't.
- **Skipping the backlink audit** — Same as wiki-ingest. Cross-links compound the wiki's value.
