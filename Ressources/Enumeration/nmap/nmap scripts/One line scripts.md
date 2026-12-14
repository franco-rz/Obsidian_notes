---
tags: [enumeration, nmap, nse, web]
---
Up: [[Enumeration]] · Related: [[Nmap scan one line]]

```bash
nmap -iL targets.txt -p 80,443 --script http-headers --script-args http-headers.path=/index.html
```

**What it does:** asks every web server listed in `targets.txt` for `/index.html` on ports 80/443 and prints the **HTTP response headers** it gets back.

- `-iL targets.txt`: read the target IPs from a file (one per line)
- `-p 80,443`: only scan the web ports
- `--script http-headers`: run the NSE script that shows the HTTP response headers
- `--script-args http-headers.path=/index.html`: request `/index.html` instead of `/`

> [!NOTE]
> This shows **headers only**, not the page content. So it finds the flag only if the flag is in a header (e.g. a custom `X-Flag:` header). If the flag is in the page body, use `--script http-fetch`, `http-title`, or `curl http://IP/index.html`.
