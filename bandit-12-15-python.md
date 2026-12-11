
Bandit (OverTheWire) Levels 12-15 and Python with Files and Strings

Status: levels 12-15 completed, level 16 still open. Level passwords are not included.

Level 12 -> 13: Hexdump and nested compressions

Goal: data.txt is a hexdump of a file compressed multiple times.
Commands:
mktemp -d, then cp data.txt and cd into the temporary folder, because the home directory is not writable.
xxd -r data.txt > data: converts the hexdump back into the original binary file.
file data: checks the compression type from the file content.
mv data data.gz and gzip -d data.gz, or bzip2 -d, or tar xf, depending on the type.
Repeat the file and decompression cycle until "ASCII text" shows up.
Concepts: a hexdump is the text representation of bytes. file looks at the content, not the extension. gzip and bzip2 require the right extension in the filename.

Level 13 -> 14: Private SSH key

Goal: there is no password, just an sshkey.private file to log in as bandit14.
Command: ssh -i sshkey.private bandit14@localhost -p 2220
Concepts: a private key proves who you are instead of a password. localhost refers to the machine you are already on. Once inside, the level password is in /etc/bandit_pass/bandit14, readable with cat.

Level 14 -> 15: Sending the password to a port

Goal: send the level password to port 30000 on localhost.
Command: cat /etc/bandit_pass/bandit14 | nc localhost 30000
How it works: nc (netcat) opens a TCP connection and sends the text. The server replies with the next password.

Level 15 -> 16: Same thing, but encrypted (SSL/TLS)

Goal: send the password to port 30001, which only accepts encrypted connections.
Command: cat /etc/bandit_pass/bandit15 | openssl s_client -connect localhost:30001 -quiet -ign_eof
Concepts: nc sends data in plain text. openssl s_client sets up a TLS connection before sending the data. -quiet stops certain characters from being treated as commands by the client.

Level 16: Still open

Goal: among ports 31000-32000 on localhost, find the one running SSL that returns a private key for the next level.
What I tried: logging in from localhost and remotely, using a temporary folder, checking the key file content and permissions.
Result: the key file turned out empty (0 lines), so the issue is earlier on, either in picking the right port or in the server response.
Next steps:
List open ports with nmap -sV -p 31000-32000 localhost.
Test each port with SSL and check the raw output.
Automate the check with a Bash for loop.

Python: Files and strings

Concepts:
open(name, mode) with modes "r" (read), "w" (write, overwrites), and "a" (append).
with closes the file automatically.
Useful string methods: split(), lower(), strip().

Minimal example: counting the words in a file.
```python
with open("prova.txt", "r") as f:
    testo = f.read()
print(len(testo.split()))
```
or
```python
def contaparole(nomefile):
    with open(nomefile,"r") as f:
        contents=f.read()
        parole=contents.split()
    return len(parole)
```
