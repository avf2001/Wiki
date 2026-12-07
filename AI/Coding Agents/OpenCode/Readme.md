# OpenCode

## Полезные плагины
- [OpenCode Orchestrator](https://github.com/agnusdei1207/opencode-orchestrator)
- [Conductor Plugin for OpenCode](https://github.com/derekbar90/opencode-conductor)
- [**Superpowers**](https://github.com/obra/superpowers) - a complete software development methodology for your coding agents, built on top of a set of composable skills and some initial instructions that make sure your agent uses them.

## Workflows
For a brownfield C# ASP.NET application, the most effective OpenCode workflows focus on **establishing context first**, then using **controlled, permission-scoped agents** to make incremental changes safely. Since you are working with an existing codebase, you should avoid letting the agent make broad, unconstrained edits.

### 🗺️ Workflow 1: Map and Document the Existing Codebase First
Before asking OpenCode to write or modify any C# code, you need to give it a map of your application. The agent cannot safely refactor what it does not understand.

*   **Use a "Map Codebase" Command**: You can create a custom OpenCode command (e.g., `/map-codebase`) that spawns parallel sub-agents to analyze different aspects of your solution (e.g., one agent for the `.csproj` dependencies and integration points, one for the architecture and folder structure, one for coding conventions and existing test patterns) . This produces structured markdown files (like `ARCHITECTURE.md` and `CONVENTIONS.md`) in a `.planning/codebase/` folder.
*   **Leverage Onboarding Tools**: If you prefer a guided setup, the `opencode-onboard` wizard explicitly handles brownfield projects. It generates `ARCHITECTURE.md` and `DESIGN.md` from your actual codebase before you start making changes . This ensures the agent has a persistent reference point for the legacy patterns it needs to respect.

### 🛡️ Workflow 2: Configure Safe, Brownfield-Specific Agents
For a legacy ASP.NET app, you want to restrict what the AI can do to prevent accidental damage to critical configuration files or database logic.

*   **Create a "Read-Only" Review Agent**: Define a subagent in `.opencode/agents/` specifically for legacy analysis. Set permissions to `edit: deny` so it can only read files and suggest changes in the chat. This is ideal for asking it to "review the authentication middleware for security issues" without risking unwanted writes .
*   **Use Least-Privilege Permissions**: For agents that do write code, use OpenCode's permission globs to restrict `bash` commands. For example, you can allow `git diff` and `dotnet build` but force the agent to ask for confirmation before running `git commit` or any command that modifies the database .

### 🔌 Workflow 3: Connect OpenCode to Your Running App via MCP (ServiceStack)
If your ASP.NET application uses ServiceStack, you can give OpenCode "eyes" into the live API endpoints using the Model Context Protocol (MCP). This is a powerful way to validate changes.

*   **Setup**: Enable the `ChatFeature` with MCP in your ServiceStack `Program.cs` or `Configure.Ai.cs` file .
*   **Usage**: In OpenCode, use the `/mcp add` command to connect to your local app (e.g., `http://localhost:5000/chat/mcp`). Once connected, you can ask OpenCode to "search for the CoffeeShop API" or "describe the GetCoffeeShopMenu endpoint." For write operations, OpenCode will trigger a two-phase confirmation, showing you a summary and requiring your explicit approval before sending a POST/PUT request to your running app . This is excellent for safely testing how your legacy APIs behave.

### 🤖 Workflow 4: Leverage the .NET SDK for Automation
If you want to script OpenCode's actions (e.g., for CI checks or repetitive refactoring tasks), you can use the official `OpenCodeDotNet.Sdk`.

*   **Integration**: Add the NuGet package to a console tool or test project. You can use `OpenCodeServer.StartAsync()` to spin up a private agent server programmatically .
*   **Use Case**: You could write a C# script that asks the agent to "scan the `Controllers` folder for any usage of the obsolete `[Authorize]` attribute and list the file paths." This keeps the AI's analysis within your .NET ecosystem.

### 💡 Practical Tip for Brownfield Work
Always use **`AGENTS.md`** (or `CLAUDE.md` as a fallback) in the root of your repository. In this file, explicitly state the legacy constraints, such as "Do not upgrade .NET Framework 4.8 to .NET 8 unless asked" or "Always use the existing `LoggingHelper` class instead of `Console.WriteLine`" . This acts as a system prompt that prevents the agent from accidentally modernizing your code in ways you haven't approved.

---
