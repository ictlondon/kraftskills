# Kraft Agency Skills

Installable [Agent Skills](https://skills.build) for AI agents. Run keyword
research, competitor analysis, audits and more from Claude Code, Cursor, Codex
or any MCP client — grounded in real data from the Kraft Agency MCP server.

## Install

```bash
npx skills add ictlondon/kraftskills
```

This installs the skills into your agent as slash commands (`/keyword-research`,
`/seo-audit`, …).

## Prerequisite

Connect your client to the Kraft Agency MCP endpoint first (in the app, under
**AI & MCP**):

```
https://app.kraftagency.co.uk/mcp
```

The first connection sends you through Kraft Agency login and authorization.
Once connected, the skills drive your project's real SEO data through MCP.

## Skills

| Skill | What it does |
| --- | --- |
| **/seo-project-setup** | Interviews you once, then saves goals, positioning and competitors to project context. **Start here.** |
| **/keyword-research** | Builds a scored keyword set from a seed, with volume, difficulty and intent. |
| **/keyword-clustering** | Groups a keyword set into topic clusters you can turn into content. |
| **/competitive-landscape** | Maps who you compete with in the SERPs and where the gaps are. |
| **/competitor-analysis** | Compares a rival domain against yours and returns the gap clusters worth writing. |
| **/link-prospecting** | Finds and qualifies link opportunities from real backlink and SERP data. |
| **/local-seo** | Works local-intent keywords and local SERP positioning. |
| **/seo-audit** | Crawls key pages, checks index status and returns fixes ordered by traffic at risk. |
| **/seo-coach** | Explains the workflows and coaches you through what to run next. |

## About

Maintained by [ICT London](https://ictlondon.co.uk) for
[Kraft Agency](https://app.kraftagency.co.uk). Licensed under MIT.
