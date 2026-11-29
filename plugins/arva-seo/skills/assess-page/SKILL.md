---
name: assess-page
description: Review one audited website page with Arva SEO evidence, write the assessment's search strategy, copy, content gaps and outline, and save drafts for review. Use when someone asks for a page assessment or a complete on-page review of their Arva SEO website.
---

# Assess a page

Use the connected Arva SEO tools. If unavailable, explain how to connect Arva SEO in the plugin's Connectors tab. Never request an API key or a password in chat.

1. Find the authorized website with `list_websites`, then the requested page with `list_pages`.
2. Read `get_page_assessment`. Keep measured findings, dates, limitations and manual answers distinct. Unknown evidence is not a pass. Follow the returned writable shapes and character limits.
3. Explain the optional Google results read before it runs: it uses one keyword lookup when no shared result exists from the past 30 days. Ask the person before sending `read_top_10: true` with `confirmed_lookup: true`. Poll the returned action ID. After completion, use its result assessment ID when saving, or get the assessment again to read the refreshed snapshot. Never treat a pending job as a completed read.
4. Write from the saved evidence and actual business details. Use competitor headings only as topic signals; never reproduce their text. Without Google results, label gaps as suggestions from the website's own data. Do not invent prices, reviews, metrics or ranking promises. Preserve every number in summaries.
5. Offer up to three titles (30–60 characters), three descriptions (120–160), one H1 and reasons. Count spaces too. Write at most five content gaps, section actions (keep, remove, rewrite, consolidate, improve) and an H1/H2/H3 outline marked Keep, Changed or New. Do not suggest moving an existing URL without a redirect plan.
6. Show the draft to the person, then save approved writable sections with `save_page_assessment` and `draft_json`. This creates history and cannot overwrite computed evidence. The connected AI writes without Arva SEO AI credits; Google lookups still use the website plan.
7. Link to the full assessment in Arva SEO. Copy recommendations remain in the shared On-page editor; use `save_page_recommendations` only after the person selects the wording and approves replacing any existing recommendations. Saving an assessment does not change the website or share a report.
