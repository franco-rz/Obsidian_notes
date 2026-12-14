---
tags: [enumeration, windows, powershell, port-scan]
---
Up: [[Enumeration]] · Related: [[Nmap scan one line]]

# PowerShell TCP Port Scan (no tools needed)

```powershell
$t = 1..200 | % { $c = New-Object Net.Sockets.TcpClient; [PSCustomObject]@{ P=$_; C=$c; T=$c.ConnectAsync("192.168.103.151", $_) } }; Start-Sleep -m 500; $t | % { if ($_.C.Connected) {$_.P }; $_.C.Close() }
```

## What it does
A quick port scanner written in plain PowerShell. Use it on a compromised Windows host when you can't upload nmap. It tries a TCP connection to every port and prints the ones that are **open**.

## How it works

1. `1..200 | % { ... }`: loops over ports 1 to 200.
2. `New-Object Net.Sockets.TcpClient`: makes a new TCP client for each port.
3. `ConnectAsync("IP", $_)`: starts the connection **without waiting**, so all ports get tried at the same time (fast).
4. `[PSCustomObject]@{ P=port; C=client; T=task }`: saves the port and its client so they can be checked afterwards.
5. `Start-Sleep -m 500`: waits 500 ms so the connections have time to finish.
6. `if ($_.C.Connected) { $_.P }`: prints the port number if the connection worked.
7. `$_.C.Close()`: closes each socket to clean up.

## How to use it
- **Target**: replace `192.168.103.151` with the IP you want to scan.
- **Port range**: change `1..200` (e.g. `1..1024`, or a list like `21,22,80,443,445,3389,5985`).
- **Timeout**: on slow networks or over a pivot, raise `-m 500` (e.g. `-m 1500`). If it's too short, you'll miss open ports.
- Run it right in a PowerShell prompt (or a shell like evil-winrm).

> [!WARNING]
> TCP connect scan only (no UDP, no service/version detection). Scanning big ranges at once opens a lot of sockets. For large scans, split them into chunks (e.g. `1..1000`, then `1001..2000`).
