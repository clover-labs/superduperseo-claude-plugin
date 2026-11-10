---
description: "Make this codebase show the pages SuperDuperSEO writes, with their SEO tags, structured data and sitemap, through the @superduperseo/content SDK. Use when connecting a site or adding its blog, and after a deploy to check the live site."
argument-hint: "[site]"
---

Connect $ARGUMENTS to this codebase. If no site was given, `list_sites` and ask.

1. `get_site_setup` for the site: the starter for this framework, the routes, the key's variable and what is already done. Follow it; it is written for the stack it detects.
2. The site's server reads its pages with a site key. `create_site_key` makes one and shows it once: put it in the environment the server runs with (a local env file that git ignores, and the host's environment settings), never in committed code. If the user prefers to handle keys themselves, give them the variable name and let them add it.
3. Install `@superduperseo/content` and add the routes and sitemap the setup describes, in the way this codebase already does things.
4. Run it locally, check that a page renders on the server with its title, description and structured data, then commit on a branch as this repository usually does.
5. Once it is deployed, `check_site` fetches the live site like a search engine and lists anything to fix. Fix it and check again until it says verified.
