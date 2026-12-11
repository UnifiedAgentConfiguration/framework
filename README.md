# Unified Agent Configuration Framework

**Version:** 1.0.0

Unified Agent Configuration configures Codex and Claude Code harnesses from a project configuration, declared Marketplaces, and a code repository. The `agentctl` CLI is its reference implementation. Central or project teams can define conventions and policy checks in conformance profiles.

![Unified Agent Configuration Framework — configuration layers and managed agent environments](assets/framework-big-picture.png)

## What version 1.0.0 provides

| Source | Contribution |
| --- | --- |
| Marketplace | Native agent plugins and, when enabled, AgentCtl conformance profiles, policy hooks, instructions, and default agent settings. |
| Project configuration | `project.yaml`, private instructions, selected skills and profiles, environment variables, and specification files. |
| Project repository | Application code, tests, and project-owned files. |

Marketplaces are explicitly listed in `project.yaml`. A central team can maintain shared profiles, while a project team can maintain project-specific profiles. Forced profiles apply whenever their Marketplace is declared.

The project configuration stays separate from the code repository. AgentCtl copies or links only managed files into the checkout, records ownership locally, and preserves tracked or unowned checkout files. Codex and Claude Code run with separate managed homes; personal agent settings are not copied into them.

## Use agentctl

1. Run `agentctl init PROJECT_CONFIG_DIR` to create a project configuration.
2. Fill in the repository source in `project.yaml`.
3. Run `agentctl setup PROJECT_CONFIG_DIR --target PROJECT_REPOSITORY_DIR` to prepare a checkout.
4. Run `agentctl doctor` to inspect the installed workspace and `agentctl update` to apply configuration changes.
5. Run `agentctl start codex` or `agentctl start claude` from the repository root or a configured project path.

`agentctl workspace` provides local workspace inspection, cleanup, and shell load/unload commands. The [agentctl repository](https://github.com/UnifiedAgentConfiguration/agentctl) documents installation, the manifest, Marketplace profiles, skills, hooks, and command behavior.

## Conformance and policy checks

A Marketplace with `agentctl: true` can provide forced or optional conformance profiles. Forced profiles apply when that Marketplace is declared; optional profiles and their hooks are selected during setup and recorded in the private project configuration. Marketplace defaults can merge into the isolated `config.toml` and `settings.json` of the supported agents.

Standalone skills can be selected for the repository root or a declared path. Native plugins are project-wide. Profile instructions express conventions; AI and Git hooks run policy commands at configured events. AgentCtl's `doctor` checks that the managed configuration is installed, while hook commands perform their own checks. Native trust prompts and operating-system permissions remain in effect. Local Git hooks do not replace server-side repository protections.

## Contracts and examples

The [Framework Specification](docs/SPECIFICATION.md) describes the implemented 1.0.0 model. The [AgentCtl OpenSpec contracts](https://github.com/UnifiedAgentConfiguration/agentctl/tree/main/openspec/specs) define CLI behavior and the `uac@v1.0.0` project manifest. The Marketplace profile catalog uses `agentctl.uac/v1.0.0`.

- [Marketplace example](https://github.com/UnifiedAgentConfiguration/marketplace-dummy)
- [Project configuration example](https://github.com/UnifiedAgentConfiguration/project-example)
- [Code repository example](https://github.com/UnifiedAgentConfiguration/project-dummy)

## License

Copyright © 2026 Stefan Bechtold.

Licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).

SPDX-License-Identifier: Apache-2.0
