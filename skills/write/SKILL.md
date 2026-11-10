---
description: "Write one page for a SuperDuperSEO site, either by SuperDuperSEO (researched, in the site's voice, price shown first) or with the user, then check it and publish it when they say so. Use when the user wants a specific page or post."
argument-hint: "[topic] [site]"
---

Write a page about $ARGUMENTS. If the site isn't clear, `list_sites` and ask.

Ask the user which way:
- **SuperDuperSEO writes it:** `create_draft` with only the keyword. The first call shows the price; write it only after the user confirms. It reads what ranks for the topic first, and uses the site's voice, notes and links.
- **Written together:** draft it with the user, then `create_draft` with the title and content (free). Use only facts the user gave or a source you can link; never invent experience, numbers or quotes.

Then:
1. `fix_post` without confirming shows what the SEO checks would change and what stays the user's to write. Apply the fixes the user accepts.
2. Show the user the page with `get_post`. Publish with `publish_post`, or `schedule_post` for later, only when they say so.
