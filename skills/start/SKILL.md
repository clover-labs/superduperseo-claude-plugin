---
description: "Set up SuperDuperSEO for a website, from adding it to its first page going live (pace, author, topics, connecting this codebase, balance). Use when the user wants SEO pages, a blog that writes itself, or to start with SuperDuperSEO."
argument-hint: "[site, e.g. example.com]"
---

Set up SuperDuperSEO for $ARGUMENTS. If no site was given, ask which one, suggesting the site this codebase serves.

1. `get_setup` lists the account's sites and what each still needs. If the site isn't there, `create_site` adds it: research starts in the background, and nothing is written or charged yet.
2. Go through what's missing one question at a time, and change only what the user agrees to:
   - **Pace:** how many pages a day or a week. `set_pace` shows what it costs before anything changes; apply it only after the user says yes.
   - **Author:** who signs the pages, usually the user. `set_author`.
   - **Topics:** `suggest_topics`, then `add_topics` with the ones the user picks.
   - **Connection:** the site has to show the pages. Run `/superduperseo:connect` in this codebase.
   - **Balance:** pages are prepaid, and only the user adds balance, in the app. `get_balance` says how much is there and how long it lasts. Never ask for payment details.
3. End with `get_setup` again and say plainly what is done and what is left. Writing starts once the first page shows on the site and the account has balance.

Ask before anything that spends money or changes the live site. Never ask for passwords, keys or card details in chat.
