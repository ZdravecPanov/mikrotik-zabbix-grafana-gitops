# MikroTik + Zabbix + Grafana GitOps Kit

Reusable repository for:
- MikroTik onboarding in Zabbix (SNMP/ICMP)
- Grafana dashboard imports
- Repeatable rollout for new routers and new servers

## Structure
- `dashboards/` Grafana JSON dashboards
- `mikrotik/` router-side snippets and notes
- `zabbix/` host/template onboarding steps
- `docs/` revision notes and operations runbooks

## Recommended baseline
1. Zabbix host per router with SNMP interface.
2. Link MikroTik SNMP template and validate item states.
3. Use Grafana Zabbix datasource (single canonical datasource only).
4. Import stable dashboard first, then clone/extend.

## Canonical dashboard candidates
- `dashboards/grafana-zabbix-mikrotik-dashboard-v4-db-exact.json`
- `dashboards/grafana-zabbix-mikrotik-dashboard-v8-runtime-only.json`

## Deployment checklist (new router)
1. Enable SNMP on MikroTik with restricted community.
2. Add Zabbix host + SNMP interface + template.
3. Validate `icmpping`, interface RX/TX, status items.
4. Import dashboard JSON and rebind datasource/group/host if needed.
5. Save as production dashboard with router/site name.

## Notes
- Keep only one active Zabbix datasource in Grafana per environment.
- Prefer runtime item names in panels (avoid `{#...}` macro patterns).
- For troubleshooting use SQL on `items` + `item_rtdata` + `history*` tables.
