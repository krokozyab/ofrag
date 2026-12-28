<h1 align="center">ofrag: an MCP server for Oracle Fusion Cloud</h1>

<p align="center">
  <strong>Ask your AI assistant about Oracle Fusion: find tables, run SQL, investigate failed imports, compare environments and trace Oracle Integration runs.</strong>
</p>

<p align="center">
  Runs on your workstation. No ofrag cloud service. Works with Claude Code, Codex, Gemini CLI, Cursor, VS Code, Claude Desktop and other MCP clients.
</p>

<p align="center">
  <a href="https://github.com/krokozyab/ofrag/releases"><img src="https://img.shields.io/badge/Download-Releases-success.svg?style=for-the-badge" alt="Download"></a>
  <a href="https://github.com/krokozyab/ofrag/stargazers"><img src="https://img.shields.io/github/stars/krokozyab/ofrag?style=for-the-badge" alt="Stars"></a>
  <a href="https://oraclefusionsql.com"><img src="https://img.shields.io/badge/Website-oraclefusionsql.com-orange?style=for-the-badge" alt="Website"></a>
</p>

<p align="center">
  <a href="https://github.com/krokozyab/ofrag/releases">Download</a> · 
  <a href="#work-without-connecting-your-fusion">Work without Fusion</a> · 
  <a href="#-quick-start">Quick Start</a> · 
  <a href="#pick-a-task">Pick a task</a> · 
  <a href="#how-it-works">How it works</a> · 
  <a href="#-tool-catalog">Tools</a> · 
  <a href="#what-can-change-data">What can change data</a> · 
  <a href="#-documentation">Documentation</a>
</p>

<a name="the-problem"></a>
<a name="-the-magic-moment"></a>
<a name="-what-is-ofrag"></a>

