---
name: plan-social-posts
description: Plan a website's social media posts in the Arva SEO Social calendar (LinkedIn, Facebook, X, Instagram, Google Business Profile), from its published pages, content ideas and keywords that moved up, and ask for approval before they go out. Use when someone asks to plan, draft or schedule social posts, or what to post this week.
---

# Plan social media posts with Arva SEO

The Social tab in Content is a calendar of planned posts with ideas for what to post. Arva SEO never posts to a social network: the person copies each post and posts it themselves, then marks it as posted.

## Before you start

The Arva SEO tools come from the Arva SEO connector. If they aren't available, tell the person to open this plugin's Connectors tab (or Settings → Connectors in Claude), choose Connect next to Arva SEO, sign in and approve access. If the tools answer that the social planner is not switched on, say so and stop.

## Steps

1. **Find the website** with `list_websites`, then read the calendar with `get_social_plan`: the planned posts (status idea, draft, ready, posted or skipped) and `suggested_posts`, each with the reason it is suggested (a published page not shared yet, a tracked keyword that moved up, or a content idea). It uses no AI credits.
2. **Choose a few** suggested posts with the person, three to five for the week, across the channels they actually use.
3. **Write each post** from its reason and its link only. Use only what the page or the data says: never invent offers, prices, dates, results or quotes. Fit the channel: X under 280 characters; Instagram with a first line that stops the scroll, a short call to action and 5 to 10 hashtags, no link (say "link in bio"), and a `picture_idea` (what to photograph or show, and a size); LinkedIn and Facebook with the page link; Google Business Profile as plain text with no hashtags or links.
4. **Save them** with `save_social_post`: the channel, `text`, `link`, `picture_idea`, `scheduled_for` and a status of `draft` (or `ready` once the person has read it). An Instagram post cannot be `ready` without a picture, so the person attaches one in the app or says they will add it themselves.
5. **Approval.** If someone else approves this website's posts, `request_social_approval` sends a post to their portal and emails them, so ask the person first. `get_social_plan` then shows their answer and comment; approving makes the post ready, and asking for changes returns it to draft. `withdraw: true` takes it back.
6. **After they post**, `save_social_post` with `status: posted` (and `posted_url`) records it.

## Rules

- Never say a post was published: Arva SEO and this skill only plan and copy.
- Ask before sending anything to someone else.
- Keep it plain and specific to the business; no stock phrases.
