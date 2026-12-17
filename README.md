# BI Pixie for Claude

BI Pixie for Claude helps Claude answer questions about Power BI and Microsoft Fabric semantic models. Before Claude writes a query, it asks BI Pixie which measures, columns and values people actually use in their reports. Claude then starts from the fields the business relies on, and avoids look-alike measures and fields that nobody uses.

The plugin holds one skill and the hosted BI Pixie connector. It runs no code on your computer. It is free, and it works on every BI Pixie plan, Free included.

## What you need

- BI Pixie, in either of its two versions. BI Pixie records how people use the reports built on your semantic models.
  - **BI Pixie Cloud**, at https://app.bipixie.com.
  - **The BI Pixie workload in Microsoft Fabric**, with a BI Pixie item in one of your Fabric workspaces. You do not need a BI Pixie Cloud account.
- Access in Power BI to the semantic models you want Claude to read. Claude reads and queries them as you, with your row-level security.

## How to use it

**Claude in the browser, Claude Desktop and Cowork.** Install the plugin, then connect the BI Pixie connector when Claude asks, and sign in with your work account. Ask a question such as "What was revenue by region last quarter in the Sales semantic model?"

The **Use BI Pixie in Claude** card on the AI Assistants page shows the connector address for your account, in case Claude asks for one. In BI Pixie Cloud, the AI Assistants page is in the portal at https://app.bipixie.com. With the workload, open your BI Pixie item in Microsoft Fabric, and the AI Assistants page is in the item.

**Claude Code.** Install the plugin with these two commands:

```
/plugin marketplace add bi-pixie/bipixie-claude-plugin
/plugin install bipixie@bipixie
```

With the plugin, Claude Code has the skill. The hosted BI Pixie connector answers only Claude's own cloud, so in Claude Code it shows as not connected. To let Claude Code read your semantic models and your BI Pixie usage, run the BI Pixie MCP server on your own computer. It is the MIT licensed `bipixie-mcp` package on PyPI, and the plugin does not install it. Run `az login`, then run `uvx bipixie-mcp setup` in a terminal. The guided setup signs you in, lets you pick your BI Pixie Dashboard semantic model, and writes the block to add to Claude Code. The full steps are in the MCP Server Setup guide: https://bipixie.com/docs/cloud/mcp-server for BI Pixie Cloud, and https://bipixie.com/docs/fabric-workload/ai-assistants for the workload.

## What data it sends

- **The hosted connector** sends your question's tool calls to BI Pixie at `https://mcp.bipixie.com/mcp`. BI Pixie runs the query in Power BI as you and returns the result to Claude. BI Pixie keeps a record of each query (which tool, which fields, how many rows) and never keeps the values it returns.
- **The plugin itself** runs nothing on your computer and installs nothing. If you add the BI Pixie MCP server to Claude Code yourself, it runs on your own computer and calls Power BI and the BI Pixie API directly, as you.
- **Whose activity BI Pixie records.** In the Power BI reports where your organization added BI Pixie's tracking pixels (Pixies), BI Pixie records how people use them: the pages they open, the visuals and filters they click, and the feedback they give. Your organization decides this and is responsible for telling those people. By default BI Pixie keeps no names: it counts people by a masked identifier, keeps only a hash of IP addresses and leaves out the values people select, and an administrator can delete one person's records.
- **Ratings and validation.** When you rate an answer, comment on it or ask a colleague to validate it, BI Pixie saves that question and answer in your BI Pixie account.
- **Usage data** comes back as counts and rankings. The skill tells Claude not to ask for the names of the people who viewed a report.
- **Changes** such as starting a benchmark always show a preview first, and run only after you agree.

## Links

- Privacy policy: https://bipixie.com/privacy
- Terms of service: https://bipixie.com/terms-of-service
- Documentation for BI Pixie Cloud: https://bipixie.com/docs/cloud/ai-assistants/claude
- Documentation for the workload: https://bipixie.com/docs/fabric-workload/ai-assistants/claude
- Support: https://bipixie.com/support

## License

MIT. See `LICENSE`.
