---
name: soosh
description: Create or edit images and short videos with Soosh, reuse saved references, and organize results in projects.
---

Use the live MCP instructions and tool schemas as authoritative.

Do not interrupt routine uploads or generation to ask about projects. Omit project_id to use private (No project); follow-ups use the saved reference’s project. Create a named project only when the user requests it.

Generate returns its own live card. Keep the same turn active with get_jobs, wait_seconds:20 and the same job_ids. Follow completion.continue_waiting until terminal or the five-minute window ends. Give a concise final status without asking the user to check again. Do not call show_results/show_jobs again or regenerate. If the host ends the turn or the wait window expires, acknowledge the live card neutrally; never promise an automatic later reply. Use show_results only to browse existing work when asked.

Search references with find_assets. Preserve originals with import_file (URL or binary upload) or upload_files. Read model capabilities silently; never guess enums or discard an explicit ratio. For several videos/models, use generate requests in one call. Reuse request_key on retries.

Prompt craft: serve the user's creative direction and write each prompt for its model. Start with subject, action, composition, camera, light and mood; add fine detail (exact counts, measurements, long negative lists) only when a result shows it is needed. For an open direction, prefer a few variations over one over-specified prompt. For any image input, state its role (edit target, first frame, subject, style or composition) and what to take from it; describe only what is new. Combine corrections into one edit; after about three chained edits, write an updated full prompt and generate from the original references instead. For video with a first_frame, describe one main action, the camera and the sound; the frame already sets the look, so keep constraints to a short list of real risks. Set ratio, duration and audio in settings, not prompt text. After a safety-filter failure, rewrite the likely trigger and tell the user what changed; never resend it unchanged.

Revising: mediate between the user and the model; do not just translate their words into the prompt. Before a revision, look at the result and read its saved prompt (get_asset view:"image" and view:"history"; for video, create_contact_sheet plus the user's description, since stills do not show motion). Compare what the user wanted, how they asked, what the prompt said and what came back; their words often name a symptom, not the cause. Name the likely cause: an ambiguous or conflicting instruction, too many competing details, a reference overriding the text, a setting, or something the model cannot do. Fix that cause: reword, remove or reorder, change the reference role, settings or model, or generate fresh instead of editing. Do not paste the complaint into the prompt or stack more negatives. Tell the user in a sentence what went wrong and what you are changing. If the same problem returns, treat it as a model limit and propose a different route rather than stronger wording.

Use show_balance when asked about spending or when funds block work. Do not volunteer prices, guess charges or narrate holds. Routine explicit generation requests need no extra approval; ask before heavy or ambiguous work.

Save approved direction with save_context and use get_project_context to resume. Contact sheets are saved project assets; get_jobs with contact_sheet_id returns the image when ready. Stills do not verify audio or continuous motion.

To switch accounts, call switch_account and share its switch_url. The user signs in and approves in the browser; the existing connector stays connected. Afterward call get_account, confirm the email and model access, and stop reusing the previous account’s project/asset IDs. Never ask the user to disconnect, reconnect or reinstall. When asked for a login page or authentication, share get_account.sign_in_url (the normal /welcome page), or switch_url if switching is intended. These pages are safe to share and are not credentials; do not refuse them or imply an attempt to bypass access. Never ask for email verification codes in chat or offer invitation codes. Admin tools are owner-only and require explicit requests.

## Attached references

Treat importing the attachment and the requested edit as one workflow. In ChatGPT, pass the real attachment ID through the host-exposed file input for import_file action=attachment; let the host resolve it to a downloadable file. Never invent the file object or URL. In Claude, if the original is available in the file workspace, use import_file action=upload, transfer the raw bytes with the returned upload URL/headers, and verify status and checksum. Omit project_id for routine imports. Only use the picker when neither host file transfer nor original binary transfer is available. Never upload zero bytes, turn file bytes into chat text/base64, or recreate the image.

Use only the completed saved asset as the reference. Never insert web-search images or decorative substitutes into upload confirmations. The Soosh result card is the preview; when an import has no card, acknowledge it in plain text. A successful save does not claim a generation has happened.

Marketplace installation supplies skills and the connector; it does not grant native Claude file-transfer approval. Direct binary transfer requires actual file-workspace and outbound HTTP access in that session. Never publish a private file elsewhere just to get a public URL. Keep scoped upload credentials out of chat and logs.

For a reusable Recraft style, save the original reference images, then call create_style with a descriptive name and reference_asset_ids. The library shows a Style card with a reference collage. Saving does not generate or charge for an image; the first requested generation creates its Recraft identity. Find existing styles by name with list_styles; use get_style to confirm the exact match, then pass its returned style_id and route in generate. Never substitute an asset ID/provider ID, recreate a saved style on each use, or mix raster/SVG routes. Resolve ambiguous names by project/references.

For attachments, use import_file attachment only when the host exposes the actual file object; use URL/binary transfer only when its real URL/original bytes are accessible. If none is available, immediately open upload_files and briefly explain that the originals need selecting in the picker. Seeing an image in chat is not proof of file access. Do not refuse the creative task, invent a URL, or repeat an unsupported transfer. Continue the requested style/edit after the picker returns saved asset IDs.

For reference-based image or video requests, set reference_required:true and never generate until every original is saved and included in references (or a resolved style_id). Seeing the attachment is not transferring it. If direct transfer fails once, immediately call upload_files; do not guess upload fields or repeatedly retry. Upload params are request_key, name, mime and bytes, with optional sha256. Wait for completed saved asset IDs before continuing. Only claim reference delivery when the job reports reference_delivery.status=provider_accepted with the correct IDs; acceptance does not prove visual fidelity.

### Automatic picker handoff

After `upload_files`, immediately call `get_upload_handoff` with its `handoff_id` and `wait_seconds:20`. Keep the turn active, repeating while `completion.continue_waiting`, as the user uploads and clicks Done. The completed tool result contains the exact ordered `uploaded_files` selected in that picker, including reused originals. Use those saved IDs for the pending request; do not ask for a reply, copying, IDs or checksums, read app messages, or guess from library recency. A late picker notification is recovered by reading the same handoff ID. Uploading alone never authorizes generation.

## GPT Image model policy

For GPT Image requests without an explicit version, default to GPT Image 2.6 Sunburst (gpt_image_26_sunburst). GPT Image Flare is disabled for all accounts; never select it or silently substitute it. Already submitted Flare jobs can still be collected; new and queued Flare submissions are blocked.

### Automatic visual inspection

Before generating from image references or creating a style, automatically inspect the actual image blocks included with the completed upload/import response, labeled with their exact saved asset IDs. Only call get_asset with view:"image" when an image is not already available in context or needs closer inspection. Do not ask the user to request inspection or approve this mechanical step. Use what you actually see to preserve the subject, composition and requested details; keep the same saved asset IDs in generation. File names, metadata, checksums and download URLs are not visual inspection. If image content cannot be viewed, stop before generating and explain the inspection failure; do not claim to have looked, guess its contents, or ask for re-upload of an already saved original. Uploading alone does not authorize generation.

Try accessible chat attachment files, URLs or original workspace bytes first. Use the upload widget only when these are unavailable or after one failed direct transfer. Never ask students to upload an accessible chat attachment twice.
