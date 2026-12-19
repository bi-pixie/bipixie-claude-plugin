# BI Pixie for Claude

BI Pixie for Claude helps Claude answer questions about Power BI and Microsoft Fabric semantic models. Before Claude writes a query, it asks BI Pixie which measures, columns and values people actually use in their reports. Claude then starts from the fields the business relies on, and avoids look-alike measures and fields that nobody uses.

The plugin holds one skill and the hosted BI Pixie connector. It runs no code on your computer. It is free, and it works on every BI Pixie plan, Free included.

## What you need

- BI Pixie, in either of its two versions.
  - **BI Pixie Cloud**, at https://app.bipixie.com.
  - **The BI Pixie workload in Microsoft Fabric**, with a BI Pixie item in one of your Fabric workspaces. You do not need a BI Pixie Cloud account.
- Access in Power BI to the semantic models you want Claude to read. Claude reads and queries them as you, with your row-level security.

## How to use it

**Claude in the browser, Claude Desktop and Cowork.** Add the plugin from the Claude directory, then connect the BI Pixie connector when Claude asks, and sign in with your work account. Ask a question such as "What was revenue by region last quarter in the Sales semantic model?"

The **Use BI Pixie in Claude** card on the AI Assistants page shows the connector address for your account, in case Claude asks for one. In BI Pixie Cloud, the AI Assistants page is in the portal at https://app.bipixie.com. With the workload, open your BI Pixie item in Microsoft Fabric, and the AI Assistants page is in the item.

The plugin is for Claude in the browser, Claude Desktop and Cowork, where the hosted BI Pixie connector answers.

## What you can do from the BI Pixie card

Every answer comes with a BI Pixie card. From the card, you can rate the answer, add a comment, and send a validation request to the data owner. You can reply to or comment on your request, and withdraw or archive it. Validators can answer a request, send it to the account admins, or stop requests from a sender, which cannot be undone. Each of these is saved or sent only when you select it on the card.

## What data it keeps

The connector at `https://mcp.bipixie.com/mcp` runs each query in Power BI as you and sends the result back to Claude.

So that you can rate an answer or ask for validation, BI Pixie keeps each answer's query, a short summary of your question and the results for up to 24 hours. When you rate the answer or ask for validation, they are saved with your rating or request:

- When you rate the answer, they are kept with your rating and any comment you add.
- When you ask for validation, the data owner receives them, with your name and your note, in their validation inbox.

Your BI Pixie admins can read ratings, comments and validation requests, with your name, so they can improve the answers.

When you answer a benchmark from its short code, BI Pixie saves each answer and the query behind it, to score the benchmark you started. To find and fix problems, BI Pixie also notes which action ran, which measures and columns it used, and whether it worked.

Nothing from the plugin runs on your computer.

## Links

- Privacy policy: https://bipixie.com/privacy
- Terms of service: https://bipixie.com/terms-of-service
- Documentation for BI Pixie Cloud: https://bipixie.com/docs/cloud/ai-assistants/claude
- Documentation for the workload: https://bipixie.com/docs/fabric-workload/ai-assistants/claude
- Support: https://bipixie.com/support

## License

MIT. See `LICENSE`.
