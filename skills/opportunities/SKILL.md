---
description: "What to improve on a SuperDuperSEO site from what people already search in Google (rising searches, better titles, sections to add, pages that split a search, new pages) and links to the site. Use when the user wants more clicks from Google or asks what to improve."
argument-hint: "[site]"
---

Find the best next changes for $ARGUMENTS from Search Console. If no site was given, `list_sites` and ask.

1. `get_opportunities` lists them best first, each with the clicks a month it should bring. Rising searches (people search them more now) are worth doing first.
2. Walk the user through the top few in plain words: the search, where the site shows for it, and what the change is.
3. For the ones the user wants, `apply_opportunity` with the item's id. The first call shows exactly what would change; apply it only after the user says yes, and on a page they wrote themselves be extra careful to keep their words.
4. Each change is measured at 28 days; `get_activity` shows how it went, with Undo.

`get_links` shows who links to the site, when the user has connected Bing Webmaster Tools in the app.
