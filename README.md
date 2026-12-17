# mcp-server-textunited

> **TextUnited MCP Server** — translation project management, terminology, document translation and text quality tools for AI agents.

[![MCP](https://img.shields.io/badge/MCP-compatible-blue)](https://modelcontextprotocol.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[TextUnited](https://www.textunited.com) is a professional translation management platform. This MCP server exposes its core capabilities as tools so that AI agents (Claude, Cursor, Copilot and others) can manage translation projects, search terminology databases, translate documents and evaluate text quality — directly from a conversation.

---

## Quick start

### 1. Get a Personal Access Token

Sign in to [app.textunited.com](https://app.textunited.com), go to **Settings → API & Integrations → Personal Access Tokens**, and create a token with the scopes your use case requires (see [Scopes](#scopes) below).

Tokens start with `tu_pat_` and are valid for up to 365 days.

### 2. Add the server to your MCP client

**Claude Desktop** (`~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "textunited": {
      "type": "streamable-http",
      "url": "https://mcp.textunited.com/mcp",
      "headers": {
        "Authorization": "Bearer tu_pat_YOUR_TOKEN_HERE"
      }
    }
  }
}
```

**Cursor** (`.cursor/mcp.json` in your project, or global `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "textunited": {
      "type": "streamable-http",
      "url": "https://mcp.textunited.com/mcp",
      "headers": {
        "Authorization": "Bearer tu_pat_YOUR_TOKEN_HERE"
      }
    }
  }
}
```

**VS Code / GitHub Copilot** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "textunited": {
      "type": "http",
      "url": "https://mcp.textunited.com/mcp",
      "headers": {
        "Authorization": "Bearer tu_pat_YOUR_TOKEN_HERE"
      }
    }
  }
}
```

---

## Scopes

Each Personal Access Token carries one or more scopes. Request only the scopes your agent needs.

| Scope | Access |
|-------|--------|
| `projects:read` | List and read translation projects |
| `projects:write` | Create translation projects, upload and translate documents |
| `assets:read` | Read terminology databases, style guides, quality skills |
| `assets:write` | Create and update terminology, domains, style guides |
| `admin:read` | List users and agencies in your account |
| `admin:write` | Manage users and agencies |

---

## Tools

### Reference data (no scope required)

| Tool | Description |
|------|-------------|
| `list_languages` | All supported languages with numeric IDs — used throughout as `languageId` |
| `list_countries` | All supported countries with IDs |
| `list_currencies` | All supported currencies with IDs |

### Translation projects

Requires `projects:read` or `projects:write`.

| Tool | Scope | Description |
|------|-------|-------------|
| `list_projects` | read | List your translation projects, newest first, with pagination |
| `get_project_details` | read | Full details of one target-language project: languages, state, progress, team, documents, work packages |
| `create_multilingual_project` | write | Create a multilingual project from an uploaded source batch |
| `get_project_creation_guide` | read | Step-by-step workflow guide — read this before preparing a creation request |
| `list_project_scenarios` | read | Translation scenarios: human translation, machine translation, proofreading combinations |
| `list_project_states` | read | Project state identifiers for filtering |
| `list_project_creation_states` | read | Valid initial states for project creation |
| `list_file_project_processes` | read | Optional automated processes (quality evaluation, glossary translation) |
| `list_quality_report_actions` | read | Decisions available after a quality evaluation process |

### Document upload & translation

Requires `projects:write`.

| Tool | Description |
|------|-------------|
| `get_document_translation_guide` | Workflow guide — read before uploading documents |
| `create_convert_batch_upload` | Start a new document upload batch |
| `add_convert_batch_file` | Add a file to an upload batch |
| `get_convert_batch_status` | Check conversion progress |
| `wait_for_convert_batch` | Wait for a batch to finish conversion |
| `translate_convert_batch` | Submit a converted batch for translation |

### Terminology (concepts & domains)

Requires `assets:read` or `assets:write`.

| Tool | Scope | Description |
|------|-------|-------------|
| `list_domains` | read | List terminology domains (subject areas) |
| `create_domain` | write | Create a terminology domain |
| `rename_domain` | write | Rename a domain |
| `set_domain_state` | write | Activate or deactivate a domain |
| `search_concepts` | read | Full-text search across terminology entries |
| `get_concept` | read | Retrieve one terminology concept with all its terms |
| `create_concept` | write | Create a new terminology concept with terms |
| `update_concept` | write | Update an existing concept |
| `delete_concept` | write | Delete a concept |
| `list_concept_classes` | read | Concept class identifiers |
| `list_concept_imports` | read | List past bulk terminology imports |
| `list_term_statuses` | read | Term status identifiers (Approved, Deprecated, …) |
| `list_term_genders` | read | Term gender identifiers |
| `list_term_numbers` | read | Term number (singular/plural) identifiers |
| `list_term_parts_of_speech` | read | Part-of-speech identifiers |
| `list_tags` | read | Terminology tags |
| `create_tag` | write | Create a terminology tag |
| `get_terminology_regex_help` | read | Regex syntax reference for terminology matching rules |

### Style guides

Requires `assets:read` or `assets:write`.

| Tool | Scope | Description |
|------|-------|-------------|
| `list_style_guides` | read | List style guides in your account |
| `get_style_guide` | read | Retrieve one style guide |
| `create_style_guide` | write | Create a style guide from a template |
| `update_style_guide` | write | Update a style guide |
| `delete_style_guide` | write | Delete a style guide |
| `get_style_guide_variant` | read | Retrieve one language variant of a style guide |
| `create_style_guide_variant` | write | Create a language variant |
| `update_style_guide_variant` | write | Update a language variant |
| `delete_style_guide_variant` | write | Delete a language variant |
| `list_style_guide_statuses` | read | Style guide status identifiers |
| `list_style_guide_templates` | read | Available templates for new style guides |
| `get_style_guide_template` | read | Retrieve one template |

### Translation quality

Requires `assets:read` or `assets:write`.

| Tool | Scope | Description |
|------|-------|-------------|
| `evaluate_translation_quality` | read | Score a translation against a style guide and skill profile |
| `list_skills` | read | List quality skill profiles available in your account |
| `run_skill_report` | read | Run a quality report for a skill profile |
| `get_skill_report` | read | Retrieve a previously run skill report |

### Machine translation

Requires `assets:read`.

| Tool | Scope | Description |
|------|-------|-------------|
| `translate_text` | read | Translate a text string into one or more target languages |

### Account management

Requires `admin:read` or `admin:write`.

| Tool | Scope | Description |
|------|-------|-------------|
| `list_users` | read | List users in your account |
| `list_agencies` | read | List translation agencies connected to your account |

---

## Example workflows

### Translate a document end-to-end

```
1. get_document_translation_guide   → read the workflow
2. list_languages                   → find source and target language IDs
3. create_convert_batch_upload      → start an upload
4. add_convert_batch_file           → upload the file
5. wait_for_convert_batch           → wait for conversion to finish
6. get_project_creation_guide       → read the project creation workflow
7. create_multilingual_project      → create the project
8. get_project_details              → track progress
```

### Search and update terminology

```
1. list_languages                   → find language ID
2. list_domains                     → pick the right subject area
3. search_concepts                  → find existing entries
4. get_concept                      → inspect one entry
5. update_concept                   → correct a term or add a language
```

### Evaluate translation quality

```
1. list_skills                      → find the quality profile
2. list_style_guides                → find the style guide
3. evaluate_translation_quality     → score source + translation pair
```

---

## Supported MCP clients

| Client | Support |
|--------|---------|
| Claude Desktop | ✅ Streamable HTTP |
| Claude.ai (web) | ✅ Remote MCP |
| Cursor | ✅ Streamable HTTP |
| VS Code + Copilot | ✅ HTTP |
| Windsurf | ✅ Streamable HTTP |
| Cline | ✅ HTTP |
| Any MCP-compatible client | ✅ Streamable HTTP transport |

---

## Authentication

The server accepts **Personal Access Tokens** passed as a Bearer token in the `Authorization` header:

```
Authorization: Bearer tu_pat_...
```

---

## Publishing to the official MCP Registry

[server.json](server.json) describes the hosted TextUnited MCP server for the official MCP Registry.

### Verify the domain

Use the [registry's DNS authentication guide](https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/authentication.mdx#dns-authentication) to set up a company-managed signing key for `textunited.com`. If a registry signing key already exists, reuse it and confirm its public proof record is still present.

Add the public `v=MCPv1` TXT record at the root of `textunited.com` (often shown as `@` in the DNS editor). Keep the private signing key in the company's secret store. Keep the TXT record in place for future listing updates.

### Validate and publish

From a checkout of the reviewed changes, validate the listing with the [publisher CLI](https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/cli/commands.md#installation):

```sh
mcp-publisher validate server.json
```

Once the TXT record resolves, authenticate and publish. This example uses an Ed25519 private key in a protected file containing the hex value. For a managed signing key, use the corresponding login command in the DNS authentication guide.

```sh
mcp-publisher login dns --domain textunited.com --private-key-file /path/to/protected-key.hex
mcp-publisher publish server.json
```

Confirm the listing's name, version, and remote URL in the public registry response:

```sh
curl -fsS 'https://registry.modelcontextprotocol.io/v0.1/servers/com.textunited%2Fmcp/versions/latest'
```

For future updates, change the listing and increment its version in `server.json`, then validate, authenticate, and publish again. Reuse the DNS record while its signing key remains in use.

## Links

- [TextUnited](https://www.textunited.com)
- [TextUnited Help Center](https://help.textunited.com)
- [API documentation](https://app.textunited.com/api/docs)
- [Support](mailto:support@textunited.com)

---

## License

MIT © TextUnited
