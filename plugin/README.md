# Feastalytics plugin

Operate a Feastalytics restaurant organization from Claude: campaigns, automations, funnels, the members program, the wallet pass, creator sourcing, Meta ads, texting, onboarding and data queries.

## What it contains

- **The `feast` skill**: Markdown instructions that teach Claude the Feastalytics workflows.
- **The hosted Feastalytics MCP server** at `https://mcp.feast-api.com/mcp`. The first call opens a browser to the Feastalytics login and a consent page. The plugin holds no keys and reads no credentials from your machine.

## Data it sends

Tool calls go to the Feastalytics API as the signed-in user and read or change that user's own organizations. Writes change production data for the restaurant, such as campaigns, automations and texts to guests. The skill tells Claude to confirm the organization and the change before any write. Privacy policy: https://feastalytics.com/legal/privacy

## Changes to your machine

Installing the plugin changes nothing outside the plugin itself: it adds no hooks, settings or other plugins.

The skill can also drive the optional `feast` command line tool. Claude asks before every step that would make a lasting change, and runs it only after you agree:

- installing or updating the CLI with `npm install -g @feastalytics/cli`
- signing in with `feast login`, which saves your session under `~/.config/feast-cli`
- installing or refreshing another Feastalytics skill with `feast skill install` or `npx skills add`

Without the CLI everything works over the MCP server, and none of these steps is needed.

## Support

https://feastalytics.com/support
