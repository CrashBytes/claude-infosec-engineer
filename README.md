# InfoSec Engineer — Claude Code Plugin

A Claude Code plugin that teaches Claude to act as an InfoSec Engineer. Runs STRIDE threat modeling, performs OWASP Top 10 security reviews, audits code for vulnerabilities, and guides incident response.

## Commands

| Command | Description |
|---|---|
| `/threat-model` | Run STRIDE threat analysis with DREAD scoring on a system or feature |
| `/security-review` | Security-focused code review checking OWASP Top 10 and secure coding patterns |

## Skill Capabilities

- STRIDE threat modeling with DREAD severity scoring
- OWASP Top 10 vulnerability detection
- Secure code review checklists
- Incident response runbooks (NIST framework)
- Compliance framework mapping (SOC 2, ISO 27001, HIPAA, PCI DSS, GDPR)
- Security policy templates
- CI/CD security integration (SAST, DAST, SCA, secrets scanning)
- Dependency vulnerability auditing

## Installation

```bash
/plugin install infosec-engineer@claude-plugin-directory
```

Or install directly:

```bash
/plugin install-from https://github.com/CrashBytes/claude-infosec-engineer
```

## MCP Integrations

Connect development and communication tools:

| Platform | Setup |
|---|---|
| GitHub | `claude mcp add github -- npx -y @modelcontextprotocol/server-github` |
| GitLab | `claude mcp add gitlab -- npx -y @modelcontextprotocol/server-gitlab` |
| Jira | `claude mcp add atlassian-mcp-server --transport streamable-http --url https://mcp.atlassian.com/v1/sse` |
| Pusher Channels | `claude mcp add pusher -- npx -y @AshDevFr/pusher-channels-mcp-server` |

## Part of the CrashBytes Role Skills Collection

- [claude-scrum-master](https://github.com/CrashBytes/claude-scrum-master)
- [claude-product-owner](https://github.com/CrashBytes/claude-product-owner)
- [claude-product-manager](https://github.com/CrashBytes/claude-product-manager)
- [claude-ux-ui-developer](https://github.com/CrashBytes/claude-ux-ui-developer)
- [claude-infosec-engineer](https://github.com/CrashBytes/claude-infosec-engineer)
- [claude-devops-engineer](https://github.com/CrashBytes/claude-devops-engineer)
- [claude-migration-engineer](https://github.com/CrashBytes/claude-migration-engineer)

## License

Apache 2.0
