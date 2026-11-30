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

This source is version 0.1.3. Maintainers can build provider-specific ZIPs from
the same public source with the [packaging guide](../../publication/STORE-READINESS.md).

## Terms and support

The [ABIGAIL Proprietary Plugin License](LICENSE.md) governs this package. The
[service terms](https://abigail.app/legal/terms-of-service.html) and
[privacy policy](https://abigail.app/privacy) govern your Abigail account.
Contact support@abigail.app for help connecting.
