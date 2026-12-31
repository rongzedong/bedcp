# 🛡️ BEDCP: Bank-Enterprise Direct Connection Security Playbook
### Practical Anti-Fraud Guide & Internal Control Standards for Bank-Enterprise Direct Connection (BEDC)

> 🌐 **Language**: [简体中文](./README.md) | **English**

This project is initiated and open-sourced by **[Liaoning Tangshi Technology Co., Ltd.](https://www.tenus.cn/)**, aiming to provide enterprises with a battle-tested security defense playbook and treasury internal control standards for Bank-Enterprise Direct Connection (BEDC / Host-to-Host) systems.

**BEDCP** ([*Bank-Enterprise Direct Connection Playbook*](./bedc-playbook.md)) is an **[Open-Source Bank-Enterprise Direct Connection Security Playbook](./bedc-playbook.md)** designed for corporate finance leaders, IT operations, and security architects.

In response to the rising wave of fund theft incidents—where attackers leverage AI-powered automated scanning and intranet lateral movement to tamper with enterprise ERP payment instructions—having a reliable defense guide is critical. Without relying on expensive hardware appliances or forcing an overhaul of legacy banking protocols, this playbook provides a complete, actionable framework combining **"Immediate Physical Fund Segregation + Frontend Zero-Trust Architecture + Account-Level Transaction History Risk Tiering."** It is easy to deploy, highly secure, and delivers immediate risk mitigation, creating a solid buffer for further security upgrades while effectively protecting enterprises from catastrophic financial losses.

---

## 🎯 Core Principles

1. **Physical Fund Segregation & Blast Radius Containment**: Strictly separate the "Corporate Master Account" from the "BEDC Disbursement Sub-Account." Enforce on-demand funding allocation and daily end-of-day sweeping to ensure the direct-connection account stays "empty overnight" even under extreme intrusion scenarios.
2. **On-Premises Physical Server Isolation**: Strictly prohibit deploying BEDC front-end servers and core signing environments on public cloud servers. Enforce on-premises physical server deployment with no public IP addresses, and completely remove all persistent third-party remote control software.
3. **Frontend Zero-Trust & Out-of-Band Approval**: Assume finance PCs (which require internet access for tax filing and invoicing) can be compromised at any time and restrict them strictly to drafting payment requests. Require explicit confirmation via a physically isolated mobile device receiving clear-text push cards, enforcing a **Fail-Safe ("Auto-Void on Timeout")** policy.
4. **Account-Level Risk Tiering**: For high-frequency enterprise operations, lock risk evaluation to exact bank account credentials (Account Name + Account Number + Bank Branch) and historical transaction frequency—applying automated risk-tiered controls for high-trust accounts while intercepting anomalies.

---

## 📂 Playbook Modules

* **[Open-Source BEDC Security Playbook (Full Guide)](./bedc-playbook.md)**

* **[01. Treasury Fund Segregation & Daily Sweeping SOP](./01-sop-policy-treasury-fund-segregation-sop.md)**
  * *Immediate Zero-Code Solution*: A concise, half-page *Corporate Account Tiered Management & Daily Sweeping Policy (Trial)* ready for immediate rollout today.
* **[02. Bank-Side Risk Control Configuration Template](./02-bank-configuration-bank-risk-control-request.md)**
  * *Zero-Development External Leverage*: Ready-to-submit *Application for Risk Time-Locks, Daily Limits, and Corporate Mobile Banking Second-Factor Review* for your bank relationship manager.
* **[03. Server Risk Engine & Development Specification](./03-architecture-spec-server-risk-engine-spec.md)**
  * *High-Throughput Enterprise Architecture*: Technical specification for IT teams or ERP vendors covering *Three-Tier Account History Routing, Account-Change Trust Reset, and SHA-256 Batch Locking*.
* **[04. Pre-Launch Red/Blue Drill & Security Acceptance Checklist](./04-checklists-uat-and-security-checklist.md)**
  * *Battle-Tested Verification*: Includes anti-tampering tests, account-change reset tests, timeout auto-void tests, and intranet port micro-segmentation checklists.

---

## 🚀 Three-Phase Progressive Roadmap

* **Phase 1 (1–2 Days · Immediate Implementation)**: Deploy **[01. Treasury Fund Segregation & Daily Sweeping SOP](./01-sop-policy-treasury-fund-segregation-sop.md)** with minimal cost and maximum stability. Implement physical master/sub-account segregation, daily sweeping, removal of third-party remote tools (e.g., Sunlogin/ToDesk) on servers, and bank-side time-locks and daily limits.
* **Phase 2 (3–5 Days · Mobile Out-of-Band Approval)**: Enable "PC ERP Drafting + Mobile Confirmation" to introduce true two-factor authentication. Physically separating drafting and approval across distinct devices effectively prevents losses even if a PC or mobile device is compromised.
* **Phase 3 (1–2 Weeks · Automated Risk Control)**: Roll out server-side "Account Transaction History Recognition" and "Hash Verification" to balance high-volume daily throughput (thousands of payments) with uncompromising security—ensuring safety without sacrificing operational efficiency.

---

## 🤝 Contributing

Corporate treasury security is an ongoing battle, and no single organization's experience can cover every banking interface or operational scenario. **We warmly welcome finance leaders, enterprise IT administrators, cybersecurity professionals, and ERP implementation specialists to contribute and improve this playbook!**

You can share your practical experience by submitting an **Issue** or **Pull Request (PR)**:
* **Bank-Specific Risk Control Guides**: Share exact menu paths, form names, and practical tips for enabling "Time-Locks," "Whitelist Auto-Approval," and "Mobile Banking Second-Factor Review" across major commercial banks.
* **Mainstream ERP Adaptation Details**: Contribute port isolation rules, database auditing setups, or anti-tampering scripts tailored to different ERP front-end environments.
* **Policy & Control Enhancements**: Add multi-account group sweeping workflows, cross-border settlement controls, or refined treasury handover logs.

👉 **[Contributing Guide](./CONTRIBUTING.md)**

---

## 📜 License

This project is licensed under **[CC BY-NC 4.0](https://creativecommons.org)**:
* **Permitted**: Any enterprise, organization, or individual may **freely use, modify, and deploy** the policies and architectural frameworks in this guide for internal security operations (please retain attribution to the original author, **Liaoning Tangshi Technology Co., Ltd.**, and the **BEDCP** project).
* **Prohibited**: Without prior written authorization from the author, no organization or individual may use the contents of this project for **direct commercial sale, paid training materials, or commercial publication**.

---

## 🏆 Initiator & Core Contributors (Credits & Contributors)
* **Project Initiator & Maintainer**: [Liaoning Tangshi Technology Co., Ltd.](https://www.tenus.cn/) (Core architecture design, three-phase implementation roadmap, and internal control policy templates)
* **Community Contributors**: Thanks to all peers who submit Issues and Pull Requests to improve this playbook (auto-generated by GitHub).
