# Wazuh SIEM Lab — Detecting & Blocking an SSH Brute-Force Attack

A complete, self-contained security exercise: stand up a [Wazuh](https://wazuh.com) all-in-one
server, launch a real SSH brute-force attack against it from a separate machine, and watch Wazuh
**detect** the attack, **map it to MITRE ATT&CK**, and **automatically block the attacker's IP** at
the firewall.

> **Tested on Wazuh 4.11.2.** For newer 4.x releases, use the matching version in the installer URL
> (`packages.wazuh.com/<version>/...`).

📄 The same write-up is available as a print-ready PDF: [**Wazuh-SSH-BruteForce-Lab.pdf**](./Wazuh-SSH-BruteForce-Lab.pdf)

---

## What this lab demonstrates

- Installing Wazuh 4.11 (indexer + manager + dashboard) on a single Ubuntu host.
- Enabling an **active response** that blocks a source IP on SSH brute-force detection.
- Generating failed SSH logins from an attacker machine.
- Reviewing the resulting alerts, their **MITRE ATT&CK** techniques, and the firewall block.

## What is Wazuh?

**Wazuh** is a free, open-source security platform that unifies **SIEM** (Security Information and
Event Management) and **XDR** (Extended Detection and Response) in a single product. It collects
security data from your servers, laptops, containers, and cloud accounts, analyzes that data in real
time against a large ruleset, and raises alerts — and can act on them automatically — when something
looks like an attack.

A lightweight **agent** runs on each monitored endpoint and ships logs and system telemetry back to a
central **manager**, which decodes every event, matches it against thousands of built-in rules, and
stores the results for searching and dashboards. On a single all-in-one host like this lab, the
manager also monitors its own operating system, so no separate agent is required.

| Component | Role |
|---|---|
| **Wazuh indexer** | Stores and indexes alerts and events (an OpenSearch database) for fast searching. |
| **Wazuh server / manager** | The brain: receives data, decodes it, runs the detection rules, and triggers active responses. |
| **Wazuh dashboard** | The web interface for exploring alerts, dashboards, and compliance reports. |

## Lab environment

| Role | Details |
|---|---|
| Wazuh server (target) | Cloud VM — 4 vCPU / 8 GB RAM / 160 GB — Ubuntu 24.04.5 LTS |
| Wazuh version | 4.11.2 (all-in-one: `wazuh-indexer`, `wazuh-manager`, `wazuh-dashboard`, `filebeat`) |
| Dashboard | `https://<server-ip>` (HTTPS, self-signed certificate) — user `admin` |
| Attacker | A separate machine, shown here as `198.51.100.77` |
| Detection source | The manager monitors its own host (agent `000`) via `journald`, so SSH attempts against the server are detected locally. |

> **Note on anonymization:** this lab ran on a disposable VM that has since been destroyed. All IP
> addresses in the screenshots use the [RFC 5737](https://datatracker.ietf.org/doc/html/rfc5737)
> documentation ranges (`203.0.113.0/24`, `198.51.100.0/24`), and the generated admin password is
> masked.

---

## Part 1 — Install the Wazuh server

### 1.1 Create the VM
Provision a fresh Ubuntu 24.04 server with at least 2 vCPU / 4 GB RAM (8 GB recommended — the indexer
is Java/OpenSearch and is memory-hungry). Log in as `root` over SSH.

### 1.2 Prepare the host
On a brand-new Ubuntu box, `unattended-upgrades` runs in the background at first boot. It holds the
APT package lock, and the Wazuh installer will time out waiting for it and then roll itself back. Stop
the background APT jobs first:

![Prepare the host](screenshots/term-01-prereq.png)

### 1.3 Run the all-in-one installer
Download Wazuh's official installation assistant and run it with `-a` (all-in-one). It installs and
wires together the indexer, manager, and dashboard, generating all certificates and passwords
automatically. This takes about 10–15 minutes.

![Run the installer](screenshots/term-02-install.png)

### 1.4 Installation finished
At the end, the installer prints the dashboard URL and the generated `admin` password. Keep it safe —
you can also extract it again from the `wazuh-install-files.tar` bundle.

![Installation finished](screenshots/term-03-summary.png)

### 1.5 Verify the services and open the firewall
Confirm all four services are `active`, then allow the dashboard port (443) and the agent enrollment
ports (1514/1515) through UFW.

![Verify services](screenshots/term-04-services.png)

### 1.6 Log in to the dashboard
Browse to `https://<server-ip>`, accept the self-signed certificate, and sign in as `admin`.

![Login page](screenshots/01-login.png)

### 1.7 The dashboard overview
The landing page summarizes alert severity over the last 24 hours and links to each security module.
"No agents registered" is expected for an all-in-one host — the manager still monitors itself.

![Overview](screenshots/02-overview.png)

---

## Part 2 — Enable active response

Active response lets Wazuh run a command automatically when a rule fires. The built-in `firewall-drop`
command inserts an `iptables` DROP rule for the offending source IP. Add the block below to
`/var/ossec/etc/ossec.conf` so it triggers on the SSH brute-force rules, then restart the manager.

![Active response config](screenshots/term-05-ar.png)

| Setting | Meaning |
|---|---|
| `command` | `firewall-drop` — add an iptables DROP for the source IP. |
| `rules_id` | `5712`, `5763` — the sshd brute-force rules. |
| `timeout` | `600` — automatically remove the block after 10 minutes. |
| `location` | `local` — run the block on the host where the alert fired. |

---

## Part 3 — Launch the attack

From a **separate** machine, hit the server's SSH service with failed logins across common usernames
and passwords. A short loop using `sshpass` is enough. The output shows the attempts first reaching
the server (`DENIED`) and then, once Wazuh fires the block, **timing out** — the attacker has been cut
off.

![The attack](screenshots/term-06-attack.png)

> ⚠️ **Don't lock yourself out.** `firewall-drop` blocks *all* traffic from the attacker IP, not just
> SSH. If you attack from the same machine you use to view the dashboard, you'll lose access to the
> dashboard too until the `timeout` expires. In this lab the dashboard was viewed from a different IP
> (through a VPN) so the evidence could be captured while the block was still active.

---

## Part 4 — What Wazuh detected

### 4.1 Threat Hunting dashboard
The Threat Hunting module immediately reflects the burst: a spike in events, dozens of authentication
failures, and a MITRE ATT&CK breakdown dominated by Password Guessing, SSH, and Brute Force.

![Threat Hunting dashboard](screenshots/04-threat-hunting.png)

### 4.2 Security events — the full attack chain
The Events table tells the whole story in order, newest at the top: many `5710` "non-existent user"
alerts, the escalation to the `5712` brute-force alert (level 10), and finally `651` "Host Blocked by
firewall-drop Active Response".

![Security events](screenshots/05-events.png)

### 4.3 Alerts breakdown

![Alerts breakdown](screenshots/term-08-alerts.png)

| Rule | Level | Meaning | MITRE |
|---|---|---|---|
| 5710 | 5 | Attempt to login using a non-existent user | T1110.001, T1021.004 |
| 5760 | 5 | sshd: authentication failed | T1110.001, T1021.004 |
| 5712 | 10 | sshd: brute force trying to get access to the system | T1110 |
| 651 | 3 | Host blocked by firewall-drop active response | — |

---

## Part 5 — MITRE ATT&CK mapping

> **What is MITRE ATT&CK?** [MITRE ATT&CK](https://attack.mitre.org) is a free, globally used knowledge
> base of real-world attacker behavior, maintained by **MITRE**, a US non-profit research
> organization. It breaks an attack down into **tactics** — the attacker's goals, such as "Credential
> Access" or "Lateral Movement" — and **techniques** — the specific methods used to achieve them, each
> with an ID such as `T1110` (Brute Force). Because every security team uses the same catalog, ATT&CK
> gives everyone a common language for describing, comparing, and defending against attacks.

Wazuh tags each rule with its MITRE ATT&CK technique, so the attack is automatically placed on this
framework.

![MITRE dashboard](screenshots/06-mitre.png)

The MITRE Events tab maps every individual alert to its technique ID and tactic:

![MITRE events](screenshots/07-mitre-events.png)

| Technique | ID | Tactic | Seen as |
|---|---|---|---|
| Brute Force | T1110 | Credential Access | Rule 5712 (the brute-force detection) |
| Brute Force: Password Guessing | T1110.001 | Credential Access | Rules 5710 / 5760 (each failed attempt) |
| Remote Services: SSH | T1021.004 | Lateral Movement | The SSH vector itself |

---

## Part 6 — Active response: blocking the attacker

When rule 5712 fired, Wazuh ran `firewall-drop` on the server. The attacker's IP was added to the
`iptables` INPUT chain as a DROP, and the action was logged in `active-responses.log` together with
the triggering alert (including its MITRE data).

![The block](screenshots/term-07-block.png)

This is why the attack loop in Part 3 switched to "timed out": every packet from the attacker IP is
now dropped. After the 10-minute `timeout`, Wazuh removes the rule automatically; you can also remove
it immediately with `iptables -D INPUT -s <attacker-ip> -j DROP`.

---

## Appendix — the attack script

```bash
# brute-force loop run from the attacker machine (authorized lab target only)
users="root admin test oracle ubuntu postgres user1 ftpuser guest dev ..."
for u in $users; do
  for p in 123456 password admin; do
    sshpass -p "$p" ssh -o ConnectTimeout=5 -o PreferredAuthentications=password \
        -o PubkeyAuthentication=no "$u@$SERVER" true
  done
done
```

---

*Built as a hands-on security lab. Wazuh 4.11.2 all-in-one on Ubuntu 24.04. The target VM was
disposable and has been destroyed; all IPs and credentials in the screenshots are anonymized.*
