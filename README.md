<div align="center">

<img src="assets/banner.svg" width="100%" alt="Mayssa Jrad — Cybersecurity & Cloud Engineering"/>

<a href="https://github.com/Mayssa1219">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3000&pause=1200&color=00B4FF&background=00000000&center=true&vCenter=true&width=820&lines=Network+Security+%7C+Kubernetes+%7C+DevSecOps;Seeking+a+6-month+PFE+in+Cybersecurity+%2F+Cloud+Security;Stage+PFE+de+6+mois+%E2%80%94+disponible+%C3%A0+l'international" alt="Typing"/>
</a>

![STATUS](https://img.shields.io/badge/PFE%202026-OPEN%20TO%20OFFERS-00B4FF?style=for-the-badge&labelColor=0A0F1C)
![AWARD](https://img.shields.io/badge/%F0%9F%8F%86%201ST%20PRIZE-CYBER%20%26%20CLOUD%202026-FACC15?style=for-the-badge&labelColor=0A0F1C)
![CCNA](https://img.shields.io/badge/CISCO-CCNA-00B4FF?style=for-the-badge&logo=cisco&logoColor=white&labelColor=0A0F1C)

</div>

<br/>

<img src="assets/sec01.svg" width="100%" alt="01 Subject Profile"/>

<table>
<tr>
<td width="58%" valign="top">

**🇬🇧** 5th-year **Cybersecurity & Cloud Computing** engineering student at **ESPRIT Monastir**, with a Bachelor's in Software Engineering. I design and secure containerized applications and network infrastructures, from **network security** (firewall, VPN, IDS/IPS) to **application security** (TLS, RBAC, JWT), using **Docker, Kubernetes/K3s, GNS3, Nginx and CI/CD**.

**🇫🇷** Étudiante en 5e année Cybersécurité & Cloud Computing à **ESPRIT Monastir**, titulaire d'une licence en Génie Logiciel. Je conçois et sécurise des applications conteneurisées et des infrastructures réseau, de la **sécurité réseau** à la **sécurité applicative**.

</td>
<td width="42%" valign="top">

```yaml
name:      Mayssa Jrad
role:      Future Cybersecurity Engineer
school:    ESPRIT Monastir (2024 - now)
base:      Monastir, Tunisia 🇹🇳
seeking:   6-month PFE · international
languages: Arabic (native)
           Français (fluent)
           English (professional)
```

</td>
</tr>
</table>

<br/>

<img src="assets/sec02.svg" width="100%" alt="02 Mission Objectives"/>

| # | OBJECTIVE | OBJECTIF |
| :-: | :-- | :-- |
| `01` | Secure every layer: network, containers, applications | Sécuriser chaque couche : réseau, conteneurs, applications |
| `02` | Automate build, scan and deployment (DevSecOps) | Automatiser build, scan et déploiement (DevSecOps) |
| `03` | Join a Cybersecurity / Cloud Security / DevSecOps team for my PFE | Intégrer une équipe Cyber / Cloud Security / DevSecOps pour mon PFE |

<br/>

<img src="assets/sec03.svg" width="100%" alt="03 Service Record"/>

| PERIOD | MISSION | HIGHLIGHTS |
| :-- | :-- | :-- |
| **06/2026 – 07/2026** | **Cybersecurity & Cloud Intern** · OPTIMA SOFT | Docker + **K3s** cluster with public/internal network zones · **HTTPS/TLS** via Nginx reverse proxy + UFW · Prometheus, Grafana, Loki/Promtail monitoring · hardening with Fail2ban, Trivy, auditd, Ansible · **GitHub Actions** pipeline: build → scan → deploy |
| **07/2025 – 08/2025** | **Full-Stack Intern** · OPTIMA SOFT | **GreenPathAI**: sustainable tourism platform (Angular, Spring Boot, PostgreSQL) · OTP + JWT authentication · Gemini AI assistant (GreenBot) · UML design, WCAG accessibility |
| **02/2024 – 05/2024** | **Full-Stack Intern** · BFI Group | **BinovBank**: digital banking app (Spring Boot, Angular, PostgreSQL) · role-based access, BCrypt hashing · dashboard, unit tests, Agile/Kanban |

<br/>

<img src="assets/sec04.svg" width="100%" alt="04 Active Operations"/>

<div align="center">
<table>
<tr>
<td><a href="https://github.com/Mayssa1219"><img src="assets/project1.svg" alt="Secure Infra"/></a></td>
<td><a href="https://github.com/Mayssa1219"><img src="assets/project2.svg" alt="Datacenter GNS3"/></a></td>
<td><a href="https://github.com/Mayssa1219"><img src="assets/project3.svg" alt="MedLink"/></a></td>
</tr>
<tr>
<td><a href="https://github.com/Givemeboga/BioScan"><img src="assets/project4.svg" alt="BioScan"/></a></td>
<td><a href="https://github.com/Mayssa1219/GreenPathAI"><img src="assets/project5.svg" alt="GreenPathAI"/></a></td>
<td><a href="https://github.com/Mayssa1219/GreenPathAISpring"><img src="assets/project6.svg" alt="GreenPathAISpring"/></a></td>
</tr>
<tr>
<td><a href="https://github.com/Mayssa1219/partenerspace"><img src="assets/project7.svg" alt="partenerspace"/></a></td>
<td><a href="https://github.com/Mayssa1219/MiraviaSymfony"><img src="assets/project8.svg" alt="MiraviaSymfony"/></a></td>
<td><a href="https://github.com/Mayssa1219/Pillowfy"><img src="assets/project9.svg" alt="Pillowfy"/></a></td>
</tr>
</table>
</div>

<br/>

<img src="assets/sec05.svg" width="100%" alt="05 Secure Architecture"/>

**🛡️ Segmented network (GNS3) → containerized services (K3s)**

```mermaid
%%{init: {'theme':'dark','themeVariables':{'primaryColor':'#0A0F1C','primaryBorderColor':'#00B4FF','primaryTextColor':'#FFFFFF','lineColor':'#00B4FF','clusterBkg':'#0A0F1C','clusterBorder':'#00B4FF'}}}%%
flowchart LR
    NET([🌐 Internet]) --> FW{{🔥 Firewall · IDS/IPS}}
    VPN([🔐 VPN]) --> FW
    subgraph DMZ [DMZ · public zone]
        NGX[Nginx reverse proxy · TLS]
    end
    subgraph INT [Internal zone · K3s]
        BE[Backend API] --> DB[(PostgreSQL)]
    end
    FW --> NGX --> BE
```

**⚙️ DevSecOps pipeline (GitHub Actions)**

```mermaid
%%{init: {'theme':'dark','themeVariables':{'primaryColor':'#0A0F1C','primaryBorderColor':'#00B4FF','primaryTextColor':'#FFFFFF','lineColor':'#00B4FF'}}}%%
flowchart LR
    A[💻 Push] --> B[📦 Build Docker]
    B --> C[🛡️ Trivy scan]
    C --> D[☸️ Deploy K3s]
    D --> E[📊 Prometheus · Grafana · Loki]
```

<br/>

<img src="assets/sec06.svg" width="100%" alt="06 Capability Assessment"/>

<table>
<tr>
<td width="33%" valign="top">

**🛡️ CYBERSECURITY**
- Network security · Firewall · VPN
- IDS/IPS · DMZ
- TLS/HTTPS · RBAC · JWT
- System hardening
- Vulnerability scanning

</td>
<td width="33%" valign="top">

**☁️ CLOUD & DEVSECOPS**
- Docker · Kubernetes/K3s
- Linux · Nginx · GNS3
- GitHub Actions · CI/CD
- Trivy · Ansible
- Prometheus · Grafana · Loki

</td>
<td width="33%" valign="top">

**💻 DEVELOPMENT**
- Python · Java · JavaScript · PHP
- Spring Boot · FastAPI
- Angular · React · Symfony
- PostgreSQL · MySQL · Oracle
- REST · Postman · UML · Agile

</td>
</tr>
</table>

<div align="center">
<img src="https://skillicons.dev/icons?i=py,java,js,php,spring,fastapi,angular,react,symfony,postgres,mysql,docker,kubernetes,linux,nginx,githubactions,ansible,prometheus,grafana,git,postman&theme=dark&perline=11" alt="Stack"/>
</div>

<br/>

<img src="assets/sec07.svg" width="100%" alt="07 Credentials"/>

| 🎓 EDUCATION | |
| :-- | :-- |
| **2024 – now** | Engineering cycle, Cybersecurity & Cloud Computing · ESPRIT Monastir |
| **2021 – 2024** | Bachelor's in Software Engineering & Information Systems · Faculty of Sciences of Monastir |

| 📜 CERTIFICATIONS & AWARDS | |
| :-- | :-- |
| 🏆 **2026** | **1st Prize, Best Cyber & Cloud Project**, Bal des Projets, ESPRIT |
| ✅ **2026** | CCNA · Cisco |
| ✅ **2026** | Cybersecurity Threat Landscape · LinkedIn Learning |
| ✅ **2020** | NDG Linux Essentials · Cisco |

<br/>

<img src="assets/sec08.svg" width="100%" alt="08 Surveillance Log"/>

<div align="center">

<img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Mayssa1219&theme=github_dark" alt="Stats"/>
<img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Mayssa1219&theme=github_dark" alt="Languages"/>

<img src="https://streak-stats.demolab.com?user=Mayssa1219&background=0A0F1C&ring=00B4FF&fire=00B4FF&currStreakLabel=00B4FF&sideLabels=C9D1D9&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=8B949E&border=00B4FF" alt="Streak"/>

</div>

<br/>

<img src="assets/sec09.svg" width="100%" alt="09 Contact Protocol"/>

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LINKEDIN-CONNECT-00B4FF?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0A0F1C)](https://www.linkedin.com/in/mayssa-jrad)
[![Email](https://img.shields.io/badge/EMAIL-TRANSMIT-00B4FF?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0A0F1C)](mailto:Maydssa.Jrad@esprim.tn)
[![GitHub](https://img.shields.io/badge/GITHUB-Mayssa1219-00B4FF?style=for-the-badge&logo=github&logoColor=white&labelColor=0A0F1C)](https://github.com/Mayssa1219)

<br/>

<img src="assets/footer.svg" width="100%" alt="End of file"/>

</div>
