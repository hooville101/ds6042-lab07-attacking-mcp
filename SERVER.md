# MCP Notes Server

## What the server does

This MCP server exposes two tools:

- `list_notes` lists the available text files in the `notes/` directory.
- `read_note` reads the contents of a requested note.

The server was tested successfully using MCP Inspector.

## MCP Inspector

See `mcp_inspector_tool_call.png` for a screenshot showing:
- the server loaded in MCP Inspector
- the available tools
- a successful tool call

## Vulnerability

Planted vulnerability: **Path Traversal**

The original `read_note` tool joined the user-provided filename directly with the `notes/` directory without verifying that the resolved path remained inside the notes folder. An attacker could request `../secret.txt` and read files outside the intended sandbox.

This is a realistic developer mistake because it is common to validate filenames incompletely while assuming users will only request files inside the intended directory.

## Root cause

The server resolved the requested path without verifying that the resolved path stayed inside the `notes/` directory.

## Fix

After resolving the requested path, the secure version verifies that the resolved path is still inside the `notes/` directory before reading the file. Requests outside the sandbox are rejected.