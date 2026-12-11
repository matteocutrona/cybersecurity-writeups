Subnetting, ARP, DNS/HTTP, Wireshark

Topics: CIDR subnetting, ARP and encapsulation, DNS and HTTP from the command line, packet capture with Wireshark.

1. Subnetting (CIDR)

An IPv4 address has 32 bits, written as 4 octets. In CIDR notation /n means the first n bits are the network part.
Subnet mask examples: /24 = 255.255.255.0, /26 = 255.255.255.192, /28 = 255.255.255.240.
Number of addresses in a subnet: 2^(32 - n). Usable hosts: that number minus 2 (network address and broadcast address).
Quick method: block size = 256 minus the last octet of the mask. The network address is the largest multiple of the block size that is not greater than the host's last octet. Broadcast = next network address minus 1.
Worked example 1: 192.168.1.130/26
Mask 255.255.255.192, block size 64 (subnets start at .0, .64, .128, .192).
Network: 192.168.1.128. Broadcast: 192.168.1.191. Usable hosts: .129 to .190 (62 hosts).
Worked example 2: 10.0.5.77/28
Mask 255.255.255.240, block size 16.
Network: 10.0.5.64. Broadcast: 10.0.5.79. Usable hosts: .65 to .78 (14 hosts).
Private ranges: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16.

2. ARP, MAC addresses and encapsulation

A MAC address is a 48-bit hardware address used inside the local network (layer 2). An IP address is a logical address (layer 3). The IP stays the same end to end; MAC addresses change at every hop.
ARP maps an IP address to a MAC address on the local network. A host broadcasts "who has this IP?" and the owner replies with its MAC. The local cache can be shown with arp -a.
Encapsulation: each layer adds its own header around the data.
Application data, then a TCP/UDP segment (ports), then an IP packet (addresses), then an Ethernet frame (MAC addresses), then bits on the wire.
The receiver removes the headers in reverse order.
Security note (concept only): ARP has no authentication, so a malicious host on the same network can send false replies (ARP spoofing). I only study this on my own lab.

3. DNS and HTTP from the command line


DNS

nslookup example.com shows the DNS server used and the IP address(es) returned.
Record types: A (IPv4), AAAA (IPv6), CNAME (alias), MX (mail), NS (name servers), TXT (text data).
Specific record: nslookup -type=MX example.com. On Kali the equivalent is dig example.com MX.

HTTP

curl.exe -v https://example.com shows the connection, the TLS handshake, the request headers (lines starting with >) and the response headers (lines starting with <).
curl.exe -I https://example.com shows only the response headers.
Status codes: 200 OK, 301 redirect, 403 forbidden, 404 not found, 500 server error.

4. Wireshark

I captured traffic on my active network interface while opening a website, then stopped the capture and used display filters:
dns shows DNS queries and responses.
http shows unencrypted HTTP.
ip.addr ==  shows traffic to or from one host.
tcp.port == 80 shows traffic on one port.
tcp.flags.syn == 1 shows the first packets of TCP handshakes (SYN, SYN-ACK).
Capture filters (set before capturing, for example port 53) limit what is recorded. Display filters only change what is shown afterwards.
With HTTPS, Wireshark shows the TLS handshake and encrypted data, not the page content. Only plain HTTP is readable.



What I learned and where I got stuck
I struggled a little bit with CIDR notation at first, but once i actually figured out how it worked, it became a lot easier and natural.
