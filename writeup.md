# HTB Writeup - ysalahx

## Baggage (Task 1)

1. Extract `Baggage.zip` and inspect `admin` and `steve` registry hives (`NTUSER.DAT`, `UsrClass.dat`, and `.LOG1`/`.LOG2`).
2. Run `regripper` to pull `shellbags`, `recentdocs`, and `muicache` outputs.
3. Check `RecentDocs` and `Shellbags` to trace `1.zip`, the VPN and password folders, `\\Prod-ns-2\prodshare`, the dam plans archive, staging folder, and exfiltration archive.
4. Try merging `.LOG1`/`.LOG2` with `regipy` (transaction logs) to verify missing or dirty entries.

![Baggage solved](images/baggage_solved.png)

## CVenom (Task 2)

1. Trace initial access from `Ayoub_Hedri.rar` (ADS / path traversal, `CVE-2025-8088`) and persistence via `EdgeUpdate.lnk`.
2. Decode the PowerShell XOR (`0x5A`) chain to get `sayonara.ps1` and the `regsvr32` / `scrobj.dll` / `update.sct` stage.
3. Inspect `CryptnetUrlCache` and hashes for `msgedgeupdate.dll`, shellcode XOR key (`0xDEAD1899`), and C2 (`102.157.64.59:30404`).
4. Check `Defender` logs, `$MFT`, and `$LogFile` for cleanup timing, then use `10:19:23` vs `10:28:20` (`USN Journal` / `$J`) to get `537` seconds.

![CVenom solved](images/cvenom_solved.png)
