# Zabbix + Grafana Revision Notes
Date: 2026-03-09
Scope: Ubuntu Zabbix server + MikroTik monitoring + initial Windows security/network setup

## 1) Environment
- Zabbix server host: Ubuntu VM on ESXi
- Zabbix version: 7.0.22
- DB: MariaDB 10.11.x
- Web: Apache + Zabbix frontend
- Grafana: 12.3.1
- Main monitored devices during this revision:
  - MikrotikVPN (MikroTik hAP ac2)
  - Zabbix server (Ubuntu host)
  - ZDRAVEC (Windows host)

## 2) Main Issues Found
1. MariaDB was inactive for a long period (stopped since 2026-01-28), causing unstable/partial Zabbix behavior.
2. systemd jobs were deadlocked (mariadb start waiting while other jobs were running), creating repeated hangs.
3. Grafana dashboards imported from JSON frequently showed "No data" due to datasource/group/host/item binding mismatches.
4. Windows perf counter custom items initially failed because of key escaping and counter resolution issues.

## 3) Corrections Performed
### 3.1 Core platform recovery (successful)
- Cleared blocked systemd job state.
- Restarted MariaDB successfully (active/running).
- Restarted Zabbix server successfully (active/running).
- Verified frontend access and key service ports.

### 3.2 MikroTik onboarding (successful)
- Added MikroTik host in Zabbix via SNMP.
- Corrected SNMP community formatting (removed bad braces/spaces).
- Linked MikroTik template and validated items.
- Disabled one unsupported memory item from MikroTik template.
- Confirmed working ICMP and interface traffic metrics.

### 3.3 Grafana for MikroTik (partially successful)
- Multiple dashboard JSON variants were generated and saved.
- A working state was reached for core MikroTik panels (ICMP + interface traffic) when panel queries were manually bound to correct group/host/item.
- Some large auto-generated variants remained inconsistent due to plugin query binding behavior.

### 3.4 Windows ZDRAVEC event/network setup (successful at item level)
- Added template: Windows eventlog by Zabbix agent active.
- Added/validated custom items:
  - Security failed logons (4625)
  - System new service installed (7045)
  - TCPv4 connections established
  - RAM private working set - telegraf
  - RAM private working set - openvpn (currently unsupported)
- Root cause for openvpn RAM: process/perf counter instance mismatch on Windows host.

## 4) Current Status (as of 2026-03-09)
### Working
- Zabbix server + DB services operational.
- Zabbix frontend login/management operational.
- MikroTik SNMP metrics operational.
- Windows eventlog items (4625/7045) created and enabled.
- Windows TCP established and telegraf RAM items operational.

### Not stable / pending
- OpenVPN RAM counter item on ZDRAVEC is unsupported.
- Some Grafana imported dashboards still show "No data" unless queries are manually rebound in panel editor.
- Security log coverage for Ubuntu is not yet implemented (auth log items not created yet).

## 5) Files Generated During Work
Location: C:\Users\Zdrav\Documents\Codex\Monitoring\Zabbix\Mikrotik and C:\Users\Zdrav\Documents\Codex\Monitoring\Zabbix
- Multiple Grafana JSON drafts for MikroTik (v3/v4/v5/v6/v7/v8)
- Windows/Ubuntu dashboard drafts:
  - windows-zdravec-security-network.json
  - windows-zdravec-security-network-v2-fixed.json
  - windows-zdravec-network-eventlog-tcp-ram-v1.json
  - windows-zdravec-network-eventlog-tcp-ram-v2-stable.json
  - ubuntu-zabbix-server-security-network.json
  - ubuntu-zabbix-server-security-network-v2-fixed.json

## 6) Recommended Next Revision Plan
1. Stabilize one canonical Grafana datasource and remove duplicate Zabbix datasources.
2. Build dashboards panel-by-panel from a verified working panel (clone method), not by bulk import first.
3. Implement Ubuntu security items:
   - auth.log failed ssh/sudo monitoring via log/logrt keys.
4. Fix/replace openvpn RAM metric on ZDRAVEC:
   - detect exact process instance name from perf counters and update item key.
5. Create final production dashboards only after all item states are 0 and have recent values.

## 7) Validation Checklist for Future Review
- systemctl is-active mariadb
- systemctl is-active zabbix-server
- Zabbix Latest data has recent timestamps for target items
- item_rtdata.state = 0 for all dashboard metrics
- Grafana panel inspector returns actual time series (not empty)

## 8) Security Note
- Administrative credentials were used during troubleshooting in terminal/API calls.
- Rotate all temporary/shared passwords and tokens after this revision.
