# Checkpoint 1 Lab Report: Virtualization, Networking & Web Service Discovery

**Author:** Eugene Onyango  
**Environment:** Windows Host (`192.168.1.112`) + Kali Linux 2025.3 VM on Oracle VirtualBox  

---

## Task 1: Kali Linux Installation & Update Verification
- Verified Kali Linux (`kali-linux-2025.3-virtualbox-amd64`) running on VirtualBox.
- Switched `/etc/apt/sources.list` from plain HTTP (`http://http.kali.org`) to HTTPS (`https://kali.download`) after encountering `Connection refused` on port 80, then verified `sudo apt update` completed cleanly (78.4 MB fetched).
- **Evidence:** `screenshots/01-kali-updated.png`

## Task 2 & 2.1: Connectivity Testing (`ping` & `traceroute`)
- **What `ping` does:** Sends ICMP Echo Request packets to a target host and measures round-trip time (latency) and packet loss from the ICMP Echo Replies.
- **What `8.8.8.8` is:** Google's Public DNS server, widely used as a reliable connectivity benchmark because it is highly available and tests raw IP routing independent of DNS resolution.
- **Objective:** Confirm outbound internet connectivity and measure latency/stability from Kali Linux.
- **Observed `ping 8.8.8.8` Result:** 4 packets transmitted, 4 received, **0% packet loss**, average RTT **62.603 ms** (`screenshots/02-kali-ping-8888.png`).
- **Observed `traceroute 8.8.8.8` Result:**
  - Default UDP traceroute showed Hop 1 as VirtualBox's NAT gateway (`10.0.2.1`) followed by `* * *` through the 30-hop limit because VirtualBox NAT does not relay UDP TTL-exceeded replies (`screenshots/03a-kali-traceroute-udp.png`).
  - ICMP traceroute (`sudo traceroute -I 8.8.8.8`) reached `dns.google (8.8.8.8)` in 1 virtual NAT hop (~70 ms) (`screenshots/03b-kali-traceroute-icmp.png`).
  - **What each line represents:** One network hop (router/gateway) along the path, showing its IP/hostname and three probe round-trip times in milliseconds.

## Task 3: IP Address Discovery & Initial Host-to-VM Ping
- **Kali Linux IP (`ip a`):** `10.0.2.15/24` (`screenshots/04b-kali-ip-a-nat.jpg`)
- **Windows Host IP (`ipconfig`):** `192.168.1.112` (`screenshots/04a-windows-ipconfig.jpg`)
- **Communication Result (NAT Mode):**
  - Kali -> Windows (`ping -c 4 192.168.1.112`): **Succeeded** (0% loss, ~1.08 ms) (`screenshots/05b-kali-ping-windows-nat-ok.png`).
  - Windows -> Kali (`ping 10.0.2.15`): **Failed** (`Reply from 172.23.148.9: TTL expired in transit`) because `10.0.2.15` is isolated inside VirtualBox's private NAT network (`screenshots/05a-windows-ping-kali-nat-fail.png`).

## Task 4: VirtualBox Network Modes (NAT vs. Bridged Adapter)
- Switched Kali's VirtualBox Adapter 1 to **Bridged Adapter** bound to the host's Wi-Fi adapter (`screenshots/06a-vbox-bridged-setting.png`) and restarted networking via `sudo systemctl restart NetworkManager`.
- **New Kali IP (Bridged):** `192.168.1.200/24` (`screenshots/06b-kali-bridged-ip.png`).
- **Windows -> Kali (`ping 192.168.1.200`):** **Succeeded** (`time<1ms`, 0% loss) (`screenshots/06c-windows-ping-kali-bridged-ok.png`).
- **Key Difference:** NAT hides the VM behind a private virtual router (outbound-only by default), while Bridged Adapter connects the VM directly to the physical LAN router so both host and VM receive IPs on the same subnet (`192.168.1.x`) and can communicate bidirectionally.

## Tasks 5, 6 & 7: XAMPP Web Server & Custom `index.html`
- Verified XAMPP (`C:\xampp-lab\`) and started **Apache** (ports `80, 443`) and **MySQL** (port `3306`) (`screenshots/07a-xampp-control-panel.jpg`).
- **Local Web Server IP:** `127.0.0.1` (`http://localhost`), the loopback address.
- Customized `C:\xampp-lab\htdocs\index.html` to display **Eugene Onyango** and verified it in the Windows browser (`screenshots/07b-xampp-custom-index.png`).

## Task 8: Accessing XAMPP from Kali Linux
- Tested remote access from Kali Linux using both `curl http://192.168.1.112` (`screenshots/08b-kali-curl-xampp.png`) and Firefox (`screenshots/08a-kali-firefox-xampp.png`).
- **Result:** Succeeded immediately because both machines were on the same `192.168.1.x` subnet (Bridged Adapter), Apache was running and listening on port `80`, and Windows Firewall allowed Apache HTTP traffic. (If blocked on another host, troubleshooting requires verifying Bridged mode, Apache status, Windows Firewall inbound rule for TCP port 80, and `Require all granted` in Apache's `httpd.conf`.)

## Task 9: Service & Version Discovery with Nmap
- Ran `nmap -sV 192.168.1.112` from Kali Linux (`screenshots/09-kali-nmap-sv-scan.jpg`).
- **Open Ports Detected:** `80/tcp`, `443/tcp`, `3306/tcp`, `8080/tcp`.
- **Apache Web Server Version:** `Apache httpd 2.4.71 ((Win64) OpenSSL/3.5.9 PHP/8.3.37)`.
- **Database Server & Version:** `MariaDB 10.3.23 or earlier` on port `3306/tcp` (reported as `unauthorized` for remote connection, which is a good default security posture).
