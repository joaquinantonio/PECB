# Capstone Project Brief – Secure Your Organisation

## Your mission

Your group is the newly formed cybersecurity team of a small local organisation. Over 10 days you will find out where it stands, deal with an attack, and fix what you can. On **Thursday 17 December** you will present a 12-month security plan to the board.

You work on three things at once: the organisation's documents, its Linux server (through terminal commands) and its network traffic (through Wireshark). Every day you add one piece, built in the 12:15–13:00 capstone slot using that day's module. By Day 10 those pieces make up your security pack.

## Your organisation and team

Your trainer assigns your group one of these organisations. All of them, and all the people and data in them, are fictional. Use the organisation's code wherever a command below says `ORG`.

| Code | Organisation | Place | What it does |
| --- | --- | --- | --- |
| `homestay` | Example Homestay & Tours | Kundasang | Homestays and mountain tours; online bookings from local and foreign guests |
| `clinic` | Example Rural Clinic | Keningau | Private rural clinic; patient records on a shared PC |
| `coop` | Example Fishermen's Cooperative | Semporna | Fishermen's cooperative exporting seafood; cold-room sensors |
| `college` | Example Private College | Kota Kinabalu | Private college; student records and an online learning platform |
| `council` | Example District Council | Fictional district | District council; public services portal and social media |

Each member takes one role for the whole project. Everyone does some of everything, but your role makes you answerable for one part.

| Role | Answerable for |
| --- | --- |
| Team lead | Plan, daily sign-off, presentation running order |
| Risk analyst | Asset list, threat profile, risk register |
| Technical lead | Terminal work and the command runbook |
| Network analyst | Wireshark findings and screenshots |
| Policy and comms lead | Policies, legal checks, awareness material |

## What you work with

- **Case pack:** two pages on your organisation, covering its staff, systems, data, suppliers and a few known problems. You also get one-page templates for each daily piece.
- **Your organisation's server:** a Linux server you open in a Killercoda Ubuntu playground in your browser. On Day 1 your trainer gives you a one-line setup command that builds your organisation's server, with its accounts, data, services and logs. Its files live under `/srv/ORG/`.
- **Your organisation's network traffic:** capture files (`.pcap`) recorded on your organisation's network, opened in Wireshark on the lab PCs. You get a new file on some days.
- **Your command runbook:** a shared document where you record every command that worked, with one line on what it does and why. Killercoda wipes the server when your session ends. Each day you rebuild it with the setup command and re-run your runbook to get back to where you were. On Day 9 the runbook becomes your proof that your fixes work.

## Using your own Linux VM (optional)

Killercoda is the default. If your group prefers its own Linux virtual machine (VM), you may use one, but you set it up and look after it yourselves.

- **Never run the setup command on a computer you actually use.** It deliberately creates weak accounts and insecure services. Run it only inside a dedicated VM whose network is set to NAT, not bridged.
- **Supported systems:** a current Ubuntu LTS release or Kali Linux. Other systems may need different commands, and your trainer can't support them.
- **Take a snapshot straight after setup** and name it "clean". Roll back to it before the Day 5 incident and for the Day 9 proof run.
- **Add `sudo`** in front of commands that need admin rights. On Killercoda you are already the admin (root).
- **Keep the runbook anyway.** It is marked, and the Day 9 proof run depends on it.
- **Wireshark:** you may capture your own VM's traffic, but only on the VM's own virtual network adapter, never on the venue Wi-Fi. The prepared capture files are still required.
- **If your VM breaks,** switch to Killercoda with the same setup command and re-run your runbook.
- **Lynis** is marked on your own before-and-after improvement, not on the raw score.

## Daily tasks

Each day has three parts: what you **build** (documents), what you do in the **terminal**, and what you find in **Wireshark**. Every command and filter you use goes into your runbook or your findings log.

### Day 1 · Mon 7 Dec · Know your organisation (Module 1)

