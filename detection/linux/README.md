# Détections — Linux

| Scénario | Fichier requête | MITRE |
|---|---|---|
| SSH Brute Force | [`../../splunk/queries/01-ssh-bruteforce.spl`](../../splunk/queries/01-ssh-bruteforce.spl) | T1110 |
| Web Enumeration | [`../../splunk/queries/05-web-enumeration.spl`](../../splunk/queries/05-web-enumeration.spl) | T1595.003 |
| User-Agent suspect | [`../../splunk/queries/06-suspicious-useragent.spl`](../../splunk/queries/06-suspicious-useragent.spl) | T1595 |

Sources : `/var/log/auth.log` (Ubuntu Server), logs serveur HTTP.