ofrag connects an AI assistant to your Oracle Fusion environment through the
[Model Context Protocol](https://modelcontextprotocol.io) (MCP). The assistant looks up
tables and joins in a local copy of the Fusion data dictionary, checks its SQL there,
and then queries Fusion with your own login and rights.

- **Schema search is local.** 27,800 tables and views with 1.1 million columns are in a
  DuckDB file next to the program, so exploring them sends no queries to Fusion.
- **Joins come from Oracle's own views.** `relationship_map` gives the exact join condition and
  says where it was learned.
- **Answers name their environment.** Live tools say which Fusion the data came from, and SQL
  results say whether all rows are there.
- **You control deployment.** Your administrator uploads the BI Publisher reports and manages
  access to them. ofrag does not install anything in Fusion.
- **Several environments in one session.** DEV, TEST and PROD, with SSO or basic authentication.

<a name="try-it-without-your-fusion"></a>

## Work without connecting your Fusion

Your security policy does not allow an AI near your Fusion? You can still use ofrag for daily work. Next to the program you put one file,
`ofjdbc-demo.db` (25 MB): 12,500 Fusion tables and views with their real names and columns, 670 of them filled with the data of a fictional company.
**No license, no registration, no login, and zero company data sent to an AI provider.**

- **Write and test SQL for BI Publisher.** The assistant finds the tables, takes the joins from Oracle's own views, checks the SQL and runs it on
  realistic rows. Duplicates from a wrong join and errors in grouping show up here, not in your report. Then you paste the SQL into BI Publisher.
- **Learn the data model.** Follow an invoice from AP through subledger accounting to GL, or a purchase order through its receipt to the invoice.
- **Plan a setup.** 2,336 tasks of Setup and Maintenance, with their steps and dependencies where Oracle describes them, and 8,401 reference documents from Oracle.
- **Check an FBDI file** before you load it. The check runs on your computer; the assistant sees the problems found, with example values from the file.

**macOS (Apple Silicon)**
```bash
mkdir -p ~/ofmcp && cd ~/ofmcp
curl -LO https://github.com/krokozyab/ofrag/releases/download/MacOS/ofmcp
curl -LO https://github.com/krokozyab/ofrag/releases/download/MacOS/ofjdbc-demo.db
chmod +x ofmcp
./ofmcp --print-machine-id                            # only checks that the program starts
claude mcp add --scope user fusion -- ~/ofmcp/ofmcp   # or: codex mcp add fusion -- ~/ofmcp/ofmcp
```

**Windows (PowerShell)**
```powershell
mkdir $HOME\ofmcp; cd $HOME\ofmcp
curl.exe -LO https://github.com/krokozyab/ofrag/releases/download/Windows/ofmcp.exe
curl.exe -LO https://github.com/krokozyab/ofrag/releases/download/Windows/ofjdbc-demo.db
.\ofmcp.exe --print-machine-id
claude mcp add --scope user fusion "$HOME\ofmcp\ofmcp.exe"
```

Or let your coding agent do it. Paste this:

> Install ofrag with its local database on this computer. Follow parts 1 and 2 of https://github.com/krokozyab/ofrag/blob/master/docs/installation.md. Show me each command before you run it.

Start a new session and ask:

- "Write a BI Publisher query for unpaid AP invoices with supplier, business unit and open holds, and test it."
- "How do AP invoices link to GL journal lines? Show one invoice as an example."
- "Which five suppliers do we owe the most?"

The local database runs on DuckDB, so a few Oracle constructs do not run there (`ROWNUM`, `(+)`, `CONNECT BY`), and it does not have your
flexfields, setup or data volumes. Run the finished SQL once in your own Fusion before you rely on it.
[Other clients and all limits](docs/installation.md#1-work-without-fusion).

For your own data, REST, approvals, audit history, BI Publisher reports and Oracle Integration, continue with the [Quick Start](#-quick-start).

## Pick a task

Give the assistant the whole job, not one query. It plans the steps, chooses the tools and checks its own results.

| Job | Ask, for example |
|---|---|
| **Build a report** | "Build a BI Publisher query for AP aging by supplier and business unit, with open holds. Test it, and prove that no join repeats an invoice." |
| **Reconcile a subledger with GL** | "Reconcile the Payables liability account with GL. Find entries that never reached GL, and explain each one." |
| **Repair a failed import** | "Last night's supplier invoice import rejected rows. Group them by cause, check each cause against the setup, and tell me what to correct in the file and what in Fusion." |
| **Find out why an invoice is not paid** | "Invoice INV-001 is overdue. Check holds, approval, accounting and payment setup, see who changed it last, and give me links to the records." |
| **Prepare a module setup** | "We are setting up bank accounts and payment terms. List the tasks in order with what each one depends on, check in TEST what is already there, and tell me what is missing." |
| **Compare setup before go-live** | "Compare the Payables setup of TEST and PROD. Explain what each difference will break, and list the fixes in the order of their dependencies." |
| **Explain a wrong number in a report** | "This report does not match GL. Read the SQL behind it, find the reason and write the corrected query." |
| **Trace a failed integration** | "Supplier sync failed in Oracle Integration. Follow the failed runs, also inside projects, to the records in Fusion, and tell me what to fix before I resubmit." |

These are only examples. The tools behind them are in the [catalog](#-tool-catalog).

## How it works

```mermaid
flowchart TB
    subgraph Local["Your workstation"]
        A["Claude Code · Codex · Gemini CLI · other MCP clients"]
        B["ofrag (ofmcp)"]
        C[("metadata.db: local DuckDB")]
        A <--> B
        B <--> C
    end

    subgraph Oracle["Your Oracle environment"]
        D["BI Publisher"]
        E["Fusion REST APIs"]
        F["Oracle Integration"]
    end

    B -->|HTTPS| D
    B -->|HTTPS| E
    B -->|HTTPS| F
```

SQL runs through BI Publisher reports that your administrator uploads. REST and Oracle
Integration use their own Oracle endpoints.

**Where your data goes.** ofrag has no server that receives your Fusion data. But whatever a tool
returns becomes part of the conversation, so your AI provider receives it. The `…_to_file` tools save
rows to your disk and return only the file path. If you set a Gemini API key, the text of each semantic
search is sent to Google.

## 🚀 Quick Start

This connects your own Fusion. ofrag is also useful [without it](#work-without-connecting-your-fusion).
You need Windows x64 or macOS on Apple Silicon, Chrome for SSO, and a Fusion user who may run the two reports.

1. **Download** the program and `metadata.db` (about 920 MB) from [Releases](https://github.com/krokozyab/ofrag/releases) into one folder.
2. **Get a license.** Run `ofmcp --print-machine-id`, request a demo license (14 days) at
   [license.oraclefusionsql.com](https://license.oraclefusionsql.com/) and save it as `license.json` in the same folder.
3. **Upload the reports** `DM_ARB2_V3.xdmz` and `RP_ARB2_V3.xdoz` from
   [ofjdbc/otbireport](https://github.com/krokozyab/ofjdbc/tree/master/otbireport) to `/Shared Folders/Custom/Financials`.
4. **Add the server** to your client. Claude Code:

   ```bash
   claude mcp add --scope user fusion -e FUSION_HOST=https://your-instance.oraclecloud.com -e OFMCP_READ_ONLY=true -- ~/ofmcp/ofmcp --db ~/ofmcp/metadata.db
   ```

   Claude Desktop, Cursor and other clients with JSON:

   ```json
   {
     "mcpServers": {
       "fusion": {
         "command": "/path/to/ofmcp",
         "args": ["--db", "/path/to/metadata.db"],
         "env": {
           "FUSION_HOST": "https://your-instance.oraclecloud.com",
           "OFMCP_READ_ONLY": "true"
         }
       }
     }
   }
   ```

   [Codex, Gemini CLI, VS Code and OpenCode](docs/installation.md#2-connect-your-ai-client).

5. **Ask**: "Which tables store AP invoices?" This needs no login. The first live query opens Chrome for sign-in.

Details, basic authentication and advice for coding agents: [Installation & Setup](docs/installation.md).

## What can change data

SQL is query-only: the BI Publisher data models run your statement as a subquery. Three groups of tools can change data:

| Tool | What it can do |
|---|---|
| `rest_call`, `rest_call_to_file` | POST, PATCH and DELETE as well as GET |
| `submit_ess_job` | Starts a scheduled process |
| `oic_run_action` | Resubmits or aborts an Oracle Integration run |

Set `OFMCP_READ_ONLY=true` to refuse all of these: REST then accepts only GET, HEAD and OPTIONS. We recommend it
for production. Without it, your MCP client's own tool approval is the only confirmation.

## 🛠 Tool Catalog

57 tools. Parameters and details are in the [reference](docs/README.md#tools-reference).

| Area | Tools |
|---|---|
| Search the schema | `semantic_search`, `search_identifiers`, `search_descriptions`, `list_tables`, `list_columns`, `table_overview`, `index_info` |
| Joins and processes | `relationship_map`, `cross_module_analyzer`, `integration_flow_mapper`, `module_summary`, `scenario_mapper`, `business_process_map`, `list_business_processes`, `process_catalog` |
| SQL | `execute_oracle_sql`, `execute_oracle_sql_to_file`, `get_sql_job_status`, `lint_sql`, `suggest_sql`, `raw_select` |
| REST | `rest_call`, `rest_call_to_file`, `get_rest_job_status` |
| BI Publisher | `run_bi_report`, `run_bi_report_to_file`, `get_bi_job_status`, `get_bi_report_sql` |
| Scheduled processes and imports | `submit_ess_job`, `get_ess_job_status`, `get_ess_job_log`, `get_import_errors`, `generate_fbdi_template`, `validate_fbdi_file` |
| Access, audit and approvals | `user_access`, `audit_history`, `approval_tasks` |
| Configuration | `lookup_values`, `profile_values`, `describe_flexfield`, `compare_environments` |
| Setup knowledge | `get_setup_task`, `search_setup_knowledge`, `list_setup_coverage`, `list_setup_lookups`, `check_setup_lookup`, `diagnose_invoice_options`, `diagnose_receipt_method` |
| Oracle Integration | `oic_read`, `oic_run_action` |
| Links to records | `fusion_deep_link` |
| Environments and login | `add_environment`, `list_environments`, `switch_environment`, `remove_environment`, `authenticate`, `get_auth_status` |

**Setup knowledge** comes from Oracle's open-source [Fusion Setup Configuration Registry](https://github.com/oracle/Fusion-Setup-Configuration-Registry) (FSCR): 2,336 setup tasks and 8,401 reference documents
for ERP, HCM, SCM and CX, bundled with ofrag and searched offline. 2,060 checks read the live setup, for one value, for a whole task or to compare two environments. ofrag does not run FSCR's scripts or setup workflows. The
references are written for Fusion 26D and later; check them against your release.
[Details](docs/README.md#setup-knowledge).

<a name="-use-cases"></a>

## ⚠️ Limitations

- **AI can be wrong.** `lint_sql` checks names and syntax, not whether a query answers your question. Check important numbers.
- **Speed.** Every SQL query is a BI Publisher report run, so expect seconds, not milliseconds.
- **The schema is a snapshot.** `metadata.db` is not read from your Fusion. A table missing from it is reported as a
  warning, and your own custom objects are not in it.
- **Your rights apply.** You see only what your Fusion user may see.
- **Oracle Integration** accepts only a browser session, so `oic_read` needs Chrome.
- **Security.** Make sure your use complies with your organization's policies, including what may be sent to an AI
  provider, and with Oracle's terms of service.

## 📄 Documentation

| Guide | Description |
|---|---|
| [Installation & Setup](docs/installation.md) | Work without Fusion, coding agents and desktop clients, license, reports |
| [Server Reference](docs/README.md) | Settings, authentication, all tools, troubleshooting |
| [Multi-Environment Management](docs/multi-environment.md) | DEV, UAT and PROD in one session, Oracle Integration instances |
| [Semantic Search Setup](docs/semantic-search-setup.md) | Optional vector search with a Gemini API key |

<a name="-ecosystem"></a>

**Related tools** ([oraclefusionsql.com](https://oraclefusionsql.com)):
- [OFJDBC](https://github.com/krokozyab/ofjdbc): read-only JDBC driver for DBeaver, IntelliJ IDEA and other SQL clients

**Third-party content:** ofrag includes reference texts of the [Fusion Setup Configuration Registry](https://github.com/oracle/Fusion-Setup-Configuration-Registry),
Copyright (c) 2026 Oracle and/or its affiliates, under the [Universal Permissive License 1.0](https://oss.oracle.com/licenses/upl/).
ofrag is an independent project, not an Oracle product.

<a name="-contact"></a>

## 📫 Contact

Bugs and requests: [Issues](https://github.com/krokozyab/ofrag/issues) · [oraclefusionsql.com](https://oraclefusionsql.com) · [LinkedIn](https://www.linkedin.com/in/sergey-rudenko-ba/) · sergey.rudenko.ba@gmail.com

---

<p align="center">
  Built by an Oracle Fusion consultant, for Oracle Fusion professionals.
  <br><br>
  If ofrag saves you time, consider leaving a ⭐
</p>
