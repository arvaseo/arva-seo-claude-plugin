---
name: speed-up-my-code
description: Speed up a website built with code or an AI tool (Claude, Cursor, Lovable, Bolt, v0, Replit, a developer) using Arva SEO's code fixes from its PageSpeed tests, changing the code in the project that is open, then marking the fixes done and testing again. Use when someone asks to make their coded or AI-built website faster, fix PageSpeed or Core Web Vitals in their code, or apply Arva SEO's code fixes.
---

# Speed up a website built with code

Arva SEO turns each PageSpeed test of a page into code fixes: the main image that should load first, chat widgets and trackers that can wait for the first tap, scripts and styles that hold up the page, videos that can show a picture until clicked, image sizes, fonts, caching lines for the host, and more. Each fix says why it matters and what to do; where Arva SEO found the tag in the page's HTML it gives the code now and after (certainty exact), otherwise advice (certainty general). Arva SEO never changes the code itself: you change it here, the person deploys, and a new test shows what worked.

## Before you start

The Arva SEO tools come from the Arva SEO connector. If they aren't available, tell the person to open this plugin's Connectors tab (or Settings → Connectors in Claude), choose Connect next to Arva SEO, sign in and approve.

Work in the website's own project folder. If no project is open, ask the person to open it (or to share the files you should change) before you begin.

## Steps

1. **Pick the website** with `list_websites`, then `get_speed_code_fixes` for the page (the most recently tested page by default, on a phone).
   - `available: false` means the website is on WordPress or a website builder, or code fixes aren't switched on yet: for WordPress use the speed-up-wordpress skill; otherwise explain the findings from `get_pagespeed_results` with their platform steps.
   - No `test` yet: offer `run_pagespeed_test`, which uses one PageSpeed test from the plan per page and device (say so first), then read the fixes once it has finished.
2. **Agree what to change.** List the open fixes (status todo or still_there), biggest saving first, in plain words. Say which are exact and which are advice. Let the person choose; skip none silently.
3. **Change the code.** For each chosen fix:
   - Find where the tag or setting comes from. The fixes name files by their address on the live site (for example `/assets/index-a1b2.js` or `/images/hero.jpg`): search the project for the component, layout, `index.html` or settings file that produces them. Built files under `dist/` or `.next/` are outputs: change the source instead.
   - Make the smallest change that does what the fix says, in the project's own style (for Next.js, the `<Image priority>` or `<Script strategy="lazyOnload">` way; for a host, the settings file the fix names).
   - Keep the page looking and working the same. For "Let chat widgets and trackers wait", keep any inline setup (such as `window.intercomSettings`) where it is.
   - For "Send the page ready-made" (pre-rendering), explain the change and its size before starting: it can touch the build setup.
4. **Show what changed**: the files and a short diff summary. Run the project's build or tests if it has them, and say if they pass.
5. **Ask the person to deploy.** Never say the site is live or faster until they confirm it is deployed.
6. **Mark the fixes done** with `update_speed_code_fix` (`status: done`, with a one-sentence note of what changed), then offer `run_pagespeed_test` on the same page and device. When it has finished, `get_speed_code_fixes` shows each fix as fixed or still_there; `get_pagespeed_results` explains how the score moved.

## Rules

- Change only what the fixes call for; ask before larger changes such as pre-rendering or replacing a library.
- Scores move a few points between tests: judge a fix by whether its finding went away, and say "about the same" for a change of 1–2 points.
- Never claim a gain before the new test shows it, and never promise rankings.
- Ask before anything that uses the plan's allowance (PageSpeed tests).
- `update_speed_code_fix` with `status: skipped` records a fix the person doesn't want; `todo` puts it back.
