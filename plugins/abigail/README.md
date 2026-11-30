# Abigail for Claude, ChatGPT and Codex

This package adds an Abigail prosecution skill and connects your assistant to
the remote MCP server at `https://mcp.abigail.app/mcp`. The server registers 58
tools for docket review, prior art research, Office Action responses, and
new application drafting. You review the documents and file in Patent Center.

## Connect your account

Use the [connection guide](https://abigail.app/integrations/mcp) to add Abigail
to your assistant and sign in through OAuth. To evaluate the local package in
Claude Code, run these commands from the repository root.

```bash
claude plugin validate --strict ./plugins/abigail
claude --plugin-dir ./plugins/abigail
```

Use `/mcp` to check the connection and sign in if prompted. Then open the Abigail
prosecution skill and ask to see your docket.

## What Claude sends and receives

When you use a tool, Claude sends its inputs to the Abigail MCP endpoint. The
result comes back to Claude and can include case records, draft text, or a
document link. When a tool runs metered work or changes a draft, the skill asks
you to confirm the action first.

## Try it with sample matters

Use a demo account with synthetic data. Open the sample docket, response matter,
or drafting session before asking for the corresponding lookup.

- "Show my Abigail docket and identify the sample matters."
- "For the sample Office Action I selected, show which issues still need review."
- "Open the saved draft in the sample application session I selected and list its sections."

This source is version 0.1.3. See the
[public repository](https://github.com/Abigail-AI-Patent-Assistant/docs)
for packaging instructions.

## Terms and support

The [ABIGAIL Proprietary Plugin License](LICENSE.md) governs this package. The
[service terms](https://abigail.app/legal/terms-of-service.html) and
[privacy policy](https://abigail.app/privacy) govern your Abigail account.
Contact support@abigail.app for help connecting.
