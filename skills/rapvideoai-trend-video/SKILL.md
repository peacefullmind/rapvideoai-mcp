---
name: rapvideoai-trend-video
description: Make an AI trend, dance or meme effect video (car alarm dance, hug video, age filter and more) from the user's photos with the RapVideoAI MCP server. Use when the user names a trend, asks what they can make from a photo, or wants a dance or effect video. Calls search_effects, get_effect, make_video and get_video.
---

# Photos → trend video

> Uses the **RapVideoAI MCP server** (`https://rapvideoai.com/mcp`). `search_effects`, `get_effect` and `suggest_effect` need no account; `get_account`, `create_upload_link`, `make_video`, `get_video` and `list_my_videos` ask the user to sign in with OAuth. Credits are spent when `make_video` starts and refunded automatically if the video fails.

## When to use

- The user names a trend or dance ("make the car alarm dance with my photo").
- The user has a photo and asks what they can make from it.
- For a personalized rap or sung song, use [`rapvideoai-personal-song`](../rapvideoai-personal-song/SKILL.md). For a dog or cat, use [`rapvideoai-pet-video`](../rapvideoai-pet-video/SKILL.md).

## Steps

1. **Find the effect.** Call `search_effects` with the trend name as `query`, and `subject` (`"person"`, `"couple"`, `"group"` or `"pet"`) if you know who is in the photos. With no query it returns the newest effects. Show the user two or three that fit, with their example clips.
2. **Open it.** Call `get_effect` with the chosen `effect` slug. Read its `versions`, the `people` modes each version allows, the photos each needs (up to 3) and the price in credits. If the version shows `needsTopic: true`, it is a song: use [`rapvideoai-personal-song`](../rapvideoai-personal-song/SKILL.md).
3. **Confirm before spending.** Tell the user the price in credits and the photos you need, in order, and wait for their go-ahead before calling `make_video`. When the user is signed in, `get_effect` already shows their `balance`; otherwise call `get_account` (it asks them to sign in). Credits are bought on rapvideoai.com/pricing; you cannot buy them.
4. **Check the photos.** Only the user or adults who agreed; never a child or a public figure.
5. **Make it.** Call `make_video` with `effect`, the chosen `version` id, a `people` mode that version allows (`solo`, `duo`, `together` or `trio`), and the photos: file objects the chat client provides (`{ download_url, file_id }`) as `photos`, or public `https://` links as `photo_urls`. Local file paths do not work. In a CLI, an IDE or any client without chat attachments, call `create_upload_link` with `effect`, `version` and `people` (the link is valid for 30 minutes), wait until the user says they have added the photos, then pass the `upload_id`.
6. **Wait for it.** Call `get_video` with the returned `id` and `wait: true`; call again while it is still processing. Give the user the link when it is ready.

## If nothing fits

Call `suggest_effect` with `idea` (the trend, up to 300 characters) and, if the user has one, `link` to an example post, so the RapVideoAI team can add it.
