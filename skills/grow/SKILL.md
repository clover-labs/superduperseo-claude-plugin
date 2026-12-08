---
description: "Where to post about the user's SuperDuperSEO site: Reddit and Hacker News threads where someone asks for a recommendation of what it offers or what people are building, directories to list it in, and posts drafted for subreddits, each with the text written. Use when the user wants more people to find the site, wants links, or asks where to post about it."
argument-hint: "[site]"
---

Help the user get $ARGUMENTS in front of people, in the places that welcome it. If no site was given, `list_sites` and ask.

1. `get_grow` says what's there: threads waiting for a reply, directories, the subreddit launch kit.
2. `get_threads` lists the threads best first, each with a reply drafted as the user's own and the subreddit's rules. Show the user the best few: the thread, why it fits, and the draft. `find_threads` searches again when the list is empty.
3. For each one the user wants to answer: edit the draft so it fits the thread (never the same text in two places), and keep the line that says the site is theirs.
   - If you can use the user's own logged-in Reddit or Hacker News in their browser, post it only after they say yes to that reply. Never create an account, never use another one, and never post more than a few a day.
   - Otherwise give them the text and the link, and they post it.
   - Then `update_thread` with state posted and the reply's address. It shows in Activity.
4. Directories: `get_directories`, then `draft_directory_listing` for the ones the user picks. Fill in the directory's own form the same way, with their yes, then `update_directory` with state submitted.
5. Subreddit posts: `get_launch_kit` has a post drafted for each subreddit that fits (`draft_launch_kit` writes one, once a month). Post with the same care, at the hour it suggests.

Anything the user doesn't want: `update_thread` with state dismissed.
