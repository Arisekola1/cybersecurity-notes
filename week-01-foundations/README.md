# Week 1: Cybersecurity Foundations

Summary of core concepts covered in Week 1 of my AltSchool Africa Cybersecurity Diploma, following the exact module sequence.

---

## 1. Version Control (Git & GitHub)
* **What it is:** A system that tracks and records changes to files and code over time so teams can collaborate safely, view revision history, and roll back mistakes without losing work.
* **Git vs. GitHub:**
  * **Git:** The local version control tool running on your computer to track changes (`git init`, `git add`, `git commit`, `git push`, `git pull`).
  * **GitHub:** The cloud platform where Git repositories are hosted, backed up, and shared.
* **Why it matters in Cybersecurity:** Protects code integrity, provides an audit trail of who changed what and when, and helps store scripts, configurations, and lab documentation securely.

---

## 2. Cyber Threats & Cyberattacks (and Common Types)
* **Cyber Threat:** Any potential danger, actor, or event that could exploit a weakness to harm systems or data (e.g., cybercriminals, insider threats, malware, unpatched software).
* **Cyberattack:** An actual deliberate attempt by an attacker to breach, disrupt, steal from, or damage a computer system or network.
* **Common Types of Cyberattacks:**
  * **Phishing / Social Engineering:** Tricking users via fake emails, messages, or calls into revealing passwords or clicking malicious links.
  * **Malware Attack:** Deploying malicious software to infect, spy on, or lock systems.
  * **DDoS (Distributed Denial of Service):** Flooding a server or website with massive fake traffic so legitimate users cannot access it.
  * **SQL Injection (SQLi):** Inserting malicious database commands into input fields to read, alter, or delete backend database records.
  * **Man-in-the-Middle (MitM):** Secretly intercepting or altering communication between two parties (e.g., on unsecured public Wi-Fi).
  * **Zero-Day Exploit:** Attacking a newly discovered software flaw before the vendor has released a security patch.

---

## 3. Malware & Common Types
* **Malware (Malicious Software):** Any program intentionally designed to infiltrate, damage, disrupt, or gain unauthorized access to a system. *(Note: Every malware attack is a cyberattack, though not every cyberattack uses malware.)*
* **Common Types of Malware:**
  * **Virus:** Attaches itself to a clean file/program and spreads when a user opens or shares that file.
  * **Worm:** Self-replicating malware that spreads automatically across networks without needing human action (e.g., WannaCry).
  * **Trojan Horse:** Disguises itself as useful, legitimate software to trick users into installing it, then opens a backdoor for attackers.
  * **Ransomware:** Encrypts a victim's files or locks their system and demands a ransom payment to restore access.
  * **Spyware:** Secretly monitors user activity, keystrokes, or browsing habits and sends stolen data back to the attacker.
  * **Adware / Rootkits:** Displays unwanted intrusive ads (Adware) or hides deep inside the operating system to evade detection (Rootkit).

---

## 4. The CIA Triad
* **Confidentiality:** Ensuring only authorized users can view or access sensitive data (protected via strong passwords, MFA, access controls, and encryption).
* **Integrity:** Ensuring data remains accurate, complete, and unaltered by unauthorized parties (protected via hashing, file permissions, version control, and backups).
* **Availability:** Ensuring systems, networks, and data are reliable and accessible whenever authorized users need them (protected via timely patching, redundancy, backups, and DDoS protection).

---

## 5. Core Security Controls

| Control | Main Job | Simple Analogy |
| :--- | :--- | :--- |
| **Firewall** | Filters incoming and outgoing network traffic based on security rules | Security guard at the compound gate |
| **Antivirus / EDR** | Detects, quarantines, and removes malicious files/programs on a device | Customs X-ray scanner checking bags inside the building |
| **MFA (Multi-Factor Auth)** | Requires 2+ verification factors before granting account access | House key + secret PIN code |
| **Encryption** | Scrambles readable data into unreadable ciphertext without the key | Locking documents inside a steel safe |

---

## 6. Cybersecurity Incident vs. Ordinary IT Problem
* **Ordinary IT Problem:** Accidental hardware/software failure or user mistake without malicious intent (e.g., a failed hard drive or accidental file deletion).
* **Cybersecurity Incident:** Deliberate unauthorized activity or attack that threatens the confidentiality, integrity, or availability of systems/data (e.g., phishing, ransomware, or unauthorized login).

---

## 7. Target Career Path
* **Short-Term Entry Targets:** Tier 1 IT Support / Service Desk $\rightarrow$ Tier 1 SOC Analyst / Junior Security Analyst.
* **Long-Term Growth:** Cloud & Identity Security Engineer.
