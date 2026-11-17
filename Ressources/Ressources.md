
## Security Principles
https://cheatsheetseries.owasp.org/cheatsheets/Secure_Product_Design_Cheat_Sheet.html#security-principles
https://dwheeler.com/secure-programs/Secure-Programs-HOWTO/follow-good-principles.html
### Shamir's Secret Sharing (SSS)
How to secure secrets:
- https://en.wikipedia.org/wiki/Shamir%27s_secret_sharing
- https://www.youtube.com/watch?v=O2Wx0B-prSU

Think of **Shamir’s Secret Sharing (SSS)** like a high-security bank vault that requires **3 out of 5 managers** to turn their physical keys at the exact same time to open the door.

In IT and networking, you use it when you have a master password or master encryption key that is **too dangerous for one person to hold**, yet **too important to lose** if one person quits or gets hit by a bus.

#### How the "Magic" Works (No Math, Just Logic)

Normally, if you have a 12-character password (`P@ssw0rd123!`) and you split it by giving 4 characters to 3 different people:
- Person A has `P@ss`
- Person B has `w0rd`
- Person C has `123!`

**That is a bad way to split a secret**, for two reasons:
1. Person A already knows a third of the password (making it way easier to guess the rest).
2. If Person C goes on vacation, nobody can log in.

**Shamir’s Secret Sharing fixes both problems.** You feed your master key into an SSS program, and tell it: _"Make 5 puzzle pieces, and make it so ANY 3 pieces can rebuild the key."_
1. **The pieces look like random gibberish.** If an attacker steals 1 or 2 pieces, those pieces give them **zero clues** about the password—not even its length or first letter. It is mathematically identical to having nothing.
2. **Any combination works.** Pieces `1 + 2 + 3` rebuild the exact password. Pieces `2 + 4 + 5` also rebuild the exact password. It doesn't matter _which_ 3 people show up, as long as 3 show up.

#### How It Actually Looks in Networking & IT

Here is where you run into this in the real world as a network or security engineer:

##### 1. Unlocking a "Sealed" Password/Secrets Vault (e.g., HashiCorp Vault)
Modern networks don't hardcode database passwords or firewall API keys into scripts; they store them in an encrypted vault.
- When the server reboots, the vault locks itself ("seals") so nobody can steal data off the hard drive.
- To unlock it, **3 out of 5 network/security engineers** each paste their personal gibberish string (their "share") into the terminal or web UI.
- Once the 3rd person hits Enter, the algorithm snaps the pieces together in RAM, unlocks the master key, and the network services start flowing again.

##### 2. Emergency "Break-Glass" Firewall / Core Switch Admin Access
Every network has an emergency local `admin` or `root` account for when RADIUS/TACACS+ goes down and nobody can log in via Active Directory.
- If one engineer knows that password, they could go rogue and wipe the core switches.
- Instead, you generate a random 64-character password, split it with SSS into **5 shares (threshold 3)**, and give one share to each senior network admin.
- During a 3:00 AM outage, three engineers hop on a call, combine their shares in an offline tool, get the emergency password, and log into the core router.

##### 3. Protecting Your Company’s Root Certificate (PKI)
If your company runs its own internal Certificate Authority (the server that issues trusted TLS/VPN certificates to every laptop and server), its master private key is the "crown jewels."
- That master key is locked inside a hardware box (an HSM).
- To turn it on or sign a new certificate, **3 security officers** have to walk up and plug in their individual smartcards or USB keys. No single admin can ever issue a fake company certificate on their own.

##### 4. Offline Ransomware Backups
If you encrypt your critical offline backups with a master password, you split that password using SSS:
- Share 1 goes to the IT Director.
- Share 2 goes to the Lead Network Engineer.
- Share 3 goes to the Lead Sysadmin.
- Share 4 goes into a physical safe at a bank.
- Even if ransomware hits the network and compromises one admin's laptop, the attacker still can't decrypt or forge anything—and even if your office burns down along with two admins' laptops, you can still recover your backups using the remaining shares.

#### The One Rule You Always Have to Remember
While the pieces are separate, the secret is completely safe. **The only vulnerable moment is the few seconds when the 3 pieces are combined** on a computer screen or in a server's memory to rebuild the original password. Because of that, IT teams always combine shares on a trusted, clean machine—and immediately change the password or re-split it after a major emergency.

## Backup
#### 3-2-1 Rule for backups
https://www.cisa.gov/sites/default/files/publications/data_backup_options.pdf

### Cyber Kill Chain
https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html

Developed by Lockheed Martin, the **Cyber Kill Chain** is a framework that models the step-by-step lifecycle of a cyberattack. The core idea for defenders is that **stopping the attacker at any single stage breaks the entire chain** and prevents them from achieving their goal.

#### The 7 Stages
1. **Reconnaissance:** Researching, identifying, and selecting targets (e.g., OSINT, port scanning, harvesting emails).
2. **Weaponization:** Coupling an exploit with a payload (e.g., creating a malicious PDF or macro-enabled document).
3. **Delivery:** Transmitting the weapon to the target environment (e.g., phishing emails, malicious links, infected USBs).
4. **Exploitation:** Triggering the vulnerability on the target system to execute the malicious code.
5. **Installation:** Installing malware or a backdoor on the victim system to maintain persistence.
6. **Command & Control (C2):** Establishing a two-way communication channel back to the attacker's server for remote control.
7. **Actions on Objectives:** Executing the final goal (e.g., data exfiltration, ransomware encryption, lateral movement).

### MITRE ~ ATT&CK and D3FEND
https://attack.mitre.org/techniques/T1592/001/
https://d3fend.mitre.org/

