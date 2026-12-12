# Test protocol and checkpoints

Run in PowerShell (read-only):

```powershell
$boot = (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
$boot
Get-WinEvent -FilterHashtable @{LogName='System';ProviderName='Microsoft-Windows-WHEA-Logger';Id=17;StartTime=$boot} -ErrorAction SilentlyContinue
```

No output is consistent with no matching events, provided the query succeeds and the log is accessible. Check errors separately if needed; this command suppresses errors. Record boot time and test start/end. Reboots reset the query window, not the historical event log.

```powershell
nvidia-smi --query-gpu=pcie.link.gen.current,pcie.link.gen.max,pcie.link.width.current,pcie.link.width.max --format=csv
```

Idle link generation can decrease normally. Verify under load using GPU-Z or an appropriate workload.

| Checkpoint (BRT) | Observation |
|---|---|
| Dec 12, 10:49 | One corrected ID 17 after reseat, F21c, idle |
| Dec 12, 11:40 | No matching ID 17 after F25 initial boot and render test |
| Dec 12, 12:27 | No matching ID 17 since current boot after final settings and game |
| Dec 12, 14:22 | No matching ID 17 since current boot |
| Dec 13, planned | ~5 h OBS/PS5 stream; pending |

Do not combine counts across boot windows without checking timestamps. No raw evidence attached yet. Record future checkpoints even if errors recur.
