# MITRE ATT&CK — Tableau de correspondance

Ce tableau relie chaque scénario de détection implémenté dans le SOC-Splunk-Lab aux techniques MITRE ATT&CK correspondantes.

## Vue d'ensemble

| # | Scénario | Technique(s) MITRE | Tactique(s) | Source des logs | Alerte Splunk |
|---|---|---|---|---|---|
| 1 | SSH Brute Force | **T1110** — Brute Force | Credential Access | `/var/log/auth.log` (Ubuntu Forwarder) | ✅ Créée |
| 2 | Windows Brute Force | **T1110** — Brute Force | Credential Access | Windows Security Event Log (4625) | ✅ Créée |
| 3 | PowerShell suspect | **T1059.001** — Command and Scripting Interpreter: PowerShell | Execution | Sysmon Event ID 1 (Process Create) | ✅ Créée |
| 4 | Network Scanning | **T1046** — Network Service Scanning | Discovery | Logs firewall pfSense | ✅ Créée |
| 5 | Web Enumeration | **T1595.003** — Active Scanning: Wordlist Scanning | Reconnaissance | Logs serveur HTTP | ✅ Créée |
| 6 | User-Agent suspect | **T1595** — Active Scanning | Reconnaissance | Logs serveur HTTP (User-Agent) | ✅ Créée |
| 7 | Account Compromise | **T1110** → **T1078** (Valid Accounts) → **T1059.001** | Credential Access → Defense Evasion/Persistence → Execution | Windows Security Event Log + Sysmon | ✅ Créée |
| 8 | Multi-Stage Attack | **T1046** → **T1110** → **T1078** → **T1059.003** (Command Shell) | Discovery → Credential Access → Defense Evasion → Execution | pfSense + auth.log Ubuntu | Corrélation manuelle (INC-003) |

## Détail par technique

### T1110 — Brute Force
**Tactique** : Credential Access
**Détection** : Volume anormal de tentatives d'authentification échouées depuis une même IP dans une fenêtre de temps courte (seuil : > 5 échecs).
**Scénarios concernés** : SSH Brute Force, Windows Brute Force, Account Compromise, Multi-Stage Attack

### T1078 — Valid Accounts
**Tactique** : Defense Evasion, Persistence, Privilege Escalation, Initial Access
**Détection** : Connexion réussie immédiatement après une série d'échecs d'authentification (corrélation temporelle).
**Scénarios concernés** : Account Compromise, Multi-Stage Attack

### T1059.001 — Command and Scripting Interpreter: PowerShell
**Tactique** : Execution
**Détection** : Usage de l'argument `-EncodedCommand` (ou variantes `-enc`, `-e`) dans la ligne de commande PowerShell, capturé via Sysmon Event ID 1.
**Scénarios concernés** : PowerShell suspect, Account Compromise

### T1059.003 — Command and Scripting Interpreter: Windows Command Shell / Unix Shell
**Tactique** : Execution
**Détection** : Commande encodée en Base64 pipée directement vers un interpréteur shell (`base64 -d | bash`).
**Scénarios concernés** : Multi-Stage Attack

### T1046 — Network Service Scanning
**Tactique** : Discovery
**Détection** : Nombre élevé de ports distincts testés depuis une même IP source vers une même cible dans un intervalle de temps court (seuil : > 10 ports distincts).
**Scénarios concernés** : Network Scanning, Multi-Stage Attack

### T1595 / T1595.003 — Active Scanning / Wordlist Scanning
**Tactique** : Reconnaissance
**Détection** : Pic de requêtes HTTP 404 (énumération de répertoires/fichiers) et/ou présence de User-Agent associés à des outils de reconnaissance connus (sqlmap, Nikto, gobuster, nmap, masscan).
**Scénarios concernés** : Web Enumeration, User-Agent suspect

## Couverture par tactique MITRE ATT&CK

| Tactique | Techniques couvertes |
|---|---|
| Reconnaissance | T1595, T1595.003 |
| Discovery | T1046 |
| Credential Access | T1110 |
| Defense Evasion | T1078, T1059.001 |
| Execution | T1059.001, T1059.003 |
| Persistence / Privilege Escalation / Initial Access | T1078 |

## Notes

- Les seuils de détection (nombre d'échecs, nombre de ports, nombre de requêtes 404) ont été calibrés empiriquement lors des tests du laboratoire et devraient être ajustés selon le contexte réel de production (taille de l'infrastructure, comportement normal des utilisateurs).
- Certaines techniques (T1078, T1059.003) n'ont été observées que dans le cadre du scénario Multi-Stage Attack, en combinaison avec d'autres techniques — illustrant l'intérêt de la corrélation multi-signaux plutôt que d'alertes isolées.
