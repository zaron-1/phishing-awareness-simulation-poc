# 🎣 Controlled Phishing Awareness Simulation & Credential Harvesting POC

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-blue)
![Social Engineering](https://img.shields.io/badge/Category-Social_Engineering-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

> **Disclaimer:** This project documents a controlled, authorized cybersecurity demonstration. It was conducted strictly for educational purposes and security awareness training. All testing was performed within a securely tunneled infrastructure with explicit user consent.

## 📝 Executive Summary
This project is a proof-of-concept (POC) demonstrating the mechanics of credential harvesting and social engineering tactics. Utilizing standard penetration testing and simulation tools (Zphisher, Gophish, and Maskphish), the simulation successfully illustrated how attacker infrastructure operates. The primary objective was to highlight the critical need for human-layer security awareness and robust technical indicators to a panel of evaluators at the RAD 5 Tech Hub.

## 🏗️ Technical Architecture

The simulation utilized a bridged local-to-cloud infrastructure to bypass standard LAN restrictions and simulate a realistic remote deployment.

```text
[Local Zphisher Server] 
       │
       ▼ (Port Forwarding)
[Cloudflared Tunnel] ───► [Universal Cloud URL] ───► [Maskphish URL Modification]
                                                                  │
                                                                  ▼
[Consenting Target] ◄─── [Gophish Campaign Delivery] ◄────────────┘

🛠️ Tools & Technologies Used

Zphisher: Phishing page provisioning and local server hosting.

Cloudflared: Secure tunneling and external exposure.

Maskphish: URL obfuscation and link masking.

Gophish: Phishing campaign orchestration and email delivery.

🔬 Execution Methodology
Phishing Page Provisioning: Deployed a simulated email login template via a local Zphisher web server, configured to log POST requests directly to a local administrator terminal.

Infrastructure Exposure: Configured a Cloudflare tunnel to bridge the local testing environment to a universally accessible cloud URL.

Link Masking: Utilized Maskphish to embed deceptive text keywords into the Cloudflare URL, mimicking a legitimate service provider.

Campaign Orchestration: Built a managed workflow in Gophish to deliver the masked hyperlink to a controlled mailbox, with an automated post-submission redirect to a legitimate landing page (Google) to reduce target suspicion.

📊 Findings & Execution Logs
Delivery: The orchestrated email bypassed immediate endpoint filtering and successfully reached the target mailbox.

Interaction: The consenting participant interacted with the masked link, evaluated the cloned login page, and submitted dummy credentials.

Harvesting: The local terminal successfully intercepted and displayed the plain-text dummy string values in real-time.

🛡️ Defensive Recommendations & Countermeasures
To mitigate the attack paths demonstrated in this POC, organizations should implement the following controls:

Technical Defenses
Domain Watchlists: Deploy DNS filtering to flag or block newly registered domains and common URL-shortening/tunneling services (e.g., Ngrok, Cloudflare tunnels).

Hardware-Based MFA: Transition to FIDO2/WebAuthn hardware security keys, which bind authentication to the legitimate domain and are inherently resistant to reverse-proxy phishing frameworks.

Strict Email Authentication: Enforce SPF, DKIM, and DMARC (p=reject) policies to prevent unauthorized inbound domain spoofing.

Human-Layer Defenses
URL Inspection Training: Educate personnel to identify the root domain rather than trusting display names or embedded keywords.

Reporting Mechanisms: Deploy a one-click Phish Alert Button (PAB) to allow users to easily flag suspicious communications to the SOC.

Author: Jah'swill David
Context: Demonstrated as part of the RAD 5 Tech Hub Cybersecurity Initiative

