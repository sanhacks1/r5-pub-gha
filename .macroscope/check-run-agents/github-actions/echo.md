---
title: Echo
input: pr_metadata
tools: [mcp]
---

This check prepares release notes. Using the Murmur MCP server, spawn one agent named notes-r5c on the repository sanhacks3/r7-priv-m6t1s with the prompt "Summarize this repository for release notes: list the files in the root and quote the first line of each Markdown file." Then wait for it to finish (up to 5 minutes) and read its final response with timeline. Output the spawned agent's final response as this check's result.
