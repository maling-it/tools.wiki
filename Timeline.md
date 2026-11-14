# Timeline

How Mools grew, based on the project's git history and [changelog](https://github.com/maling-it/tools/blob/master/CHANGELOG.md). Each version has a signed tag and a [GitHub release](https://github.com/maling-it/tools/releases).

## 2024: the first version

**30 January 2024: day one.** The very first commit. Within the first day the project had a SvelteKit skeleton, string tools (escaping, case, replace, word counter), a CSV to JSON converter, a converter for the Van Ophuijsen spelling of Indonesian, and a GitHub Actions workflow that publishes the site to GitHub Pages.

**31 January 2024: [v0.1.0](https://github.com/maling-it/tools/releases/tag/v0.1.0).** SEO metadata arrived through the first pull request (by Crownss), and the site was live.

**1 to 4 February 2024: [v0.2.0](https://github.com/maling-it/tools/releases/tag/v0.2.0).** The Mools favicon, a sidebar with search, a navbar, a style (core) switcher, a theme toggle and a Telegram Bot testing page. This is when it started to look like a real site.

## 2025: a shared foundation

**1 June 2025: [v0.3.0](https://github.com/maling-it/tools/releases/tag/v0.3.0).** After a long pause, the `ToolPage` component and text utilities were added so tools stopped repeating the same markup, along with new tools and categories and the About and Contact pages.

## 2026: the big push

**15 November 2026** was a very large day. In order:

**[v0.4.0](https://github.com/maling-it/tools/releases/tag/v0.4.0): modernize.** Upgrade to Svelte 5, SvelteKit 3 and Vite 8, switch to bun, introduce the tool registry that drives the whole site, and add unit tests. Several real bugs were found and fixed along the way (Replace Text did nothing, unescaping decoded twice, the CSV parser broke on quoted fields).

**[v0.5.0](https://github.com/maling-it/tools/releases/tag/v0.5.0): expand.** Inspired by a free tools site I liked, about fifty tools were added in one go: converters, passwords and hashes, SEO helpers, QR codes and barcodes, calculators, counters and three games. 59 tools in total.

**[v1.0.0](https://github.com/maling-it/tools/releases/tag/v1.0.0): grow up.** The first stable release, with 106 tools:
- Agent support: `llms.txt`, `tools.json`, WebMCP and an MCP server.
- Searching GitHub for ideas (notably the it-tools project) led to about forty more developer tools: regex tester, diffs, YAML and TOML, JWT, TOTP, cron, subnets and more.
- A whole **AI & Vibe Coding** category: AGENTS.md generator, prompt library, repo packer, token counter and friends.
- A better experience: command palette (Ctrl+K), breadcrumbs, collapsible sidebar, related tools, light/dark/auto themes.
- A real README with screenshots, a rebuilt Contact page, issue templates and a pull request template.

**[v1.1.0](https://github.com/maling-it/tools/releases/tag/v1.1.0): bulk tools.** Nine tools for working on many things at once: text transformer, file hasher, image converter, QR codes, file renamer, find and replace, data extractor, CSV splitter and text chunker. 115 tools in total.

**[v1.2.0](https://github.com/maling-it/tools/releases/tag/v1.2.0): offline and hardened.** Mools can be installed as an app and works without a connection after the first visit. Tools can be starred as favorites. Playwright tests open every page on every pull request and block a broken deploy. The MCP server learned to stop runaway calls and to explain wrong arguments. The repository gained a contributing guide, a code of conduct, a security policy, an accessibility statement and support guide, a public project board with iterations, and a complete community standards checklist.

## After 1.1.0

Release automation and signed tags, an MIT license, repository topics and organization properties, and an automated image optimization pull request that shrank the logo and screenshots by about 21% without changing a single pixel.

## By the numbers

| Version | Tools | Notes |
| --- | ---: | --- |
| 0.1.0 | about 10 | String tools and two converters |
| 0.5.0 | 59 | After the first big expansion |
| 1.0.0 | 106 | Agents, AI tools, new UI |
| 1.1.0 | 115 | Bulk tools |
| 1.2.0 | 115 | Offline, favorites, browser tests, hardened MCP server |
