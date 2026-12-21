# Apify for Claude Code

Official Apify plugin for Claude Code. It adds the Apify MCP server, one `apify` routing agent, and five bundled skills for the main Apify workflows: using existing Actors, building and deploying your own Actors, actorizing existing projects, generating Actor output schemas, and integrating Apify into existing applications.

> **Apify** is the largest marketplace of tools for AI: ready-made **Actors** you can run, or build your own. Find your Actor at [Apify Store](https://apify.com/store).

## What you get

| Component | Name | Purpose |
|---|---|---|
| Agent (entry point) | `apify` | Routes every Apify request to the right skill or transport path. **This is the one you should invoke.** |
| MCP server | `apify` (`https://mcp.apify.com/`) | Lets the agent search the Apify Store, fetch Actor details, run Actors, and read the Apify docs. |
| Skill | `apify-actor-development` | Create, debug, and deploy a brand new Apify Actor from scratch. |
| Skill | `apify-actorization` | Convert an existing JS/TS, Python, or CLI project into an Apify Actor. |
| Skill | `apify-generate-output-schema` | Generate `dataset_schema.json` / `output_schema.json` / `key_value_store_schema.json` for an existing Actor. |
| Skill | `apify-sdk-integration` | Add Apify Actor execution to an existing application using the `apify-client` package. |
| Skill | `apify-ultimate-scraper` | CLI-driven data extraction workflow for selecting, configuring, and running pre-built Actors across 15+ platforms. |

## Installation

Requires the **Claude Code** CLI, installed and authenticated.

1. In Claude Code, run:

    ```text
    /plugin install apify
    ```

1. Review the plugin details, choose an install scope (**Install for you (user scope)** is the typical choice), and press Enter.

1. If prompted, run `/reload-plugins` to activate the plugin in the current session.

1. Run `/plugin` and open the **Installed** tab to confirm the `apify` plugin appears as enabled.

If the command can't find the plugin, see [Troubleshooting](#troubleshooting). For plugin management and install scopes, see [Claude Code's plugin installation guide](https://code.claude.com/docs/en/discover-plugins).

## First-run setup

The plugin uses **three setup paths** depending on what you're doing. The `apify` agent will guide you through the right one, but here is the high-level map.

### Path 1 — Using existing Actors through MCP

Uses **OAuth**. The first time the agent calls a tool that needs auth (for example `run-actor` or `get-dataset-items`), Claude Code opens `console.apify.com` in your browser and asks you to sign in. Read-only tools such as `search-actors`, `fetch-actor-details`, `search-apify-docs`, and `fetch-apify-docs` work without auth.

### Path 2 — CLI workflows for Actor development, actorization, or scraper runs

These skills expect the local `apify` CLI to be available. Install it first:

```bash
npm install -g apify-cli
```

For interactive use, authenticate with:

```bash
apify login
```

In headless or CI environments, export an **`APIFY_TOKEN`** instead; the CLI can read it automatically:

```bash
export APIFY_TOKEN="apify_api_xxxxxxxxxxxx"
```

Generate a token at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations). Don't have an account? [Sign up free](https://console.apify.com/sign-up) — no credit card required.

### Path 3 — SDK integration into an existing application

Uses an **`APIFY_TOKEN`** environment variable with the `apify-client` package or the REST API:

```bash
export APIFY_TOKEN="apify_api_xxxxxxxxxxxx"
```

### Working in headless / SSH environments (no browser)

The MCP OAuth flow needs a browser. If you're running Claude Code over SSH or in any environment without a browser, you have these options:

1. **Authenticate locally first.** Run Claude Code once on your laptop so the OAuth refresh token is stored, then reconnect remotely.
2. **Use the CLI-based skills.** `apify-actor-development`, `apify-actorization`, and `apify-ultimate-scraper` can work in headless environments when the `apify` CLI is installed and `APIFY_TOKEN` is exported.
3. **Use the SDK integration skill.** `apify-sdk-integration` uses `apify-client` and only needs `APIFY_TOKEN`.

## How to use it

Start a Claude Code session and describe what you need. The `apify` agent reads the request, chooses between MCP, CLI, or SDK-based workflows, and dispatches to the right skill or tool.

```
find me 5 well-rated coffee shops in Seattle and export to CSV
build me an Actor that scrapes a sitemap and stores titles
add Apify to this Next.js app so I can run a scraper from /api/scrape
generate output schemas for the Actor in this folder
```

## Components reference

### MCP server

The `apify` MCP server is configured in `.mcp.json` and the agent uses it for Route 1 tasks. It exposes:

- `search-actors` — search the Apify Store by keyword (no auth)
- `fetch-actor-details` — Actor specs, input schema, pricing (no auth)
- `run-actor` — execute an Actor and return results (OAuth)
- `get-dataset-items` — retrieve dataset rows from a previous run (OAuth)
- `search-apify-docs` / `fetch-apify-docs` — Apify documentation lookup

### Bundled scripts

This plugin export does **not** include standalone helper scripts. Instead, the bundled skills ship with markdown references that the agent uses while working:

