"""
vpnjantit_multi_checker.py

Finds free server hosts on vpnjantit.com for several protocols
(WireGuard, SSH, V2ray Vless, V2ray Vmess, Xray Vless Reality, V2ray Trojan),
resolves each host to an IP, then ping-tests each IP and saves a sorted
list of the ones that responded.

Design notes:
- Scraping and DNS resolution need your VPN/proxy ON (since vpnjantit.com
  is blocked without it).
- Pinging must happen with your VPN/proxy OFF, so the ping reflects your
  real raw internet connection, not the VPN's.
- Because of that, the script pauses after collecting host/IP pairs and
  asks you to confirm before it starts pinging. Turn your VPN off at that
  point, then confirm.
"""

import re
import os
import shutil
import socket
import subprocess
import platform
import sys
import importlib
from concurrent.futures import ThreadPoolExecutor, as_completed


# -------------------------------------------------------------------
# Auto-install prerequisites (works on Termux or any other system).
# If something is already installed, these functions just do nothing.
# -------------------------------------------------------------------
def ensure_pip_package(pip_name: str, import_name: str = None):
    import_name = import_name or pip_name
    try:
        importlib.import_module(import_name)
        return
    except ImportError:
        pass
    print(f"Installing missing package: {pip_name} ...")
    try:
        subprocess.run(
            [sys.executable, "-m", "pip", "install", "--quiet", pip_name],
            check=True,
        )
    except subprocess.CalledProcessError:
        print(f"pip install failed, retrying with --user ...")
        subprocess.run(
            [sys.executable, "-m", "pip", "install", "--quiet", "--user", pip_name],
            check=False,
        )


def is_termux() -> bool:
    return "com.termux" in os.environ.get("PREFIX", "") or shutil.which("pkg") is not None


def ensure_ping_binary():
    if shutil.which("ping"):
        return  # already installed, nothing to do

    print("'ping' command not found, trying to install it ...")
    if is_termux():
        subprocess.run(["pkg", "install", "-y", "inetutils"], check=False)
    elif shutil.which("apt"):
        subprocess.run(["sudo", "apt", "install", "-y", "iputils-ping"], check=False)
    elif shutil.which("apk"):
        subprocess.run(["sudo", "apk", "add", "iputils"], check=False)
    else:
        print("Could not auto-install ping. Please install it manually.")


ensure_pip_package("requests")
ensure_ping_binary()

import requests  # noqa: E402  (imported after auto-install above)

BASE = "https://www.vpnjantit.com"

# URL slug for each service (the part right before "-{country}")
# e.g. WireGuard -> /free-wireguard-{country}
SERVICES = {
    "1": {"label": "WireGuard", "slug": "free-wireguard"},
    "2": {"label": "SSH Tunnel", "slug": "free-ssh"},
    "3": {"label": "V2ray Vless", "slug": "free-v2ray-vless"},
    "4": {"label": "V2ray Vmess", "slug": "free-v2ray-vmess"},
    "5": {"label": "Xray Vless Reality", "slug": "free-xray-vless-reality"},
    "6": {"label": "V2ray Trojan", "slug": "free-v2ray-trojan"},
}

HEADERS = {
    "User-Agent": (
        "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 "
        "(KHTML, like Gecko) Chrome/124.0 Safari/537.36"
    )
}

HOST_RE = re.compile(r"([a-z0-9\-]+\.vpnjantit\.com)", re.IGNORECASE)
# Country nav links look like: /free-vpn?server=Country Name
COUNTRY_RE = re.compile(r"/free-vpn\?server=([^\"'&]+)")


def slugify(country: str) -> str:
    return country.strip().lower().replace(" ", "-")


def discover_countries() -> list:
    """Finds the list of countries currently listed on the site's nav menu."""
    try:
        resp = requests.get(f"{BASE}/free-wireguard", headers=HEADERS, timeout=15)
        resp.raise_for_status()
    except requests.RequestException as e:
        print(f"Error fetching country list: {e}")
        return []

    countries = set()
    for m in COUNTRY_RE.finditer(resp.text):
        name = requests.utils.unquote(m.group(1)).strip()
        if name:
            countries.add(name)
    return sorted(countries)


