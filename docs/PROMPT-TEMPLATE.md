# Prompt Template for Future Tasks

Use this prompt format when you ask for new rollout work:

## Context
- Workspace path: <absolute path>
- Goal: <what to build/fix>
- Environment: <OS/Zabbix/Grafana versions>
- Devices: <router models + IPs + roles>

## Inputs
- Existing files: <paths>
- Canonical datasource name: <Grafana datasource>
- Zabbix host/group names: <exact strings>

## Required Output
- Files to create/update: <exact paths>
- Validation commands: <must-run checks>
- Acceptance criteria: <how we know it works>

## Constraints
- No UI clicks / API only OR UI-first (choose one)
- Keep one dashboard per device OR unified dashboard
- Must include rollback notes

## Example
"Work in C:\\...\\Zabbix. Create a reusable MikroTik package for RB5009 + hAP ac2. Use datasource `alexanderzobnin-zabbix-datasource`, host group `Network devices`. Generate one stable dashboard JSON and one per-interface JSON. Add verification SQL and troubleshooting notes."