- **Build:** read the case pack and agree roles. List your key assets: information, systems, people and suppliers. Rate how much confidentiality, integrity and availability matter for each (High, Medium or Low).
- **Terminal:** run the setup command, then take an inventory of the server and add what you find to the asset list. Start your runbook with these commands.
    - `hostnamectl` shows what the server is
    - `ip a` shows its network addresses
    - `ss -tulpn` shows which services are listening, and on which ports
    - `cut -d: -f1 /etc/passwd` lists the accounts
    - `ls -lR /srv/ORG` shows what data is stored
- **Wireshark:** open `day1-traffic.pcap`. Filter `http.request.method == "POST"`, then right-click a packet and choose Follow > TCP Stream. Can you read what someone typed into the login or booking form? Now filter `tls.handshake.type == 1` and try the same on an HTTPS session.
- **Hand in:** asset list, runbook started, one terminal and one Wireshark screenshot.

### Day 2 · Tue 8 Dec · Who is attacking you? (Module 2)

- **Build:** threat profile: your top 5 threats, who would carry them out and why, each with a real Malaysian example from the news.
- **Terminal:** read the server's login log. Is this a brute-force attack, and which accounts were targeted?
    - `grep -c "Failed password" /srv/ORG/logs/auth.log` counts failed logins
    - `grep "Failed password" /srv/ORG/logs/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head` lists the addresses that tried most
    - change `$(NF-3)` to `$(NF-5)` to list the account names they tried
- **Wireshark:** open `day2-traffic.pcap`.
    - Filter `dns` and read the domain names looked up. Which one imitates your organisation and could be a phishing site?
    - Filter `tcp.flags.syn == 1 && tcp.flags.ack == 0`, then open Statistics > I/O Graphs. Is someone flooding your web server?
- **Hand in:** threat profile, backed by your log and Wireshark evidence.

### Day 3 · Wed 9 Dec · Where do you stand? (Module 3)

- **Build:** NIST CSF 2.0 current profile. Rate each of the 6 functions (Govern, Identify, Protect, Detect, Respond, Recover) using the CSF's four Tiers (1 Partial, 2 Risk Informed, 3 Repeatable, 4 Adaptive), with one reason each. Then write a one-page top-level security policy.
- **Terminal:** check whether the server does what your policy says, and list every gap.
    - `grep "^PASS_" /etc/login.defs` shows the password-age rules
    - `chage -l USERNAME` shows whether a user's password ever expires
    - `awk -F: '($2==""){print $1}' /etc/shadow` lists accounts with no password
    - `getent group sudo` shows who has admin rights
- **Wireshark:** none today.
- **Hand in:** CSF current profile, policy and list of gaps.

### Day 4 · Thu 10 Dec · Rate the risks (Module 4)

- **Build:** risk register of 8–10 risks. Score each on likelihood and impact (1–5 each), choose a treatment using the ISO/IEC 27005 options (avoid, modify, share or retain) and name the controls, labelled technical, administrative or physical. Classify your data as public, internal, confidential or personal.
- **Terminal:** run a security audit. Every weakness you find should appear in the risk register.
    - `apt-get update && apt-get install -y lynis`, then `lynis audit system --quick`. Note the hardening index and the top warnings: this is your "before" score.
    - `apt list --upgradable` shows missing updates
    - `find /srv/ORG -type f -perm -o=r` lists files anyone on the server can read
- **Wireshark:** go back to `day1-traffic.pcap` and open Statistics > Protocol Hierarchy. Which unencrypted protocols does your organisation use (HTTP, FTP, Telnet)? Each one belongs in your risk register.
- **Hand in:** risk register, with each risk linked to its evidence where you have it.

### Day 5 · Fri 11 Dec · Incident! (Module 5)

Today the incident runs across both the lab slot and the capstone slot.

- **Build:** incident report covering the timeline, what happened and what was affected (confidentiality, integrity, availability). Include how you contained it, how you recovered and whether your backups work.
- **Terminal:** rebuild your server with the incident version of the setup command (your trainer gives it to you), then investigate.
    - `grep "Accepted" /srv/ORG/logs/auth.log` shows whether a brute-force attempt succeeded, from which address and as which user
    - `tail -5 /etc/passwd` shows whether a new account has appeared
    - `crontab -l` and `ls -l /etc/cron.d` show whether something has been scheduled to run
    - `ls -la /tmp`, then `sha256sum FILENAME` on anything suspicious, to record its fingerprint
