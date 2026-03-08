# MikroTik Router SNMP Baseline

## RouterOS commands (example)

```routeros
/snmp set enabled=yes contact="NOC" location="Site-A"
/snmp community add name=monitoringRO addresses=<ZABBIX_SERVER_IP>/32 read-access=yes
```

## Validate
- Router reachable from Zabbix server
- UDP/161 allowed
- Correct community configured in Zabbix host interface
