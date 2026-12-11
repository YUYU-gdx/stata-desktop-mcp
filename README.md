# Stata Desktop MCP

Local Stata execution for Codex and other MCP clients. This is the renamed distribution of YUYU-gdx/stata-fix. The Codex plugin ships the MCP configuration and a workflow skill for Stata and CSMAR research data.

## Codex Desktop

Install a licensed copy of Stata, Git, and [uv](https://docs.astral.sh/uv/getting-started/installation/). Confirm that `uvx` and `git` are on PATH.

```powershell
codex plugin marketplace add YUYU-gdx/stata-desktop-mcp
```

Open the plugin directory in Codex Desktop, select the Stata Desktop MCP marketplace and install **Stata Desktop MCP**. Start a new session. The plugin launches `uvx` with a pinned GitHub release and resolves the Python dependencies on first launch. Ask Codex to run `stata_detect` and then `display 2+2`.

## MCP-only installation

```powershell
codex mcp add stata_desktop -- uvx --from git+https://github.com/YUYU-gdx/stata-desktop-mcp.git@v0.2.0 stata-desktop-mcp
```

Other MCP clients can use [the same stdio configuration](plugins/stata-desktop-mcp/.mcp.json). Use one installation method to avoid duplicate servers. The [workflow skill](SKILL.md) is also available for separate installation.

## Stata and CSMAR

On Windows the MCP prefers Stata Automation COM and opens an isolated session. It can use PyStata when COM is unavailable. To keep a desktop window open, start Stata as a regular desktop application and explicitly select its window with the GUI tools. Windows foreground restrictions can affect command delivery.

The workflow skill routes licensed CSMAR data requests to the Windows CSMAR-PYTHON SDK. Obtain the SDK and access for your own account from CSMAR. Stata and the CSMAR SDK are separately installed products.

## Troubleshooting

See the [workflow skill](SKILL.md#4-安装故障与-cli-备用路径) for the diagnostic sequence, including Stata detection, duplicate plugin instances, COM registration, GUI focus, SDK compatibility, and CLI isolation tests. Open an issue with a minimal reproduction and sanitized logs.

## Development

Run `uv run pytest -q`. The project is released under the [MIT license](LICENSE).
