# asi.contact — Design Spec

**Domain:** asi.contact (+ asi.forsale as future redirect/secondary)
**Stack:** Astro 5 + Tailwind 4 → Cloudflare Pages via GitHub (`sunnyp81/asi-contact`)
**Theme:** Dark (futuristic ASI brand)

## What It Is

A hybrid directory + content site covering Artificial Superintelligence. Two programmatic content types (companies and concepts) plus editorial pillar guides and auto-generated comparison pages. Targets broad audience — from general public searching "what is ASI" to researchers and investors tracking the space.

Monetisation deferred until traffic dictates the model (ads, sponsored listings, affiliate, or hybrid).

## URL Structure

| Route | Source | Count (Phase 1 → Final) |
|-------|--------|------------------------|
| `/` | Homepage template | 1 |
| `/companies/` | Index template | 1 |
| `/companies/[slug]/` | Programmatic from `companies.json` | 50 → 100 |
| `/concepts/` | Index template | 1 |
| `/concepts/[slug]/` | Programmatic from `concepts.json` | 80 → 150 |
| `/compare/[a]-vs-[b]/` | Auto-generated from `related_concepts` pairs | 30 → 60 |
| `/guide/[slug]/` | Markdown in `src/content/pillars/` | 5 |
| `/categories/[slug]/` | Programmatic from `categories.json` | 8 → 12 |
| `sitemap-index.xml` | Auto-generated | 1 |
| `robots.txt` | Static | 1 |
| `llms.txt` | Static | 1 |

**Total pages at launch (Phase 1):** ~140
**Total pages final (Phase 3):** ~250+

## Data Layer

All data lives in `src/data/`. No database, no CMS, no API. Edit JSON to add/update.

### companies.json

```json
{
  "slug": "anthropic",
  "name": "Anthropic",
  "url": "https://anthropic.com",
  "founded": 2021,
  "hq": "San Francisco, USA",
  "funding": "$7.6B+",
  "team_size": "~1,000",
  "focus": "AI Safety",
  "asi_approach": "Constitutional AI — training models via principles rather than purely human feedback",
  "categories": ["safety", "research"],
  "related_concepts": ["constitutional-ai", "ai-alignment", "scalable-oversight", "rlhf"],
  "related_companies": ["openai", "deepmind", "conjecture"],
  "description": "Anthropic is an AI safety company founded by former OpenAI researchers Dario and Daniela Amodei. [200-400 words unique per company]",
  "faq": [
    { "q": "What is Anthropic's approach to ASI?", "a": "..." },
    { "q": "Who founded Anthropic?", "a": "..." }
  ]
}
```

### concepts.json

```json
{
  "slug": "intelligence-explosion",
  "term": "Intelligence Explosion",
  "definition": "A theoretical scenario where an AI system recursively improves its own intelligence...",
  "long_description": "[300-600 words unique per concept]",
  "category": "safety",
  "difficulty": "advanced",
  "related_concepts": ["recursive-self-improvement", "takeoff-speed", "singularity"],
  "key_researchers": ["I.J. Good", "Ray Kurzweil", "Eliezer Yudkowsky"],
  "key_companies": ["openai", "deepmind", "miri"],
  "faq": [
    { "q": "What is an intelligence explosion?", "a": "..." },
    { "q": "Who first proposed the intelligence explosion?", "a": "..." }
  ]
}
```

### categories.json

```json
{
  "slug": "safety",
  "name": "AI Safety & Alignment",
  "description": "Research and organisations focused on ensuring ASI remains beneficial and controllable.",
  "icon": "shield"
}
```

### Comparison Generation

Comparisons auto-generate from `related_concepts` links. For each concept, pair it with each entry in its `related_concepts` array. Deduplicate by sorting slugs alphabetically (so `asi-vs-agi` and `agi-vs-asi` both resolve to `/compare/agi-vs-asi/`). Each comparison page gets:
- Side-by-side table (definition, timeline, risk, companies)
- Auto-generated intro paragraph
- Unique comparison prose (seeded per pair)

### Pillar Guides (Markdown)

5 editorial pages in `src/content/pillars/`:

1. `what-is-asi.md` — "What Is Artificial Superintelligence?"
2. `asi-vs-agi-vs-ani.md` — "ASI vs AGI vs ANI: The Three Levels of AI"
3. `asi-safety-alignment.md` — "ASI Safety & Alignment: The Existential Challenge"
4. `asi-timeline.md` — "When Will ASI Arrive? Predictions & Timelines"
5. `companies-building-asi.md` — "Who Is Building ASI? The Key Players"

Each ~1,500 words. Auto-links to relevant `/companies/` and `/concepts/` pages via a custom Astro component that matches entity names in text.

## Page Templates

### Homepage (`/`)
- Nav: asi.contact | Companies | Concepts | Guides | Compare
- Hero: title + tagline + search bar (client-side filter, no backend)
- Two-column grid: Featured Companies (5) + Key Concepts (5)
- Guides row: 5 pillar cards
- Schema: WebSite + SearchAction

### Company Profile (`/companies/[slug]/`)
- Breadcrumb: Home → Companies → [Name]
- Header: name + metadata grid (founded, HQ, focus, funding, team size, ASI approach)
- Body: unique description (200-400 words)
- Sidebar links: Related Concepts + Similar Companies
- FAQ section (2-3 per company)
- Schema: Organization + BreadcrumbList + FAQPage

### Concept Page (`/concepts/[slug]/`)
- Breadcrumb: Home → Concepts → [Term]
- Header: term + difficulty badge + category badge
- Definition callout (highlighted box)
- Body: long description (300-600 words)
- Three-column links: Related Concepts + Key Researchers + Companies Working On This
- Compare bar: links to relevant comparison pages
- FAQ section (2-3 per concept)
- Schema: Article + BreadcrumbList + FAQPage

### Comparison Page (`/compare/[a]-vs-[b]/`)
- Breadcrumb: Home → Compare → [A] vs [B]
- H1: "[A] vs [B]: What's the Difference?"
- Comparison table (definition, timeline, risk, companies)
- Unique comparison prose
- Links back to both concept pages
- Schema: Article + BreadcrumbList + FAQPage

### Index Pages (`/companies/`, `/concepts/`, `/categories/[slug]/`)
- Filterable grid/list with category filters
- Client-side filtering (no backend)
- Schema: CollectionPage + BreadcrumbList

## Design System

