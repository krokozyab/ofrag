# Installation Guide

This guide walks you through downloading the program, obtaining a demo license, uploading the reports and configuring your MCP client.

## 1) Download Files

- Download **`metadata.db`** (about 920 MB) and the program from [Releases](https://github.com/krokozyab/ofrag/releases): **`ofmcp.exe`** for Windows x64 or **`ofmcp`** for macOS on Apple Silicon.
- `metadata.db` is a unified database containing schema metadata, vector embeddings, and REST API catalog — no other database files needed.
- Save both files in the same folder (e.g., `C:\Users\User\ofmcp\`).
- On macOS, make the program executable: `chmod +x ofmcp`. It is not notarized by Apple, and the Windows program is not signed, so the system may block the first start. On macOS, allow it in System Settings → Privacy & Security.

## 2) Generate a Machine ID

Open a terminal in the folder where `ofmcp.exe` lives and run:

```powershell
ofmcp.exe --print-machine-id
```

On macOS: `./ofmcp --print-machine-id`.

Copy the printed machine ID. You will use it to request a license.

## 3) Request a License

- Open: https://license.oraclefusionsql.com/
- Enter your **email** and **machine ID**.
- Submit the form.
- You will receive a verification email. Click the link.
- You will receive a second email with your license.

Save the license content as `license.json` in the same folder as `ofmcp.exe`,
or set `LICENSE_PATH` in Claude Desktop (see below).

## 4) Setup Fusion Reports

In BI Publisher, upload these files to `/Shared Folders/Custom/Financials`, in this order:

1. `DM_ARB2_V3.xdmz` (data model)
2. `RP_ARB2_V3.xdoz` (report)

They are in the [otbireport folder of the ofjdbc repository](https://github.com/krokozyab/ofjdbc/tree/master/otbireport).
Users of ofrag need the right to run the report.

- **Already have `DM_ARB` and `RP_ARB`?** They keep working. When both versions are in the folder, ofrag uses V3 and
  falls back to the old report for columns V3 cannot return (`ROWID`, `LONG`, `XMLTYPE`).
- **Another folder?** Set `FUSION_SQL_REPORT_PATH` to it, and point the report to the data model in that folder.

## 5) Configure Claude Desktop

Open Claude Desktop and go to Settings:

![Open Claude Desktop Settings](https://github.com/krokozyab/ofjdbc_claudie_mcp/blob/main/pics/w_setup_1.png)

Navigate to Configuration:

![Claude Desktop Configuration](https://github.com/krokozyab/ofjdbc_claudie_mcp/blob/main/pics/w_setup_2.png)

Edit `claude_desktop_config.json` with the correct paths.

### Option A: Single Environment (FUSION_HOST in config)

If you work with a single Oracle Fusion instance, set `FUSION_HOST` directly:

**SSO:**
```json
{
  "mcpServers": {
    "fusion-metadata": {
      "command": "C:\\Users\\User\\ofmcp\\ofmcp.exe",
      "args": ["-db", "C:\\Users\\User\\ofmcp\\metadata.db"],
      "env": {
        "FUSION_HOST": "https://your-instance.oraclecloud.com",
        "LICENSE_PATH": "C:\\Users\\User\\ofmcp\\license.json",
        "GEMINI_API_KEY": "AIzaSy...your-key"
      }
    }
  }
}
```

**Basic Auth:**
```json
{
  "mcpServers": {
    "fusion-metadata": {
      "command": "C:\\Users\\User\\ofmcp\\ofmcp.exe",
      "args": ["-db", "C:\\Users\\User\\ofmcp\\metadata.db"],
      "env": {
        "FUSION_HOST": "https://your-instance.oraclecloud.com",
        "FUSION_USER": "user",
        "FUSION_PASSWORD": "password",
        "LICENSE_PATH": "C:\\Users\\User\\ofmcp\\license.json",
        "GEMINI_API_KEY": "AIzaSy...your-key"
      }
    }
  }
}
```

### Option B: Multi-Environment (Recommended)

If you work with multiple Oracle Fusion instances (dev, SIT, UAT, prod), **do not** set `FUSION_HOST` in the config. Instead, use a minimal config and manage environments at runtime:

```json
{
  "mcpServers": {
    "fusion-metadata": {
      "command": "C:\\Users\\User\\ofmcp\\ofmcp.exe",
      "args": ["-db", "C:\\Users\\User\\ofmcp\\metadata.db"],
      "env": {
        "LICENSE_PATH": "C:\\Users\\User\\ofmcp\\license.json",
        "GEMINI_API_KEY": "AIzaSy...your-key"
      }
    }
  }
}
```

Then add environments interactively in the agent conversation:

```
→ add_environment(name="dev", fusion_host="https://dev.oraclecloud.com", auth_type="sso")
→ add_environment(name="uat", fusion_host="https://uat.oraclecloud.com", auth_type="basic", username="user", password="pass")
→ switch_environment(name="dev")
```

A password given this way becomes part of the conversation and is stored in `environments.json` as plain text. Prefer SSO.

No restart needed when adding or switching environments. See [Multi-Environment Management](./multi-environment.md) for full details.

## 6) Check It

Restart the client and ask: "Which tables store AP invoices?" This works without a login. Then ask for live data, such as "Count the invoices in AP_INVOICES_ALL": Chrome opens for sign-in.

## Notes

- For production, add `"OFMCP_READ_ONLY": "true"` to `env`: ofrag then refuses REST writes, ESS jobs and Oracle Integration actions.
- **Upgrading:** replace the program and restart the client. Running clients keep the old version until then.

- The demo license expires after 14 days.
- Make sure the paths match your actual folder structure.
- `GEMINI_API_KEY` is optional but recommended — it enables vector similarity search in `semantic_search`. Get a free key at [Google AI Studio](https://aistudio.google.com/apikey).
- `metadata.db` is a unified database containing schema metadata, vector embeddings, and REST API catalog. No additional database files are needed.
