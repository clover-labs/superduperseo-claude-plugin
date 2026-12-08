# SuperDuperSEO for Claude Code

SEO pages for your site, run from your coding agent. [SuperDuperSEO](https://superduperseo.com) researches what people search, writes pages in your site's voice, hosts them, publishes them on your own domain and measures what Google does with them. This plugin connects Claude Code to it and adds a few commands for the everyday work.

## Install

In Claude Code:

```
/plugin marketplace add clover-labs/superduperseo-claude-plugin
/plugin install superduperseo@superduperseo
```

Then run `/mcp`, choose `plugin:superduperseo:superduperseo` and sign in with your SuperDuperSEO account (or create one at [superduperseo.com](https://superduperseo.com)).

If you added the server before with `claude mcp add superduperseo ...`, remove that one (`claude mcp remove superduperseo`) so the tools aren't there twice.

## Commands

| Command | What it does |
| --- | --- |
| `/superduperseo:start example.com` | Adds the site and goes through what it needs before the first page: pages a day, author, topics, connection, balance |
| `/superduperseo:connect` | Makes this codebase show the pages, with their SEO tags, structured data and sitemap ([`@superduperseo/content`](https://www.npmjs.com/package/@superduperseo/content)), then checks the live site |
| `/superduperseo:today` | What moved in Google, what was written and published, and what needs you |
| `/superduperseo:write "topic"` | One page: written by SuperDuperSEO (price shown first) or by you and Claude, checked, published when you say |
| `/superduperseo:opportunities` | The best changes from what people already search: rising searches, better titles, sections, new pages |
| `/superduperseo:grow` | Where to post about the site: Reddit and Hacker News threads asking for what it offers or what people build, directories, subreddit posts, each drafted for your own accounts |

You can also just ask ("how is my blog doing?", "write a page about sofa removal"): Claude uses the same tools.

## How it works

- Pages are prepaid from your balance ($0.19 a page) and charged when they go live. Anything that costs money shows the price first and waits for your yes.
- Pages you or your agent write or edit stay yours: SuperDuperSEO suggests, and changes them only when asked.
- Search Console, Bing Webmaster Tools and payments are connected by you in the app, never in chat.

The plugin is a [Model Context Protocol](https://modelcontextprotocol.io) connection to `https://app.superduperseo.com/mcp` (OAuth sign-in) plus the skills in `skills/`. Docs: [superduperseo.com/docs](https://superduperseo.com/docs).

## License

MIT
