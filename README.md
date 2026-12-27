<p align="center">
  <img src="assets/shadex-command-center.svg" alt="ShadeX at a neon-blue cybersecurity command center" width="960">
</p>

<p align="center">
  <img src="assets/demo-identity-3d.svg" width="960" alt="ShadeX · Chetan Biranje · Cybersecurity & AI Security Researcher">
</p>

## `01` · Connect

[![Portfolio](https://img.shields.io/badge/Portfolio-080F1D?style=for-the-badge&logo=firefox&logoColor=39D9FF)](https://chetanbiranje.tech/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-080F1D?style=for-the-badge&logo=linkedin&logoColor=39D9FF)](https://www.linkedin.com/in/chetanbiranje) [![Medium](https://img.shields.io/badge/Medium-080F1D?style=for-the-badge&logo=medium&logoColor=39D9FF)](https://chetanbiranje.medium.com/) [![HackerOne](https://img.shields.io/badge/HackerOne-080F1D?style=for-the-badge&logo=hackerone&logoColor=39D9FF)](https://hackerone.com/chetanbiranje) [![X](https://img.shields.io/badge/X-080F1D?style=for-the-badge&logo=x&logoColor=39D9FF)](https://x.com/Chetan_Biranje) [![Sponsor](https://img.shields.io/badge/Sponsor-080F1D?style=for-the-badge&logo=githubsponsors&logoColor=39D9FF)](https://github.com/sponsors/Chetan-Biranje)

## `02` · About Me

<img align="right" width="145" src="assets/demo-arch-3d.svg" alt="3D-style Arch Linux logo">

- **Cybersecurity & AI Security Researcher** (ShadeX) based in Pune, India.
- Focus: **Web & API Security**, **AI Security**, **Application Security (AppSec)**, **DevSecOps**, and **reproducible vulnerability research**.
- Building open-source security tooling and evidence-first research workflows with **Python** and **C11** on **Arch Linux**.
- Writing practical defensive engineering notes on [Medium](https://chetanbiranje.medium.com/).

## `03` · Flagship Projects

| Repository | Focus | Stack |
| --- | --- | --- |
| [**Raksha**](https://github.com/Chetan-Biranje/Raksha) | Open-source AI security & local runtime research: context-aware authorization, multilingual (EN/MR/HI/Hinglish) prompt-injection benchmarks, Indic tokenization & C11 baseline. | `Python` · `C11` |
| [**Rakshika**](https://github.com/Chetan-Biranje/Rakshika) | Evidence-first, tenant-isolated open-source AI research platform (arXiv feed, local RAG, Raksha AI, LaTeX/Overleaf exports, installable PWA). Live: [rakshika.chetanbiranje.dev](https://rakshika.chetanbiranje.dev) | `Python` · `RAG` · `PWA` |
| [**ShadeGuard**](https://github.com/Chetan-Biranje/ShadeGuard) | Open-source defensive application security tooling by ShadeX. | `Python` |
| [**SHADEX-Research-Portfolio**](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio) | Structured index of cybersecurity research repositories, roadmap, and publication gates. | `Python` |

> [!NOTE]
> **Research status honesty:** Unlinked preliminary notes (such as an internal AI privacy pilot referencing 14/16 synthetic identifier masking cases) are treated as **pending public evidence** until their test harness, logs, and failure analysis are published.

## `04` · Featured Case Study (Verified)

### Who can change a project in a multi-tenant API?

> **Verification rule:** A denied write must leave the stored project name and archive state unchanged.

**Test environment** · `Python` · `SQLite` · `GitHub Actions`

This controlled demo tests **12 role and action combinations** across two fictional organizations, asserting both the response status and the resulting database state.

| Evidence | What it verifies |
| --- | --- |
| [Research note](research/multi-tenant-api-authorization-review.md) | Permission matrix and server-side review checks |
| [Python demo and tests](research/api-authorization-demo/) | Authorization logic and database state assertions |
| [GitHub Actions run #46970504429](https://github.com/Chetan-Biranje/Chetan-Biranje/actions/runs/46970504429) | Verified passing CI run (`completed` / `success`) |
| [Medium article](https://chetanbiranje.medium.com/what-should-an-api-authorization-test-assert-after-a-denied-request-f96a7b3f95bc) | Why a denied response alone gives an incomplete test |

<details>
<summary>Open the permission matrix</summary>

| Caller | Read | Rename | Archive |
| --- | --- | --- | --- |
| Viewer | Allowed | Denied | Denied |
| Editor | Allowed | Allowed | Denied |
| Admin | Allowed | Allowed | Allowed |
| User outside the organization | Denied | Denied | Denied |

</details>

## `05` · Skills & Tools

![Arch Linux](https://img.shields.io/badge/Arch_Linux-080F1D?style=flat-square&logo=archlinux&logoColor=39D9FF) ![Python](https://img.shields.io/badge/Python-080F1D?style=flat-square&logo=python&logoColor=39D9FF) ![C11](https://img.shields.io/badge/C11-080F1D?style=flat-square&logo=c&logoColor=39D9FF) ![Burp Suite](https://img.shields.io/badge/Burp_Suite-080F1D?style=flat-square&logo=burpsuite&logoColor=39D9FF) ![Docker](https://img.shields.io/badge/Docker-080F1D?style=flat-square&logo=docker&logoColor=39D9FF) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-080F1D?style=flat-square&logo=githubactions&logoColor=39D9FF)

## `06` · Stats & Achievements

<sub>Local snapshot cards and live streak. Full activity: <a href="https://github.com/Chetan-Biranje">GitHub profile</a>.</sub>

<p align="center">
  <img width="48%" src="assets/demo-stats-local.svg" alt="GitHub statistics">
  <img width="48%" src="https://streak-stats.demolab.com?user=Chetan-Biranje&amp;background=080F1D&amp;ring=39D9FF&amp;fire=39D9FF&amp;currStreakLabel=39D9FF&amp;sideLabels=C6D9EB&amp;dates=829AB7&amp;currStreakNum=C6D9EB&amp;sideNums=C6D9EB&amp;border=25445C" alt="Contribution streak">
</p>
<p align="center">
  <img width="48%" src="assets/demo-language-local.svg" alt="Profile repository language snapshot">
  <img width="48%" src="assets/demo-activity-local.svg" alt="Contribution snapshot">
</p>

<p align="center">
  <a href="https://github.com/Chetan-Biranje?achievement=pull-shark&amp;tab=achievements"><img src="https://github.githubassets.com/assets/pull-shark-bronze-a37accb528d1.png" width="56" height="56" alt="Pull Shark ×2"></a>
  <a href="https://github.com/Chetan-Biranje?achievement=pair-extraordinaire&amp;tab=achievements"><img src="https://github.githubassets.com/assets/pair-extraordinaire-default-579438a20e01.png" width="56" height="56" alt="Pair Extraordinaire"></a>
  <a href="https://github.com/Chetan-Biranje?achievement=yolo&amp;tab=achievements"><img src="https://github.githubassets.com/assets/yolo-default-be0bbff04951.png" width="56" height="56" alt="YOLO"></a>
  <a href="https://github.com/Chetan-Biranje?achievement=quickdraw&amp;tab=achievements"><img src="https://github.githubassets.com/assets/quickdraw-default-39c6aec8ff89.png" width="56" height="56" alt="Quickdraw"></a>
</p>

<p align="center"><a href="https://github.com/Chetan-Biranje?tab=achievements">Pull Shark ×2 · Pair Extraordinaire · YOLO · Quickdraw</a></p>

## `07` · Publications & Research Archive

### Selected Writing (Medium)
- [DevSecOps: Building Security into GitHub Actions](https://chetanbiranje.medium.com/devsecops-building-security-into-github-actions-1c264b9b64b5)
- [Secure Python Coding: Input Validation and File Safety](https://chetanbiranje.medium.com/secure-python-coding-input-validation-and-file-safety-dbe5c0b3a76d)
- [OAuth 2.0 Security: PKCE and Redirect URI Protection](https://medium.com/@chetanbiranje/oauth-2-0-security-pkce-and-redirect-uri-protection-1cf1343760ef)
- [JWT Security: Common Mistakes and Defensive Validation](https://medium.com/@chetanbiranje/jwt-security-common-mistakes-and-defensive-validation-d58a193a78d2)
- [What 31 Bug Reports Taught Me About Counting Progress](https://chetanbiranje.medium.com/what-31-bug-reports-taught-me-about-counting-progress-07febb73543b)
- [My first bug bounty report was a duplicate. Here is what I changed.](https://chetanbiranje.medium.com/my-first-bug-bounty-report-was-a-duplicate-here-is-what-i-changed-0ca0e3d234ed)
- [Bug bounty report template](research/bug-bounty-report-template.md)

<details>
<summary><strong>Browse full research methodology, roadmap &amp; topic index</strong></summary>

### Research Methodology
1. Establish scope, authorization, and test boundaries.
2. Map application architecture, trust boundaries, and user roles.
3. Identify security assumptions and formulate falsifiable test cases.
4. Validate findings in controlled environments with synthetic data.
5. Document evidence, impact, root cause, and remediation.
6. Retest fixes and maintain regression tests.

### Technical Research Focus
| Domain | Research topics |
| --- | --- |
| AI Security | Prompt-injection benchmarks, Indic tokenization, context-aware authorization |
| Web & API Security | OWASP Top 10, BOLA, BFLA, IDOR, session management |
| Identity & Access | OAuth 2.0, PKCE, OpenID Connect, JWT validation, RBAC |
| Application Security | Threat modeling, secure code review, business logic |
| DevSecOps | SAST, DAST, dependency scanning, CI/CD permissions |
| Digital Forensics | Evidence handling, log analysis, and incident timelines |

### Research Index ([SHADEX-Research-Portfolio](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio))
- **Reporting & Labs:** [ShadeX-Security-Labs](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/ShadeX-Security-Labs) · [ShadeX-Cybersecurity-Roadmap](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/ShadeX-Cybersecurity-Roadmap) · [ShadeX-Secure-Coding](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/ShadeX-Secure-Coding) · [ShadeX-Bug-Bounty-Tracker](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/ShadeX-Bug-Bounty-Tracker) · [ShadeX-Bug-Report-Templates](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/ShadeX-Bug-Report-Templates) · [ShadeX-Security-Research](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/ShadeX-Security-Research)

| Topic Folder | Scope |
| --- | --- |
| [Bug-Bounty-Research-Notes](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/Bug-Bounty-Research-Notes) | Responsible vulnerability research and reporting |
| [OAuth-OIDC-Security-Research](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/OAuth-OIDC-Security-Research) | OAuth and OIDC testing notes |
| [API-Authorization-Research](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/API-Authorization-Research) | API authorization, BOLA and BFLA |
| [Business-Logic-Security-Research](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/Business-Logic-Security-Research) | Business logic flaws |
| [Web-Application-Security-Research](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/Web-Application-Security-Research) | Web application security |
| [Application-Security-Playbooks](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/Application-Security-Playbooks) | AppSec checklists and playbooks |
| [Secure-Coding-Research](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/Secure-Coding-Research) | Secure coding notes |
| [Threat-Modeling-Research](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/Threat-Modeling-Research) | Threat modeling |
| [DevSecOps-Security-Research](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/DevSecOps-Security-Research) | DevSecOps and supply chain |
| [OWASP-Security-Labs](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/OWASP-Security-Labs) | OWASP-based labs |
| [Security-Recon-Research](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/Security-Recon-Research) | Reconnaissance methods |
| [Linux-Security-Research](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/Linux-Security-Research) | Linux and container hardening |
| [Digital-Forensics-Research](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/Digital-Forensics-Research) | Digital forensics |
| [CVE-Analysis-Notes](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/CVE-Analysis-Notes) | Defensive write-ups of public CVEs |
| [Python-Security-Utilities](https://github.com/Chetan-Biranje/SHADEX-Research-Portfolio/tree/main/research/Python-Security-Utilities) | Small Python security tools |

### Planned Research Roadmap *(not claims of completed work)*
- Publish reproducible harness, failure breakdown, and logs for the AI privacy pilot.
- Extend authorization regression tests across additional roles and tenant boundaries.
- Develop controlled OAuth and session-security labs.
- Expand secure CI/CD, supply-chain security, and defensive CVE analysis research.

### Standards & References
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) · [OWASP API Security](https://owasp.org/www-project-api-security/) · [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) · [MITRE CWE](https://cwe.mitre.org/) · [NIST NVD](https://nvd.nist.gov/)

</details>

## `08` · Responsible Disclosure & AI Assistance

- **Responsible Disclosure:** I follow each program’s disclosure rules and keep unpublished report details private. Case studies use fictional organizations and synthetic data.
- **Documentation Standard:** Public reports separate **verified evidence**, **assumptions**, and **planned work**, and exclude confidential credentials or program data.
- **AI Assistance:** AI tools may assist with drafting or coding; contributors review and verify AI-assisted changes before merging.

<p align="center"><img src="assets/demo-metal-footer.svg" width="960" alt="ShadeX metallic blue footer"></p>
