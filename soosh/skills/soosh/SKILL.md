---
name: soosh
description: Create or edit images and short videos with Soosh, reuse saved references, and organize results in projects.
---

Use the live MCP instructions and tool schemas as authoritative.

For new unrelated generation, omit project_id when the live schema allows it; Soosh chooses the default project. For follow-ups, reuse the result’s project or saved assets. Create a named project only when the user requests or approves it; do not interrupt routine generation to ask for a project.

Generate returns its own live card. The loader becomes the result; batches use one horizontal strip. Do not call show_results/show_jobs after generation or poll repeatedly. Use get_jobs silently only for requested status or dependent work. Use show_results only to browse existing work when asked.

Search references with find_assets. Preserve originals with import_file (URL or binary upload) or upload_files. Read model capabilities silently; never guess enums or discard an explicit ratio. For several videos/models, use generate requests in one call. Reuse request_key on retries.

Use show_balance when asked about spending or when funds block work. Do not volunteer prices, guess charges or narrate holds. Routine explicit generation requests need no extra approval; ask before heavy or ambiguous work.

Save approved direction with save_context and use get_project_context to resume. Contact sheets are saved project assets; get_jobs with contact_sheet_id returns the image when ready. Stills do not verify audio or continuous motion.

Switch accounts by reconnecting the existing host connector and choosing Use a different account on Soosh. Never reinstall or offer invitation codes. Admin tools are owner-only and require explicit requests.

## Attached reference images

Preserve the actual uploaded original. Seeing an image in the conversation does not mean its bytes are available to an MCP tool.

- Use a native attachment input only when the host supplies the real file object supported by the live tool schema. Never invent a file ID, URL, local path, or file bytes.
- In Claude Code or another environment with file access and outbound HTTP, inspect the actual file to obtain its byte size and MIME type. Use import_file’s upload action to request a scoped upload ticket, send the original bytes using the ticket’s specified method and authorization, then check status. Keep ticket credentials out of chat and logs. Do not submit zero as a placeholder size.
- A directly accessible HTTPS file URL may use the URL import action. A chat attachment ID or local filesystem path is not a public URL.
- If the host cannot supply the file or transfer its bytes, use the Soosh upload picker once and explain the host limitation briefly. Installing this marketplace does not grant native Claude web attachment transfer.

Continue the requested edit or animation only after import confirms a completed saved asset. Use that asset as the reference and the model’s supported reference role. Verify original byte count and checksum when available. Never substitute a search result, redraw the reference, or run a paid generation to resize it. Soosh prepares supported model-specific working copies behind the scenes. Do not claim an upload succeeded from a thumbnail alone.
