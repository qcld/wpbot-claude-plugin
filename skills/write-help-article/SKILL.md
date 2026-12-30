---
name: write-help-article
description: Write or update an article in the WPBot Help Center of a WordPress website. Use when someone wants a help article, how-to, FAQ page or documentation written or updated, wants to know which help articles are missing, or wants to turn support questions into articles.
---

# Write a help article

Write in the site's own style, in the right place, without a second article about the same thing.

## Before you start

Look for the `helpcenter_*` tools. Without them, say that this needs WPBot's Help Center switched on, and offer to write the text in the conversation.

## Steps

1. No subject yet? Read `helpcenter_list_gaps` and suggest the questions asked most.
2. Search with `helpcenter_search`. If an article covers the subject, read it with `helpcenter_get_article` and update that one.
3. Read `helpcenter_get_style_guide` and `helpcenter_get_structure`. Follow the guide where it differs from this page.
4. Collect the facts: `chatbot_search_knowledge`, related articles, the user. Ask for steps or settings you cannot check. Never invent a menu path or a button.
5. Show the draft with its title, category and address. Change what the user wants.
6. After their yes, save it with `helpcenter_upsert_article`. Use an existing category. The title is shown above the text, so do not repeat it as a heading.
7. Say what happened, from the tool's answer: saved as a draft, waiting for approval, or published. In a Help Center set to Autopilot, a saved article is public at once: say so before you save.

## Writing

- One task or question per article. The answer or result comes first.
- Steps are numbered, one action each. Names of buttons and menus exactly as on the screen.
- Short sentences. Say what to do when it does not work.
- Link to at most a few related articles that exist.
