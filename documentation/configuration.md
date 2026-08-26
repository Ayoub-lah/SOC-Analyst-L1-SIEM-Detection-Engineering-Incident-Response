# Guide de configuration

## 1. Collecte des logs

### Windows-10-Endpoint (`inputs.conf` du Universal Forwarder)

```ini
[WinEventLog://Security]
disabled = 0

[WinEventLog://System]
disabled = 0

[WinEventLog://Application]
disabled = 0

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = false
index = main
```

**Point d'attention** : si le canal Sysmon remonte une erreur `errorCode=5` (accès refusé) dans `splunkd.log`, c'est que le compte de service du forwarder (souvent `NT SERVICE\SplunkForwarder`, un compte de service virtuel) n'a pas la permission de lire ce canal. Fix :

```powershell
Add-LocalGroupMember -Group (Get-LocalGroup -SID "S-1-5-32-573") -Member "NT SERVICE\SplunkForwarder"
```

(ajoute le compte de service au groupe local *Event Log Readers*, qui a déjà accès en lecture au canal)

### Ubuntu Server (`inputs.conf` du Universal Forwarder)

```ini
[monitor:///var/log/auth.log]
disabled = false
index = main

[monitor:///var/log/syslog]
disabled = false
index = main
```

### pfSense (logs réseau)

1. Sur pfSense : **Status → System Logs → Settings**
   - Enable Remote Logging
   - Remote log servers : `<IP_Splunk>:514`
   - Remote Syslog Contents : cocher au minimum *Firewall Events*
   - **Important** : cocher aussi *Log packets matched from the default pass rules* (pas seulement *default block rules*) pour capturer les connexions autorisées, pas uniquement les bloquées

2. Sur les règles explicites (ex. *Default allow LAN to any rule* dans Firewall → Rules → LAN), activer individuellement *Log packets that are handled by this rule* si le trafic concerné n'apparaît pas malgré le réglage global (les règles explicites n'héritent pas automatiquement du réglage système).

3. Côté Splunk : **Settings → Data Inputs → UDP → New**
   - Port : `514`
   - Sourcetype : `pfsense`
   - Index : `main`

## 2. Requêtes SPL de détection

Voir le dossier [`splunk/queries/`](../splunk/queries/) pour l'ensemble des requêtes, et [`mitre/attack-mapping.md`](../mitre/attack-mapping.md) pour leur correspondance MITRE ATT&CK.

Exemple — détection SSH Brute Force :
```spl
index=main source="/var/log/auth.log" "Failed password"
| rex field=_raw "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip
| where count > 5
```

## 3. Création des alertes

Pour chaque requête de détection :

1. Lancer la recherche dans Splunk
2. **Save As → Alert**
3. Alert type : *Scheduled*, fréquence recommandée : toutes les 5 minutes
4. Trigger Conditions : *Number of Results is greater than 0*
5. Trigger Actions : *Add to Triggered Alerts* (suffisant pour un lab ; ajouter un webhook/email en environnement de production)

## 4. Dashboard SOC

**Dashboards → Create New Dashboard** (Classic Dashboard)

Panels recommandés :
- **Total Events** (Single Value) : `index=main | stats count`
- **Events Timeline** (Line/Column Chart) : `index=main | timechart span=1h count`
- **Top Source IPs** (Bar Chart) : extraction des IP depuis les logs pfSense
- **Events by Source Type** (Pie Chart) : `index=main | top limit=10 sourcetype`
- **Events by Machine** (Bar Chart) : `index=main | top limit=10 host`
- **Top MITRE Techniques Detected** (Bar Chart) : requête combinant les 8 scénarios via `append` avec un champ `technique` évalué par `eval`

**Point d'attention** : dans une requête combinant plusieurs sous-recherches via `append`, ajouter explicitement `earliest=0` à la recherche principale et à chaque sous-recherche — sans cela, les sous-recherches n'héritent pas toujours du "All time" sélectionné au niveau du panel, et certains résultats attendus n'apparaissent pas.

## 5. Maintenance : synchronisation horaire

Les VM du lab (particulièrement celles sans accès Internet pour NTP) peuvent dériver après des mises en pause/reprise prolongées. Vérifier régulièrement :

```bash
timedatectl status
```

Si l'horloge matérielle (RTC) est correcte mais pas l'horloge système :
```bash
sudo hwclock --hctosys
```

Une horloge désynchronisée fausse les corrélations temporelles lors des investigations (Phase 7).
