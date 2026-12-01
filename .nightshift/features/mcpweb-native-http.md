---
status: exploring
---

# Native HTTP hosting for McpWeb

Source: a session on 2026-12-01 in which the user asked how much work a more reliable replacement for the "Open WebUI McpWeb Bridge" scheduled task would be. This draft records the current setup, the proposed replacement and the questions that the user has not yet decided.

## Current setup

The bridge lives outside the repository, in `%LOCALAPPDATA%\ai-docker\mcpweb\`:

- `Install-McpWebBridge.ps1` generates a bearer key into `McpWeb.json` and registers the scheduled task. The task runs with an interactive logon, so it runs only while the user is logged in. A daily trigger repeats every 2 minutes, and the setting `MultipleInstances IgnoreNew` turns that repetition into a restart loop.
- `Run-McpWebBridge.ps1` starts `mcpo` 0.0.21 through `uvx --offline`. `mcpo` wraps the published `McpWeb.exe` over stdio and serves it as OpenAPI on `127.0.0.1:18573` with `--strict-auth`. The script polls `/openapi.json` every 45 seconds, and it kills the process tree when a health check fails or after 12 hours.
- `Configure-OpenWebUI.ps1` writes one tool connection of type `openapi` with the URL `http://host.docker.internal:18573` directly into the `tool_server.connections` row of the Open WebUI database inside the `open-webui` container. It then verifies the three tool paths and calls `get_context` from inside the container.

Each of these parts can break the bridge on its own: the Python toolchain and the offline package cache that `uvx --offline` needs, the stdio-to-OpenAPI translation in `mcpo`, the timing windows of the supervising script, the Task Scheduler restart loop and the hardcoded path to the Release publish output. The task was disabled on 2026-12-01; this draft does not record why.

## Proposed design

McpWeb serves MCP over HTTP itself and runs as a Windows service, so that `mcpo`, `uvx`, the supervising script and the scheduled task all go away.

1. **An HTTP mode in McpWeb.** `McpWeb/Program.cs` builds a generic host with `WithStdioServerTransport()`. An HTTP mode would build a `WebApplication` with `ModelContextProtocol.AspNetCore`, call `WithHttpTransport()` and map the endpoint with `MapMcp()`. The tool registrations, services and configuration stay shared between the modes. A command-line switch or a configuration key selects the mode, so that Claude Code keeps using stdio.
2. **Bearer authentication.** A small middleware checks the existing key from `McpWeb.json`, which replaces `mcpo --strict-auth`.
3. **Windows service hosting.** `Microsoft.Extensions.Hosting.WindowsServices` and `UseWindowsService()` let the Service Control Manager run McpWeb, and `sc.exe failure` sets recovery actions that restart it when it exits.
4. **Native MCP in Open WebUI.** Open WebUI connects to the MCP endpoint directly over Streamable HTTP, without an OpenAPI translation. `Configure-OpenWebUI.ps1` then writes an MCP connection instead of an `openapi` connection.

The server binds `127.0.0.1:18573` as `mcpo` does today. The container already reaches that loopback listener through `host.docker.internal`, as the verification in `Configure-OpenWebUI.ps1` shows.

The estimate from the session is half a day to a day. Most of that time goes to HTTP integration tests next to the stdio tests in `McpWebIntegrationTests.cs` and to the install script for the service.

## Alternative considered

A service wrapper such as NSSM or WinSW could replace only the scheduled task and keep `mcpo`. That costs about an hour, but it keeps the Python toolchain and the translation layer, which are the likeliest sources of failure.

## Open questions

- **Open WebUI support for native MCP.** The session recalled from memory that Open WebUI supports MCP over Streamable HTTP from about version 0.6.31. Nobody has checked the installed version, or the connection type and fields that the `tool_server.connections` row needs for an MCP connection.
- **Service account and secrets.** The Serper key lives in `appsettings.Development.json`, and the bridge sets `DOTNET_ENVIRONMENT=Development` per process. A service needs that environment variable set on the service, and the key needs to live somewhere that the service account can read.
- **Hang detection.** The current script restarts McpWeb when a health probe fails, but the recovery actions of the Service Control Manager restart it only when the process exits. If the bridge has hung without exiting in practice, the design needs a health endpoint or a watchdog that makes the process exit.
- **Deployment folder.** If the service runs the exe from the repository's publish folder, every `dotnet publish` fails while the service holds the file locked. A deploy step that copies the build to a folder of its own avoids that.
- **Where the install scripts live.** The bridge scripts are outside the repository today. The service install script could stay beside them or move into the repository.
