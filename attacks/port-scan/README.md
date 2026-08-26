# Port Scanning — Commandes de simulation

## Reconnaissance / Network Scanning
```bash
nmap -sV --top-ports 100 192.168.51.20
```

**Point important** : cibler la VM Splunk (`192.168.51.20`, traversant pfSense) plutôt qu'une
machine du même sous-réseau LAN que l'attaquant (Kali → Windows/Ubuntu, tout sur `192.168.50.0/24`,
ne traverse jamais pfSense donc ne génère aucun log firewall).

**Prérequis Splunk-side** : activer sur pfSense le logging des connexions autorisées en plus
des connexions bloquées (voir `documentation/configuration.md`), sinon seule une fraction
du trafic scanné apparaît dans les logs.
