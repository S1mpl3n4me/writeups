# HackTheBox — Machine Writeups
 
Full writeups for retired HackTheBox machines, from reconnaissance to root.
 
| Machine | OS | Difficulty | Key techniques | Writeup |
| :------ | :--: | :--------: | :------------- | :-----: |
| Facts | Linux | Easy | Path traversal (CVE-2024-46987) → file read → SSH key passphrase crack → `facter` sudo misconfiguration | [Read](Facts) |
 
## Writeup structure
 
Every machine writeup follows the same layout:
 
1. **Reconnaissance** — port and service discovery
2. **Enumeration** — mapping the attack surface
3. **Exploitation** — abusing the identified vulnerability
4. **Initial Access** — establishing a foothold
5. **Privilege Escalation** — reaching `root` or `SYSTEM`