- **Terminal, containing and recovering:**
    - `usermod -L USERNAME` locks the compromised account
    - delete the attacker's scheduled task
    - `iptables -A INPUT -s ADDRESS -j DROP` blocks the attacker's address
    - `tar -czf /root/backup.tgz /srv/ORG/data` makes a backup. Delete a test file, then restore it with `tar -xzf /root/backup.tgz -C /`
- **Wireshark:** open `day5-incident.pcap`. What left your network? Use Statistics > Conversations to find the biggest transfer to an outside address, then try File > Export Objects > HTTP or the filter `ftp || ftp-data`.
- **Hand in:** incident report; containment and backup commands added to the runbook.

### Day 6 · Sat 12 Dec · Make people your firewall (Module 6)

- **Build:** a bilingual (BM and English) awareness poster or one-pager for your staff or customers, plus a 5-question phishing quiz. Add a short table of who is responsible for what in security.
- **Terminal:** test how strong your staff's passwords really are, using a file of leaked password hashes on your server. How many fell, and how fast? Use the answer in your poster.
    - `apt-get install -y john` installs John the Ripper
    - `john --wordlist=/usr/share/john/password.lst /srv/ORG/leaked/hashes.txt` tries common passwords
    - `john --show /srv/ORG/leaked/hashes.txt` shows which ones were cracked
- **Wireshark:** take your Day 1 screenshot of a password readable in HTTP traffic and blur part of it for the poster. This is what anyone on the same network can see.
- **Hand in:** poster, quiz and responsibilities table.

### Day 7 · Mon 14 Dec · What does the law say? (Module 7)

- **Build:** which laws apply to your organisation and why: the PDPA, the Cyber Security Act 2024, and GDPR if you offer services to people while they are in the EU, such as online bookings from Europe. Write an incident response plan with breach-notification steps: the Commissioner within 72 hours, and, if the breach could cause significant harm, affected people no later than 7 days after notifying the Commissioner. Write one topic-specific policy, for example on passwords or acceptable use.
- **Terminal:** find the personal data the PDPA protects, and lock it down.
    - `grep -rEn "[0-9]{6}-[0-9]{2}-[0-9]{4}" /srv/ORG` finds files containing MyKad-format numbers (all fictional)
    - `ls -l FILENAME` shows who can read each one
    - `chmod 640 FILENAME` removes access for everyone else
- **Wireshark:** open `day7-traffic.pcap` and filter `frame matches "[0-9]{6}-[0-9]{2}-[0-9]{4}"` (the same MyKad pattern you searched for in the terminal), then Follow > TCP Stream. Is personal data crossing the network unencrypted? If an attacker had captured this, would it be a notifiable breach under the PDPA?
- **Hand in:** summary of the laws that apply, incident response plan and topic-specific policy.

### Day 8 · Tue 15 Dec · Lock it down (Module 8)

- **Build:** before-and-after network diagram showing segmentation, firewall, MFA, encryption and backups.
- **Terminal:** harden the server, then rebuild it and re-run your whole runbook to check it still works from scratch.
    - `ufw default deny incoming`, `ufw allow 22/tcp`, `ufw allow 443/tcp`, `ufw --force enable`, then `ufw status verbose` sets up the firewall
    - for each unneeded service you found on Day 1, `systemctl disable --now SERVICE`, then `ss -tulpn` to confirm it has stopped
    - `sha256sum` a sensitive file, then encrypt it with `openssl enc -aes-256-cbc -pbkdf2 -salt -in FILE -out FILE.enc`
    - decrypt it with `openssl enc -d -aes-256-cbc -pbkdf2 -in FILE.enc -out check.txt` and run `sha256sum` again. Matching fingerprints prove nothing changed (integrity).
