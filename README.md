# Ethical Hacking Security Assessment

Project for CY468 (Ethical Hacking) at City University of Seattle, Summer 2026.

## What I did

Over ten weeks, I ran a full security assessment against Metasploitable 2, a server built to be vulnerable on purpose. I wrote up the results each week in a security assessment report, the same kind a professional penetration tester delivers to a client.

All testing was done in an isolated lab on my own computer, using Docker to run two containers on a private network:
- **Attacker:** Kali Linux
- **Target:** Metasploitable 2

Nothing was tested outside this lab.

## How the assessment went

1. **Reconnaissance and scanning:** found the host and its open services with Nmap.
2. **Enumeration:** used enum4linux to pull 35 user accounts, SMB shares, and the password policy with no login, plus Nikto and Nessus for vulnerability scanning.
3. **Vulnerability assessment:** confirmed vsftpd 2.3.4 was the backdoored 2011 release (CVE-2011-2523), even though Nessus's default scan didn't flag it as critical.
4. **Exploitation:** used Metasploit to exploit the backdoor and get a root shell.
5. **Post-exploitation:** created a hidden account that let me log back in over SSH even if the backdoor was patched.
6. **Data exfiltration:** copied the password file (`/etc/shadow`) to my attacker machine with Meterpreter.
7. **Password cracking:** cracked 3 of 7 password hashes in under two minutes with John the Ripper.
8. **Persistence:** planted a cron job that connected back to my machine every minute, which worked because nothing blocked outbound traffic.

## Key takeaways

- **One unpatched service led to full compromise.** A single outdated FTP package gave root access, and from there everything else followed.
- **Scanners miss things.** Checking service versions by hand caught a critical issue that Nessus didn't flag.
- **Defense needs layers.** I recommended patch management, stronger password rules (the system allowed 5-character passwords), and egress filtering to block reverse shells.

## Tools

Kali Linux, Docker, Nmap (with NSE scripts), Metasploit, Meterpreter, Nessus, Nikto, enum4linux, John the Ripper, Netcat

## Files

- `CY468_Security_Assessment_Report.pdf`: the full report