---
description: "How to work with the SuperDuperSEO tools well: ask before spending, never ask for secrets, keep the user's own words theirs, and where to start. Use whenever you use a SuperDuperSEO tool."
user-invocable: false
---

SuperDuperSEO writes, hosts, publishes and measures SEO pages for the user's sites. Its tools come from the `superduperseo` MCP server in this plugin; the first time, the user signs in through `/mcp`.

- **Where to start:** `get_setup` for what a site still needs, `get_inbox` for what waits for the user, `get_results` for how it is doing.
- **Money:** pages are prepaid from the account's balance. Tools that spend show the price first and need confirm; ask the user before confirming. Only the user adds balance, in the app.
- **Secrets:** never ask for passwords, card details or API keys in chat (Search Console, Bing). Those connections are made by the user in the app. A site key from `create_site_key` goes into the server's environment, never into code.
- **The user's words:** a page the user or their agent wrote or edited is theirs. Suggest changes and apply them only when asked.
- **Never invent:** no made-up experience, numbers, quotes or reviews in pages, replies or posts.
- **A tool you don't see:** if the user's tool list is older than this server's, `call_tool` runs any tool by name.
- **Plain words:** tell the user what changed and what it cost, in a sentence or two.
