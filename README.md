# honeypot

A home lab honeypot setup using Cowrie SSH honeypot on Kali Linux. Attracts and logs attacker activity including login attempts, commands typed, and session details.

> ⚠️ All attacks were simulated by myself on my own local machine for educational purposes only.

---

## What is a Honeypot?

A honeypot is a fake vulnerable system designed to attract attackers. It looks like a real server but everything is logged — every login attempt, every command typed, every file downloaded. Security teams use honeypots to study attacker behaviour and detect threats early.

---

## Tools Used

| Tool | Purpose |
|------|---------|
| **Cowrie** | SSH honeypot — logs all SSH login attempts and commands |
| **Kali Linux** | Security testing environment |
| **Python venv** | Isolated environment to run Cowrie |

---

## Environment

- OS: Kali Linux (VirtualBox)
- Cowrie version: latest (cloned from GitHub)
- Honeypot port: 2222 (SSH)
- Date: July 2026

---

## Setup

```bash
# Clone Cowrie
git clone https://github.com/cowrie/cowrie.git
cd cowrie

# Create virtual environment
python3 -m venv cowrie-env
source cowrie-env/bin/activate

# Install dependencies
pip install -r requirements.txt
pip install -e .

# Copy and configure
cp src/cowrie/data/etc/cowrie.cfg.dist etc/cowrie.cfg

# Start honeypot
cowrie start
```

---

## Real Attack Data Captured

**Session duration:** 189.7 seconds
**Total connections:** 1
**Total commands logged:** 9
**Login attempts:** 1
**Attacker IP:** 127.0.0.1 (simulated local attack)

---

## Commands Logged by Honeypot

All commands typed by the attacker were captured in real time:

```
10:05:48  CMD: admin
10:05:56  CMD: moon
10:05:58  CMD: apple
10:06:03  CMD: admin123
10:06:12  CMD: annad234
10:06:49  CMD: commander
10:06:53  CMD: tractor
10:06:59  CMD: 1234567890
```

These show a typical attacker behaviour pattern — trying common passwords first, then random commands after gaining access.

---

## How Cowrie Works

```
Attacker → connects to port 2222
         → sees a fake Ubuntu SSH server
         → tries passwords (all accepted)
         → gets a fake shell
         → types commands (all logged)
         → Cowrie fakes responses
         → everything saved to cowrie.log
```

1. Cowrie listens on port 2222 pretending to be a real SSH server
2. It accepts any password (or specific ones from userdb.txt)
3. Once logged in the attacker sees a fake Ubuntu shell
4. Every command is logged with timestamp and source IP
5. Cowrie fakes responses — `ls`, `cat`, `wget` all appear to work
6. All session data saved to `cowrie.log` and `cowrie.json`

---

## Log Analysis

### Login attempts
```bash
grep -i "login" logs/cowrie.log
```

### Commands run by attacker
```bash
grep "CMD" logs/cowrie.log
```

### Connection summary
```bash
grep "New connection\|Connection lost" logs/cowrie.log
```

---

## Screenshots

![Cowrie Commands](screenshots/cowrie_commands.png)
![Cowrie Logins](screenshots/cowrie_logins.png)

---

## What I Learned

### Attacker behaviour patterns
Real attackers follow predictable patterns — they try common passwords first (`admin`, `admin123`, `password`), then once inside they run reconnaissance commands (`whoami`, `uname -a`, `cat /etc/passwd`).

### Why honeypots matter
Honeypots give defenders early warning — if something is connecting to your honeypot it means someone is scanning your network. The attacker wastes time on a fake system while defenders detect and respond.

### Log forensics
Every action in a honeypot is timestamped and logged. This is exactly how SOC analysts investigate real incidents — they read logs to reconstruct what an attacker did and when.

---

## Repository Structure

```
honeypot/
├── README.md
├── logs/
│   ├── cowrie.log     ← human readable attack log
│   └── cowrie.json    ← machine readable JSON log
└── screenshots/
    ├── cowrie_commands.png
    └── cowrie_logins.png
```

---

## Disclaimer

This honeypot was set up on my own local Kali Linux machine in an isolated VirtualBox environment. All attack simulation was performed by myself for educational purposes. Never set up a honeypot on a network you don't own.

---

## License

MIT
