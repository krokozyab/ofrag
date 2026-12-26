# Installation Guide

There are two ways to use ofrag. Without your Fusion, it takes a few minutes and is enough to write and test SQL. You can connect your Fusion later.

| | Without your Fusion | With your Fusion |
|---|---|---|
| Files | program + `ofjdbc-demo.db` (25 MB) | program + `metadata.db` (920 MB) |
| License | not needed | needed, [demo license](#3-connect-your-fusion) for 14 days |
| Reports in BI Publisher | not needed | two, uploaded by your administrator |
| Data | a fictional company, on your disk | your environment, with your rights |

1. [Work without Fusion](#1-work-without-fusion)
2. [Connect your AI client](#2-connect-your-ai-client): [Claude Code](#claude-code) · [Codex](#codex) · [Gemini CLI](#gemini-cli) · [Cursor](#cursor) · [VS Code](#vs-code-github-copilot) · [OpenCode](#opencode) · [Claude Desktop](#claude-desktop)
3. [Connect your Fusion](#3-connect-your-fusion)
4. [Advice for coding agents](#4-advice-for-coding-agents)
5. [If it does not work](#5-if-it-does-not-work)

ofrag runs on **Windows x64** and **macOS with Apple Silicon**. There is no Linux build, so it does not run in Linux containers or cloud agents.

---

<a name="1-try-the-demo"></a>

## 1) Work without Fusion

Put the program and `ofjdbc-demo.db` into one folder. That is the whole installation.

**macOS**
```bash
mkdir -p ~/ofmcp && cd ~/ofmcp
curl -LO https://github.com/krokozyab/ofrag/releases/download/MacOS/ofmcp
curl -LO https://github.com/krokozyab/ofrag/releases/download/MacOS/ofjdbc-demo.db
chmod +x ofmcp
./ofmcp --print-machine-id
```

**Windows (PowerShell)**
```powershell
mkdir $HOME\ofmcp; cd $HOME\ofmcp
curl.exe -LO https://github.com/krokozyab/ofrag/releases/download/Windows/ofmcp.exe
curl.exe -LO https://github.com/krokozyab/ofrag/releases/download/Windows/ofjdbc-demo.db
.\ofmcp.exe --print-machine-id
```

You can also download the files in a browser from [Releases](https://github.com/krokozyab/ofrag/releases).

The last command only checks that the program starts: it prints an ID, which you need later for a license. The program is not notarized
by Apple and not signed for Windows, so the system may block the first start. On macOS, allow it in System Settings → Privacy & Security.
Do this in a terminal first: an AI client only reports that the server failed.

Now [connect your AI client](#2-connect-your-ai-client) and ask:

- "Write a BI Publisher query for unpaid AP invoices with supplier, business unit and open holds, and test it."
- "Which five suppliers do we owe the most?"
- "How do AP invoices link to their payments?"
- "Which invoices were rejected by the Payables import, and why?"
- "Which invoice holds are not released yet?"

### From a question to a report

1. Describe the report. The assistant finds the tables and takes the joins from Oracle's own views.
2. It checks the SQL and runs it on the local database. Ask it to compare the number of rows before and after each join: a wrong join repeats invoices and doubles totals.
3. Paste the SQL into your data model in BI Publisher and run it there once. Your flexfields, setup, security and data volumes are not in the local database.

### What the local database is

- 12,500 tables and views of Oracle Fusion with their real names and columns, 670 of them with the rows of a fictional company. "Today" is 30 November 2026.
- ofrag shows it as the environment `demo`. It is active when you have set no other environment, and every answer of a data tool names it.
- There is no login. ofrag reads the file on your disk and sends nothing to Oracle. The SQL is read-only. Your questions, and what the tools return, go to your AI provider as in any chat, so do not paste client data.
- The first question takes about two seconds longer: the file is unpacked to the temporary folder and takes about 360 MB there.

**Works here:** SQL and exports to a file, schema search, joins, `lint_sql`, lookups, user access, import errors of AP, AR and GL, checks of FBDI files (`validate_fbdi_file`), 8,401 setup reference documents.

**Needs a real Fusion:** REST calls, scheduled processes, BI Publisher reports, approvals, audit history, links to records, comparison of environments and Oracle Integration.

The local database runs on DuckDB, not on Oracle. Most Oracle SQL works there; `ROWNUM`, `(+)`, `CONNECT BY` and PL/SQL packages do not, and the error message says what to use instead. `lint_sql` checks for Oracle, so it accepts `ROWNUM`.

---

## 2) Connect your AI client

The commands below are for work without Fusion. For your own Fusion, use the same client with the extra settings from [part 3](#3-connect-your-fusion).
Always give the **full path** to the program. On Windows it is, for example, `C:\Users\User\ofmcp\ofmcp.exe`.

### Let the agent do it

A coding agent can install ofrag itself. Paste this:

> Install ofrag with its local database on this computer. Follow parts 1 and 2 of https://github.com/krokozyab/ofrag/blob/master/docs/installation.md. Show me each command before you run it.

### Claude Code

```bash
claude mcp add --scope user fusion -- ~/ofmcp/ofmcp
```

On Windows: `claude mcp add --scope user fusion "$HOME\ofmcp\ofmcp.exe"`.

Start a new session; `/mcp` shows the server. `--scope user` makes it available in all your projects.

### Codex

```bash
codex mcp add fusion -- ~/ofmcp/ofmcp
```

This writes to `~/.codex/config.toml`. For your own Fusion with SSO, add a longer limit there: Codex stops a tool after 60 seconds, and
the first query waits until you have signed in.

```toml
[mcp_servers.fusion]
command = "/Users/you/ofmcp/ofmcp"
tool_timeout_sec = 300
```

### Gemini CLI

```bash
gemini mcp add --scope user fusion ~/ofmcp/ofmcp
```

### Cursor

Add to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "fusion": {
      "command": "/Users/you/ofmcp/ofmcp"
    }
  }
}
```

### VS Code (GitHub Copilot)

```bash
code --add-mcp "{\"name\":\"fusion\",\"command\":\"$HOME/ofmcp/ofmcp\"}"
```

On Windows, or for one project only, create `.vscode/mcp.json`. The key is `servers` here, not `mcpServers`:

```json
{
  "servers": {
    "fusion": {
      "command": "C:\\Users\\User\\ofmcp\\ofmcp.exe"
    }
  }
}
```

### OpenCode

```bash
opencode mcp add fusion --global -- ~/ofmcp/ofmcp
```

### Claude Desktop

Open Settings:

![Open Claude Desktop Settings](https://github.com/krokozyab/ofjdbc_claudie_mcp/blob/main/pics/w_setup_1.png)

Go to the configuration:

![Claude Desktop Configuration](https://github.com/krokozyab/ofjdbc_claudie_mcp/blob/main/pics/w_setup_2.png)

Add to `claude_desktop_config.json` and restart Claude Desktop:

```json
{
  "mcpServers": {
    "fusion": {
      "command": "C:\\Users\\User\\ofmcp\\ofmcp.exe"
    }
  }
}
```

### Another client

Any MCP client that starts local servers over stdio works. It needs only the path to the program as the command.

---

## 3) Connect your Fusion

<a name="4-setup-fusion-reports"></a>

You need Chrome for SSO and a Fusion user who may run the two reports below.

**1. Download `metadata.db`** (about 920 MB) from [Releases](https://github.com/krokozyab/ofrag/releases) into the folder of the program. It holds the
Fusion data dictionary, the vectors for semantic search and the REST catalog; no other database files are needed.

**2. Get a license.** Copy the ID that `ofmcp --print-machine-id` prints and request a license at
[license.oraclefusionsql.com](https://license.oraclefusionsql.com/) with your email and this ID. Click the link in the first email; the second one brings the
license. Save it as `license.json` in the folder of the program. The demo license is valid for 14 days.

**3. Upload the reports** to `/Shared Folders/Custom/Financials` in BI Publisher, in this order:

1. `DM_ARB2_V3.xdmz` (data model)
2. `RP_ARB2_V3.xdoz` (report)

They are in the [otbireport folder of the ofjdbc repository](https://github.com/krokozyab/ofjdbc/tree/master/otbireport).
Users of ofrag need the right to run the report.

- **Already have `DM_ARB` and `RP_ARB`?** They keep working. When both versions are in the folder, ofrag uses V3 and
  falls back to the old report for columns V3 cannot return (`ROWID`, `LONG`, `XMLTYPE`).
- **Another folder?** Set `FUSION_SQL_REPORT_PATH` to it, and point the report to the data model in that folder.

**4. Add the settings to your client.** `--db` is the path to `metadata.db`, `FUSION_HOST` is your Fusion. Remove the entry from part 2 first
if it has the same name (`claude mcp remove fusion -s user`, `codex mcp remove fusion`, `gemini mcp remove --scope user fusion`).

Claude Code:
```bash
claude mcp add --scope user fusion -e FUSION_HOST=https://your-instance.oraclecloud.com -e OFMCP_READ_ONLY=true -- ~/ofmcp/ofmcp --db ~/ofmcp/metadata.db
```

Codex:
```bash
codex mcp add fusion --env FUSION_HOST=https://your-instance.oraclecloud.com --env OFMCP_READ_ONLY=true -- ~/ofmcp/ofmcp --db ~/ofmcp/metadata.db
```

Gemini CLI:
```bash
gemini mcp add --scope user -e FUSION_HOST=https://your-instance.oraclecloud.com -e OFMCP_READ_ONLY=true fusion ~/ofmcp/ofmcp --db ~/ofmcp/metadata.db
```

Claude Desktop, Cursor and other clients with JSON (in VS Code, the outer key is `servers`):
```json
{
  "mcpServers": {
    "fusion": {
      "command": "C:\\Users\\User\\ofmcp\\ofmcp.exe",
      "args": ["--db", "C:\\Users\\User\\ofmcp\\metadata.db"],
      "env": {
        "FUSION_HOST": "https://your-instance.oraclecloud.com",
        "OFMCP_READ_ONLY": "true"
      }
    }
  }
}
```

`OFMCP_READ_ONLY=true` refuses REST writes, scheduled processes and Oracle Integration actions. Remove it only if you need them.

**5. Check it.** Restart the client and ask "Which tables store AP invoices?" This works without a login. Then ask for live data, such as
"Count the invoices in AP_INVOICES_ALL": Chrome opens for sign-in.

With `FUSION_HOST` set, your Fusion is the active environment. The local database stays available by name: "count the invoices in the demo environment".

### Several environments

Do not set `FUSION_HOST`. Ask the agent to add them, no restart needed:

```
→ add_environment(name="dev", fusion_host="https://dev.oraclecloud.com", auth_type="sso")
→ add_environment(name="uat", fusion_host="https://uat.oraclecloud.com", auth_type="sso")
→ switch_environment(name="dev")
```

See [Multi-Environment Management](./multi-environment.md).

### Other settings

| Variable | What for |
|---|---|
| `FUSION_USER`, `FUSION_PASSWORD` | Basic authentication instead of SSO. The client keeps the password as plain text, so prefer SSO |
| `LICENSE_PATH` | `license.json` in another folder |
| `GEMINI_API_KEY` | Better [semantic search](./semantic-search-setup.md). The text of each search goes to Google |

All settings: [Server Reference](./README.md#configuration).

---

## 4) Advice for coding agents

- **Keep read-only on.** Coding agents are often allowed to run tools without asking. `OFMCP_READ_ONLY=true` holds even then.
- **Keep secrets out of the repository.** If you share a project configuration (`.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`), do not put passwords or the license there.
- **Export large results.** `execute_oracle_sql_to_file` saves the rows to `~/fusion_exports` and gives the agent only the path. The rows then stay out of the
  conversation, unless the agent opens the file.
- **Tell the agent when to use ofrag.** Put this into `CLAUDE.md`, `AGENTS.md` or `GEMINI.md` of your project:

  ```markdown
  ## Oracle Fusion
  - For Oracle Fusion tables, columns and SQL use the MCP server `fusion`; do not guess names from memory.
  - Before a join, call `relationship_map` or `table_overview`. Before running SQL, call `lint_sql`.
  - Say which environment an answer comes from. Never total rows that are marked TRUNCATED or UNKNOWN.
  ```

---

## 5) If it does not work

| What you see | What to do |
|---|---|
| The client says that the server failed or closed | Run the program in a terminal with `--print-machine-id`. If the system blocks it, allow it there. Check that the path in the client is a full path |
| It still fails, but starts in the terminal | `ofjdbc-demo.db` is not beside the program and there is no `metadata.db`: ofrag needs one of them. The log is in `~/.ofrag/logs` |
| No environment `demo` | `ofjdbc-demo.db` must be in the same folder as the program and keep its name |
| `licence not found` | The question went to a real Fusion. For the demo, ask to "switch to the demo environment" |
| `there is no file … metadata.db` | Download it and give its full path after `--db`, or switch to the demo |
| SSO does not finish in time in Codex | Set `tool_timeout_sec = 300`, see [Codex](#codex) |

**Upgrading:** replace the program and restart the client. Running clients keep the old version until then.
