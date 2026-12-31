# Install Popow

Choose your app and sign in with your Popow account. If Popow is already installed,
open its existing connection. For CLI installs, keep the login command running until
you complete sign-in and consent in the browser. Open the URL printed by the command if needed.

## Claude web, desktop, Cowork and Claude Code

We recommend the Popow connector on Claude. The plugin package is the alternative.

### Popow connector (recommended)

Open [Popow in Claude](https://claude.ai/directory/popow), select **Connect**, and sign in.
The connector always gives Claude Popow's tools. Claude Code and Claude chats that
[load skills from connectors](https://claude.com/docs/connectors/building/skills) also get
Popow's skills from the server; in chats they can take a day to appear. Elsewhere, Popow's
tools give Claude the steps of each workflow.

Claude Code signed in with the same claude.ai account lists the connector in `/mcp`.
To add it from the terminal instead, run the command below and finish on claude.ai as it prints.
Then run `/reload-plugins` or start a new session.

```bash
claude mcp add --web popow https://mcp.popow.ai/mcp
```

### Popow plugin package

The plugin package copies Popow's skills into your Claude account or computer. They stay at the
installed version until you update the plugin, as described in [Updates](#updates).

- **Claude web, desktop Chat and Cowork:** On the [Plugins page](https://claude.ai/plugins), select **Add → Add marketplace → Add from a repository**, paste `https://github.com/popow-ai/plugin` and select **Sync**. Select **View Popow → Add**, then connect Popow in the plugin's **Connectors** section and sign in. If Claude asks for **Use your own OAuth client**, enter `b459679b-695c-4f8c-bd33-c901f8156c41` and leave the secret empty.
- **Claude Code:** If Popow is already synced from your Claude account, use that installation. For a direct CLI installation, run:

  ```bash
  claude plugin marketplace add popow-ai/plugin
  claude plugin install popow@popow --scope user
  claude mcp login plugin:popow:popow
  ```

  For a synced installation or if the login command is unavailable, use **/mcp → Popow → Authenticate**.
  If tools or skills are missing, run `/reload-plugins`. In the same session, ask:

  ```text
  /popow:getting-started-with-popow Check my Popow connection and show me where to start.
  ```

The Claude mobile apps cannot add plugins. Add Popow on the web or in the desktop app. Its skills then also work in mobile chats.

### Check the connection

Ask Claude to run Popow’s `whoami`. If it returns `authenticated: false`, open the same connector and reconnect.

## Codex CLI and desktop Code/Work

```bash
codex plugin marketplace add popow-ai/plugin
codex plugin add popow@popow --json
codex -c mcp_oauth_callback_port=39603 mcp login popow
```

In the ChatGPT desktop app, if Settings shows Popow as signed out, you can also
go to **Settings → MCP servers → From plugins → popow → Authenticate**.

After sign-in, start a new Codex conversation for the first use and ask:

```text
$popow:getting-started-with-popow Check my Popow connection and show me where to start.
```

## ChatGPT web and desktop Chat

1. Open the [Popow plugin page in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af9a0bf0d5881919082b127f5167d5e).
2. Select **Install plugin** if shown. Select **Connect** if prompted, then sign in to Popow or create an account.
3. Return to ChatGPT, select Popow in your conversation, and ask: **“What can I do with Popow?”**

## Updates

- **Claude connector:** nothing to update. Popow updates the server with each stable release.
- **Claude plugin package on web/desktop:** keep marketplace **Sync automatically** on.
- **Claude plugin package in Claude Code, direct CLI install:** open `/plugin → Marketplaces → popow → Enable auto-update`.
- **Codex CLI:** the registered Git marketplace refreshes at startup.

After updating in Claude Code, run `/reload-plugins` in your interactive session
or start a new session. In other apps, start a new session after updating.
For manual CLI updates:

```bash
# Codex
codex plugin marketplace upgrade popow
codex plugin add popow@popow --json

# Claude Code
claude plugin marketplace update popow
claude plugin update popow@popow
```

## Ask your assistant to set up Popow

```text
Follow https://raw.githubusercontent.com/popow-ai/plugin/main/install.md for my app. Start sign-in and verify my connection with whoami.
```

[Support](https://popow.ai/support) · [Privacy Policy](https://popow.ai/privacy) · [Terms of Service](https://popow.ai/terms)
