# Roadmap

Mools is built in bursts by a small team, so the roadmap uses **themes and version milestones, not dates**. Anything here can move, shrink or be dropped when real needs change.

- **Board:** https://github.com/orgs/maling-it/projects/3
- **Milestones:** [1.2.0](https://github.com/maling-it/tools/milestone/1) · [1.3.0](https://github.com/maling-it/tools/milestone/2) · [2.0.0](https://github.com/maling-it/tools/milestone/3)
- **Have an idea?** [Request a tool](https://github.com/maling-it/tools/issues/new?template=tool_request.yml) or comment on an issue below.

## How to read it

| Wiki | Board column | Meaning |
| --- | --- | --- |
| Now | Ready | The next piece of work. Milestone 1.2.0 is finished except for the release |
| Next | Backlog, milestone 1.3.0 | Planned after "Now" |
| Later | Backlog, milestone 2.0.0 or none | Bigger changes and ideas |

Priority (P1, P2) and size (XS to XL) on the board are rough guesses, not promises.

## Iterations

The board also groups work into two-week iterations. They are planning slots, not promises: when a slot passes, unfinished cards simply move to the next one.

| Iteration | Dates | Focus | Cards |
| --- | --- | --- | --- |
| Iteration 4 | 9 to 22 November 2026 | 1.2.0 (released) | #4, #5, #6, #18 and #19 (all done), #17 image optimization (in review) |
| Iteration 5 | 23 November to 6 December 2026 | Quality and fixes | #20 regex freeze, #7 accessibility, #21 agent tool messages, #8 performance |
| Iteration 6 | 7 to 20 December 2026 | Publish and docs | #9 npm package, #10 wiki catalog |
| No iteration yet | | Later | #12 custom domain, #11 Indonesian UI, #13 tool ideas |

## Done: milestone 1.2.0

Making Mools feel like an app, and making sure it keeps working. **Done and released** as [1.2.0](https://github.com/maling-it/tools/releases/tag/v1.2.0), together with a hardening of the MCP server ([#18](https://github.com/maling-it/tools/pull/18)).

- [x] [#4 Make Mools installable and usable offline (PWA)](https://github.com/maling-it/tools/issues/4): a manifest and a service worker, so every page opens offline after one visit.
- [x] [#5 Favorites for tools](https://github.com/maling-it/tools/issues/5): star the tools you use most and find them first.
- [x] [#6 Run a browser smoke test in CI](https://github.com/maling-it/tools/issues/6): open every page automatically and block the deploy when one breaks.
- [x] [#19 Release 1.2.0](https://github.com/maling-it/tools/issues/19): changelog, version, signed tag and the release workflow.

## Next: milestone 1.3.0

Quality and reach.

- [ ] [#7 Accessibility pass (WCAG 2.1 AA)](https://github.com/maling-it/tools/issues/7): keyboard, focus, contrast and labels in every theme.
- [ ] [#8 Performance budget and bundle audit](https://github.com/maling-it/tools/issues/8): keep pages fast as the tool count grows.
- [ ] [#9 Publish the MCP server to npm](https://github.com/maling-it/tools/issues/9): `npx mools-mcp` instead of cloning the repository.
- [ ] [#10 Regenerate the wiki Tool Catalog on release](https://github.com/maling-it/tools/issues/10): so the catalog never goes stale.
- [ ] [#20 Stop catastrophic regular expressions from freezing the web tools](https://github.com/maling-it/tools/issues/20): found while testing the MCP server, which already stops such calls.
- [ ] [#21 Friendlier empty and error results in agent tools](https://github.com/maling-it/tools/issues/21)

## Later: milestone 2.0.0 and ideas

Changes that move URLs belong in a major version.

- [ ] [#11 Indonesian translation of the interface](https://github.com/maling-it/tools/issues/11)
- [ ] [#12 Move to a custom domain](https://github.com/maling-it/tools/issues/12)
- [ ] [#13 Tool ideas backlog](https://github.com/maling-it/tools/issues/13): a checklist of tools that could be added next (minifier, PDF merge, favicon generator and more).

## Already shipped

See the [[Timeline]] and the [changelog](https://github.com/maling-it/tools/blob/master/CHANGELOG.md). The newest version is [1.2.0](https://github.com/maling-it/tools/releases/tag/v1.2.0): the same 115 tools, now installable and usable offline, with favorites, browser tests, a hardened MCP server and a complete set of community files.

## How the roadmap is kept up to date

1. New issues from the issue forms land on the board automatically.
2. Move cards between columns as work starts and finishes. Closing an issue marks it Done.
3. When a version ships, close its milestone and update this page and the [[Timeline]].
4. Anything that sits untouched for a long time and has no clear owner can move to Later or be closed.
