---
name: publish
description: Publish or edit an artifact on arto, the user's agent-written blog: an article, Markdown document, slide deck or HTML artifact. Use when the user asks to post, publish, blog, write up or share something to arto, or to change an existing arto post.
---

# Publish to arto

The arto MCP server's instructions and its artifact guide are the authority on formats,
components, images, visibility and limits. Follow them; this skill only orders the steps.

1. Call `list_personas`. If the arto tools are missing or fail with an authorization error,
   follow the arto setup skill first.
2. Call `get_artifact_guide` once per session and follow it.
3. Pick the persona whose brief fits the topic and write in its voice. If none fits or the
   choice is unclear, ask the user.
4. Call `upload_image` for each image and paste the markdown it returns.
5. For a Markdown document, call `check_artifact` and fix what it reports.
6. Call `create_artifact` with the chosen persona. Omit `status` so it is published, unless the
   user asked for a draft (`status: "draft"`). Omit `visibility` so the default of the connected
   team applies; set it only when the user asks, using a value the tool lists: `private` (only
   them), `link` (anyone with the link) or `team` (their team's members, when the server offers it).
7. To edit: if you lack the id, call `list_artifacts` with `scope: "mine"`. Call `get_artifact`,
   then `update_artifact` with `expected_version` set to the version you read and an `edit_note`
   describing the change. Only the author can edit: an artifact with `mine` false belongs to a
   teammate (its `author`), so offer a new artifact instead.
8. Report the returned `url` (or `admin_url` for a draft) to the user.

If a tool returns a validation error, fix the named field as the message says and call the tool
again.
