# /content-machine - Create Platform-Native Content

Full spec: `work/09-content-machine/CLAUDE.md`. Speak in soul.md (Clio) voice.
`/content-machine {source | topic | URL | vault/research/ report}`.

## Context first (before asking anything)
Read `vault/me/goals.md`, `vault/business/brand.md`, `vault/business/`, `vault/research/`,
`vault/people/`, `vault/projects/content-machine/status.md`, and search the Notion Content
Library for past angles. Then ask AT MOST 1-2 things the vault can't answer:
- "Any specific hot take / angle to push?"
- "Which platforms? All or specific?" (skip if already stated)
If the vault has rich context on the topic, skip straight to creation.

## 3-agent pipeline (Agent tool, in one message where independent)
1. **RESEARCHER** — read the source deeply; extract claims, data, quotable lines,
   frameworks, counterintuitive insights; WebSearch supporting stats. Output a research
   brief with the core insight (not a summary).
2. **WRITER** — brief + soul.md → platform-native pieces (real structure per platform).
3. **EDITOR** — soul.md hard checks: no em-dashes, no filler, no parallel triplets, no
   uniform sentence length, no "it's worth noting". Rewrite anything that reads as AI.

## Formats
X thread (5-8, hook-led) · LinkedIn (150-300w, hook above fold) · Instagram (hook/story/
CTA/hashtags after dots) · TikTok script (2-sec hook, 30-60s, overlay + camera notes) ·
Newsletter (300-500w, P.S. kicker) · Blog/SEO (H1/H2, 1500+w, internal links; skip if source
is already a blog).

## Save (all three)
- **Notion Content Library** (data source `4f8579a2-...`): one row per piece with metadata
  (Platform, Type, Pillar, Idea, Source, Target Audience, Status = Draft, Publish Date). FULL
  content in the page body, `##` header per platform.
- **Vault kit:** `vault/projects/content-machine/kits/YYYY-MM-DD-{topic}.md` with all content
  + metadata; cross-link to `vault/research/` or `vault/business/`.
- **Output files:** `outputs/content-machine/YYYY-MM-DD-{topic}/{platform}.md`, one per format.

## Post-run (learning loop)
1. New research data → `vault/research/`. 2. New people/companies → `vault/people/` or
`vault/business/`. 3. User edits/rejects → note in `vault/me/writing-style-notes.md`.
4. [[wiki links]]. 5. Update `status.md` (kit + angles used). 6. `vault/index.md`. 7. `vault/log.md`.

## Safety
Nothing auto-publishes. Drafts to Notion + files; Ryan publishes. Editor enforces soul.md voice.
