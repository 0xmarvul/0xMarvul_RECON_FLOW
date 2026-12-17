<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1120,45:0d5a6e,100:0b1120&height=200&section=header&text=0xMarvul%20RECON%20FLOW&fontSize=42&fontColor=00D9FF&animation=twinkling&fontAlignY=40&desc=Bug%20Bounty%20Recon%20Automation&descAlignY=64&descSize=16&descColor=8B949E" width="100%"/>

</div>

<div align="center">

![Bash](https://img.shields.io/badge/Bash-0d1117?style=for-the-badge&logo=gnubash&logoColor=00D9FF)
![Kali Linux](https://img.shields.io/badge/Kali%20Linux-0d1117?style=for-the-badge&logo=kalilinux&logoColor=00D9FF)
![License](https://img.shields.io/badge/License-MIT-0d1117?style=for-the-badge&logoColor=00D9FF)

</div>

---

A single-command recon pipeline for bug bounty hunters. Chains subdomain enumeration, live host detection, URL gathering, JS extraction, parameter discovery, and sensitive file detection — with checkpoint/resume so interrupted scans never start over.

---

## Features

- **Subdomain Enumeration** — Subfinder, Assetfinder, crt.sh, Shrewdeye, HackerTarget, RapidDNS, Anubis-DB, Chaos
- **Parallel Mode** — Run all enumeration tools simultaneously (`-parallel`)
- **Active Bruteforce** — dnsx + SecLists 20k wordlist with wildcard DNS detection (`-bruteforce`)
- **Live Host Detection** — httpx single pass: clean URLs + status, title, server, size
- **Technology Detection** — Detects CMS, frameworks, and web servers
- **URL Discovery** — Gospider, Waybackurls, Katana, merged into `allurls.txt`
- **Extended URL Discovery** — GAU + Hakrawler (`-moreurls`)
- **URL Cleanup** — Filters images, fonts, and media; keeps `.pdf`, `.zip`, etc.
- **Parameter Discovery** — ParamSpider with output detection across all versions
- **JS / PHP / JSON / BIGRAC Filtering** — Automatic categorization of sensitive file types
- **GF Patterns** — Filter URLs by vuln type: XSS, SQLi, SSRF, LFI, RCE, IDOR, SSTI (`-gf`)
- **Grep Juicy URLs** — Categorized extraction: configs, backups, secrets, admin, APIs, cloud (`-grep`)
- **Directory Bruteforce** — Dirsearch with your own wordlist or default (`-dir`)
- **Secret Finding** — SecretFinder on all extracted JavaScript files (`-secret`)
- **Screenshot Capture** — Gowitness on all live hosts + HTML report (`-gowitness`)
- **Port Scanning** — Naabu fast discovery + Nmap service detection (`-port`)
- **Subdomain Takeover** — Nuclei takeover templates (`-takeover`)
- **Discord Notifications** — Scan start, completion, errors, and critical findings
- **ENTER to skip** — Skip any long-running tool, partial results saved
- **P to pause / C to resume** — Freeze and resume the scan mid-tool
- **Checkpoint / Resume** — Automatically resumes from last completed step after any interruption

---

## Setup

**1. Clone the repo**

```bash
git clone https://github.com/0xmarvul/0xMarvul_RECON_FLOW.git
cd 0xMarvul_RECON_FLOW
chmod +x 0xMarvul_RECON_FLOW.sh
```

**2. Add your Chaos API key (optional)**

Chaos gives you massive passive subdomain datasets from ProjectDiscovery. Get a free key at https://cloud.projectdiscovery.io, then open the script and set:

```bash
CHAOS_KEY="your-api-key-here"
```

Install the Chaos client:

```bash
go install -v github.com/projectdiscovery/chaos-client/cmd/chaos@latest
```

**3. Add your Discord webhook (optional)**

Create a webhook in your Discord server under Server Settings > Integrations > Webhooks, then set:

```bash
DISCORD_WEBHOOK="https://discord.com/api/webhooks/YOUR_WEBHOOK_URL"
```

You can also pass it at runtime without editing the script:

```bash
./0xMarvul_RECON_FLOW.sh target.com --webhook "https://discord.com/api/webhooks/YOUR_WEBHOOK_URL"
```

**4. Add your Dirsearch wordlist**

The script looks for your wordlist at `~/Desktop/WORDLIST/ULTRA_MEGA.txt`. You need to provide your own — place your preferred wordlist there:

```bash
mkdir -p ~/Desktop/WORDLIST
cp /path/to/your/wordlist.txt ~/Desktop/WORDLIST/ULTRA_MEGA.txt
```

You can use any wordlist (SecLists, custom, etc.). Or pass a custom path at runtime:

```bash
./0xMarvul_RECON_FLOW.sh target.com -dir /path/to/your/wordlist.txt
```

If neither is found, Dirsearch falls back to its built-in wordlist.

---

## Required Tools

Install the core tools before running:

```bash
# Go-based tools
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install -v github.com/tomnomnom/assetfinder@latest
go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
go install -v github.com/jaeles-project/gospider@latest
go install -v github.com/tomnomnom/waybackurls@latest
go install -v github.com/projectdiscovery/katana/cmd/katana@latest
go install -v github.com/devanshbatham/paramspider@latest

# System tools
sudo apt install jq curl

# Optional but recommended
go install -v github.com/projectdiscovery/chaos-client/cmd/chaos@latest
go install -v github.com/projectdiscovery/dnsx/cmd/dnsx@latest
go install -v github.com/projectdiscovery/naabu/v2/cmd/naabu@latest
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
go install -v github.com/lc/gau/v2/cmd/gau@latest
go install -v github.com/hakluke/hakrawler@latest
go install -v github.com/sensepost/gowitness/v3@latest
pip3 install dirsearch
pip3 install secretfinder
sudo apt install nmap seclists
```

---

## Usage

```
./0xMarvul_RECON_FLOW.sh <domain> [flags]

Subdomain:
  -parallel            Run enumeration tools in parallel (faster)
  -bruteforce          Active bruteforce with dnsx + SecLists (20k wordlist)

URL Gathering:
  -moreurls            Extra URL gathering with GAU and Hakrawler

Analysis:
  -gf                  GF patterns — filter URLs by vuln type
  -grep                Grep juicy URLs (configs, backups, secrets, etc.)
  -secret              Find secrets in JavaScript files

Active:
  -dir                 Directory bruteforce with Dirsearch
  -dir /path/wordlist  Use custom wordlist for Dirsearch
  -port                Port scanning with Naabu + Nmap
  -takeover            Subdomain takeover check with Nuclei
  -gowitness           Screenshot all live hosts

Misc:
  --webhook <url>      Discord webhook URL (overrides script variable)
  --no-notify          Disable Discord notifications
```

**Examples:**

```bash
# Basic recon
./0xMarvul_RECON_FLOW.sh target.com

# Fast parallel + active bruteforce
./0xMarvul_RECON_FLOW.sh target.com -parallel -bruteforce

# Deep URL analysis
./0xMarvul_RECON_FLOW.sh target.com -moreurls -gf -grep

# Screenshots + port scan
./0xMarvul_RECON_FLOW.sh target.com -gowitness -port

# Full recon
./0xMarvul_RECON_FLOW.sh target.com -parallel -moreurls -dir -secret -gf -gowitness
```

---

## Checkpoint / Resume

The scan saves progress after every completed step. If interrupted for any reason — Ctrl+C, power cut, crash — just run the same command again and it picks up from where it stopped.

```
target.com/
  .checkpoint          # tracks completed steps
  all_subs.txt
  live_hosts.txt
  allurls.txt
  ...
```

To start a fresh scan on a domain you already scanned, the script will ask before overwriting.

---

## Output Files

All results go into a directory named after the target:

| File | Contents |
|---|---|
| `all_subs.txt` | All unique subdomains (deduplicated) |
| `live_hosts.txt` | Live hosts (clean URLs) |
| `live_hosts_detailed.txt` | Live hosts with status, title, server, size |
| `tech_detect.txt` | Detected technologies |
| `allurls.txt` | All URLs combined and cleaned |
| `javascript.txt` | JavaScript file URLs |
| `php.txt` | PHP file URLs |
| `json.txt` | JSON file URLs |
| `BIGRAC.txt` | Sensitive files: swagger, .env, configs, credentials |
| `params.txt` | Discovered URL parameters |
| `gf/` | GF pattern results per vuln class |
| `grep_results/` | Juicy URLs by category |
| `gowitness_output/` | Screenshots + HTML report |
| `takeover_results.txt` | Subdomain takeover candidates |
| `secrets_found.txt` | Secrets extracted from JavaScript |
| `mar0xwan.txt` | Dirsearch results |
| `open_ports.txt` | Open ports (Naabu) |
| `ports_detailed.txt` | Service detection (Nmap) |

---

## Notes

- **Dirsearch wordlist**: the default path is `~/Desktop/WORDLIST/ULTRA_MEGA.txt`. Each user provides their own wordlist — the script does not ship one. Pass `-dir /path/to/wordlist` to use a different path.
- **Chaos**: requires a free API key from https://cloud.projectdiscovery.io. Without it, the Chaos step is skipped.
- **Discord**: set `DISCORD_WEBHOOK` in the script or pass `--webhook <url>` at runtime. Without it, notifications are silently skipped.
- This tool is for authorized security testing and bug bounty hunting only. Use it only on targets you have explicit permission to test.

---

<div align="center">

Built by [0xMarvul](https://github.com/0xmarvul)

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1120,45:0d5a6e,100:0b1120&height=120&section=footer&animation=twinkling" width="100%"/>
