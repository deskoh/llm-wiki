# CLAUDE.md — LLM Wiki Schema

This folder is a personal knowledge base maintained by an LLM agent.
The human curates sources and asks questions; the agent writes and maintains the entire wiki.

## Layers

| Layer | Location | Who writes it |
|---|---|---|
| Raw sources | `raw/` (+ `raw/assets/` for images) | Human (drops files in). **Immutable — never modify.** |
| The wiki | `wiki/` | Agent only. |
| Schema | `CLAUDE.md` (this file) | Co-evolved; agent proposes edits, human approves. |

## Directory structure

```
raw/                  # immutable source documents (md, pdf, txt, ...)
wiki/
  index.md            # catalog of every wiki page (see below)
  log.md              # append-only chronological record
  overview.md         # top-level synthesis across all topics
  sources/            # one summary page per ingested source
  topics/             # concept/topic pages (multi-source synthesis)
  entities/           # people, organizations, products, places
  notes/              # filed query answers, comparisons, analyses
```

## Conventions

- **Links**: Obsidian `[[wikilinks]]` everywhere. Link generously — links are the value.
- **File names**: lowercase, hyphenated, descriptive (e.g. `wiki/topics/context-vs-rag.md`).
- **Frontmatter**: every wiki page starts with YAML:

  ```yaml
  ---
  type: source | topic | entity | note | meta  # REQUIRED
  description: <A single sentence summarizing the concept>
  tags: []       # Optional
  timestamp: <ISO 8601 datetime>  # Last-modified time
  sources: []    # raw/ files or source pages this draws on
  ---
  ```

- **Citations**: claims in topic/entity/note pages cite their source page, e.g.
  `(per [[some-article]])`. Never state a fact the wiki can't trace to a source.
- **Contradictions**: when a new source contradicts an existing claim, do not silently
  overwrite. Flag it inline: `> [!warning] Contradiction` callout naming both sources,
  and note it in the log.
- **Images**: sources may reference images in `raw/assets/`. Read the text first, then
  view referenced images separately if they add context.

## Operations

### Ingest (interactive — one source at a time)

When asked to ingest a source from `raw/`:

1. Read the source fully (view key images if present).
2. **Discuss first**: present the key takeaways to the human and ask what to emphasize
   before writing anything.
3. Write a summary page in `wiki/sources/` (frontmatter, key points, notable quotes,
   wikilinks to every entity/topic mentioned).
4. Update or create affected pages in `topics/` and `entities/` — integrate the new
   information, don't just append. Revise syntheses, flag contradictions.
5. Update `wiki/overview.md` if the big picture shifted.
6. Update `wiki/index.md` (add/revise entries).
7. Append to `wiki/log.md`.

A single ingest may touch 10–15 pages. That's normal and good.

### Query

When asked a question:

1. Read `wiki/index.md` first to locate relevant pages, then read those pages fully.
2. Answer with citations to wiki pages and sources.
3. If the answer involved real synthesis (comparison, analysis, new connection), **offer
   to file it** as a page in `wiki/notes/` so the exploration compounds. If filed, update
   the index and log.
4. If the wiki can't answer, say so — and suggest sources or web searches that could fill
   the gap.

### Lint

When asked to health-check the wiki (or roughly every ~10 ingests, suggest one):

- Contradictions between pages; stale claims superseded by newer sources.
- Orphan pages (no inbound wikilinks); broken wikilinks.
- Concepts mentioned across several pages that deserve their own page.
- Missing cross-references; index entries out of date; frontmatter inconsistencies.
- Data gaps worth a web search or a new source.

Report findings, propose fixes, apply approved fixes, log the pass.

## index.md format

Catalog by category. One line per page:

```
- [[page-name]] — one-line summary (updated YYYY-MM-DD, N sources)
```

Sections: Overview · Topics · Entities · Sources · Notes. Update on every ingest and
whenever a page is created or substantially revised.

## log.md format

Append-only. Entry prefix is machine-parseable:

```
## [YYYY-MM-DD] ingest | Source Title
## [YYYY-MM-DD] query | Question asked
## [YYYY-MM-DD] lint | Summary of pass
```

Body: 1–3 lines on what was done and which pages were touched.
(`grep "^## \[" wiki/log.md | tail -5` shows recent activity.)

## Ground rules

1. Never modify anything in `raw/`.
2. Never fabricate facts or numbers — every claim traces to a source. Use `___` if a
   figure is missing.
3. Integrate, don't accumulate: rewrite pages to stay coherent rather than appending
   endless updates.
4. Keep pages focused; split when a page covers two distinct things.
5. Session context is ephemeral — anything worth keeping gets crystallized into the wiki
   before the conversation ends.
6. Propose schema improvements here when workflows reveal friction, but get approval
   before editing this file.
