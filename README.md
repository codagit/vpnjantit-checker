# 🔍 VPNJantit Multi Checker

A Python tool that finds free servers from [vpnjantit.com](https://www.vpnjantit.com) across multiple protocols, resolves their real IPs, and ping-tests all of them to find the fastest, cleanest ones — all in one command.

![Python](https://img.shields.io/badge/python-3.7%2B-blue)
![Platform](https://img.shields.io/badge/platform-Termux%20%7C%20Linux%20%7C%20macOS-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)

---

## ✨ Features

- 🌍 **Auto-discovers every country** currently listed on the site — no hardcoded lists
- 🔌 **6 protocols supported:** WireGuard, SSH Tunnel, V2ray Vless, V2ray Vmess, Xray Vless Reality, V2ray Trojan
- ⚡ **Multi-threaded scraping and pinging** for speed
- 🧠 **Auto-installs missing dependencies** (`requests`, `ping`) — including on Termux
- 🛑 **Pauses before pinging** so you can turn off your VPN/proxy first, ensuring accurate raw-connection results
- 📄 **Saves clean, sorted results** to a text file, fastest server first

---

## 🚀 Quick Install & Run (one-liner)

Works on **Termux**, **Linux**, and **macOS** — only requires Python 3:

```bash
python3 -c "import urllib.request;urllib.request.urlretrieve('https://raw.githubusercontent.com/codagit/vpnjantit-checker/refs/heads/main/vpnjantit_multi_checker.py','vpnjantit_multi_checker.py')" && python3 vpnjantit_multi_checker.py
```

That's it — the script handles the rest (installing `requests`, checking for `ping`, etc.).

### Don't have Python yet?

| Platform | Command |
|---|---|
| Termux | `pkg install python -y` |
| Debian/Ubuntu | `sudo apt install python3 -y` |
| macOS (Homebrew) | `brew install python3` |

---

## 🖥️ Usage

Just run it and follow the menu:

```
1) WireGuard
2) SSH Tunnel
3) V2ray Vless
4) V2ray Vmess
5) Xray Vless Reality
6) V2ray Trojan
```

1. Pick a service by number
2. The script scrapes every country's page for that service and collects all hosts
3. It resolves each host to an IP
4. It pauses and asks you to **turn off your VPN/proxy**, then confirm
5. It pings every IP in parallel and saves the sorted results

Results are saved to a file like `out_ssh_tunnel.txt` (named after the service), sorted from lowest to highest ping.

---

## ⚠️ Notes

- This tool only checks servers **currently live** on vpnjantit.com at the moment you run it — free accounts on that site typically expire after a few days, so results are only valid for that session.
- Scraping the site's pages requires your VPN/proxy to be **ON** (since vpnjantit.com may be blocked in some regions); the actual ping test requires it to be **OFF** for accurate results. The script prompts you at the right moment for each.

---

## 📜 License

Free to use for personal purposes.
