# SOC Lab: Monitoring and Detection

A monitoring and detection lab built during an internship at a car dealership group.

## Stack

| Component | Version | Role |
|-----------|---------|------|
| pfSense | 2.9.0 | Firewall (WAN / LAN) |
| Zabbix | 7.0 | Monitoring with availability alerts |
| Wazuh | 4.9 | SIEM with MITRE ATT&CK mapping |

## Architecture

```text
            WAN
             |
      +-------------+
      |   pfSense   |  firewall
      +-------------+
             |
            LAN
             |
     +-------+--------------+
     |       |              |
+--------+ +--------+ +------------+
| Zabbix | | Wazuh  | | Monitored  |
| server | | server | | hosts      |
|        | |        | | (agents)   |
+--------+ +--------+ +------------+
```

## Results

- **271 MITRE ATT&CK alerts over the full test campaign.**
- **Agent failure detected in 3 minutes.**

## Screenshots

### Wazuh: MITRE ATT&CK dashboard

![Wazuh MITRE ATT&CK dashboard](docs/screenshots/wazuh-mitre.png)

*Dashboard view over a 24-hour window*

### Zabbix: global dashboard

![Zabbix dashboard with current problems](docs/screenshots/zabbix-dashboard.png)

### pfSense: LAN setup in the installer

![pfSense installer, LAN network mode setup](docs/screenshots/pfsense-01.png)

### pfSense: LAN configuration from the console

![pfSense console, static LAN configuration and subnet mask](docs/screenshots/pfsense-04.png)

### pfSense: console menu after LAN configuration

![pfSense 2.9.0 console menu](docs/screenshots/pfsense-07.png)

More pfSense screenshots are available in [docs/screenshots/](docs/screenshots/).
