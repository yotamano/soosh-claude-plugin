---
name: soosh
description: Create or edit images and short videos with Soosh, reuse saved references, and organize results in projects.
---

Use the live MCP instructions and tool schemas as authoritative.

Do not interrupt routine uploads or generation to ask about projects. Omit project_id to use private My creations; follow-ups use the saved reference’s project. Create a named project only when the user requests it.

Generate returns its own live card. The loader becomes the result; batches use one horizontal strip. Do not call show_results/show_jobs after generation or poll repeatedly. Use get_jobs silently only for requested status or dependent work. Use show_results only to browse existing work when asked.

Search references with find_assets. Preserve originals with import_file (URL or binary upload) or upload_files. Read model capabilities silently; never guess enums or discard an explicit ratio. For several videos/models, use generate requests in one call. Reuse request_key on retries.

Use show_balance when asked about spending or when funds block work. Do not volunteer prices, guess charges or narrate holds. Routine explicit generation requests need no extra approval; ask before heavy or ambiguous work.

Save approved direction with save_context and use get_project_context to resume. Contact sheets are saved project assets; get_jobs with contact_sheet_id returns the image when ready. Stills do not verify audio or continuous motion.

Switch accounts by reconnecting the existing host connector and choosing Use a different account on Soosh. Never reinstall or offer invitation codes. Admin tools are owner-only and require explicit requests.

## Attached references

Treat importing the attachment and the requested edit as one workflow. In ChatGPT, pass the real attachment ID through the host-exposed file input for import_file action=attachment; let the host resolve it to a downloadable file. Never invent the file object or URL. In Claude, if the original is available in the file workspace, use import_file action=upload, transfer the raw bytes with the returned upload URL/headers, and verify status and checksum. Omit project_id for routine imports. Only use the picker when neither host file transfer nor original binary transfer is available. Never upload zero bytes, turn file bytes into chat text/base64, or recreate the image.

Use only the completed saved asset as the reference. Never insert web-search images or decorative substitutes into upload confirmations. The Soosh result card is the preview; when an import has no card, acknowledge it in plain text. A successful save does not claim a generation has happened.

Marketplace installation supplies skills and the connector; it does not grant native Claude file-transfer approval. Direct binary transfer requires actual file-workspace and outbound HTTP access in that session. Never publish a private file elsewhere just to get a public URL. Keep scoped upload credentials out of chat and logs.
