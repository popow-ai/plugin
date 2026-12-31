---
name: checking-popow-access
description: "Check which Popow account is signed in and whether its trial or plan gives access. Help restore the connection when it fails."
metadata:
  harness-level: L2
  layer: entity
---

**Progress.** For multi-step work, even if brief, show the user a task list first. Mark each item done as you finish it. For long tasks, give any time estimate from the tool or similar work up front and share progress and next steps at milestones or delays. Before drafting several pages, mention that similar drafts took a few minutes to write and check. Respect approvals.

# Check Popow access

Answer only the requested account or access question. When supporting another task, return the verified account, access status and any gaps to it. Keep the original request and the selected environment.

If tools are missing or unresponsive, go to **Restore the connection**. Otherwise start with **Check the connection**.

## Check the connection

Call this plugin's own whoami once. Only pass `include_access: true` when the user asks about access, credits, a trial or a plan, including the standard opening request, and the tool supports it. Omit it for login alone. Mention other connections only on request. If `authenticated: false`, or whoami is missing and the host marks this server as needing sign-in, go to step 3 of **Restore the connection**. Check the trial or plan after sign-in. Neither the host’s “Connected” label nor a tool list proves the account is signed in. A timeout alone does not prove sign-out.

If `authenticated: true`, name the verified account in one line. For a requested access check, use `plugin_access.status`:

- `trial_active`: the account is on the free trial, free credits to try Popow. Do not lead with an end date; give `trial_ends_at` only when the user asks when the credits expire.
- `plan_active` or `access_granted`: the account can use Popow. Only a returned `plan` confirms a subscription and its details. With no `plan`, paid subscription status remains unknown.
- `trial_expired` or `no_access`: say the trial ended (only for `trial_expired`) or that the account has no trial or plan, and link to the returned `billing_url` to choose a plan with the same account.
- `unknown` or no `plugin_access`: say login is confirmed but the trial or plan could not be checked, and point to `billing_url` if returned.

Showing videos, reading results already returned, managing your saved list and whoami keep working without a trial or plan. When a paid call is refused before it runs with "needs N, M remain", relay those numbers, the refill date when it gives one, and the Billing link, and offer the free tools. The user chooses whether to subscribe. Never start checkout or run a search as an access check.

## Restore the connection

1. **Check updates first when tools are missing, incompatible or unresponsive.** Inspect the installed plugin's source and version through the current host and use that source's supported update action, keeping its marketplace or app identity, branch, MCP URL and environment. Never compare Local or Dev against Prod, or downgrade a private app-backed copy to match the public version. If the version cannot be confirmed, say so and continue with sign-in.
2. **Check login once.** Follow **Check the connection**. If the host blocks MCP startup or tool exposure, use its connection status or error instead of calling whoami again.
3. **Start sign-in.** Use one path for the current host and this plugin's own server only (for example `popow-local` for Popow (Local)). Start the login command when terminal access permits it and you can keep it running while the user signs in. Otherwise give the user the exact next action. Do not name buttons the host does not show.
   - Claude desktop: the session's Connectors panel → this server's Authenticate → Connect, then Reconnect once the browser says sign-in is complete.
   - Claude Code in a terminal: For a directly installed plugin, run `claude mcp login plugin:popow:popow` in an interactive terminal. If the command is unavailable or the plugin is synced, open `/mcp`, select this server, and choose Authenticate or Re-authenticate. Run `/reload-plugins` first if the server is missing from the current interactive session.
   - Claude web: the plugin's Connectors → Connect → Sign in now → Use your own OAuth client, with this connection's `oauth.clientId` from the installed package and an empty secret. If whoami stays false, Disconnect → Connect once.
   - Codex: run `codex -c mcp_oauth_callback_port=39603 mcp login popow`. Run `codex mcp logout popow` first only when a saved credential fails to refresh.
   - ChatGPT: its Reconnect prompt, or the app's connection settings.

   Ask the user to finish sign-in and consent in their browser. If the browser does not open, give them the sign-in URL only while the login command is still running. Never ask them to paste passwords, tokens or callback URLs. Keep the task pending until they finish.
4. **Check and resume.** Refresh the host's tools or start a new session if required. Repeat **Check the connection** once, including the trial or plan check for a first-use or plan request. Once sign-in is confirmed, retry the original task once. Report success only from the actual result in that host; a sign-in success page is not proof.

Never add a second connector or MCP server for Popow, switch a connection's MCP URL (including to the frozen review connection), or replace an app reference with a raw MCP entry. If OAuth settings cannot be edited, explain that the host needs the connector removed and added again, and confirm who uses it before removing a shared one.

For an owned ChatGPT app-backed plugin, update skills with host-native editing tools, keeping its plugin ID, app reference and permissions. If complete source files are unavailable, ask for the published archive as described in the install guide; do not rebuild skills from search snippets. If tool names or schemas are stale, use **Refresh tools** in its connection settings and start a new conversation; updating skill files alone does not refresh them. Web chat never receives terminal commands.

Update commands for a direct CLI installation of the published Prod package `popow@popow` only (account-synced and directory copies keep their own source's update action):

- Codex: `codex plugin marketplace upgrade popow`, then `codex plugin add popow@popow --json`.
- Claude Code: `claude plugin marketplace update popow`, then `claude plugin update popow@popow`.

If version and login checks pass but a request still fails, report the exact error as a service or connection failure. Stop after one recovery attempt. Do not repeatedly update, clear credentials or ask for sign-in.

## Anti-Patterns

- Treating zero search matches as a connection failure.
- Claiming a different host's login or search proves this host works.
