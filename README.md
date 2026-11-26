# CompTIA Security+ (SY0-701) — Study Notes

> Original learning notes written in plain language.  
> *Complex ko simple. Simple ko powerful.*

<p>
  <img alt="Author Harsh Saini" src="https://img.shields.io/badge/Author-Harsh%20Saini%20(MR%20CYBER)-222222" />
  <img alt="License CC BY-NC 4.0" src="https://img.shields.io/badge/License-CC%20BY--NC%204.0-blue" />
</p>

## About

This repository organizes study notes around the five CompTIA Security+ SY0-701 exam domains. The material is intended as a learning aid and revision companion—not a replacement for the official exam objectives, vendor documentation, or hands-on practice.

Always check [CompTIA's official website](https://www.comptia.org/) for current exam details and objectives before scheduling an exam.

## Table of contents

### Domain 1 — General Security Concepts
[Open PDF notes](CompTIA_SecurityPlus_Notes.pdf)

Topics include the CIA triad, AAA, security controls, Zero Trust, physical security, cryptography fundamentals, and change management.

### Domain 2 — Threats, Vulnerabilities, and Mitigations
[Open PDF notes](CompTIA_SecurityPlus_Notes.pdf)

Topics include threat actors, social engineering, malware, application and network attacks, vulnerabilities, and mitigations.

### Domain 3 — Security Architecture
[Open PDF notes](CompTIA_SecurityPlus_Notes.pdf)

Topics include cloud models, security infrastructure, data protection, resilience, and recovery.

### Domain 4 — Security Operations
[Open PDF notes](CompTIA_SecurityPlus_Notes.pdf)

Topics include hardening, IAM, vulnerability management, monitoring, incident response, forensics fundamentals, and automation.

### Domain 5 — Security Program Management and Oversight
[Open PDF notes](CompTIA_SecurityPlus_Notes.pdf)

Topics include governance documents, risk management, third-party risk, and security awareness.

## Suggested study workflow

1. Review the official exam objectives and map them to the notes.
2. Study one domain at a time and write a short summary in your own words.
3. Use practice questions from legitimate study resources to identify knowledge gaps.
4. Reinforce concepts with safe labs and practical defensive exercises.
5. Revisit topics you find difficult and verify details against current documentation.

## Local study progress tracker

Use the included command-line helper to track each domain and keep a short revision note. Progress is stored locally in your home directory; it is not uploaded.

```bash
python study_tracker.py list
python study_tracker.py set 1 in-progress
python study_tracker.py note 1 "Review CIA triad and control types"
python study_tracker.py set 1 reviewed
```

Run `python study_tracker.py --help` for options. The tracker is a planning aid, not an exam readiness score.

## Quick revision map

| Domain | Core areas to review |
|---|---|
| D1 | CIA, AAA, control categories, cryptography |
| D2 | Threat actors, attack types, vulnerabilities, mitigations |
| D3 | Cloud models, architecture, data protection, resilience |
| D4 | Hardening, IAM, monitoring, incident response |
| D5 | Governance, risk, vendor management, awareness |

This is a navigation aid, not a complete exam blueprint. Use the official objectives as the source of truth.

## Contributing

Found an error or want to improve an explanation? Open an issue or submit a pull request. Please cite reliable references for technical corrections and keep contributions original.

## Author

**Harsh Saini · MR CYBER**

- GitHub: https://github.com/mrcyberharsh
- Website: https://mrcyberharsh.github.io/mrcyber/

## License

These notes are licensed under **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**.

You may share and adapt the material with appropriate attribution, but you may not use it commercially without permission. See the license text for the complete terms.

---

© 2026 Harsh Saini · MR. CYBER PULSE
