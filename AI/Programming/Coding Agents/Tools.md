# Инструменты

- [MCP серверы]()
  - [Roslyn](#roslyn)

- [Git. Ship. Done.](https://github.com/open-gsd/gsd-core) - A light-weight meta-prompting, context engineering, and spec-driven development system for Claude Code, OpenCode, 
Antigravity CLI, Kimi CLI, Kilo, Codex, Copilot, Cursor, Windsurf, and more. [Site](https://opengsd.net/)
- [BMad Method](https://github.com/bmad-code-org/bmad-method) - Breakthrough Method for Agile Ai Driven Development [Site](https://docs.bmad-method.org/)

## MCP Servers

### Roslyn

#### Установка
Ввести команду
```shell
dotnet tool install -g RoslynMcp
```
или скачать nuget пакет `https://www.nuget.org/packages/RoslynMcp`
```shell
dotnet tool install --global --add-source ~ RoslynMcp --version 1.2.3
```
#### Настройка OpenCode
`opencode.json` file:
```
{
}
```

3. аа
```shell
load_solution @src/Solution.sln
analyzteh the solution for outdated patterns
```
# Roslyn
View avalable tools
```
List all available Roslyn MCP tools
```

# DotNetCodeReviewer MCP Server

dotnet tool install --global --add-source ~ DotNetCodeReviewer.McpServer --version 1.0.0

opencode
```json
"dotnet-code-reviewer": {
    "type": "local",
    "command": [ "dncr-mcp" ]

}
```

## Available Tools
| | |
|-|-|
| review_file | Review a single C# file |
| review_project | Review every C# file under a directory |
| check_clean_architecture | Validate Clean Architecture layer boundaries |
| audit_nuget | Check NuGet package-reference hygiene |
| scan_security | Security-focused scan (SQL injection, secrets, weak crypto) |
| audit_ef_core | Entity Framework / data-access scan |
| check_async_patterns | Async-correctness scan |
| suggest_tests | Suggest unit-test scenarious for a file |

## Skills
- /graphiphy
- /awesome-design-md
- /get-shit-done
- /everything-claude-code
- /ui-ux-pro-max
- /grill-me
- /superpowers
- /to-spec
- /agent-browser

## Other
- OpenSpec
- Spec Kit
- Context7
- Impeccable
