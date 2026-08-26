# Brute Force — Commandes de simulation

## SSH Brute Force (contre Ubuntu Server)
```bash
head -20 /usr/share/wordlists/rockyou.txt > /tmp/small.txt
hydra -l root -P /tmp/small.txt ssh://192.168.50.22
```

## Windows Brute Force (contre Windows-10-Endpoint)
RDP et SMB via Hydra se sont révélés peu fiables (module RDP expérimental, SMB très lent).
Méthode retenue : verrouillage manuel de session (Win+L) + plusieurs tentatives de mot de passe incorrect,
suivies d'une reconnexion réussie — génère les mêmes Event ID 4625/4624 qu'une attaque distante réelle.

## Account Compromise (chaîne complète)
5 échecs de connexion, puis connexion réussie avec le bon mot de passe, suivie immédiatement
d'une commande PowerShell encodée et d'une requête réseau sortante — voir `attacks/powershell/`.
