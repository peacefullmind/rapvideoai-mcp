---
name: rapvideoai-personal-song
description: Make a personalized lip-synced rap or sung song video (birthday, love, anniversary, Christmas, a friendly roast) performed by the people in the user's photos, with the RapVideoAI MCP server. Use when the user wants a song about someone. Calls search_effects, get_effect, make_video (with a topic) and get_video.
---

# Photos + a story → personal song video

> Uses the **RapVideoAI MCP server** (`https://rapvideoai.com/mcp`). `search_effects`, `get_effect` and `suggest_effect` need no account; `get_account`, `create_upload_link`, `make_video`, `get_video` and `list_my_videos` ask the user to sign in with OAuth. Credits are spent when `make_video` starts and refunded automatically if the video fails.

## When to use

- "Make a birthday song for Sam, he's always late. Here's a photo of us."
- A rap, love song or Christmas song about real people, performed by one or two people from the photos.
- For a trend or dance with no lyrics of its own, use [`rapvideoai-trend-video`](../rapvideoai-trend-video/SKILL.md).

## Steps

1. **Pick the style.** Call `search_effects` with a `query` such as `"birthday song"`, `"love song"`, `"anniversary song"`, `"christmas song"` or `"rap"`, and `subject: "person"` or `"couple"` if you know who is in the photos. Songs are for one or two people. Offer the user the ones that fit.
2. **Open it.** Call `get_effect` with the chosen `effect` slug and read its `versions` (for example different stages), the `people` modes each allows (`solo`, `duo` or `together`; there is no three-person song), the photos each needs and the price in credits.
3. **Write the topic with the user.** The `topic` is required for songs and raps, up to 120 characters: who it is for, names, one or two real details or inside jokes. Real details make better lyrics than adjectives.
4. **Confirm before spending.** Tell the user the price in credits and the photos you need, in order, and wait for their go-ahead before calling `make_video`. When the user is signed in, `get_effect` already shows their `balance`; otherwise call `get_account` (it asks them to sign in). Credits are bought on rapvideoai.com/pricing; you cannot buy them.
5. **Check the photos.** Only the user or adults who agreed; never a child or a public figure.
6. **Make it.** Call `make_video` with `effect`, `version`, an allowed `people` mode, the `topic`, and the photos: file objects the chat client provides (`{ download_url, file_id }`) as `photos`, or public `https://` links as `photo_urls`. Local file paths do not work. In a CLI, an IDE or any client without chat attachments, call `create_upload_link` with `effect`, `version` and `people` (the link is valid for 30 minutes), wait until the user says they have added the photos, then pass the `upload_id`.
7. **Wait for it.** Call `get_video` with the returned `id` and `wait: true` until it is ready, then share the link.