def fetch_hosts_from_page(url: str) -> set:
    hosts = set()
    try:
        resp = requests.get(url, headers=HEADERS, timeout=15)
        if resp.status_code != 200:
            return hosts
    except requests.RequestException:
        return hosts

    for m in HOST_RE.finditer(resp.text):
        hosts.add(m.group(1).lower())
    return hosts


def collect_all_hosts(service_slug: str) -> set:
    countries = discover_countries()
    print(f"Found {len(countries)} countries. Fetching each country's page...")

    urls = [f"{BASE}/{service_slug}-{slugify(c)}" for c in countries]
    all_hosts = set()

    with ThreadPoolExecutor(max_workers=15) as executor:
        future_to_url = {executor.submit(fetch_hosts_from_page, u): u for u in urls}
        done = 0
        for future in as_completed(future_to_url):
            done += 1
            hosts = future.result()
            all_hosts |= hosts
            print(f"  [{done}/{len(urls)}] {future_to_url[future]} -> {len(hosts)} hosts", end="\r")

    print()
    return all_hosts


def resolve_ip(host: str):
    try:
        return socket.gethostbyname(host)
    except socket.gaierror:
        return None


def ping_ip(host: str, ip: str, timeout_s: int = 2):
    system = platform.system().lower()
    if system == "windows":
        cmd = ["ping", "-n", "1", "-w", str(timeout_s * 1000), ip]
    else:
        cmd = ["ping", "-c", "1", "-W", str(timeout_s), ip]

    try:
        result = subprocess.run(
            cmd, capture_output=True, text=True, timeout=timeout_s + 3
        )
    except Exception:
        return host, ip, None

    match = re.search(r"time[=<]([\d.]+)\s*ms", result.stdout)
    if match:
        return host, ip, float(match.group(1))
    return host, ip, None


def choose_service():
    print("Which service do you want to check?\n")
    for key, val in SERVICES.items():
        print(f"  {key}) {val['label']}")
    choice = input("\nEnter the number: ").strip()
    return SERVICES.get(choice)


def wait_for_ping_confirmation(count: int) -> bool:
    print(
        f"\n{count} hosts with a valid IP were found.\n"
        "Now turn OFF your VPN/proxy (since pinging must use your real,\n"
        "raw internet connection, not the VPN).\n"
    )
    while True:
        answer = input("Type 'y' once your VPN is off and you're ready to ping (or 'n' to cancel): ").strip().lower()
        if answer in ("y", "yes"):
            return True
        if answer in ("n", "no"):
            return False


def main():
    service = choose_service()
    if not service:
        print("Invalid choice.")
        return

    print(f"\nCollecting all {service['label']} hosts from every country...")
    print("(Make sure your VPN/proxy is ON right now, this part needs it.)\n")
    all_hosts = collect_all_hosts(service["slug"])

    if not all_hosts:
        print("No hosts found. The page structure or service slug may have changed.")
        return

    print(f"\nFound {len(all_hosts)} unique hosts total. Resolving IPs ...")

    host_ip_pairs = []
    for host in sorted(all_hosts):
        ip = resolve_ip(host)
        if ip:
            host_ip_pairs.append((host, ip))

    if not host_ip_pairs:
        print("None of the hosts resolved to an IP.")
        return

    if not wait_for_ping_confirmation(len(host_ip_pairs)):
        print("Cancelled.")
        return

    print("\nStarting ping test using your current (VPN-off) connection...\n")

    results = []
    with ThreadPoolExecutor(max_workers=30) as executor:
        futures = [executor.submit(ping_ip, host, ip) for host, ip in host_ip_pairs]
        for future in as_completed(futures):
            results.append(future.result())

    successful = [(h, ip, t) for h, ip, t in results if t is not None]
    successful.sort(key=lambda x: x[2])

    print(f"\nPing results: {len(successful)} succeeded out of {len(results)}\n")

    out_file = f"out_{service['label'].replace(' ', '_').lower()}.txt"
    with open(out_file, "w", encoding="utf-8") as f:
        for host, ip, t in successful:
            line = f"{t:.1f}ms  {host}  {ip}"
            print(line)
            f.write(line + "\n")

    print(f"\nResults saved to {out_file}")


if __name__ == "__main__":
    main()
