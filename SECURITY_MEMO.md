**MEMO**

**To:** CTO, ConnectSphere  
**From:** Nurudeen Hamzah, Independent Cybersecurity Governance Consultant  
**Re:** Security due-diligence review — the three risks to fix first

## PART 1 — THREE PRIORITISED RISKS

### Risk 1: Publicly accessible backup storage (Component 12)

**What:** Component 12 has bucket-level public read enabled

**Why:** Publicly accessible backup storage could potentially lead to unauthorised access to ConnectSphere’s backup data. These backups may contain ConnectSphere users' professional profiles, LinkedIn URLs and event attendance records. In the event of a data breach, user privacy could be compromised, damaging trust in the platform and making it liable under privacy regulations.

**Principle:** Violates Confidentiality (CIA Triad) because sensitive information is accessible to unauthorised parties. It also violates the Principle of Least Privilege because users are granted access beyond what they need.

**Fix:** Disable public bucket access and enforce the principle of least privilege restricting users to resources they need. Server-side encryption should also be enabled should in case the previous fix is bypassed, the data stolen would be meaningless.

### Risk 2: Publicly exposed administrative dashboard (Component 11)

**What:** Component 11 is accessible from the public internet, and the vendor’s default account remains enabled. This creates an opportunity for attackers to target administrative access.

**Why:** If an attacker compromises an administrative account, they could manipulate user profiles, delete forum content or disrupt ConnectSphere’s operations. ConnectSphere’s business goal is to provide a reliable and secure professional networking environment. If attackers gain administrative control, they could undermine users' trust in the platform and potentially disrupt its services.

**Principle:** Violates Secure by Default because an unnecessary vendor account remains active in production. Also, if attackers gain administrative privileges, they could alter user information which directly violates Integrity in the CIA triad.

**Fix:** Disable the vendor default account and create named administrator accounts with role-based permissions. Furthermore, dashboard access should be restricted to an approved VPN or private network.

### Risk 3: Stored Cross Site Scripting (Component 10)

**What:** Forum post bodies are stored as raw HTML in component 10 and returned without escaping. This allows malicious JavaScript submitted by users (attackers) to execute in another user’s browser.

**Why:** Attackers could submit or post malicious scripts through forum discussions which could compromise user sessions, perform unauthorised actions or redirect regular users to malicious websites.

**Principle:** Violates Input validation and Output Encoding principles because user-submitted content that cannot be trusted is treated as clean and executable HTML.

**Fix:** All forum submissions should be treated as untrusted input and stored as plain text where possible. In an instance where HTML formatting is required, a trusted sanitisation library should be used with a strict allow list.

## PART 2 – TWO RECOMMENDATIONS FROM MY PATHWAY (SYSTEMS ENGINEERING)

1. Implement service-to-service authentication and authorisation. Component 8 accepts requests from web servers 3–5 without authentication; implement mutual TLS or securely issued service credentials, alongside request-level authorisation, to ensure only trusted services can access the Email Service API.
2. Implement centralised secrets management. Component 1 includes a service API key in the client bundle, making it extractable by users; move privileged credentials to a secure server-side secrets manager, rotate the exposed key and ensure the client communicates through the backend rather than carrying privileged secrets.