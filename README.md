# Hack The Box Writeups

A short and simple summary of the steps I took to solve two Hack The Box tasks.

| # | Task | Focus |
|---|------|-------|
| 1 | Baggage | Windows registry forensics (ShellBags, RecentDocs, transaction logs) |
| 2 | CVenom | Incident investigation (initial access, persistence, payload, cleanup timeline) |

## Tools and artifacts

- **Baggage:** `regripper`, `regipy`, `NTUSER.DAT`, `UsrClass.dat`
- **CVenom:** PowerShell decoding, `CryptnetUrlCache`, Defender logs, `$MFT`, `$LogFile`, `$J`

## Files

- [`writeup.md`](writeup.md) - the steps for both tasks, with the solve screenshots
- [`writeup.pdf`](writeup.pdf) - the same writeup as a PDF
- `images/` - the screenshots

**Author:** ysalahx
