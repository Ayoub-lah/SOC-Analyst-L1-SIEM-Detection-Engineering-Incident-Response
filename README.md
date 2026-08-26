# SOC-Splunk-Lab

Mise en place d'un **SOC virtuel basé sur Splunk SIEM**, reproduisant les principales activités d'un SOC Analyst L1 : collecte de logs, détection, corrélation, investigation, mapping MITRE ATT&CK et réponse à incident.

## Contexte

Ce laboratoire simule un environnement d'entreprise complet — Windows, Linux, firewall, machine attaquante — surveillé par Splunk Enterprise comme SIEM central. L'objectif est de démontrer une chaîne de sécurité de bout en bout : **génération d'événements → collecte → SIEM → détection → alerte → investigation → MITRE ATT&CK → réponse → rapport d'incident**.

## Architecture

```
                         INTERNET
                            |
                       +---------+
                       | pfSense |
                       | Firewall|
                       +----+----+
                            |
                 +----------+----------+
                 |                     |
          +------+-------+      +------+-------+
          | Windows 10   |      | Ubuntu       |
          | Endpoint     |      | Server       |
          | Sysmon       |      | SSH / HTTP   |
          +------+-------+      +------+-------+
                 |                     |
                 +----------+----------+
                            |
                            v
                  +-------------------+
                  | Splunk Universal  |
                  | Forwarder         |
                  +---------+---------+
                            |
                            v
                  +-------------------+
                  | Splunk Enterprise |
                  |       SIEM        |
                  +---------+---------+
                            |
             +--------------+--------------+
             |              |              |
             v              v              v
         Dashboard       Alerts       Investigation

                     ^
                     |
              +------+------+
              |    Kali     |
              |  Attacker   |
              +-------------+
```

- **EVE-NG** (VM VMware) héberge 4 nœuds réseau : pfSense, Windows-10-Endpoint (Sysmon), Ubuntu-Server, Kali-Attacker — sous-réseau `192.168.50.0/24`
- **Splunk Enterprise** tourne sur une VM VMware séparée (Ubuntu Linux) — sous-réseau `192.168.51.0/24` (VMnet1, hôte uniquement)
- pfSense fait le pont entre les deux réseaux (LAN interne ↔ WAN vers Splunk)

## Composants

| Composant | Rôle |
|---|---|
| **Splunk Enterprise** | SIEM central — réception, indexation, recherche, corrélation, alertes, dashboards |
| **Splunk Universal Forwarder** | Installé sur Windows-10-Endpoint et Ubuntu-Server, transfère les logs vers Splunk |
| **Windows-10-Endpoint + Sysmon** | Poste victime — génère Windows Event Logs et logs Sysmon (création de processus, connexions réseau) |
| **Ubuntu-Server** | Serveur Linux — SSH, service HTTP, logs système et applicatifs |
| **pfSense** | Firewall — logs réseau (connexions autorisées/bloquées) |
| **Kali Linux** | Machine attaquante — Nmap, Hydra, Gobuster, curl, scripts de simulation |

## Scénarios de détection implémentés

| # | Scénario | MITRE ATT&CK |
|---|---|---|
| 1 | SSH Brute Force | T1110 |
| 2 | Windows Brute Force | T1110 |
| 3 | PowerShell suspect (commande encodée) | T1059.001 |
| 4 | Network Scanning | T1046 |
| 5 | Web Enumeration | T1595.003 |
| 6 | User-Agent suspect | T1595 |
| 7 | Account Compromise (corrélation) | T1110 → T1078 |
| 8 | Multi-Stage Attack (chaîne complète) | T1046 → T1110 → T1078 → T1059.003 |

Voir [`mitre/attack-mapping.md`](mitre/attack-mapping.md) pour le détail complet.

## Structure du repository

```
SOC-Splunk-Lab/
├── README.md
├── architecture/
│   └── network-diagram.png
├── splunk/
│   ├── queries/          # Requêtes SPL de détection (une par scénario)
│   └── alerts/           # Configuration des alertes Splunk
├── detection/
│   ├── windows/          # Détections basées sur logs Windows/Sysmon
│   ├── linux/            # Détections basées sur logs Linux (auth.log, HTTP)
│   └── network/          # Détections basées sur logs pfSense
├── attacks/
│   ├── brute-force/
│   ├── port-scan/
│   ├── powershell/
│   └── web-enumeration/
├── incidents/
│   ├── INC-001.md        # SSH Brute Force
│   ├── INC-002.md        # Account Compromise
│   └── INC-003.md        # Multi-Stage Attack
├── mitre/
│   └── attack-mapping.md
├── screenshots/
│   ├── dashboard.png
│   ├── alerts.png
│   └── investigation.png
└── documentation/
    ├── installation.md
    ├── configuration.md
    └── detection.md
```

## Compétences démontrées

- **SOC** : Monitoring, Alert Triage, Incident Detection, Investigation, Incident Response
- **SIEM** : Splunk, gestion des logs, corrélation d'événements, alerting, dashboarding
- **Detection Engineering** : SPL, règles de détection, tuning d'alertes, analyse de faux positifs
- **Threat Detection** : MITRE ATT&CK, analyse d'IOC, analyse réseau et endpoint
- **Systèmes** : Windows, Linux, Sysmon, SSH
- **Réseaux** : TCP/IP, Firewall (pfSense), scan de ports

## Auteur

Projet réalisé par Ayoub Lahlaibi, dans le cadre du Master Sécurité IT & Big Data (FSTT, Université Abdelmalek Essaâdi), en complément du cursus universitaire.

- GitHub : [github.com/Ayoub-lah](https://github.com/Ayoub-lah)
- LinkedIn : ayoub-lahlaibi
