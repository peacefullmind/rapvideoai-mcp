<p align="center"><img src="assets/logo.png" width="96" alt="RapVideoAI logo"></p>

# RapVideoAI MCP Server

[![RapVideoAI MCP connector](https://glama.ai/mcp/connectors/com.rapvideoai/rapvideoai/badges/score.svg)](https://glama.ai/mcp/connectors/com.rapvideoai/rapvideoai)

Make viral AI trend videos and personalized rap or birthday songs from your photos, right in ChatGPT, Claude, Cursor or any MCP client.

**Remote server:** `https://rapvideoai.com/mcp` (Streamable HTTP, OAuth 2.1)
**Docs:** https://rapvideoai.com/developers · **Website:** https://rapvideoai.com
**Official MCP Registry:** `com.rapvideoai/rapvideoai`

This repository holds the connection config and docs. The server itself is hosted by RapVideoAI; there is nothing to install or run.

## What it does

Ask your assistant for a trend ("make the car alarm dance with my photo") or a personalized song ("a birthday song for Sam, he's always late"). It finds the effect, shows the example clip and price, takes your photos and returns the finished video, usually in 2 to 4 minutes.

- 85+ viral trend effects and dances, plus rap, birthday, love and Christmas songs with lip-sync
- One person, two people (one photo each or one photo of both), three people, or pets
- Photos attached in the chat, photo links, or a phone upload link
- Interactive cards in ChatGPT (MCP Apps): example clips, versions and prices, then a progress bar and the video player

Browsing effects needs no account. Making a video signs in to RapVideoAI with OAuth and uses the credits in that account (most videos are 10 credits; a failed video refunds them automatically).

## Connect

**ChatGPT:** add a custom app (developer mode) with the URL `https://rapvideoai.com/mcp` and OAuth sign-in.

**Claude:** Settings → Connectors → add a custom connector with `https://rapvideoai.com/mcp`.

**Claude Code**
```bash
claude mcp add --transport http rapvideoai https://rapvideoai.com/mcp
```

**Cursor** (`~/.cursor/mcp.json`)
```json
{ "mcpServers": { "rapvideoai": { "url": "https://rapvideoai.com/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`)
```json
{ "servers": { "rapvideoai": { "type": "http", "url": "https://rapvideoai.com/mcp" } } }
```

**Codex** (`~/.codex/config.toml`, then `codex mcp login rapvideoai`)
```toml
[mcp_servers.rapvideoai]
url = "https://rapvideoai.com/mcp"
```

## Install as a plugin (MCP server + skills)

**Claude Code**
```bash
/plugin marketplace add peacefullmind/rapvideoai-mcp
/plugin install rapvideoai@rapvideoai
```

**Gemini CLI**
```bash
gemini extensions install https://github.com/peacefullmind/rapvideoai-mcp
```

**Codex** reads `.codex-plugin/plugin.json` and **Cursor** reads `plugin.json` when this repository is added as a plugin.

## Skills

| Skill | Use it for |
|---|---|
| [`rapvideoai-trend-video`](skills/rapvideoai-trend-video/SKILL.md) | A trend, dance or meme effect from your photos |
| [`rapvideoai-personal-song`](skills/rapvideoai-personal-song/SKILL.md) | A lip-synced rap, birthday, love or Christmas song about real people |
| [`rapvideoai-pet-video`](skills/rapvideoai-pet-video/SKILL.md) | A trend, dance or rap video starring your dog or cat |

## Tools

| Tool | What it does | Sign-in |
|---|---|---|
| `search_effects` | Find trend effects, dances and songs by name, idea or who is in the photos (person, couple, group, pet); returns example clips and prices | No |
| `get_effect` | One effect: versions, people and photos needed, length, price | No |
| `make_video` | Make the video from chat photos, photo links or an upload link; spends credits | Yes |
| `get_video` | Status, minutes left and the finished video link; can wait | Yes |
| `list_my_videos` | Your latest videos | Yes |
| `get_account` | Credit balance | Yes |
| `create_upload_link` | A 30-minute page to add photos from any device | Yes |
| `suggest_effect` | Ask for a trend that isn't there yet | No |

## Example prompts

- "What trend video can I make from this photo of me?"
- "Make the car alarm dance with my photo."
- "Make a birthday song for my friend Sam, he's always late. Here's a photo of us."
- "Show me effects for my dog."

## Photos and privacy

Use photos of yourself, or of adults who agreed; never children or public figures. Photos and videos are stored in your RapVideoAI account, the same as on the website. See the [privacy policy](https://rapvideoai.com/privacy-policy).

## License

The connection config and docs in this repository are MIT licensed. The RapVideoAI service itself is hosted by RapVideoAI.

Questions: support@rapvideoai.com
