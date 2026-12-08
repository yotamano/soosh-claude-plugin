# Soosh for Claude

Create and edit images, generate short videos, and reuse saved references with your Soosh account.

## Install

In Claude: Plugins → Add → Add marketplace (or Add from a repository), enter `yotamano/soosh-claude-plugin`, then install Soosh and connect your account. Availability depends on your Claude plan and client.

In Claude Code:

```text
/plugin marketplace add yotamano/soosh-claude-plugin
/plugin install soosh@soosh
```

Complete the Soosh OAuth sign-in when prompted. New accounts start with zero available funds; generation requires enabled models and sufficient allowance. This package contains no credentials or prepaid credit.

Try attaching an image and asking: “Use this image as a reference for a short Seedance video.”

## Reference files

When Claude can access the attached original in its file workspace and make HTTP requests, it transfers that file directly to Soosh, verifies the saved original, and continues the requested edit. This path has been tested in Claude web chat. Routine uploads are saved privately in (No project) without asking you to choose a project.

Availability depends on the Claude client and enabled file/network tools. This marketplace does not unlock Claude’s directory-gated native file-transfer beta. If the original is inaccessible, Soosh provides an upload picker with paste and drag-and-drop support. The plugin never reconstructs or substitutes an inaccessible reference.

## Data and access

This package connects to https://soosh.soosh-cloud.workers.dev/mcp using OAuth. Requested prompts, reference files, project content and settings are sent to Soosh; generation inputs are sent to the model providers needed for the requested operation. Soosh stores account information, saved assets, projects and generation history. It does not need your full chat history. Generation can spend your existing Soosh allowance. Disconnect through Claude to remove the connection.

- [Website](https://soosh.soosh-cloud.workers.dev/)
- [Privacy](https://soosh.soosh-cloud.workers.dev/privacy)
- [Terms](https://soosh.soosh-cloud.workers.dev/terms)
- [Support](https://soosh.soosh-cloud.workers.dev/support)

This is a developer-maintained marketplace, not an Anthropic directory approval. Only the plugin manifest, skill, connection configuration, icon and documentation are distributed here. The Soosh service source remains private.