- **Wireshark:** open `day8-traffic.pcap`, which loads the same page over HTTP and over HTTPS. Find the Client Hello and Server Hello, then show that the HTTPS content can't be read. If the session uses TLS 1.3, everything after the Server Hello, including the server's certificate, is already encrypted.
- **Hand in:** network diagram; hardening and encryption commands added to the runbook.

### Day 9 · Wed 16 Dec · Plan the next 12 months (Module 9)

- **Build:** NIST CSF 2.0 target profile. Turn the gaps between your current and target profiles into a 12-month roadmap, with low-cost priorities and 3 measures of progress.
- **Terminal, the proof run:**
    1. Build a fresh server with the setup command.
    2. Run `lynis audit system --quick` and note the hardening index.
    3. Run your whole runbook.
    4. Run Lynis again. The before and after scores become one of your 3 measures.
- **Wireshark:** pick your 2 strongest findings for the presentation. Check each has its filter, screenshot and meaning written down.
- **Afternoon:** 60-minute presentation rehearsal.
- **Hand in:** roadmap, final runbook and before-and-after scores.

### Day 10 · Thu 17 Dec · Present (Module 10)

- **Morning capstone slot:** final changes.
- **Last session:** presentations, 15 minutes per group.

## What you hand in on 17 December

1. **Board presentation:** at most 10 slides and 10 minutes, then 5 minutes of questions from the panel. It must include:
    - a live terminal demo of at least 3 runbook commands, with what each one shows (a screen recording is acceptable if the network fails)
    - your 2 strongest Wireshark findings, each with the filter you used
    - your before-and-after Lynis scores
    - every team member speaking
2. **Security pack:** one file holding all your daily pieces. That means the asset list, threat profile, CSF current and target profiles, policies, risk register and incident report. It also holds the law summary and incident response plan, the awareness poster and quiz, the network diagram and the roadmap.
3. **Command runbook:** every command, grouped by stage (inventory, investigation, containment, hardening, encryption), each with one line on what it does and why.
4. **Wireshark findings log:** each finding with the capture file, the filter or menu used, a screenshot, and what it means for your organisation.

## Minimum technical requirements

Your project must meet all of these. If any is missing, the terminal and Wireshark marks are capped at half.

- [ ] Runbook with at least 20 working commands, each explained in one line
- [ ] At least 5 terminal screenshots, each with a sentence on what it shows
- [ ] At least 4 Wireshark findings, each with file, filter, screenshot and meaning
- [ ] Day 5 incident investigated with both the server log and the capture file
- [ ] Lynis hardening index recorded before and after your runbook
- [ ] A live terminal demo in the presentation

## How you are marked

Your group is marked out of 100. Terminal and Wireshark work together make up 30 marks, and they also feed into the incident and risk marks.

| Criterion | Marks |
| --- | --- |
| Risk thinking: assets, threats and risk register fit your organisation | 15 |
| Frameworks, standards and laws used correctly (NIST CSF 2.0, ISO/IEC 27001 and 27032, PDPA, Cyber Security Act 2024) | 15 |
| Incident handling on Day 5: what happened, the response, who had to be notified | 15 |
| Terminal work: correct commands, clear runbook, before-and-after proof | 15 |
| Wireshark analysis: right filters, right conclusions | 15 |
| Presentation, live demo and answers to the panel | 15 |
| Roadmap: realistic priorities for your organisation's budget | 5 |
| Awareness material | 5 |
| **Total** | **100** |

Each member also rates their teammates' contribution on a short form. Your trainer uses the ratings to adjust individual marks where someone did much more or much less than their share.

## Rules

- **Lab systems only.** Run commands only on your organisation's Killercoda server, and analyse only the capture files you are given. Never scan, capture traffic from or log in to any real system, including your college's or the venue's network. Doing so can be a crime under Malaysian law.
- **Fictional data.** Every name, MyKad number, password and record in the lab is invented. Treat it as if it were real anyway: blur personal data and passwords in your slides.
- **Save as you go.** Killercoda wipes your server when the session ends. Copy each command into the runbook as soon as it works.
- **Work in BM or English.** Your documents and presentation can be in either language. Keep standard and framework terms in English, as they appear in the exam.
