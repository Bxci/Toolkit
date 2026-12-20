# Bxci Automation Toolkit

A menu-driven Bash toolkit that wraps common security and OSINT tasks into one interactive script, built while studying cybersecurity and automation.

## What it does

Running `menu.sh` opens a main menu with seven tools:

1. **Info Gathering** — WHOIS, nslookup, dig, subdomain enumeration (Subfinder), DNSRecon, metadata extraction, and OSINT tools
2. **Brute Force** — credential brute-forcing helpers
3. **Metadata Extraction** — pull metadata from files
4. **OSINT Tools** — email/username discovery (theHarvester), breached-credential checks (h8mail), website history (Wayback Machine), and automated recon (SpiderFoot)
5. **ZIP Cracking** — password-crack protected ZIP archives
6. **Data Breach Tools** — check an email for leaks with h8mail, or open haveibeenpwned.com
7. **All-in-One Decoder** — paste or load an encoded string and try Base64, Hex, Binary, ROT13, and Base32 decoding in one pass

A walkthrough PDF (`BXCI_Automations_Walkthrough.pdf`) is included in the repo.

## How to run

```bash
chmod +x menu.sh
./menu.sh
```

Then pick a tool from the menu and follow the prompts.

## Requirements

- Linux (Kali or similar) with Bash
- The external tools each module calls, as needed: `whois`, `dig`, `subfinder`, `dnsrecon`, `theHarvester`, `h8mail`, `spiderfoot`, `base64`, `xxd`, `perl`

## Notes

Built as a learning project to practice Bash menus, functions, and chaining existing security tools together. Use only on systems and targets you own or have permission to test.
