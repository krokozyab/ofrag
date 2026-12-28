# Oracle Fusion MCP Server Documentation

A Model Context Protocol (MCP) server for Oracle Fusion Cloud ERP that provides intelligent metadata exploration, SQL execution, and business process mapping for AI assistants.

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Configuration](#configuration)
- [Authentication](#authentication)
- [Licensing](#licensing)
- [Tools Reference](#tools-reference)
- [Resources & Prompts](#resources--prompts)
- [Troubleshooting](#troubleshooting)
- [Security Best Practices](#security-best-practices)

---

## Overview

`ofmcp` is an MCP server that exposes Oracle Fusion metadata tools, SQL linting, and live SQL execution. It enables AI assistants (Claude Code, Codex, Gemini CLI, Cursor, Claude Desktop, etc.) to intelligently query and analyze Oracle Fusion Cloud data.

### Key Features

- **Schema search** - Find tables and columns by name, description or meaning, in a local cache
- **Joins** - Exact join conditions learned from Oracle's own views
- **SQL** - Check SQL offline, run it through BI Publisher, export large results to files
- **REST** - Call Fusion REST resources with managed sign-in
- **BI Publisher** - Run reports and read the SQL inside them
- **Imports and scheduled processes** - Check FBDI files, submit jobs, read logs and rejected rows
- **Access, audit, approvals** - Who may do what, who changed what, who has the task
- **Configuration** - Lookups, profile options, flexfields, comparison of two environments
- **Setup knowledge** - Setup tasks with their steps and dependencies, offline references and read-only live checks
- **Oracle Integration** - Integrations, runs, errors, payloads and configuration changes, also inside projects

### Components

| Component | Description |
|-----------|-------------|
| `ofmcp` | MCP server (stdio transport) for MCP clients (Claude Desktop, Gemini, etc.) |
| `metadata.db` | Unified DuckDB — schema metadata, vector embeddings, and REST API catalog. Not needed for the demo |
| `license.json` | Machine-bound license file. Not needed for the demo |
| `ofjdbc-demo.db` | Local database with Fusion's tables and a fictional company: with it beside the program, the environment `demo` is there without settings or login |
| `environments.json` | Optional multi-environment config (managed via tools, not manually) |

---

## Quick Start

These steps connect your own Fusion. ofrag also works [without your Fusion](./installation.md#1-work-without-fusion), for example to write and test SQL: two files, no license.

1. **Get your machine ID:**
   ```powershell
   ofmcp.exe --print-machine-id
   ```
   *(On macOS: `./ofmcp --print-machine-id`)*

2. **Request a License:**
   - Open: https://license.oraclefusionsql.com/
   - Enter your **email** and **machine ID**.
   - Submit the form.
   - You will receive a verification email. Click the link.
   - You will receive a second email with your license.
   - Save as `license.json` next to the executable.

3. **Configure your MCP Client.** Commands for Claude Code, Codex, Gemini CLI, VS Code and OpenCode are in the [installation guide](./installation.md#2-connect-your-ai-client). JSON for Claude Desktop, Cursor and others:
   
   **Windows:**
   ```json
   {
     "mcpServers": {
       "fusion-metadata": {
         "command": "C:\\path\\to\\ofmcp.exe",
         "args": ["--db", "C:\\path\\to\\metadata.db"],
         "env": {
           "FUSION_HOST": "https://your-instance.oraclecloud.com",
            "LICENSE_PATH": "C:\\path\\to\\license.json"
         }
       }
     }
   }
   ```

   **macOS:**
   ```json
   {
     "mcpServers": {
       "fusion-metadata": {
         "command": "/path/to/ofmcp",
         "args": ["--db", "/path/to/metadata.db"],
         "env": {
           "FUSION_HOST": "https://your-instance.oraclecloud.com",
            "LICENSE_PATH": "/path/to/license.json"
         }
       }
     }
   }
   ```

4. **Start using tools:**
   - `get_auth_status` - Check authentication state
   - `authenticate` - Log in via browser SSO
   - `list_tables` - Browse available tables
   - `execute_oracle_sql` - Run live queries

---

## Installation

### Prerequisites

For your own Fusion (the [demo](./installation.md#1-work-without-fusion) needs none of these):

- Chrome/Chromium browser (for SSO authentication)
- Oracle Fusion Cloud instance access
- Valid license file
- **Fusion reports**: `DM_ARB2_V3.xdmz` and `RP_ARB2_V3.xdoz` uploaded to `/Shared Folders/Custom/Financials`. See the [installation guide](./installation.md#3-connect-your-fusion).

### Invocation

The `ofmcp` executable is designed to be invoked directly by an LLM client (Claude Desktop, Gemini, Claude Code, etc.) as a subprocess. It communicates using the Model Context Protocol (MCP) over stdio.

**Command:**
```bash
./ofmcp --db metadata.db
```

---

## Configuration

### Oracle Fusion Connection

#### FUSION_HOST

**Required**: Yes (unless using [multi-environment management](./multi-environment.md) or the [demo](./installation.md#1-work-without-fusion))
**Type**: URL
**Default**: None

Oracle Fusion SaaS instance URL.

**Example:**
```bash
FUSION_HOST=https://you_server.oraclecloud.com
```

**Notes:**
- Must be a valid HTTPS URL
- Do not include trailing slashes
- This is the base URL for your Oracle Fusion Cloud instance
- Not needed when environments are added with `add_environment`

**Error if missing:**
```
FUSION_HOST not configured. Use add_environment or set FUSION_HOST in your MCP client config
```

---

#### FUSION_SQL_REPORT_PATH

**Required**: No
**Type**: Report path or folder
**Default**: `/Custom/Financials/RP_ARB.xdo`

The folder of the SQL reports, or the path of the old report `RP_ARB.xdo` in it. The current report `RP_ARB2_V3.xdo` is looked up in the same folder.

```bash
FUSION_SQL_REPORT_PATH=/Custom/folder/RP_ARB.xdo   # uses /Custom/folder/RP_ARB2_V3.xdo when it is there
```

- Without the V3 report, queries go to the old one.
- With both, the old report also serves columns that V3 cannot return (`ROWID`, `LONG`, `XMLTYPE`).
- If the path itself points to `RP_ARB2_V3.xdo`, only V3 is used.
- `RP_ARB2_V3` refers to `/Custom/Financials/DM_ARB2_V3.xdm`. In another folder, point the report to the data model there.

#### FUSION_SQL_JSON_REPORT

**Required**: No
**Type**: Report path or `false`
**Default**: `RP_ARB2_V3.xdo` in the folder of `FUSION_SQL_REPORT_PATH`

Another path for the V3 report, or `false` to use only the old report.

---

### Safety and Files

#### OFMCP_READ_ONLY

**Required**: No
**Type**: Boolean (`1`, `true`, `yes`, `on`)
**Default**: off

Refuses the tools that change data: `rest_call` and `rest_call_to_file` accept only GET, HEAD and OPTIONS, and `submit_ess_job` and `oic_run_action` are refused. SQL tools are query-only in any case. Recommended for production.

#### OFMCP_EXPORT_DIRS

**Required**: No
**Type**: Absolute directories, separated by `:` (`;` on Windows)
**Default**: none

Export tools write only inside `~/fusion_exports`. This adds other directories. A relative `output_file` is taken from `~/fusion_exports`.

```bash
OFMCP_EXPORT_DIRS=/Users/me/reports:/Volumes/shared/exports
```

---

### Search and Processes

#### GEMINI_API_KEY

**Required**: No

Turns on vector similarity in `semantic_search`. The text of each search is sent to Google. See [Semantic Search Setup](./semantic-search-setup.md).

#### OFMCP_PROCESS_CONFIG

**Required**: No
**Type**: File path

A JSON file with your own business processes, added to the built-in ones.

---

### Authentication Variables

The system supports two authentication methods:

1. **Bearer Token (OAuth/SSO)** - Default, uses browser-based authentication
2. **Basic Authentication** - Uses username and password

#### FUSION_USER

**Required**: No (Optional for Basic Auth)
**Type**: String
**Default**: None

Username for Basic Authentication.

**Example:**
```bash
FUSION_USER=john.doe@company.com
```

**Notes:**
- Only used if both `FUSION_USER` and `FUSION_PASSWORD` are set
- If set, Basic Authentication is used instead of SSO

---

#### FUSION_PASSWORD

**Required**: No (Optional for Basic Auth)
**Type**: String
**Default**: None

Password for Basic Authentication.

**Example:**
```bash
FUSION_PASSWORD=SecurePassword123
```

**Notes:**
- Only used if both `FUSION_USER` and `FUSION_PASSWORD` are set
- If set, Basic Authentication is used instead of SSO
- Stored as plain text in your client configuration: restrict access to that file

**Authentication Flow:**
```
If FUSION_USER + FUSION_PASSWORD are set:
  → Use Basic Authentication (base64 encoded)
Else:
  → Use Bearer Token Authentication
  → Launch Chrome for SSO
  → Cache tokens for reuse
```

---

### Licensing

#### LICENSE_PATH

**Required**: No
**Type**: File Path
**Default**: `./license.json` (same directory as executable)

Path to the license key file.

**Example:**
```bash
LICENSE_PATH=/Users/username/ofmcp/license.json
```

**Example (Windows):**
```bash
LICENSE_PATH=C:\Users\Administrator\ofmcp\license.json
```

**Notes:**
- If not set, looks for `license.json` next to the executable
- Can be absolute or relative path
- Supports tilde expansion: `~/ofmcp/license.json`
- File must contain valid JSON license data

---

### Browser Configuration

#### FUSION_EXPLORER_CHROME_PATH

**Required**: No
**Type**: File Path
**Default**: Auto-detected

Custom path to Chrome/Chromium executable for SSO authentication.

**Example (macOS):**
```bash
FUSION_EXPLORER_CHROME_PATH=/Applications/Google Chrome.app/Contents/MacOS/Google Chrome
```

**Example (Windows):**
```bash
FUSION_EXPLORER_CHROME_PATH=C:\Program Files\Google\Chrome\Application\chrome.exe
```

**Notes:**
- Only needed if Chrome is not in standard location
- Used for browser-based SSO authentication
- Auto-detection searches these locations:

**macOS:**
- `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`
- `/Applications/Chromium.app/Contents/MacOS/Chromium`

**Windows:**
- `%LOCALAPPDATA%\Google\Chrome\Application\chrome.exe`
- `C:\Program Files\Google\Chrome\Application\chrome.exe`
- `C:\Program Files (x86)\Google\Chrome\Application\chrome.exe`

**Chrome Profile Storage:**
- Profile data is saved to `~/.ofrag/chrome-profile`
- This maintains SSO session across restarts
- Can be deleted to clear saved sessions

**Error if missing:**
```
Chrome browser not found
```

---

### Configuration Priority

The system resolves Oracle Fusion connection settings in this order:

1. **Per-request `environment` parameter** (highest priority)
2. **Active environment** from `environments.json` (managed via `add_environment` / `switch_environment`)
3. **Environment variables** set by the MCP client (lowest priority)

> **Note:** Environments added with `add_environment` take precedence over the variables. See [Multi-Environment Management](./multi-environment.md).

---

### Configuration Examples

#### Example 1: SSO Authentication (Recommended)

**Environment Variables:**
```bash
FUSION_HOST=https://you_server.oraclecloud.com
FUSION_SQL_REPORT_PATH=/Custom/folder/RP_ARB.xdo
LICENSE_PATH=/Users/username/ofmcp/license.json
```

**Behavior:**
- Uses browser-based SSO authentication
- Opens Chrome for login
- Caches tokens automatically
- Refreshes tokens when expired

---

#### Example 2: Basic Authentication

**Environment Variables:**
```bash
FUSION_HOST=https://you_server.oraclecloud.com
FUSION_USER=john.doe@company.com
FUSION_PASSWORD=SecurePassword123
FUSION_SQL_REPORT_PATH=/Custom/folder/RP_ARB.xdo
LICENSE_PATH=/Users/username/ofmcp/license.json
```

**Behavior:**
- Uses Basic Authentication
- No browser required
- Credentials sent with every request
- No token caching

---

#### Example 3: MCP Configuration (.mcp.json)

```json
{
  "mcpServers": {
    "fusion-metadata-go": {
      "command": "/path/to/ofmcp",
      "args": ["--db", "/path/to/metadata.db"],
      "env": {
        "FUSION_HOST": "https://you_server.oraclecloud.com",
        "FUSION_SQL_REPORT_PATH": "/Custom/folder/RP_ARB.xdo",
        "LICENSE_PATH": "/path/to/license.json"
      }
    }
  }
}
```

---

#### Example 4: Custom Chrome Path

```bash
FUSION_HOST=https://you_server.oraclecloud.com
FUSION_EXPLORER_CHROME_PATH=/opt/google/chrome/chrome
LICENSE_PATH=/opt/ofmcp/license.json
```

**Use Case:**
- Chrome installed in non-standard location
- Multiple Chrome versions installed
- Using Chromium instead of Chrome
- Docker/container environments

---

## Authentication

The server supports two authentication methods for Oracle Fusion access.

### SSO Authentication (Recommended)

Browser-based Single Sign-On using OAuth tokens.

**Setup:** Do NOT set `FUSION_USER` or `FUSION_PASSWORD`

**Flow:**
1. On first query, Chrome opens to Oracle Fusion login page
2. Complete SSO login in browser
3. Tokens are kept in `~/.ofrag/tokens`, readable only by you, and shared by all ofrag processes. Chrome opens again only when there is no valid token

**Benefits:**
- More secure (no stored passwords)
- Tokens expire automatically
- Supports MFA and corporate SSO

### Basic Authentication

Username/password authentication for environments without browser access.

**Setup:** Set both `FUSION_USER` and `FUSION_PASSWORD`

```bash
FUSION_USER=user@company.com
FUSION_PASSWORD=SecurePassword123
```

**Note:** Credentials are sent with every request. Use SSO when possible.

### Authentication Tools

Two MCP tools provide visibility and control over authentication:

#### `get_auth_status`

Check current authentication state.

**Parameters:** None

**Returns:**
- `authenticated` - Whether currently authenticated
- `user` - Authenticated username
- `connection_name` - Oracle Fusion host
- `expires_at` - Token expiry time
- `expires_in` - Human-readable time remaining
- `refresh_needed` - Whether token should be refreshed
- `auth_method` - "sso" or "basic"

**Example Response:**
```
## Authentication Status: Authenticated

- **Connection:** you_server.oraclecloud.com
- **User:** john.doe@company.com
- **Auth Method:** sso
- **Expires In:** 45 minutes
- **Expires At:** 2025-01-31T19:30:00Z
```

#### `authenticate`

Force browser-based re-authentication.

**Parameters:**
- `timeout_seconds` (optional) - Wait time for login (default: 300, min: 30, max: 600)

**Behavior:**
1. Invalidates any cached tokens
2. Launches Chrome browser
3. Waits for user to complete SSO login
4. Caches new tokens
5. Returns success with user info

**Use Cases:**
- Initial authentication
- Re-authenticate after permission changes
- Switch to different user
- Recover from auth errors

---

## Licensing

A real Fusion or Oracle Integration needs a machine-bound license file, and so do the metadata tools while such an environment is active. The environment `demo` works without one.

### Getting a License

1. **Generate machine ID:**
   Open a terminal in the folder where `ofmcp` lives and run:
   ```bash
   ./ofmcp --print-machine-id
   ```
   Copy the printed machine ID. You will use it to request a license.

2. **Request a Demo License:**
   - Open: https://license.oraclefusionsql.com/
   - Enter your **email** and **machine ID**.
   - Submit the form.
   - You will receive a verification email. Click the link.
   - You will receive a second email with your license.

3. **Save as `license.json`** next to the executable, or set `LICENSE_PATH`.

### License Format

```json
{
  "payload": {
    "customerId": "acme",
    "machineId": "e620c6fb85e6db527444a4f32e5b2b6568b3694e...",
    "expiresAt": "2025-12-31T23:59:59Z",
    "issuedAt": "2025-01-01T12:00:00Z",
    "plan": "enterprise"
  },
  "sig": "base64-encoded-signature"
}
```

### License Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `licence not found` | Missing file | Place `license.json` next to binary or set `LICENSE_PATH` |
| `licence invalid` | Signature mismatch | Get new license for this machine |
| `licence expired` | Past expiry date | Renew license |

---

## Tools Reference

Parameters marked with `*` are required. Live tools also accept `environment`, which is required where marked, and name the environment in the answer.

### Schema Search (local)

| Tool | Description | Main parameters |
|------|-------------|-----------------|
| `semantic_search` | Tables, columns and REST resources by business meaning | `query`*, `limit` |
| `search_identifiers` | Tables and columns by name or part of a name | `query`*, `limit`, `mode` |
| `search_descriptions` | Words in table and column descriptions; all words must match | `query`*, `limit` |
| `list_tables` | Tables in the cache | `schema`, `limit` |
| `list_columns` | Columns of a table with types and descriptions | `table_name`* |
| `table_overview` | Size of a table and tested SQL examples that join it correctly | `table_name`* |
| `index_info` | Indexes or unique keys of a table | `table_name`* |

### Joins and Business Processes (local)

| Tool | Description | Main parameters |
|------|-------------|-----------------|
| `relationship_map` | Exact join conditions with their source, or a join path to another table. Source `NAME` means a guess | `table_name`*, `related_table` |
| `cross_module_analyzer` | Modules that a table is connected to | `table_name`* |
| `integration_flow_mapper` | Where data comes from and where it goes | `table_name` or `process` |
| `module_summary` | Purpose and key tables of a module | `module`* |
| `scenario_mapper` | Tables for a task such as month-end close | `scenario` or `intent` |
| `business_process_map` | Stages, tables and sample SQL of one process | `process_code`* |
| `list_business_processes` | Codes of the processes | - |
| `process_catalog` | All processes in full; a large answer | - |

### SQL

| Tool | Description | Main parameters |
|------|-------------|-----------------|
| `lint_sql` | Checks syntax, tables and columns offline. A table missing from the cache is a warning | `sql`* |
| `suggest_sql` | Completes partial SQL | `sql` |
| `raw_select` | SELECT on the local cache, not on Fusion | `sql`* |
| `execute_oracle_sql` | Runs a query in Fusion. The first line says whether the rows are complete; after an unknown name, a hint lists similar ones | `sql`*, `parameters` |
| `execute_oracle_sql_to_file` | Runs a query in the background and saves all pages to CSV, JSON or Markdown | `sql`*, `format`, `output_file` |
| `get_sql_job_status` | Progress of an export; without `job_id`, all exports | `job_id` |

### REST

| Tool | Description | Main parameters |
|------|-------------|-----------------|
| `rest_call` | REST call with managed Fusion sign-in, or to another HTTP address. Answers are cut at 50 KB. **POST, PATCH and DELETE change data** | `url`*, `method`, `body` |
| `rest_call_to_file` | Saves the full answer; `paginate=true` reads all pages | `url`*, `paginate`, `output_file` |
| `get_rest_job_status` | Progress of an export | `job_id` |

### BI Publisher

| Tool | Description | Main parameters |
|------|-------------|-----------------|
| `run_bi_report` | Runs a report and returns the result | `report_path`*, `parameters` |
| `run_bi_report_to_file` | Saves a report as PDF, Excel, CSV, XML, RTF or HTML | `report_path`*, `format` |
| `get_bi_job_status` | Progress of a report export | `job_id` |
| `get_bi_report_sql` | SQL, parameters, lists of values and triggers of a report or data model; the contents of a folder | `path`*, `name` |

### Scheduled Processes and Imports

| Tool | Description | Main parameters |
|------|-------------|-----------------|
| `submit_ess_job` | Submits a scheduled process. **Changes data** | `job_package_name`*, `parameters` |
| `get_ess_job_status` | Status of a request | `request_id`* |
| `get_ess_job_log` | Log or output of a request and its child requests, with a text filter | `request_id`*, `contains` |
| `get_import_errors` | Rows an import rejected and why, for 17 interfaces: Payables, Receivables, GL, suppliers, customers, items and others | `request_id`, `interface`, `batch` |
| `generate_fbdi_template` | CSV template of an interface table | `interface_table`* |
| `validate_fbdi_file` | Checks an FBDI CSV offline: required values, lengths, numbers, dates, shifted fields. It does not check that suppliers or accounts exist | `file`*, `interface_table`, `control_file` |

### Access, Audit and Approvals

| Tool | Description | Main parameters |
|------|-------------|-----------------|
| `user_access` | Roles and data access of a user; who has a privilege and through which role | `user`, `privilege` |
| `audit_history` | Who changed what, with old and new values. Only for objects turned on in Manage Audit Policies | `object`, `user`, `from`, `to` |
| `approval_tasks` | Approval tasks, who has them and for how long. Tasks of others need the right to administer workflow tasks | `keyword`, `state`, `since` |

### Configuration

| Tool | Description | Main parameters |
|------|-------------|-----------------|
| `lookup_values` | Values of a lookup type | `lookup_type`* |
| `profile_values` | Profile option values at site, product and user level | `profile_name`* |
| `describe_flexfield` | Contexts and segments of a descriptive flexfield | `flexfield_code`* |
| `compare_environments` | Differences in lookups, profile options, flexfields, value sets or payment terms, and with `object_type=setup_lookup` in the rows of any runnable setup check | `source_env`*, `target_env`*, `object_type`*, `filter` or `lookup_id` with `values` |

### Setup Knowledge

The references come from Oracle's open-source [Fusion Setup Configuration Registry](https://github.com/oracle/Fusion-Setup-Configuration-Registry) (FSCR), at commit
[`c2a9694d`](https://github.com/oracle/Fusion-Setup-Configuration-Registry/commit/c2a9694d8906528d7ab627451efc2ef9be167e5c) of 18 December 2026, under the Universal Permissive License 1.0.
They are bundled with the program, so searching them needs no network.

- **Texts only.** FSCR's scripts and setup workflows are not run. Only `check_setup_lookup` and the two `diagnose_` tools read your Fusion, and they change nothing.
- **Checks.** FSCR describes 5,839 ways to look up a setup value; ofrag can run 2,060 of them, each as REST GET requests: one at a time, or up to 10 for a setup task. The result describes what was read, not whether the setup is ready.
- **Release.** The references are written for Fusion 26D and later and were not verified on a live instance as a whole.
- **Tasks.** The catalog has 2,336 tasks of Setup and Maintenance in 54 offerings. Steps and dependencies are shown where FSCR describes them. It comes from an Oracle test environment, so your offerings can differ.
- **Search in English**, with setup terms such as "payment terms prerequisites".

| Tool | Description | Main parameters |
|------|-------------|-----------------|
| `get_setup_task` | Finds a task of Setup and Maintenance, or shows one: offerings, CSV support, ordered steps, dependencies with the checks for them. Offline | `query` or `task_code`, `module` |
| `search_setup_knowledge` | Offline search in the FSCR references for ERP, HCM, SCM and CX, with a link to each source. `rule_type` limits it to dependencies, validation, defaults and other kinds | `query`*, `module`, `rule_type` |
| `list_setup_coverage` | Modules covered by the references | - |
| `list_setup_lookups` | Read-only checks of setup values that can be run | `module`, `query` |
| `check_setup_lookup` | Runs one of these checks, or those of a whole task, and names the values the others need | `environment`*, `lookup_id` or `task_code`, `values` |
| `diagnose_invoice_options` | Payment terms in the AP invoice options of a business unit | `business_unit_id`*, `environment`* |
| `diagnose_receipt_method` | Bank and customer dependencies of an automatic receipt method | `receipt_method_id`*, `environment`* |

### Oracle Integration

Add the instance first, see [Multi-Environment Management](./multi-environment.md#oracle-integration-instances).

Oracle Integration lists what is inside projects separately. Without `project`, the answer covers what is outside them and names the projects left out; `project="*"` reads all of them.

| Tool | Description | Main parameters |
|------|-------------|-----------------|
| `oic_read` | Integrations, runs, errors, payloads, statistics, changes, connections, lookups, agents, certificates and projects | `environment`*, `what`*, `project` |
| `oic_run_action` | Resubmits a failed run or aborts a running one. **Changes data and cannot be undone** | `environment`*, `run_id`*, `action`* |

### Links to Fusion Records

| Tool | Description | Main parameters |
|------|-------------|-----------------|
| `fusion_deep_link` | Links that open invoices, payments, receipts, journals, assets, purchase orders, suppliers and other records. Without `name`, lists the kinds | `name`, `records` |

### Environment Management

| Tool | Description | Required Params |
|------|-------------|-----------------|
| `add_environment` | Add or update a named Oracle Fusion environment (dev, UAT, prod) with SSO or basic auth | `name`, `fusion_host` |
| `list_environments` | List all configured environments and show which one is active | - |
| `switch_environment` | Switch the active environment — all subsequent commands use the new environment | `name` |
| `remove_environment` | Remove a named environment | `name` |

See [Multi-Environment Management](./multi-environment.md) for full details, cross-environment comparison examples, and configuration storage.

### Authentication

| Tool | Description | Required Params |
|------|-------------|-----------------|
| `get_auth_status` | Show current auth state — method, user, token expiry, refresh status. Accepts optional `environment` parameter | - |
| `authenticate` | Force browser-based SSO re-authentication (invalidates cached tokens). Accepts optional `environment` parameter | - |

---

## Resources & Prompts

### MCP Resources

Use these URIs with MCP resource-aware clients:

**Metadata:**
- `ofmcp://metadata/schema` - List tables
- `ofmcp://metadata/table/{table}` - Table columns
- `ofmcp://metadata/indexes/{table}` - Table indexes
- `ofmcp://metadata/relationships/{table}` - Table relationships
- `ofmcp://metadata/module/{module}` - Module summary
- `ofmcp://metadata/process/{process_code}` - Process mapping

**Search:**
- `ofmcp://search/identifiers/{query}` - Identifier search
- `ofmcp://search/semantic/{query}` - Semantic search
- `ofmcp://search/descriptions/{query}` - Description search

### MCP Prompts

Pre-built prompt templates:
- `list_tables`, `list_columns`, `table_overview`
- `search_identifiers`, `semantic_search`
- `lint_sql_and_fix`, `execute_oracle_sql`
- `relationship_map`, `business_process_map`
- `ap_invoice_query` - Domain-specific AP invoice helper

---


## Troubleshooting

### Authentication Issues

| Problem | Solution |
|---------|----------|
| "Access denied" or "Access SOAP" error | User lacks Oracle Fusion privileges. Contact admin. |
| SSO browser doesn't open | Check `FUSION_EXPLORER_CHROME_PATH` or install Chrome |
| Token expired | Run `authenticate` to re-login |
| "Not authenticated" | Run `authenticate` or check `get_auth_status` |

**Clear cached sessions:**
```bash
rm -rf ~/.ofrag/chrome-profile ~/.ofrag/tokens
```

### Configuration Issues

| Problem | Solution |
|---------|----------|
| "FUSION_HOST not configured" | Set `FUSION_HOST` in the client configuration or use `add_environment` |
| "licence not found" | Place license.json next to binary or set `LICENSE_PATH`. For the demo, call `switch_environment` with `name="demo"` |
| "there is no file … metadata.db" | Give the full path after `--db`, or switch to the demo |
| "licence invalid" | Machine ID mismatch - get new license |

### Forcing SSO / Overriding System Environment

If you experience issues where a specific user seems to be stuck or the configuration is ignored (e.g., Gemini reports a user from a previous session despite no visible config), you can force SSO mode by explicitly setting empty environment variables in your MCP client configuration.

**Gemini / Claude Config Example:**
```json
"env": {
  "FUSION_HOST": "https://your-instance.oraclecloud.com",
  "FUSION_SQL_REPORT_PATH": "/Custom/Financials/RP_ARB.xdo",
  "FUSION_USER": "",
  "FUSION_PASSWORD": ""
}
```
Setting `FUSION_USER` and `FUSION_PASSWORD` to empty strings will override any system-level environment variables and force the server to use browser-based SSO.

### Connection Issues

| Problem | Solution |
|---------|----------|
| SOAP timeout | Check network connectivity to Oracle Fusion |
| SSL errors | Verify FUSION_HOST uses HTTPS |
| HTTP 500 errors | Check BI Publisher report path and permissions |

---

## Security Best Practices

1. **Protect sensitive files**
   ```bash
   chmod 600 environments.json license.json
   ```

2. **Use SSO over Basic Auth** - Tokens expire, passwords don't

3. **Environment-specific configs** - Separate dev/prod settings

4. **Set `OFMCP_READ_ONLY=true` for production** - Refuses REST writes, ESS jobs and Oracle Integration actions

5. **Know what your AI provider receives** - Results of tools become part of the conversation; the `_to_file` tools return only a path

6. **Audit access** - Monitor tool usage via logs in `~/.ofrag/logs/`



---

## Support

- **Issues:** https://github.com/krokozyab/ofrag/issues
- **Documentation:** See `docs/` folder for detailed guides
