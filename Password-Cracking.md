1. Extracting Password Hashes

1.1 The /etc/shadow File

The /etc/shadow file stores hashed passwords with the following format:
`username:$id$salt$hashed_password:last_change:min:max:warn:inactive:expire`
$id$: Specifies the hashing algorithm:

$1$ → MD5

$2a$ → Blowfish

$5$ → SHA-256

$6$ → SHA-512

$y$ → Yescrypt

salt: Random value to defend against rainbow table attacks.

hashed_password: The result of hashing salt + password.

Example:
`champuser:$6$randomsalt$hashedpassworddata:19362:0:99999:7:::`

1.2 Extracting Only Hashed Accounts

To filter /etc/shadow for entries that contain hashes:
`sudo grep -v '^[^:]*:[*!]:' /etc/shadow > ~/week6/only_hashes.txt`
This command excludes lines with * or !, indicating no valid password.

2. Merging /etc/passwd and /etc/shadow with unshadow

To prepare hashes for cracking:
`unshadow /etc/passwd /etc/shadow > passwd.hashes`

3. Cracking Passwords with John the Ripper

3.1 Running John the Ripper
`john --wordlist=/usr/share/wordlists/rockyou.txt passwd.hashes`
3.2 Checking Cracked Passwords
`john --show passwd.hashes`

4. Cracking Passwords with Hashcat

4.1 Identifying the Hash Type

Run:
`hashcat -m 1800 -a 0 passwd.hashes /usr/share/wordlists/rockyou.txt`
-m: Hash type (e.g., 1800 for SHA-512).
-a: Attack mode (0 for dictionary).

Understanding hash formats and using tools like John the Ripper and Hashcat are fundamental for password security testing. Ensure to use these tools responsibly in a controlled environment.

