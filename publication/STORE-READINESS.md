# Build the Abigail plugin package

Use the public source under `plugins/abigail`. Install Python's `jsonschema`
dependency and save the current
[plugin schema](https://agent-plugins.org/schemas/1.0.0/plugin.schema.json) and
[MCP schema](https://agent-plugins.org/schemas/1.0.0/mcp.schema.json) as
`plugin.schema.json` and `mcp.schema.json` in one directory outside the package.

From the repository root, run the builder for the target you need. Substitute
your output and schema directory paths.

```bash
python publication/build_package.py --target portable --output /path/abigail-portable.zip --schema-dir /path/schemas
python publication/build_package.py --target openai --output /path/abigail-openai.zip --schema-dir /path/schemas
```

Both ZIPs contain the same skill, proprietary license, and square PNG. The
OpenAI ZIP also adds the documented OAuth dynamic registration extension
to its `mcp.json`. Both use `https://mcp.abigail.app/mcp` as the server URL.
The OAuth resource identifier is `https://mcp.abigail.app`.

The builder writes a SHA-256 receipt next to each ZIP. It checks the portable
source against the Agent Plugins schemas and the OpenAI MCP extension against
a separate local contract. Provider scans, sign-in and tool review are separate
steps. Keep account details and reviewer materials outside the public source
and ZIPs.

## Claude

Use the [directory developer portal](https://claude.ai/directory/manage).
For the server, choose **MCP connector**. Afterward, submit **Plugin bundle**
from the same organization, using the public GitHub repository and the
`plugins/abigail` folder. Both entries use the same MCP URL. Follow the
[Claude publishing guide](https://claude.com/docs/directory/publish) for review
and pairing.

## ChatGPT and Codex

Use the [OpenAI Plugins portal](https://platform.openai.com/plugins) and choose
the owning organization, project, and verified developer identity. Use the
OpenAI ZIP and the remote **With MCP** route. The public template uses the
Abigail brand. The publisher's submission materials must match the verified
identity. Follow the [OpenAI submission guide](https://developers.openai.com/plugins/deploy/submission)
for domain verification, tool scanning, and review.
