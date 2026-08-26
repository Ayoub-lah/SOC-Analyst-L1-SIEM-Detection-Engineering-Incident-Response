# Détections — Windows

| Scénario | Fichier requête | MITRE |
|---|---|---|
| Windows Brute Force | [`../../splunk/queries/02-windows-bruteforce.spl`](../../splunk/queries/02-windows-bruteforce.spl) | T1110 |
| PowerShell suspect | [`../../splunk/queries/03-powershell-suspect.spl`](../../splunk/queries/03-powershell-suspect.spl) | T1059.001 |
| Account Compromise | [`../../splunk/queries/07-account-compromise.spl`](../../splunk/queries/07-account-compromise.spl) | T1110 → T1078 |

Sources : Windows Security Event Log (4624/4625), Sysmon Event ID 1 (Process Create).
