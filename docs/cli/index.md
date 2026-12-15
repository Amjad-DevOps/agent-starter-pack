# CLI Reference

The Agent Starter Pack provides a command-line interface (CLI) to create and setup Generative AI Agent templates in Google Cloud. 

## Migrating to Agents CLI

The `agent-starter-pack` command is a compatibility entry point for the newer [Agents CLI](https://google.github.io/agents-cli/).

| Agent Starter Pack | Agents CLI |
| --- | --- |
| `uvx agent-starter-pack create` | `uvx google-agents-cli create` or `uvx google-agents-cli scaffold create` |
| `uvx agent-starter-pack enhance` | `uvx google-agents-cli scaffold enhance` |
| `uvx agent-starter-pack upgrade` | `uvx google-agents-cli scaffold upgrade` |
| `uvx agent-starter-pack setup-cicd` | `uvx google-agents-cli infra cicd` |
| `uvx agent-starter-pack register-gemini-enterprise` | `uvx google-agents-cli publish gemini-enterprise` |
| `-d agent_engine` | `-d agent_runtime` |

Use `uvx google-agents-cli --help` to discover the current command groups. For the full migration instructions, see the [Agents CLI migration guide](https://google.github.io/agents-cli/reference/from-agent-starter-pack/).

## Available Commands

- [`create`](create.md) - Create a new generative AI application project
- [`setup-cicd`](setup_cicd.md) - Set up CI/CD pipeline for your project
- [`enhance`](enhance.md) - Add agent-starter-pack capabilities to existing projects without creating a new directory
- [`extract`](extract.md) - Create a minimal, shareable agent by removing deployment scaffolding
- [`upgrade`](upgrade.md) - Upgrade project to the latest agent-starter-pack version
- [`list`](list.md) - List available agents and templates
- [`register-gemini-enterprise`](register_gemini_enterprise.md) - Register a deployed Agent Engine to Gemini Enterprise

For detailed usage instructions, click on the command links above.
