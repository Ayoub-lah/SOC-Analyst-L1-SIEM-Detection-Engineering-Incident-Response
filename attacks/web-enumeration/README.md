# Web Enumeration — Commandes de simulation

## Contexte
Apache n'a pas pu être installé (réseau du lab EVE-NG sans accès Internet réel).
Substitution par un serveur HTTP Python léger, générant des logs équivalents.

## Serveur HTTP de test (sur Ubuntu Server)
```bash
mkdir -p ~/webroot && echo '<h1>Test page</h1>' > ~/webroot/index.html
nohup python3 -m http.server 8080 --directory ~/webroot > /tmp/http_access.log 2>&1 &
```

## Énumération (depuis Kali)
```bash
gobuster dir -u http://192.168.50.22:8080 -w /usr/share/wordlists/dirb/common.txt
```

## Variante avec User-Agent suspects (pour le scénario dédié)
```bash
curl -A "sqlmap/1.7" http://192.168.50.22:8080/
curl -A "Nikto/2.5.0" http://192.168.50.22:8080/
curl -A "python-requests/2.31" http://192.168.50.22:8080/
```

**Note technique** : utiliser `python3 -u` (unbuffered) plutôt que `python3` seul —
sinon les lignes de log restent en mémoire tampon et n'apparaissent pas immédiatement
dans le fichier surveillé par Splunk.
