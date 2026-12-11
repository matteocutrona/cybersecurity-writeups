
Networking and Python with Sockets

Topics: introduction to cybersecurity, networking fundamentals (TryHackMe Pre Security), Python socket library, first port scanner on localhost.

Networking concepts


Models

TCP/IP (4 layers): network access, internet, transport, application.
OSI (7 layers): physical, data link, network, transport, session, presentation, application.
They help figure out at which layer a problem is happening (cable, address, port, application).

Addresses and ports

The IP identifies the computer, the port identifies the service.
Private IPs: 10.x.x.x, 172.16-31.x.x, 192.168.x.x. 127.0.0.1 is localhost, meaning the machine itself.
Common ports: 21 FTP, 22 SSH, 25 SMTP, 53 DNS, 80 HTTP, 443 HTTPS.

TCP and UDP

TCP: reliable, connection-oriented. Three-way handshake: SYN, SYN-ACK, ACK.
UDP: faster, no delivery guarantee.

DNS and HTTP

DNS translates a domain name (website) into an IP address.
HTTP works on a request-and-response model. Main methods: GET and POST. Status codes: 200 ok, 301 redirect, 403 forbidden, 404 not found, 500 server error. HTTPS is HTTP inside TLS.

Diagram: what happens when I open a website

Browser
  | 1. DNS: the website name becomes an IP address
  v
DNS Server
  | 2. TCP connection to port 443 (SYN, SYN-ACK, ACK handshake)
  v
Web Server
  | 3. HTTP request: GET /
  v
  | 4. Response: status code 200 and the page
  v
Browser displays the page

Cybersecurity, two sides

Offensive: authorized attacking to find vulnerabilities.
Defensive: monitoring and responding to attacks (SOC).

Python: socket and port scanner

Concepts:
import socket. AF_INET is IPv4, SOCK_STREAM is TCP.
settimeout(1) keeps the program from hanging on a port that does not respond.
connect_ex((host, port)) returns 0 if the port is open, or another number if it is closed (on Windows often 10061).
with closes the connection automatically.
Basic function (minimal example):
python
import socket

def is_port_open(host, port):
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.settimeout(1)
        return s.connect_ex((host, port)) == 0

Test: python -m http.server 8000 in a second PowerShell window opens port 8000 on the PC. The script should print True with the server running and False when it is off.
My scanner:
python
import socket

def portaaperta(host,porta):
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.settimeout(1)
        return (s.connect_ex((host, porta))==0


def porte_aperte(host, intervallo):
    aperte=[]
    for i in intervallo:
       if portaaperta(host,i):
           aperte.append(i)
    return aperte


print(porte_aperte('127.0.0.1', range(8000, 9999) ))
