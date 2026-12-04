---
name: getting-started-with-popow
description: "Use at the start of a Popow conversation, when the user asks what Popow can do, how to start, or whether they are signed in or have a free trial or subscription, and when Popow tools are missing, whoami reports not signed in, authentication fails, a plugin version is incompatible, or Popow does not respond. Check the connection, then start the user's first task or retry the original one."
metadata:
  harness-level: L2
  layer: entity
---

# Get started with Popow

Get the user connected and doing their first piece of work. Run only the branch that applies:

- The user asks about login, their free trial or subscription: **Check the connection** and guide them through the next step for that account. Offer a first task only if they also asked how to start.
- The user already asked for a specific task, or a Popow call failed: connect if needed, then continue that request with its matching skill. Do not introduce Popow or ask what they want.
- The user asks what Popow can do, how to start, or opens with only "Popow": connect, then **Choose the first task**.
- Tools are missing, sign-in fails or Popow does not respond: **Restore the connection**.

Use the user's explicit language choice first, then the language of the preceding conversation. For an opening request to check login, trial or plan access and get started, choose the reply language **after** whoami. If `ui_locale` is `ko`, write the entire reply in Korean, including guidance and examples, even when that opener is in English. Otherwise use the host's preferred language if available, or the opener's language.

Never end with only "Popow is not connected" or ask the user to repeat a request. Keep their original request and the selected environment throughout.

## Check the connection

Call this plugin's own whoami once. For first use or a trial or subscription question, pass `include_access: true` if its tool schema supports it. For other connection checks, omit it. Mention other connections only on request. If `authenticated: false`, or whoami is missing and the host marks this server as needing sign-in, go to step 3 of **Restore the connection**. Check the plan after sign-in. Neither the host’s “Connected” label nor a tool list proves the account is signed in. A timeout alone does not prove sign-out.

If `authenticated: true`, name the verified account in one line. For first use or a plan check, use `plugin_access.status` to explain the access available to this Popow account:

- `trial_active`: say the free trial is active and give the end date from `trial_ends_at` if returned.
- `plan_active`: say a workspace plan gives this account access to Popow. For `access_granted`, say the account already has access. In either case they can start using Popow; neither status identifies the selected workspace or establishes that the user personally pays.
- `trial_expired` or `no_access`: say the trial ended only for `trial_expired`. For `no_access`, say the account currently lacks access. Link to the returned `billing_url` so they can check options with the same account; if they cannot manage the workspace plan, direct them to their workspace admin. Pause the task until access is available.
- `unknown` or an older response without `plugin_access`: say login is confirmed and the plan could not be verified. Point to the returned Billing link, or to Billing in their workspace if there is no link.

The user chooses whether to start a trial or subscribe. Never enroll them, start checkout, or run a search as an access check.

## Choose the first task

Say in two or three sentences what Popow does with the tools this host actually exposes, not generic assistant abilities: it finds short-form reference videos from a description or a TikTok or Reels link, in its library and live on TikTok and Instagram when connected, reads highly liked comments, researches why customers buy or hesitate, saves videos and creators with notes, and shows videos as playable cards. Leave out what the exposed tools cannot do.

Then ask one short question about what they are making, with up to four starting points. Each starting point is one line plus a request they can copy with their own product swapped in:

| Starting point | Example request | Skill |
|---|---|---|
| Find reference videos | Find TikTok videos showing sunscreen as a makeup-prep step. | finding-references |
| Understand a video they have | What makes this video work? [TikTok or Reels link] | starting-from-a-video |
| Learn what viewers say | Find the most liked comments about sunscreen white cast. | finding-comments |
| Understand customers first | Why do people hesitate to buy tinted sunscreen in the US? | understanding-customers |

Recommend the one that fits what the user has already said. If they have saved videos, offer viewing-saved-videos instead of one row. When they answer, hand the request to that skill unchanged.

Do not run a search, read comments or save anything just to demonstrate Popow; searches use the user's account and onboarding does not authorize saves. Do not list every skill or tool, name a skill the host does not have, or re-introduce Popow later in the conversation.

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
4. **Check and resume.** Refresh the host's tools or start a new session if required. Repeat **Check the connection** once, including the access check for a first-use or plan request. Once sign-in is confirmed, retry the original task once unless whoami reported that access is blocked. Report success only from the actual result in that host; a sign-in success page is not proof.

Never add a second connector or MCP server for Popow, switch a connection's MCP URL (including to the frozen review connection), or replace an app reference with a raw MCP entry. If OAuth settings cannot be edited, explain that the host needs the connector removed and added again, and confirm who uses it before removing a shared one.

For an owned ChatGPT app-backed plugin, update skills with host-native editing tools, keeping its plugin ID, app reference and permissions. If complete source files are unavailable, ask for the published archive as described in the install guide; do not rebuild skills from search snippets. If tool names or schemas are stale, use **Refresh tools** in its connection settings and start a new conversation; updating skill files alone does not refresh them. Web chat never receives terminal commands.

Update commands for a direct CLI installation of the published Prod package `popow@popow` only (account-synced and directory copies keep their own source's update action):

- Codex: `codex plugin marketplace upgrade popow`, then `codex plugin add popow@popow --json`.
- Claude Code: `claude plugin marketplace update popow`, then `claude plugin update popow@popow`.

If version and login checks pass but a request still fails, report the exact error as a service or connection failure. Stop after one recovery attempt. Do not repeatedly update, clear credentials or ask for sign-in.

## Anti-Patterns

- Treating zero search matches as a connection failure.
- Claiming a different host's login or search proves this host works.
