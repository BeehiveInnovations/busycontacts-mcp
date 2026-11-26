# BusyContacts for Claude

BusyContacts for Claude lets Claude and other Model Context Protocol (MCP) assistants work with your contacts, tags, and address books in BusyContacts on your Mac. You can search contacts, check upcoming dates, review email and calendar activity metadata, create or edit cards and fields, organize tags and links, compare address books, or import and export vCards. For full setup steps and the 33-tool reference, see the [BusyContacts AI & MCP Server guide](https://www.busymac.com/docs/busycontacts/mcp/).

## Examples

- "List my BusyContacts address books and show which ones are writable."
- "Show upcoming birthdays and anniversaries over the next 30 days."
- "Add Ada Lovelace at Analytical Engines to my Work address book with her work email, and tag her Conference."

## Requirements

- macOS 13.5 or later
- BusyContacts for Mac open with **Automation** turned on in **BusyContacts > Settings > Automation**
- Claude Desktop, Claude Code, Codex, or another MCP client on the same Mac

## Setup

Automation is opt-in and off by default. Turn it on in **Settings > Automation**, and keep BusyContacts open while an assistant connects.

- **Direct HTTP:** **Claude Code**, **Codex**, and other Streamable HTTP clients connect directly from **Set Up an App**, with no plugin needed.
- **Claude plugin:** Clients that load a repository plugin can use this repository directly.
- **Claude Desktop extension:** When a `.mcpb` release is available on the [Releases page](https://github.com/BeehiveInnovations/busycontacts-mcp/releases), download and open it in Claude Desktop (0.11.0 or later).

To connect from another device or a cloud client, run your own HTTPS reverse proxy as explained in the [BusyContacts AI & MCP Server guide](https://www.busymac.com/docs/busycontacts/mcp/#remote).

## What the connector runs

The plugin starts one local MCP server, `server/BusyContactsMCPBridge`. This native macOS program is built by Beehive Innovations, signed with the Busy Apps FZE Developer ID, and notarized by Apple. Your client starts it with no arguments and talks to it over standard input and output.

It connects only to your running BusyContacts app on the same Mac by launching that signed app's `--mcp-stdio` helper solely to read its local Keychain access key and forward requests to BusyContacts' loopback (`127.0.0.1`) HTTP server. It does not open a window or contacts database, launch BusyContacts when closed or off, use Unix sockets, or make outbound Internet connections.

## Privacy and data

Turning **Automation** off stops the local server and revokes the access key immediately. BusyContacts never relays contacts through a BusyMac service.

Your existing permissions remain in effect: read-only address books stay read-only, excluded sources stay hidden, **My Notes** and **My Tags** stay out of results unless requested, and activity metadata (never message contents) is shared only while **Share contact activity with automation** is on in **Settings > Integrations**. Read-only tools are marked read-only; tools that replace, overwrite, or delete data are marked destructive.

BusyContacts returns only the contact data requested, which your AI provider handles under its own terms and privacy policy. Changes save in BusyContacts and sync through your accounts like edits made in the app.

## Source code

This repository contains the compiled connector and plugin files only. The BusyContacts source code is private.

## Privacy and support

- Privacy policy: https://www.busymac.com/privacy
- Documentation: https://www.busymac.com/docs/busycontacts/mcp/
- Support: https://www.busymac.com/docs/
- BusyContacts: https://www.busymac.com/busycontacts/