- **Theme:** Dark background (#0a0a0a), accent blue (#4a4aff), muted text (#888)
- **Typography:** System font stack (no web fonts — fastest CWV)
- **Layout:** Max-width 1200px, responsive grid
- **Components:** Nav, Hero, Card, CompanyCard, ConceptCard, ComparisonTable, FAQ, Breadcrumb, CategoryBadge, DifficultyBadge, SearchBar, RelatedLinks
- **OG Images:** Satori-generated per page (company name/concept term on dark background with ASI branding)
- **No custom illustrations.** Clean typography + data-driven layout.

## Schema Strategy

| Page Type | Schema Types |
|-----------|-------------|
| Homepage | WebSite + SearchAction |
| Company | Organization + BreadcrumbList + FAQPage |
| Concept | Article + BreadcrumbList + FAQPage |
| Comparison | Article + BreadcrumbList + FAQPage |
| Guide | Article + BreadcrumbList + FAQPage |
| Category | CollectionPage + BreadcrumbList |

All schema is JSON-LD inline per page (not injected globally).

## Hub & Spoke Topology

The site uses a strict hub-and-spoke model for topical authority. Each pillar guide is a **hub** that owns a cluster of **spoke** pages (companies, concepts, comparisons).

### Hub → Spoke Assignment

Every company and concept belongs to exactly one primary pillar hub (via its `category` or a new `hub` field). The 5 hubs and their clusters:

| Hub (Pillar Guide) | Spoke Categories | Est. Spokes |
|---|---|---|
| What Is ASI? | core-definitions | ~25 concepts + 10 companies |
| ASI vs AGI vs ANI | ai-levels, benchmarks | ~20 concepts + 10 companies |
| ASI Safety & Alignment | safety, alignment, governance | ~25 concepts + 15 companies |
| When Will ASI Arrive? | timelines, predictions, milestones | ~15 concepts + 10 companies |
| Who Is Building ASI? | labs, hardware, infrastructure | ~15 concepts + 25 companies |

### Linking Rules (Enforced by Hermes)

1. **Every spoke links UP to its hub.** Every company/concept page has a "Part of: [Hub Title]" link near the top, pointing to its parent pillar guide.
2. **Every hub links DOWN to all its spokes.** Each pillar guide contains a structured section listing all companies + concepts in its cluster, with links.
3. **Spokes cross-link laterally** within the same hub (related concepts, similar companies) and may link to spokes in other hubs via `related_concepts`/`related_companies`.
4. **Comparison pages link UP to both parent hubs** (if the two concepts belong to different hubs, both get a backlink).
5. **Homepage links to all 5 hubs** prominently, plus featured spokes from each cluster.
6. **Category pages are secondary indexes**, not hubs. They link to the relevant hub + their member spokes.

### Data Change

Add `hub` field to both `companies.json` and `concepts.json`:

```json
"hub": "asi-safety-alignment"
```

This maps to the pillar guide slug. The auto-linking component uses this to generate the "Part of" breadcrumb and to build the hub's spoke listing.

### Hermes Hub-Spoke Validation

The auditor checks:
- Every company and concept has a non-empty `hub` field
- Every `hub` value maps to an existing pillar guide slug
- Every pillar guide's spoke listing matches the data (no orphaned spokes, no missing links)
- Every spoke page contains a link to its hub
- Hub pages contain links to all their spokes

## Phase Plan

### Phase 1 — Foundation (~140 pages)
- Project scaffold (Astro 5 + Tailwind 4)
- All templates (homepage, company, concept, index, category)
- Seed data: 50 companies + 80 concepts + 8 categories
- Sitemap, robots.txt, llms.txt
- OG image generation (Satori)
- JSON-LD schema on every page
- Push to GitHub (`sunnyp81/asi-contact`)

### Phase 2 — Comparisons + Pillars (~45 pages)
- Comparison template + auto-generation from related_concepts pairs (~30 pages)
- 5 pillar guides (~1,500 words each)
- Auto-linking component (entity names in pillar text → directory pages)
- Internal linking audit pass

### Phase 3 — Scale + Submit (~250+ total)
- Expand to 100 companies + 150 concepts
- Add category pages
- CF Pages connect + custom domain `asi.contact`
- GSC + Bing verify + submit sitemap-index.xml
- IndexNow ping

### Phase 4 — Monetise
- AdSense application (once traffic warrants)
- Sponsored listing CSS slots on company profiles (no backend — manual placement)
- Affiliate links where applicable (AI tools, courses, books)

## Hermes Guardrail Agent

**Cron:** `asi-contact-auditor` on VPS (`hermes.aifor.tech`)
**Schedule:** Daily 09:00
**Script:** `/root/.hermes/scripts/asi-contact-auditor.mjs`

### What It Does
1. `git pull` latest from `sunnyp81/asi-contact`
2. Parse and validate all JSON data files:
   - No empty `description` or `long_description` fields
   - No duplicate slugs
   - All `related_concepts` and `related_companies` references resolve to existing slugs
   - All `categories` references resolve to existing category slugs
   - FAQ arrays have at least 2 entries per entity
3. Count pages by type and compare against phase targets
4. Scan for unexpected route patterns (files outside the defined template structure)
5. Verify schema markup exists in every built page
6. Report to Telegram (`@HeyyyHermesbot`):
   - Progress vs phase targets (e.g., "Companies: 50/50, Concepts: 72/80")
   - Data validation issues
   - Scope creep alerts (unexpected page types, >20% over phase target)

### Scope Creep Rules
- Alert if any new `src/pages/` routes appear that aren't in this spec
- Alert if any page type count exceeds its phase target by >20%
- Alert if new data files appear in `src/data/` that aren't defined here
- Alert if `package.json` adds dependencies not in the approved list (astro, tailwindcss, @astrojs/sitemap, satori, sharp)

## Files Not Committed
- `.env` (if any API keys added later)
- `node_modules/`
- `dist/`
- `.superpowers/`

## Success Criteria
- All pages render with valid HTML + schema
- Every company/concept has unique prose (no duplicate descriptions)
- Internal link mesh: every page links to at least 3 other pages
- Lighthouse performance >90 on all page types
- Sitemap includes all pages
- Hermes auditor passes with 0 issues before each phase ships
