---
tags: [enumeration, nmap, port-scan]
---
Up: [[Enumeration]] · Related: [[One line scripts]] · [[Windows enumeration - Scanning]]

```bash
for p in $(seq 65535 -1 1); do
      nmap -p "$p" -Pn -n 192.168.103.52
    done | grep open
```

**What it does:** scans all TCP ports on `192.168.103.52` **backwards**, from 65535 down to 1, one port at a time, and shows only the open ones.

- `seq 65535 -1 1`: counts from 65535 down to 1 (steps of `-1`)
- `for p in ...; do ... done`: runs one `nmap` for each port number
- `-p "$p"`: scan only that one port
- `-Pn`: skip the ping/host discovery and assume the host is up (useful when ICMP is blocked)
- `-n`: no DNS lookups (faster)
- `| grep open`: hide everything except lines with `open`

> [!NOTE]
> Why the loop? Nmap can't scan in reverse order. By default it **randomizes** the port order, and `-r` only scans in increasing order. Running one nmap per port is the only way to force a descending order.
> The downside: it's **slow** (up to 65,535 separate nmap runs). Use it only when the order really matters.
