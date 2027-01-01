# Grove: AI plugin

Connect Claude, Codex or Cursor to your firm in [Grove](https://www.grove.tax). Then ask about your work, or have it done, in plain words:

- "Which returns are waiting on clients, and who needs follow-up first?"
- "Send the clients on that list a document reminder."
- "Add the 2025 property tax bill to Dana's checklist and let her know."
- "What did this client tell us in their interview?"

You sign in with your own Grove account, so there are no API keys. Your assistant works in your firm with your permissions: it can see and change only what you can.

The plugin has two parts: the **connector**, which reaches Grove, and the **skill**, which teaches your assistant how to use it well.

## Install in Claude (web and desktop)

**On a Pro or Max plan**, or any plan you use on your own:

1. Open [**Customize > Plugins**](https://claude.ai/customize/plugins).
2. Choose **Add > Add marketplace** and enter `grove-tax/grove-mcp`.
3. Select **Grove**, then **Add**.
4. Open the plugin's **Connectors** section, connect Grove, and sign in.

**On a Team or Enterprise plan**, an Owner adds the connector for everyone first:

1. An Owner opens **Organization settings > Connectors**, chooses **Add > Custom > Web**, and enters `https://app.grove.tax/api/mcp`.
2. Each person then opens **Customize > Connectors**, connects Grove, and signs in with their own Grove account.
3. To give everyone the skill too, the Owner adds this repository under **Organization settings > Plugins & skills**. If your organization allows it, people can also add the plugin themselves with the steps above.

**To use the connector without the plugin**, open **Customize > Connectors**, choose **Add > Add custom connector**, and enter `https://app.grove.tax/api/mcp`.

## Install in Claude Code

```
/plugin marketplace add grove-tax/grove-mcp
/plugin install grove@grove
/reload-plugins
```

Then run `/mcp`, choose Grove, and sign in.

## Install in Codex

```bash
codex plugin marketplace add https://github.com/grove-tax/grove-mcp.git
```

Then install **Grove** from the Plugins panel. You sign in the first time it uses Grove.

For the connector alone, add this to `~/.codex/config.toml`:

```toml
[mcp_servers.grove]
type = "http"
url = "https://app.grove.tax/api/mcp"
```

## Install in Cursor

Add `https://app.grove.tax/api/mcp` as an MCP server in Cursor's settings. For the skill, copy `plugins/grove/skills/grove/` into `~/.cursor/skills/`, or your project's `.cursor/skills/`.

## Update the plugin

Grove's tools update by themselves: your assistant always sees the current ones. The skill updates with the plugin.

- **Claude (web and desktop):** open the plugin in **Customize > Plugins** and choose **Check for updates**, or turn on **Sync automatically** for the marketplace.
- **Codex:** run `codex plugin marketplace upgrade`.
- **Claude Code:** run these in your terminal, then `/reload-plugins` in any open session. To get updates automatically, open `/plugin`, go to **Marketplaces**, select **grove**, and turn on auto-update.

  ```bash
  claude plugin marketplace update grove
  claude plugin update grove@grove
  ```

**Updating from version 0.1?** That version could save a list of your clients to `~/grove/clients.md` or `./grove-clients.md`. Grove no longer uses the file, so you can delete it.

## Check that it works

Ask your assistant:

> Who am I signed in as in Grove, and what needs me today?

It should name you and your firm, then list your firm's work.

## What it can do

- **Find and read:** your firm's work and its status, clients, checklists, messages, interviews, documents by name, delivery and activity.
- **Change:** checklists, statuses, deadlines, preparers, notes, document details and client records; start a new client, tax return or other engagement (bookkeeping, payroll, extensions, amendments, IRS notices and more).
- **Manage engagements:** create engagements from templates, link engagements to parents, edit due dates, work with recurring series.
- **Reach clients:** portal invitations, document reminders, checklist notices and portal messages. The skill tells your assistant to contact only the clients you name or approve, and to show you any message it wrote before sending it.
- **If your firm has them on:** Drake and Lacerte backup imports, and AI Prep.

It can't text or call a client, open or download a document, or show full SSNs, bank details, or the income and deductions on a return. For those it links you to the page in Grove.

Tool names use the canonical engagement-first style (such as `list_engagements`, `get_engagement`). The older `*_return*` names (`list_returns`, `get_return`, etc.) still work for backward compatibility.

## More than one firm

If you work in more than one Grove firm, your assistant asks which one at the start of a conversation, and each request works only in the firm you named. To keep a connection in one firm, add that firm's short name from its Grove web address: `https://app.grove.tax/api/mcp?firm=your-firm`. Ask "which Grove firms can I connect to?" for the exact addresses.

## Troubleshooting

- **"None of your Grove firms has MCP turned on for you."** You're signed in, but the connector isn't on for your firm, or for you. Email [support@grove.tax](mailto:support@grove.tax).
- **You're signed in to the wrong account or firm.** Sign out of Grove in your browser, then disconnect and reconnect the connector with the email you use for Grove.
- **You can't add the connector in Claude.** On Team and Enterprise plans, only an Owner can add it. Ask yours to follow the steps above.
- **Your assistant says Grove can't do something in the list above.** Update the plugin, then start a new conversation.

## For contributors

```
.claude-plugin/marketplace.json    Claude marketplace: lists the plugin
.agents/plugins/marketplace.json   Codex marketplace: lists the plugin
AGENTS.md                          Short fallback for Codex without the plugin
plugins/grove/
  .claude-plugin/plugin.json       Claude manifest
  .codex-plugin/plugin.json        Codex manifest
  .mcp.json                        The connector's address
  skills/grove/                    The skill
```

- **Raise `version` in both `plugin.json` files with every change.** Installed copies update only when it changes.
- Describe how to choose and order tools, not their arguments. Each tool's own description already covers those and stays current.
- To test against another server, change the address in your installed copy of `.mcp.json`. Don't commit it.

## License

MIT
