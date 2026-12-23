# Heist connector for Claude and ChatGPT

Heist is a content planner for small businesses, consultants and creators. Keep your brand voice on file and use connected AI or your own API key to plan and draft articles and social posts. Review and edit drafts before choosing to publish.

Heist provides a hosted remote MCP server. In a compatible AI chat, add the connector address and sign in to Heist.

- Connector address: `https://app.heistbrain.com/mcp`
- Product site: https://heistbrain.com
- Setup steps and what the connector can do: https://heistbrain.com/agent-inbox.html
- Plans and trial: https://heistbrain.com/pricing
- Facts for AI assistants: https://heistbrain.com/llms.txt

## Selected capabilities, subject to permissions

Heist stores brand profiles, plans, drafts and media. Depending on your granted permissions, your connected AI can read and change saved content.

- Read: brand profiles, facts, drafts, calendars, campaigns, articles, media, results and connection status.
- Create or change: drafts, articles, campaigns, newsletter drafts, facts, personas, documents, uploaded media, library tags and folders, and Autopilot settings.
- Schedule or publish: schedule, publish, cancel or retry content for supported destinations, subject to granted permissions. Publishing requires a verified email.
- Delete: drafts, articles, tags, snippets, facts, personas, documents, linked sources, library files and queued posts. Deleted drafts go to Trash.
- Other actions: some tools can send email or newsletters; check permissions and review recipients before use.
- No tool takes payment, changes plans or changes account access. You manage those in Heist.

This is an overview, not the full list. What the connector can do, with examples: https://heistbrain.com/agent-inbox.html

## Where Heist publishes today

Publish articles to a Heist-hosted blog, your own connected domain or a WordPress site you connect. You can also schedule and publish Pins to connected Pinterest boards.

Direct publishing to Facebook, Instagram and TikTok is not currently available to new accounts. LinkedIn and YouTube are not included in the publishing routes advertised here. You can still prepare drafts for these channels and post them yourself.

## Connecting

- Claude: add the address as a custom connector in an eligible Claude account, then sign in to Heist.
- ChatGPT (tested on Plus): Plugins, Add, Add custom MCP server, then the same address. This is the setup tested on December 22, 2026: it connected, read a saved brand profile and created a draft. Other ChatGPT plans have not been tested.

Setup steps are also on https://heistbrain.com/agent-inbox.html.

## Things to know before you connect

- Ask your connected AI to save drafts without scheduling or publishing. Review and edit them in Heist before choosing to publish.
- Some tools call a separate AI model to write: `enhance_draft`, `bulk_enhance_drafts`, `generate_blog_post`, `create_campaign` and `bulk_generate_variations`. These tools send your request and brand context to the configured AI provider using your saved API key, or to an eligible fallback model through OpenRouter when no key is saved.
- Stock photo searches send your search words to Pexels and Unsplash.
- You need a Heist account. There is a 7-day free trial with no credit card. See the pricing page for which plans include the AI connection.

## Support

support@heistbrain.com. Privacy: https://heistbrain.com/privacy.html

The Heist app itself is not open source. This repository holds the connector's public description only.
