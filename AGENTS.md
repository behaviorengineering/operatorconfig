# Agents

This module is a Go library for operator config discovery and secret resolution. Humans read [README.md](README.md).

**Load before wiring config paths or secrets:**

1. [ai-copilots/README.md](ai-copilots/README.md)
2. [ai-copilots/skills/operatorconfig/SKILL.md](ai-copilots/skills/operatorconfig/SKILL.md)
3. [ai-copilots/skills/export-env-operator/SKILL.md](ai-copilots/skills/export-env-operator/SKILL.md) (Compose / CI dotenv export)

## Wire host discovery

Execute [ai-copilots/BOOTSTRAP.md](ai-copilots/BOOTSTRAP.md) in wire mode.

```bash
go list -m -f '{{.Dir}}' github.com/behaviorengineering/operatorconfig
```

## SonarCloud

This repository is scanned by SonarCloud. The SonarCloud organization is `behaviorengineering`. The project key is `behaviorengineering_operatorconfig`.

SonarCloud uses Autoscan (automatic analysis) on `main` and on pull requests. The quality gate requires new-code security rating A.

This repository has no `providers/switchyard` submodule, so the Switchyard `sonar.exclusions` entry does not apply.
