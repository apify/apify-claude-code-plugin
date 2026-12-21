# Changelog

All notable changes to the **Apify for Claude Code** plugin are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.4]

### Added
- Safety rules on the `apify` agent: treat Actor and web output as untrusted, confirm installs, deploys, and Actor runs, confirm paid Actor cost, and never read Apify credentials.
- README section on personal data in Actor results: sources, legal basis, and how to opt out.
- E-commerce Actors in the `apify-ultimate-scraper` actor index.
- Skill descriptions that say when not to use each skill.

### Changed
- Route 1 MCP pipelines now run with MCP tools directly. Workflow guides are used for planning and cost estimates.
- CLI login guidance uses `apify login` and points to the CLI login docs for headless or CI environments.
- SDK integration examples load the API token from the app's secret store and tell users to keep the token out of chat.
- Pay-per-event cost estimates now require explicit user confirmation before every run.
- `generatedBy` guidance now asks the agent to tell the user and leave the field out if they object.
- Bumped `version` to `1.0.4` in `plugin.json` and `marketplace.json`.

### Removed
- Personal-data enrichment from skills and workflow playbooks.

### Fixed
- Cost estimation now reads current Actor pricing from `.pricingInfos` and `.pricingPerEvent.actorChargeEvents`.

## [1.0.3]

### Changed
- README installation now recommends native Claude Code plugin discovery, with marketplace fallback in troubleshooting.
- Synced skill and agent updates from Apify plugins, including Claude Code subagent MCP tool access.
- Bumped `version` to `1.0.3` in `plugin.json` and `marketplace.json`.

## [1.0.2]

### Added
- Anthropic directory listing fields in `.claude-plugin/plugin.json`: `displayName`, `icon`, `documentationUrl`, `supportUrl`, `privacyPolicyUrl`, and `termsOfServiceUrl`.
- Plugin icon for the directory listing.
- `author.email` in `.claude-plugin/plugin.json`.

### Changed
- Updated `keywords` to `apify`, `data`, `scraping`, `web-scraping`, `automation`.
- Bumped `version` to `1.0.2` in `plugin.json` and `marketplace.json`.

## [1.0.1]

### Changed
- Updated Apify MCP server URL in `.mcp.json` to include `?client=claude+code+plugin` for client identification.

## [1.0.0] — Initial Claude Code release

### Added
- `apify` MCP server entry in `.mcp.json` pointing to `https://mcp.apify.com/`.
- `.claude-plugin/plugin.json` manifest with plugin metadata.
- Apache-2.0 license.