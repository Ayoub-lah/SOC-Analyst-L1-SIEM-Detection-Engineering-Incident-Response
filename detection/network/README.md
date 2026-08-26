# Détections — Réseau

| Scénario | Fichier requête | MITRE |
|---|---|---|
| Network Scanning | [`../../splunk/queries/04-network-scanning.spl`](../../splunk/queries/04-network-scanning.spl) | T1046 |

Source : logs firewall pfSense (syslog UDP:514, sourcetype `pfsense`).

**Note d'architecture** : le trafic entre machines du même sous-réseau interne (ex. Kali → Ubuntu)
ne traverse pas pfSense et n'est donc jamais logué côté firewall. Seul le trafic routé
via pfSense (LAN → WAN, ex. vers la VM Splunk) génère des logs réseau exploitables.
