# PowerShell suspect — Commandes de simulation

## Commande encodée en Base64
```powershell
$cmd = "Write-Host 'Activite suspecte simulee'"
$bytes = [System.Text.Encoding]::Unicode.GetBytes($cmd)
$encoded = [Convert]::ToBase64String($bytes)
powershell -EncodedCommand $encoded
```

## Processus enfant suspect
```powershell
powershell -Command "Start-Process notepad.exe"
```

## Connexion réseau sortante (simulation de beacon C2)
```powershell
Invoke-WebRequest -Uri http://192.168.50.22:8080 -UseBasicParsing | Out-Null
```

Capturé par Sysmon Event ID 1 (Process Create) — le champ `CommandLine` contient
l'argument `-EncodedCommand` en clair, décodable en Base64.
