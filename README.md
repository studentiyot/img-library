# img-library

Reference image archive for use with Readwise Highlights, Notion, and PKM.

**Live Base URL:** `https://img.wholespace.info/`  
**Hosting:** GitHub Pages (`studentiyot/img-library`) via Cloudflare DNS (`DNS only`)  
**License:** CC0-1.0

## [ i ] Directory structure

Storage is intentionally decoupled from taxonomy so files never have to move and permanent URLs never break. Keep folders flat and chronological (1 level deep):

```text
img-library/
├── 2027/
│   └── felke-morris_fig-9-18.jpg
├── CNAME
├── LICENSE
├── README.md
└── index.csv

```

## [ ii ] File naming convention

Use **all lowercase**, **hyphens** (`-`) between words, and **underscores** (`_`) to separate facets:

```text
[source-or-domain]_[specific-subject].[ext]

```

**Examples:**

* `felke-morris_fig-9-18.jpg`
* `brook-empty-space_deadly-theatre-diagram.png`
* `whitework_drawn-thread-hemstitch-detail.webp`

## [ iii ] Usage & media guidelines

* **Live URL pattern:** `https://img.wholespace.info/YYYY/filename.ext`
* **Readwise Highlights:** Embed using standard Markdown: `![Alt text](https://img.wholespace.info/YYYY/filename.ext)`
* **Notion:** Paste the live URL via `/image` → **Embed link** (or `/video` for small clips).
* **Media scope:** Keep this repository focused on still images, scans, and diagrams (`.webp`, `.png`, `.jpg`, `.svg`). Avoid archiving large video files (`.mp4`), as Git tracks binary history permanently and GitHub Pages enforces a 1 GB soft repo limit.

## [ iv ] Metadata index (`index.csv`)

`index.csv` is a flat metadata table that maps each permanent URL to its source, broad domain, and subject descriptors. GitHub renders it as a searchable table in the browser, and as plain CSV it remains portable for future Notion imports, Python scripts, or SKOS/RDF mapping.

### Schema

| Column | Purpose & Starter Rule |
| --- | --- |
| `id` | Stable sequential ID (`img-0001`, `img-0002`). Decouples the record from its filename and provides a clean URI anchor for future SKOS/RDF work. |
| `filename` | Relative repo path (`2027/felke-morris_fig-9-18.jpg`). |
| `url` | Permanent live HTTPS link (`https://img.wholespace.info/...`). |
| `title` | Human-readable label or caption. |
| `domain` | Single broad top-level bucket (e.g., `web-dev`, `theatre`, `craft`, `cataloging`, `reading`, `pkm`). |
| `subject_terms` | Pipe-separated (`\|`) lowercase descriptors (e.g., `html-forms\|css-layout`). |
| `resource_type` | Controlled visual form: `diagram`, `screenshot`, `photograph`, `illustration`, `chart`, or `scan`. |
| `source` | Brief citation (author, title, figure/page). |
| `date_added` | ISO 8601 date (`YYYY-MM-DD`). |
| `notes` | Optional free-text context (where embedded, alt-text drafts, etc.). |

### Three low-friction rules for practicing taxonomy

1. **Keep `domain` strict, let `subject_terms` breathe:** Limit `domain` to 5–7 broad, mutually exclusive buckets. Use `subject_terms` for specific, cross-cutting concepts so you never agonize over where a multi-topic image belongs.
2. **Enforce lowercase + hyphens:** Writing `html-forms` instead of `HTML Forms` prevents accidental duplicates when sorting or filtering.
3. **Wait until ~25 rows to formalize:** Don't build a rigid hierarchy on day one. After 25–30 images, review `subject_terms` to let recurring terms reveal your preferred labels (`prefLabel`) and broader/narrower relationships.

---

_**Future taxonomy growth:** a companion <mark>`VOCABULARY.md`</mark> in the repo root (linked from `README.md`). As taxonomy/ontology starts formalizing approved `domain` buckets, `resource_type` values, and preferred `subject_terms`, <mark>`VOCABULARY.md`</mark> will be a lightweight authority list alongside the index._

---
