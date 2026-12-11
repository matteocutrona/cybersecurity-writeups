
Bandit (OverTheWire), Levels 0-11

Bandit is a wargame that teaches Linux command-line basics through an SSH connection.
Host: bandit.labs.overthewire.org
Port: 2220
Level passwords are not included here, just the reasoning behind each solution.

Level 0: Connection

Goal: Connect to the server via SSH.
Command: ssh bandit0@bandit.labs.overthewire.org -p 2220
How it works: Opens a remote session as bandit0. -p 2220 specifies the port, since it is different from the standard port 22.

Level 0 -> 1

Goal: Find the password in a file inside the home directory.
Commands: ls, cat readme
How it works: ls lists the files, and cat prints the content of readme.

Level 1 -> 2

Goal: Read a file named -.
Command: cat ./-
Why: Without ./, the dash is treated as an option or standard input. Adding ./ makes it a file path.

Level 2 -> 3

Goal: Read a file with spaces in its name.
Command: cat "spaces in this filename"
Why: The shell uses spaces to separate arguments. You need quotes, a backslash escape (), or Tab autocomplete.

Level 3 -> 4

Goal: Find a hidden file inside the inhere folder.
Commands: cd inhere, ls -a, cat on the hidden file
Why: On Linux, files starting with a dot are hidden, and ls -a reveals them.

Level 4 -> 5

Goal: Find the only human-readable file among several files.
Commands: file ./*, then cat on the "ASCII text" file
Why: file checks the content type so you do not open binary files by mistake. The ./ is needed because the filenames start with a dash.

Level 5 -> 6

Goal: Find a readable, 1033-byte, non-executable file buried in a bunch of folders.
Command: find . -type f -size 1033c ! -executable
How it works: find searches by specific criteria: -type f looks for files only, -size 1033c checks the exact size in bytes, and ! negates the condition after it.

Level 6 -> 7

Goal: Find a file anywhere on the server owned by user bandit7, group bandit6, and 33 bytes in size.
Command: find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
How it works: Starts from the root / and filters by user, group, and size. 2>/dev/null hides "Permission denied" errors that would otherwise flood the screen.

Level 7 -> 8

Goal: Find the password next to the word "millionth" in a very long file.
Command: grep millionth data.txt
How it works: grep prints only the lines that contain the searched word.

Level 8 -> 9

Goal: Find the only line that appears just once.
Command: sort data.txt | uniq -u
Why: uniq only compares adjacent lines, so you have to sort the file first with sort. -u shows only unique lines, and the pipe | passes the output of one command to the next.

Level 9 -> 10

Goal: Extract the password from a binary file, where it is one of the few readable strings preceded by some = signs.
Command: strings data.txt | grep "=="
How it works: strings pulls readable text from a binary file, and grep filters the lines with the = characters.

Level 10 -> 11

Goal: Decode a base64 file.
Command: base64 -d data.txt
Note: Base64 is an encoding, not encryption. It does not protect anything; it just represents data as plain text.

Level 11 -> 12

Goal: Read a file where every letter has been shifted by 13 positions (ROT13).
Command: cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
How it works: tr replaces characters based on a map. Applying ROT13 twice brings back the original text.

Recurring concepts

Pipes (|) and redirection (2>/dev/null) to combine commands.
Quotes and ./ to handle unusual filenames.
Using man and --help as the first step to understand a new command.

Personal notes

The level I had the most trouble with was 11 to 12. Figuring out ROT13 felt a bit trickier than the rest.
