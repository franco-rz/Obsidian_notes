---
tags: [fundamentals, frameworks, kill-chain]
---
# Cyber Kill Chain

Up: [[Security Fundamentals]] · Related: [[MITRE ATT&CK and D3FEND]]

https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html

Developed by Lockheed Martin, the **Cyber Kill Chain** is a framework that models the step-by-step lifecycle of a cyberattack. The core idea for defenders is that **stopping the attacker at any single stage breaks the entire chain** and prevents them from achieving their goal.

## The 7 Stages
1. **Reconnaissance:** Researching, identifying, and selecting targets (e.g., OSINT, port scanning, harvesting emails). → see [[Enumeration]]
2. **Weaponization:** Coupling an exploit with a payload (e.g., creating a malicious PDF or macro-enabled document).
3. **Delivery:** Transmitting the weapon to the target environment (e.g., phishing emails, malicious links, infected USBs).
4. **Exploitation:** Triggering the vulnerability on the target system to execute the malicious code.
5. **Installation:** Installing malware or a backdoor on the victim system to maintain persistence.
6. **Command & Control (C2):** Establishing a two-way communication channel back to the attacker's server for remote control.
7. **Actions on Objectives:** Executing the final goal (e.g., data exfiltration, ransomware encryption, lateral movement).
