# Virtualization, Networking & Web Service Discovery Lab

Hands-on CompTIA Security+ lab (Checkpoint 1) demonstrating VirtualBox virtualization, network diagnostics (`ping`, `traceroute`), VirtualBox networking modes (**NAT** vs. **Bridged Adapter**), local web hosting with **XAMPP (Apache & MySQL/MariaDB)**, cross-host web access, and active service/version discovery with **Nmap**.

---

## Lab Architecture & Environment

| Component | Role | Details |
| :--- | :--- | :--- |
| **Host Machine** | Windows 11/10 Host | Wi-Fi IP: `192.168.1.112` (Gateway `192.168.1.1`) |
| **Hypervisor** | Oracle VirtualBox | Tested both **NAT** and **Bridged Adapter** modes |
| **Guest VM** | Kali Linux 2025.3 (amd64) | NAT IP: `10.0.2.15` -> Bridged IP: `192.168.1.200` |
| **Web & DB Stack** | XAMPP 8.3.37 (Windows) | Apache `2.4.71` (Ports `80`, `443`) + MariaDB (`3306`) |

---

## Key Findings & Results

### 1. External Connectivity (`ping` & `traceroute`)
- **`ping 8.8.8.8`:** Verified stable internet connectivity from Kali Linux to Google Public DNS with **0% packet loss** and an average round-trip time of **62.603 ms** (and **55.460 ms** on a 4-packet follow-up).
- **`traceroute 8.8.8.8`:** Default UDP traceroute stopped after Hop 1 (`10.0.2.1`, VirtualBox's NAT gateway) because VirtualBox NAT does not forward UDP TTL-exceeded replies. Running `sudo traceroute -I 8.8.8.8` (ICMP mode) reached `dns.google (8.8.8.8)` cleanly in 1 virtual NAT hop (~70 ms).

### 2. VirtualBox Networking Modes: NAT vs. Bridged Adapter

| Test | NAT Mode (`10.0.2.15`) | Bridged Adapter Mode (`192.168.1.200`) |
| :--- | :--- | :--- |
| **Same LAN as Windows (`192.168.1.112`)?** | No (`10.0.2.x` private NAT bubble) | Yes (`192.168.1.x` home Wi-Fi subnet) |
| **Kali -> Windows (`ping 192.168.1.112`)** | Success (`~1.08 ms`, 0% loss) | Success (`<1 ms`, 0% loss) |
| **Windows -> Kali** | **Failed** (`TTL expired in transit` via `172.23.148.9`) | **Success** (`<1 ms`, 0% loss) |

### 3. Local Web Hosting & Remote Access (XAMPP)
- Started **Apache** and **MySQL/MariaDB** via XAMPP Control Panel (`C:\xampp-lab\`) and verified loopback access at `http://localhost` (`127.0.0.1`).
- Customized `htdocs/index.html` to display **Eugene Onyango** and verified both locally (`http://localhost`) and remotely from Kali Linux via `curl http://192.168.1.112` and Firefox (`http://192.168.1.112`).

### 4. Active Service & Version Discovery (`nmap -sV 192.168.1.112`)

| Port | State | Service | Detected Version |
| :--- | :--- | :--- | :--- |
| `80/tcp` | open | `http` | `Apache httpd 2.4.71 ((Win64) OpenSSL/3.5.9 PHP/8.3.37)` |
| `443/tcp` | open | `ssl/http` | `Apache httpd 2.4.71 ((Win64) OpenSSL/3.5.9 PHP/8.3.37)` |
| `3306/tcp` | open | `mysql` | `MariaDB 10.3.23 or earlier (unauthorized)` |
| `8080/tcp` | open | `http-proxy` | Local Node.js web service |

---

## Visual Evidence Showcase

### 1. Bridged Adapter Bidirectional Connectivity (`Windows -> Kali 192.168.1.200`)
![Bridged Ping Success](screenshots/06c-windows-ping-kali-bridged-ok.png)

### 2. Custom Local Web Server (`XAMPP` on Windows `localhost`)
![Custom XAMPP Page](screenshots/07b-xampp-custom-index.png)

### 3. Cross-Host Web Access from Kali Linux (`http://192.168.1.112`)
![Kali Firefox Accessing XAMPP](screenshots/08a-kali-firefox-xampp.png)

### 4. Active Service & Version Discovery (`nmap -sV 192.168.1.112`)
![Nmap Service Version Scan](screenshots/09-kali-nmap-sv-scan.jpg)

---

## Security Takeaways
1. **Network Isolation Matters:** NAT isolates a VM from inbound LAN traffic by default, whereas Bridged Adapter exposes the VM directly on the physical network.
2. **Minimize Exposed Services:** Running `nmap -sV` revealed not only Apache (`80`/`443`) but also an exposed database port (`3306`) and a local dev server (`8080`). In production, database ports should be bound to `127.0.0.1` or restricted via firewall rules, and server version banners should be minimized (`ServerTokens Prod`).

---

## Repository Structure
- `README.md` — Executive summary and lab overview.
- `reports/checkpoint-1-lab-report.md` — Complete Q&A lab report for Tasks 1–9.
- `screenshots/` — Chronological visual evidence of every lab step (`01` through `09`).
- `configs/` — Supporting configuration artifacts.

*Author: Eugene Onyango*
