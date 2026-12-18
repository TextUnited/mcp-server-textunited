# TextUnited MCP Server

[![MCP](https://img.shields.io/badge/MCP-compatible-blue)](https://modelcontextprotocol.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[TextUnited](https://www.textunited.com/) is an enterprise language layer that uses the risk level your team sets to determine how each translation is produced and reviewed. It applies your approved terminology and style guides across translation workflows, including AI translation.

The TextUnited Model Context Protocol (MCP) server connects compatible AI assistants to your TextUnited account. Your assistant can look up approved terms, use your language resources to translate text and files, check translation quality, and create or track translation projects. Available actions depend on your TextUnited permissions and MCP client.

## What you can do

| Area | Examples |
| --- | --- |
| Terminology | Find approved terms by language and domain, check term status, and manage concepts, terms, domains, and tags with write access. |
| Style guides | Read style guides and language variants. Create or update them with write access. |
| Text translation | Translate text into one or more target languages. Use your company’s translation memory and select terminology, a domain, or a style guide as appropriate. |
| File translation | Upload supported files, check processing status, and download the translated results as a ZIP. |
| Translation projects | Create multilingual projects from prepared files and check project status and progress. |
| Translation quality | Evaluate a source and translation pair against a style guide and quality profile. Use the results to inform human review. |

## Quick start

1. Add a remote MCP server in your client. Use `https://mcp.textunited.com/mcp` as the server URL and **Streamable HTTP** as the transport. Some clients label it **HTTP**.
2. Choose OAuth or a personal access token, depending on what your client supports.
3. Verify access with an account-specific request. Try asking, “List the terminology domains in my TextUnited account.” A successful response to a general language-list request only verifies that the client can reach the server.

### OAuth

If your client supports OAuth for remote MCP servers, select OAuth when you add the server, then sign in to TextUnited and authorize access. For ChatGPT, custom MCP availability and actions depend on your plan, workspace settings, and TextUnited permissions.

### Personal access token

1. Sign in to [TextUnited](https://app.textunited.com/) and go to **Account → Security & access → API tokens**.
2. Create a personal access token with the scopes required for your workflow. Start with `assets:read` for the terminology example above.
3. Copy the token when it is displayed and configure your client to send it as a Bearer token.

```http
Authorization: Bearer tu_pat_YOUR_TOKEN_HERE
```

For client-specific setup, see [Connect the TextUnited MCP server to your AI tools](https://www.textunited.com/en/blog/connecting-the-textunited-mcp-server).

## Token scopes

| Scope | Use |
| --- | --- |
| `assets:read` | Look up terminology and style guides. |
| `assets:write` | Manage terminology and style guides. |
| `projects:read` | List translation projects and check their details and progress. |
| `projects:write` | Upload documents, submit file translations, and create translation projects. |

The client discovers tools available to the connected account. For a lookup-only workflow, start with read access. For translation and quality workflows, check the tools available to your connection. See [API authentication and scopes](https://docs.textunited.com/docs/authentication) for general token guidance.

## Example prompts

**Check terminology before publishing**

> Find the approved German term for “Feature name” in our product terminology. Show the domain and term status.

**Translate with company language resources**

> Translate this release note into German. Use our product terminology and German style guide. List any terms that need clarification.

**Check a translation**

> Evaluate this German translation against the source and our German style guide. Flag issues that a reviewer should check.

**Track a project**

> Find the translation project named “Product manual update.” Summarize its status and progress for each target language.

## Troubleshooting

- **Connection fails.** Check that the client supports remote MCP over HTTP, that the URL includes `/mcp`, and that custom MCP servers are allowed in your workspace.
- **The server connects, but account data is unavailable.** Check the connected TextUnited account, token expiry, and scopes.
- **An expected action is missing.** Check the tools listed by your client and the permissions granted to the connection.

## Resources

- [TextUnited MCP overview](https://www.textunited.com/en/mcp-server)
- [MCP connection guide](https://www.textunited.com/en/blog/connecting-the-textunited-mcp-server)
- [TextUnited API documentation](https://docs.textunited.com/docs/introduction)
- [TextUnited n8n community node](https://github.com/TextUnited/n8n-nodes-textunited) for automated workflows
- [Contact TextUnited support](mailto:support@textunited.com)

## License

[MIT](LICENSE) © TextUnited
