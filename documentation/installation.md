# Guide d'installation

## Prérequis

- VMware Workstation/Player (ou équivalent)
- EVE-NG (image téléchargée depuis [eve-ng.net](https://www.eve-ng.net/))
- Image Splunk Enterprise (Ubuntu Linux + Splunk Enterprise, ou installation manuelle)
- Images pour EVE-NG : pfSense, Windows 10, Ubuntu Server, Kali Linux
- Au moins 16 Go de RAM et 100 Go d'espace disque sur la machine hôte (recommandé)

## 1. Mise en place de l'infrastructure VMware

Deux VM VMware distinctes sont nécessaires :

1. **VM EVE-NG** — héberge les 4 nœuds réseau internes (pfSense, Windows-10-Endpoint, Ubuntu-Server, Kali-Attacker) sur un réseau interne `192.168.50.0/24`
2. **VM Splunk** (Ubuntu Linux + Splunk Enterprise) — réseau `192.168.51.0/24`

Configurer l'adaptateur réseau des deux VM sur un même **réseau personnalisé VMnet1 (Hôte uniquement)** dans VMware, afin qu'elles puissent communiquer entre elles via le PC hôte.

## 2. Topologie EVE-NG

Dans l'interface web EVE-NG, créer la topologie suivante :

- pfSense : interface `e0` → switch interne "LAN-Internal", interface `e1` → cloud "wan" (mappé vers l'adaptateur VMnet1 du PC hôte)
- Windows-10-Endpoint, Ubuntu-Server, Kali-Attacker : tous connectés au switch "LAN-Internal"

Assignation des interfaces pfSense : **WAN = vtnet1**, **LAN = vtnet0**

## 3. Configuration réseau pfSense

1. LAN pfSense en IP statique `192.168.50.1/24`, serveur DHCP actif sur ce segment
2. WAN pfSense en DHCP (récupère une IP sur le segment VMnet1, ex. `192.168.51.135`)
3. Comme VMnet1 (Hôte uniquement) n'a pas de passerelle native vers l'extérieur, créer une **gateway manuelle** sur pfSense pointant vers l'IP de l'adaptateur VMnet1 du PC hôte (ex. `192.168.51.1`)
4. Créer une règle NAT sortante : `192.168.50.0/24 → WAN address`

## 4. Installation de Splunk Enterprise

Sur la VM Splunk (Ubuntu Linux) :

```bash
wget -O splunk.tgz "<lien de téléchargement Splunk Enterprise>"
tar xvzf splunk.tgz -C /opt
sudo /opt/splunk/bin/splunk start --accept-license
```

L'interface web Splunk est accessible sur `http://<IP_Splunk>:8000`.

## 5. Installation du Splunk Universal Forwarder

**Sur Ubuntu Server :**
```bash
wget -O forwarder.tgz "<lien de téléchargement Universal Forwarder>"
sudo tar xvzf forwarder.tgz -C /opt
sudo /opt/splunkforwarder/bin/splunk start --accept-license
sudo /opt/splunkforwarder/bin/splunk add forward-server <IP_Splunk>:9997
```

**Sur Windows-10-Endpoint :**
- Télécharger et exécuter l'installeur `.msi` du Universal Forwarder
- Configurer l'IP et le port de destination (`<IP_Splunk>:9997`) durant l'installation

## 6. Installation de Sysmon (Windows-10-Endpoint)

```powershell
# Télécharger Sysmon et la configuration SwiftOnSecurity
.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

## 7. Vérification

Dans Splunk, lancer :
```spl
index=main | stats count by sourcetype
```

Vérifier la présence des sourcetypes attendus : `WinEventLog:Security`, `WinEventLog:Microsoft-Windows-Sysmon/Operational`, `syslog`, `pfsense`.

Voir [`configuration.md`](configuration.md) pour la suite de la configuration (inputs, alertes, dashboard).
