# Settimana 3: reti e Python con socket

Argomenti: introduzione alla cybersecurity, fondamenti di reti (TryHackMe Pre Security), libreria `socket` di Python, primo port scanner su localhost.

## Concetti di rete

### Modelli
- **TCP/IP (4 livelli):** accesso alla rete, internet, trasporto, applicazione.
- **OSI (7 livelli):** fisico, collegamento dati, rete, trasporto, sessione, presentazione, applicazione.
- Servono per capire a quale livello si trova un problema (cavo, indirizzo, porta, applicazione).

### Indirizzi e porte
- L'**IP** identifica il computer, la **porta** identifica il servizio.
- IP privati: `10.x.x.x`, `172.16-31.x.x`, `192.168.x.x`. `127.0.0.1` è localhost, cioè la macchina stessa.
- Porte comuni: 21 FTP, 22 SSH, 25 SMTP, 53 DNS, 80 HTTP, 443 HTTPS.

### TCP e UDP
- **TCP:** affidabile, con connessione. Handshake in tre passi: SYN, SYN-ACK, ACK.
- **UDP:** più veloce, senza garanzia di consegna.

### DNS e HTTP
- **DNS** traduce un nome (sito) in un indirizzo IP.
- **HTTP** funziona a richiesta e risposta. Metodi principali: GET e POST. Codici: 200 ok, 301 reindirizzamento, 403 vietato, 404 non trovato, 500 errore del server. HTTPS è HTTP dentro TLS.

### Schema: cosa succede quando apro un sito
```
Browser
  | 1. DNS: il nome del sito diventa un indirizzo IP
  v
Server DNS
  | 2. Connessione TCP alla porta 443 (handshake SYN, SYN-ACK, ACK)
  v
Server web
  | 3. Richiesta HTTP: GET /
  v
  | 4. Risposta: codice 200 e la pagina
  v
Browser mostra la pagina
```

### Cybersecurity, due lati
- **Offensiva:** attaccare in modo autorizzato per trovare le falle.
- **Difensiva:** monitorare e rispondere agli attacchi (SOC).

## Python: socket e port scanner

**Concetti:**
- `import socket`. `AF_INET` è IPv4, `SOCK_STREAM` è TCP.
- `settimeout(1)` evita che il programma resti bloccato su una porta che non risponde.
- `connect_ex((host, porta))` restituisce `0` se la porta è aperta, un altro numero se è chiusa (su Windows spesso `10061`).
- `with` chiude la connessione da solo.

**Funzione base (esempio minimo):**
```python
import socket

def porta_aperta(host, porta):
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.settimeout(1)
        return s.connect_ex((host, porta)) == 0
```

**Test:** `python -m http.server 8000` in un secondo PowerShell apre la porta 8000 sul PC. Lo script deve stampare `True` con il server acceso e `False` da spento.

**Il mio scanner:** 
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


print(porte_aperte('127.0.0.1',(8000, 9999) ))

.
