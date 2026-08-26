# Alertes Splunk configurées

7 des 8 scénarios ont une alerte Splunk active (Scheduled, exécution toutes les 5 min,
déclenchement sur "Number of Results > 0", action "Add to Triggered Alerts") :

1. SSH Brute Force Detection
2. Windows Brute Force Detection
3. PowerShell Suspicious Command Detection
4. Network Scanning Detection
5. Web Enumeration Detection
6. Suspicious User-Agent Detection
7. Account Compromise Detection (corrélation)

Le 8e scénario (Multi-Stage Attack) est documenté via reconstruction manuelle
dans `incidents/INC-003.md` plutôt que via une alerte automatique unique, la corrélation
automatique multi-cibles s'étant révélée peu fiable en raison du bruit de fond réseau
et d'un décalage d'horloge alors présent sur une des VM (voir INC-003.md pour le détail).

Voir capture d'écran : `screenshots/splunk/alerts.png`
