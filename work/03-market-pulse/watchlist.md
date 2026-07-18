# Market Pulse — Watchlist

Who Market Pulse scans daily. Edit this file to add or drop targets. Two tiers.

Set 2026-07-18. Owner: Ryan Ahmed.

---

## Tier 1 — Competitors (education)

Scraped for pricing, product, and careers changes. Findings tagged as competitive moves
and mirrored to `vault/business/competitors/{slug}.md`.

### DeepLearning.AI
- slug: `deeplearning-ai`
- home: https://www.deeplearning.ai/
- product/courses: https://www.deeplearning.ai/courses/
- news (The Batch): https://www.deeplearning.ai/the-batch/
- careers: https://www.deeplearning.ai/careers/
- why: largest player in AI education. Direct benchmark for content and positioning.

### Coursera
- slug: `coursera`
- home: https://www.coursera.org/
- pricing (Coursera Plus): https://www.coursera.org/courseraplus
- product (Professional Certificates): https://www.coursera.org/professional-certificates
- careers: https://careers.coursera.com/
- blog/news: https://blog.coursera.org/
- why: distribution channel and competitor. Pricing and promo shifts affect enrollment.
- see also: [[business/udemy]] for Ryan's own platform presence context.

### Udemy
- slug: `udemy`
- home: https://www.udemy.com/
- pricing (Personal Plan): https://www.udemy.com/personal-plan/
- product (Udemy Business): https://business.udemy.com/
- careers: https://about.udemy.com/careers/
- newsroom: https://about.udemy.com/newsroom/
- why: Ryan's volume platform (97K learners). Track its pricing, subscription push, and
  AI-course positioning. Competitive lens; his own presence lives at [[business/udemy]].

---

## Tier 2 — Curriculum signals (frontier AI labs)

NOT competitors. Scanned for releases, pricing, and product changes that reshape what
Ryan teaches. Findings tagged **curriculum signal** and written to
`vault/business/market/trends.md`, never to competitor pages.

### Anthropic
- slug: `anthropic`
- news: https://www.anthropic.com/news
- pricing: https://www.anthropic.com/pricing
- why: agentic AI direction. New model / API features drive course updates.

### OpenAI
- slug: `openai`
- news: https://openai.com/news/
- pricing: https://openai.com/api/pricing/
- why: sets student expectations. Launches change what "build a real AI system" means.

### Google DeepMind
- slug: `google-deepmind`
- blog: https://deepmind.google/discover/blog/
- why: research-to-product signals, Gemini releases relevant to applied AI curriculum.

---

## Scan rules
- Tier 1: diff pricing against `vault/projects/market-pulse/pricing-history/`. Any change
  is at least FYI; a cut or new plan touching Ryan's segment is Action Needed.
- Tier 2: only surface releases material to applied/agentic AI teaching. Routine blog
  posts stay out of the brief.
- Any named executive (hire, departure, quote) → `vault/people/{name}.md`.
- If a site blocks scraping, fall back to WebSearch for the same signal and note the gap.
