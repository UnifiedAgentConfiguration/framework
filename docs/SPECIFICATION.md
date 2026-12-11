# Unified Agent Configuration Framework Specification

**Version:** 1.0.0

## Scope

Unified Agent Configuration defines how a project configuration, declared Marketplaces, and a code repository configure the Codex or Claude Code harness for a local workspace. The `agentctl` 1.0.0 CLI is the reference implementation. This version specifies only behavior that the CLI provides.

Shared conventions and policies come from profiles maintained by a central team or by the project team. AgentCtl installs their instructions, agent settings, and event hooks into the managed workspace. Hook commands can check policy compliance when their configured events occur.

## Repository roles

| Repository | Role |
| --- | --- |
| [framework](https://github.com/UnifiedAgentConfiguration/framework) | This architecture and its contracts. |
| [agentctl](https://github.com/UnifiedAgentConfiguration/agentctl) | Workspace setup, managed agent homes, diagnostics, and updates. |
| [marketplace-dummy](https://github.com/UnifiedAgentConfiguration/marketplace-dummy) | Example Marketplace with AgentCtl profiles and agent defaults. |
| [project-example](https://github.com/UnifiedAgentConfiguration/project-example) | Example private project configuration. |
| [project-dummy](https://github.com/UnifiedAgentConfiguration/project-dummy) | Example code repository. |

A project configuration and its code repository are separate. The configuration directory contains `project.yaml`, private instructions, optional skills, a specification directory, and optional profile selections. The code repository contains application code and tests. AgentCtl records its machine-local workspace state outside both repositories.

## Configuration sources

AgentCtl combines three sources:

1. **Declared Marketplace sources.** A Marketplace can supply native agent plugins and, with `agentctl: true`, AgentCtl conformance profiles and agent defaults. A forced profile is applied when its Marketplace is declared. A central team or a project team can own the source.
2. **Project configuration.** `project.yaml` selects agents, Marketplace sources, a code repository, a specification directory, project-wide plugins and skills, environment variables, and optional repository paths.
3. **Project repository.** The checkout supplies code, tests, and its own files. Tracked and unowned checkout files remain under the project's control.

The effective configuration depends on the declared sources and the selected local checkout. Project teams choose which sources to declare; a forced profile is mandatory within a declared source. Managed settings and hooks do not by themselves create a security boundary.

## Project manifest

A `project.yaml` uses `kind: project` and `apiVersion: uac@v1.0.0`. It declares `codex`, `claude-code`, or both. Marketplace and repository sources use `local`, `github`, or `remote` notation. Git-backed sources may select a ref; local sources use filesystem paths.

The `project` section requires `repository` and `specification`. It may declare `environmentVariables`, project-wide `plugins`, standalone `skills`, and `paths`. A path may add environment variables and skills. Plugins cannot be declared on a path. A project may choose `openspec` or `speckit` as its specification type. AgentCtl links an OpenSpec directory into the checkout; for Spec Kit it keeps `.specify` in the configuration directory and sets `SPECIFY_INIT_DIR` when starting an agent. AgentCtl does not install either specification tool.

The [AgentCtl manifest contract](https://github.com/UnifiedAgentConfiguration/agentctl/blob/main/openspec/specs/project-manifest/spec.md) defines the accepted fields and validation rules. The [project example](https://github.com/UnifiedAgentConfiguration/project-example/blob/main/project.yaml) provides a complete configuration.

## Marketplaces and conformance profiles

A Marketplace entry registers native plugins by default. `plugins: false` disables native registration. `agentctl: true` enables the Marketplace's `.agentctl/config.yaml` profile catalog, whose API version is `agentctl.uac/v1.0.0`. At least one of these two capabilities must be enabled.

AgentCtl's named technology profiles serve as conformance profiles: each groups conventions and optional policy checks for a project or technology. The catalog field remains `profiles`. A profile is `forced` or `optional`. A forced profile applies at the repository root whenever its Marketplace is declared. Interactive setup can select an optional profile at the root or at a declared project path. Selected profiles and approved optional hook IDs are stored in the private configuration's `.agentctl/selections.yaml`. Update applies forced profiles and the recorded optional selections; a newly added optional hook waits for another setup selection.

A profile may add an `AGENTS.md` snippet, declared assets, AI hooks, and Git hooks. AgentCtl composes the snippet into managed instructions and copies assets into managed checkout storage. Git hooks are repository-wide and use a worktree-specific `core.hooksPath`. Path-scoped AI hooks run only for the selected path. Native agents may still require their own trust confirmation before running hooks.

An opted-in Marketplace may also provide `.agentctl/agents/codex/config.toml` and `.agentctl/agents/claude-code/settings.json`. Setup and update merge them into the corresponding managed agent homes. Marketplace values replace matching local values; unrelated local values remain. JSON objects merge recursively. Later Marketplace entries take precedence. `<PROJECT CONFIG DIR>` and `<PROJECT REPOSITORY DIR>` resolve to canonical local paths.

A Marketplace is a declared source. Central and project teams can publish conformance profiles there. AgentCtl applies the selected source; it does not verify organizational authority beyond the declaration in `project.yaml`.

## Conventions and policy checks

Conformance profiles can express conventions in `AGENTS.md`, set agent defaults, and attach commands to supported AI and Git events. AgentCtl generates native hook configuration and a Git hook path, then forwards hook exit statuses. Git hooks with failing commands stop the corresponding Git operation. AI hook behavior follows the supported native agent's event and exit semantics, including any native trust decision.

`agentctl doctor` checks whether managed configuration and hook files match the declared sources; it does not execute every policy check or certify a repository as compliant. A central team can publish forced profiles in a shared Marketplace; a project team can publish profiles in its own declared Marketplace. Git hooks are local checks, so repository-level protections remain a separate control.

## Plugins, skills, and instructions

Native plugins use `plugin@native-marketplace-name` identities and apply to the whole checkout for the selected agents. AgentCtl registers the declared Marketplace and invokes the native agent CLI to install plugins. Optional exact or caret SemVer constraints are checked against the installed native version; the native install command does not select a version.

Standalone skills are declared directly in `project.skills` or `project.paths[].skills`. AgentCtl resolves a named `SKILL.md` from a local or Git source and copies its directory into the managed skill location for Codex or Claude Code. Root skills apply throughout the repository; path skills add to that path and its descendants. AgentCtl detects source or destination conflicts and preserves tracked, unowned, or locally modified checkout files.

Private Markdown templates under `instructions/` are copied to managed checkout paths. AgentCtl adds scope guidance to `AGENTS.md` and writes a `CLAUDE.md` import where Claude Code is configured. These files guide agent behavior; they do not enforce filesystem access.

## Workspace lifecycle

- `agentctl init` creates an editable project configuration without overwriting an existing manifest.
- `agentctl setup` binds or clones a checkout, copies managed instructions and skills, configures selected profiles and hooks, registers native Marketplaces and plugins, and prepares isolated agent homes.
- `agentctl doctor` reports drift in the managed workspace.
- `agentctl update` reconciles a registered workspace or bootstraps a checkout from an existing configuration.
- `agentctl start codex` and `agentctl start claude` run the native agent from an isolated home. The nearest configured project path selects path-specific environment variables and skills.
- `agentctl workspace` lists, inspects, cleans up, loads, and unloads local workspace registrations. Shell initialization is available for bash, zsh, and PowerShell.

Setup and update preserve user-owned checkout content and stop on conflicting destinations. `--dry-run` previews an existing checkout without changing it. Machine-local state uses schema version `1.0.0` under the user's `.agentctl/workspaces/` directory. AgentCtl JSON output uses `schemaVersion: "1.0.0"`.

The executable, the project manifest contract, the Marketplace profile contract, and this specification use version 1.0.0.

## Security boundary

Managed Codex and Claude Code homes separate project settings from personal agent settings. This isolation is configuration management, not a sandbox. Marketplace assets and policy hooks can execute local commands. Native agent trust prompts, operating-system permissions, repository protections, and any sandbox configured in the native agent remain responsible for their own enforcement.
