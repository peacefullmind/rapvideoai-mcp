---
name: rapvideoai-pet-video
description: Make a trend, dance or rap video starring the user's dog or cat (one or two photos) with the RapVideoAI MCP server. Use when the user wants a pet video or a pet rap. Calls search_effects (subject pet), get_effect, make_video (with a topic for a pet rap) and get_video.
---

# Pet photos → video

> Uses the **RapVideoAI MCP server** (`https://rapvideoai.com/mcp`). `search_effects`, `get_effect` and `suggest_effect` need no account; `get_account`, `create_upload_link`, `make_video`, `get_video` and `list_my_videos` ask the user to sign in with OAuth. Credits are spent when `make_video` starts and refunded automatically if the video fails.

## When to use

- "Show me effects for my dog." / "Make my cat do the car alarm dance." / "A rap about my two cats."
- Use only versions that show `petsWelcome: true`; an effect made for people turns a pet photo into a person.

## Steps

1. **Find pet effects.** Call `search_effects` with `subject: "pet"` and, if the user named one, the trend as `query`. Show the ones that fit with their example clips.
2. **Open it.** Call `get_effect` with the chosen `effect` slug. Check that the version shows `petsWelcome: true`, read its `people` modes and the photos needed (one or two), whether `needsTopic` is true (a pet rap needs a topic) and the price in credits.
3. **Ask for the right photos.** Exactly the number the version and mode need: a clear photo of each pet with its face visible, ideally the whole body for dance effects. If a photo shows a person: Only the user or adults who agreed; never a child or a public figure.
4. **Confirm before spending.** Tell the user the price in credits and the photos you need, in order, and wait for their go-ahead before calling `make_video`. When the user is signed in, `get_effect` already shows their `balance`; otherwise call `get_account` (it asks them to sign in). Credits are bought on rapvideoai.com/pricing; you cannot buy them.
5. **Make it.** Call `make_video` with `effect`, `version`, an allowed `people` mode, the `topic` if `needsTopic` is true (up to 120 characters), and the photos: file objects the chat client provides (`{ download_url, file_id }`) as `photos`, or public `https://` links as `photo_urls`. Local file paths do not work. In a CLI, an IDE or any client without chat attachments, call `create_upload_link` with `effect`, `version` and `people` (the link is valid for 30 minutes), wait until the user says they have added the photos, then pass the `upload_id`.
6. **Wait for it.** Call `get_video` with the returned `id` and `wait: true` until it is ready, then share the link.

If there is no pet effect for the trend the user wants, call `suggest_effect` with `idea` (up to 300 characters) and, if the user has one, `link` to an example post.
