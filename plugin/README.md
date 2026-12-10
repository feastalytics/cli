# Feastalytics plugin

Operate a Feastalytics restaurant organization from Claude: campaigns, automations, funnels, the members program, the wallet pass, creator sourcing, Meta ads, texting, onboarding and data queries.

## What it contains

- **The `feast` skill**: Markdown instructions that teach Claude the Feastalytics workflows.
- **The hosted Feastalytics MCP server** at `https://mcp.feast-api.com/mcp`. The first call opens a browser to the Feastalytics login and a consent page. The plugin holds no keys and reads no credentials from your machine.

## Data it sends

Tool calls go to the Feastalytics API as the signed-in user and read or change that user's own organizations. Writes change production data for the restaurant, such as campaigns, automations and texts to guests. The skill tells Claude to confirm the organization and the change before any write. Privacy policy: https://feastalytics.com/legal/privacy

## AI models behind some tools

Some tools pass the request to an AI model that writes the result, run by Feastalytics through these providers:

- **Anthropic (Claude)**: scripts, captions, ad copy, image layouts, website and post breakdowns, and other written results.
- **OpenAI**: some generated ad images.
- **ElevenLabs**: voiceovers, music and speech transcripts in videos.

Reads such as campaign results and data queries return Feastalytics data and use no model.

## Changes to your machine

Installing the plugin changes nothing outside the plugin itself: it adds no hooks, settings or other plugins, and the skill never installs or updates software. The optional `feast` command line tool and further Feastalytics skills are installed by you, from https://github.com/feastalytics/cli#install. If you use the CLI, `feast login` saves your session under `~/.config/feast-cli`.

## Support

https://feastalytics.com/support
