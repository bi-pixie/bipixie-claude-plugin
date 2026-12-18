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

## What data it keeps

- **Your chats stay in Claude.** BI Pixie does not store your questions, Claude's answers or the data Power BI returns. The connector at `https://mcp.bipixie.com/mcp` runs each query in Power BI as you and returns the result to Claude. BI Pixie's service logs note only which tool ran, the measure and column names a query used, and how many rows came back, never your question, the answer, a data value or who asked.
- **BI Pixie saves something only when you choose to share it.** When you rate an answer, BI Pixie keeps the question and the answer with your rating, and any comment you add. When you ask for validation, BI Pixie sends the question, the answer, the query Claude ran and your note to your team's validator, so they can check it. Your BI Pixie admins can read these ratings, comments and requests, with your name, and the card tells you so first.
- **Changes** such as starting a benchmark always show a preview first, and run only after you agree.
- **The plugin itself** runs nothing on your computer and changes nothing there.

## Links

- Privacy policy: https://bipixie.com/privacy
- Terms of service: https://bipixie.com/terms-of-service
- Documentation for BI Pixie Cloud: https://bipixie.com/docs/cloud/ai-assistants/claude
- Documentation for the workload: https://bipixie.com/docs/fabric-workload/ai-assistants/claude
- Support: https://bipixie.com/support

## License

MIT. See `LICENSE`.