- `skills/apify-actor-development/references/` — Actor config, schemas, logging, standby mode, and README guidance
- `skills/apify-actorization/references/` — JS/TS, Python, and CLI actorization guides plus schema/output notes
- `skills/apify-ultimate-scraper/references/` — Actor index, gotchas, and workflow playbooks for common scraping use cases

The executable requirements come from the skills themselves: Route 1 uses the MCP server, Route 2 relies on the local `apify` CLI, and Route 3 uses the `apify-client` SDK.

## Data and credentials

The plugin ships only text files (Markdown, JSON, and the license) and an icon image. It has no hooks, scripts, or executables, so it has no code of its own that reads, stores, or sends your Apify credentials. Everything it does goes through one of the three setup paths:

| Path | What leaves your machine | Where it goes | Which credential is used |
|---|---|---|---|
| Path 1 — MCP server | Your Actor searches, Actor inputs, and requests for run results and docs | `https://mcp.apify.com` | OAuth sign-in with your Apify account. Claude stores the OAuth token, not the plugin. |
| Path 2 — Apify CLI | Commands Claude runs with your local `apify` CLI, for example Actor runs and `apify push`, which uploads your Actor's source code | Apify API | The CLI's own login from `apify login`, or `APIFY_TOKEN` if you set it for headless use |
| Path 3 — SDK integration | Nothing at setup. Claude writes code into your application. | Apify API, when you run your application | Your application reads `APIFY_TOKEN` from its own environment |

Also good to know:

- **Your Apify account does the work.** Actors run on the Apify platform under your account and use its credits, including paid Actors. Run results are stored in your account's datasets and key-value stores, and the results Claude asks for are returned into the conversation.
- **Usage attribution.** The MCP server URL includes `?client=claude+code+plugin`, and Actor runs started through the CLI pass `--user-agent apify-claude-code-plugin/…`, so Apify can see that a request came from this plugin.
- **Public docs.** To answer questions, Claude may fetch public pages such as `https://docs.apify.com/llms.txt` and Apify Store pages. No credentials are sent with these requests.

Apify processes this data under its [privacy policy](https://docs.apify.com/legal/privacy-policy).

### Personal data in Actor results

Some Actors on Apify Store can return business contact details of named people, such as a work email address, phone number, or social media profile.

**Where the data comes from.** Apify does not keep a database of contacts and does not sell contact data. An Actor collects data when you run it, from the sources described on its Apify Store page, typically publicly available web pages such as company websites, business directories, and public profiles.

**Legal basis.** You decide what data to collect, from which sources, and for what purpose. You are the controller of personal data in your results and need your own legal basis for collecting and using it. Apify processes this data only on your behalf, as a processor under the [Data Processing Addendum](https://docs.apify.com/legal/data-processing-addendum). Apify does not hold or use it for its own purposes.

**How to opt out.** Apify does not keep a database of contacts, so there is no Apify list to be removed from. Actors read data from the original source, and removing it there is what stops it from appearing in future results. If you believe an Actor run through Apify returned your personal data, write to [privacy@apify.com](mailto:privacy@apify.com) and tell us which Actor or source is involved.

## Troubleshooting

**The install command can't find Apify.** Add the Apify marketplace, then install from it:

```text
/plugin marketplace add apify/apify-claude-code-plugin
/plugin install apify@apify
```

Choose an install scope when prompted. If Claude Code requests a reload, run `/reload-plugins`, then open `/plugin` and check the **Installed** tab.

**Validating a local checkout.** If you cloned this repo, run `/plugin validate .` from the repo root to check the plugin and marketplace manifests.

**OAuth browser never opens / hangs.** See the "Working in headless / SSH environments" section above and switch to a CLI- or SDK-based path if needed.

**`apify` CLI not found.** Install it with `npm install -g apify-cli` before using `apify-actor-development`, `apify-actorization`, or `apify-ultimate-scraper`.

**`APIFY_TOKEN` not found.** Export `APIFY_TOKEN` in your shell before starting Claude Code when using headless CLI auth or the `apify-sdk-integration` skill.

**The wrong skill keeps getting picked.** The five bundled skills are marked `user-invocable: false` and are meant to be routed through the `apify` agent. If routing looks wrong, describe the goal more explicitly: use existing Actors, build an Actor, actorize a project, generate output schemas, or integrate Apify into an app.

**`apify` vs `apify-client`** — these are two different npm packages. The `apify` package is the SDK for **building** Actors (used inside an Actor's code, on the Apify platform). The `apify-client` package is the API client for **calling** Actors from your own application. The agent picks the right one for you; if you're installing manually, double-check.

## Resources

- Apify Console — [console.apify.com](https://console.apify.com)
- Apify Store — [apify.com/store](https://apify.com/store)
- Docs (LLM-friendly) — [docs.apify.com/llms.txt](https://docs.apify.com/llms.txt)
- Docs (full) — [docs.apify.com/llms-full.txt](https://docs.apify.com/llms-full.txt)
- Source repo — [github.com/apify/apify-claude-code-plugin](https://github.com/apify/apify-claude-code-plugin)
- Issues / feedback — open an issue on the source repo, or email [support@apify.com](mailto:support@apify.com)

## License

Apache-2.0. See [LICENSE](./LICENSE).