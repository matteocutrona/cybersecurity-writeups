# Wireshark rooms and Bandit levels 16-22

Completed on TryHackMe: **Wireshark: The Basics**, **Wireshark: Packet Operations**, **Wireshark: Traffic Analysis**.
Completed on OverTheWire: **Bandit levels 16-22** (the levels I had been stuck on).
No level passwords are included: only commands and reasoning.

## 1. Wireshark: The Basics
- The interface has three panes: packet list, packet details (one section per protocol layer) and packet bytes.
- A capture can be live or opened from a file (`pcap` / `pcapng`).
- Navigation: find a packet, go to a packet number, mark and comment packets, export objects (for example files transferred over HTTP).
- Colouring rules make problems visible quickly (resets, errors, SYN packets).
- **Capture filters** limit what is recorded. **Display filters** only change what is shown afterwards.

## 2. Wireshark: Packet Operations
- **Statistics** menu: protocol hierarchy, conversations, endpoints, resolved addresses. Good for a first look at an unknown capture.
- Filtering helpers: apply or prepare a filter from a field, conversation filters, follow a TCP stream.
- Operators: `==`, `!=`, `contains`, `matches`, `in`, combined with `and`, `or`, `not`.
- **Expert Information** points to retransmissions, resets and other anomalies.

## 3. Wireshark: Traffic Analysis
What suspicious traffic looks like, with the filters I used:

- **Port scans (Nmap):**
  - A SYN scan is many packets with `tcp.flags.syn == 1 and tcp.flags.ack == 0` from one source to many ports, with resets from closed ports.
  - A connect scan completes the handshake. Null, FIN and Xmas scans use unusual flag combinations.
  - UDP scans produce ICMP "port unreachable" replies (`icmp.type == 3`).
- **ARP poisoning / man in the middle:** two IP addresses claiming the same MAC address, and many unsolicited ARP replies (`arp.opcode == 2`, `arp.duplicate-address-detected`).
- **Host identification:** `dhcp`, `nbns` and `kerberos` traffic reveals hostnames, users and domains.
- **Tunnelling:** ICMP packets with large payloads, and DNS queries with very long or random names or many TXT records.
- **Cleartext protocols:** FTP (`ftp.request.command == "USER"` or `"PASS"`) and HTTP (`http.request.method == "POST"`) can expose credentials. This is why encryption matters.
- **Encrypted traffic (TLS):** the handshake is visible, the content is not. Decryption is possible only with the session key log from my own client.

**MITRE ATT&CK mapping (for a SOC report):**
- Port scan: Network Service Discovery (T1046).
- ARP poisoning: Adversary-in-the-Middle, ARP Cache Poisoning (T1557.002).
- Cleartext credentials: Network Sniffing (T1040).
- Tunnelling: Protocol Tunneling (T1572) and Application Layer Protocol: DNS (T1071.004).

**What I found in the labs:** [add 2-3 lines of your own and 2-3 screenshots: for example a SYN scan, an ARP anomaly and a cleartext credential]

## 4. Bandit levels 16-22

- **16 → 17:** find the right port among 31000-32000 with `nmap`, then talk to it with `openssl s_client`. Only one port that speaks TLS returns a private key. Save it, `chmod 600`, then `ssh -i`.
- **17 → 18:** `diff passwords.old passwords.new` shows the single line that changed.
- **18 → 19:** `.bashrc` logs me out on login. SSH can run a command instead of a shell: `ssh user@host -p 2220 cat readme`.
- **19 → 20:** a setuid binary runs with its owner's permissions. `ls -l` shows the `s` bit. I use it to run `cat` on the next level's password file.
- **20 → 21:** I act as the server. `nc -l -p PORT` in the background sends the current password, and the provided program connects to my port and replies with the next one.
- **21 → 22:** a cron job runs at fixed times. I read `/etc/cron.d/` to find the script, then the script to see where it writes its output.
- **22 → 23:** the cron script builds a file name with `md5sum`. I reproduce the calculation for the other user to find the file.

**What finally unblocked level 16:** [write what you found: wrong port, wrong user, empty output... and how you fixed it]

**Concepts for the SOC job:** setuid, cron and listening ports are all things that attackers abuse and that appear in logs.

## What I learned and where I got stuck

[Write 3 lines of your own: the hardest part, what you would do differently, and one thing you can now explain from memory.]
