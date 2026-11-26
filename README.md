# PECB Cybersecurity Foundation – Capstone: Secure Your Organisation

Course material for the 10-day PECB Cybersecurity Foundation training (7–17 December 2026). Everything here is for students. Every organisation, person, password, MyKad number and record is fictional, and every outside address and domain name is reserved for documentation.

## What's here

| Folder | What it holds | When you need it |
| --- | --- | --- |
| [`brief/`](brief/Capstone-Project-Brief.md) | The capstone project brief: daily tasks, hand-ins, marking and rules | Day 1, and every day after |
| [`case-packs/`](case-packs/) | Two pages on each organisation: people, systems, data, suppliers, known problems | Day 1 (read only your group's) |
| [`lab/`](lab/orglab-setup.sh) | The setup script that builds your organisation's Linux server | Every lab session |
| [`captures/`](captures/) | Wireshark capture files, one folder per organisation | When your trainer tells you |
| [`templates/`](templates/) | Word templates for the daily documents, the Excel registers, and the command cheat sheet (English and BM) | Every day |

## Build your organisation's server

Open an Ubuntu playground on [Killercoda](https://killercoda.com/playgrounds), then run the line for your session. Replace `ORG` with your group's code.

```bash
curl -fsSL https://raw.githubusercontent.com/joaquinantonio/PECB/main/lab/orglab-setup.sh | bash -s -- ORG
```

| Code | Organisation |
| --- | --- |
| `homestay` | Example Homestay & Tours |
| `clinic` | Example Rural Clinic |
| `coop` | Example Fishermen's Cooperative |
| `college` | Example Private College |
| `council` | Example District Council |

- Running the line again resets your server to its starting state. Killercoda wipes the server when your session ends, so rebuild it each day and re-run your runbook.
- On Day 5 your trainer gives you the incident version of the command.
- **Own Linux VM (optional):** only a dedicated Ubuntu LTS or Kali VM on NAT networking, never a computer you actually use. Put `sudo` before `bash`. Read "Using your own Linux VM" in the brief first.

## Rules

- **Lab systems only.** Run commands only on your organisation's lab server, and analyse only the capture files you are given. Never scan, capture traffic from or log in to any real system.
- **Fictional data, real care.** Blur passwords and personal data in anything you show.
- **Save as you go.** Copy each command that works into your runbook.
