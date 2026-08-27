<img width="1774" height="887" alt="image" src="https://github.com/user-attachments/assets/7d164d5e-a854-4f11-862d-5723cc22e8df" />
<p align="center">

</p>

<h1 align="center">Ángel García</h1>

<p align="center">
  <strong>Software Developer</strong><br>
  Backend · Full Stack · Cloud · Security
</p>

<p align="center">
  <a href="mailto:angelotthx@gmail.com">
    <img src="https://img.shields.io/badge/angelotthx@gmail.com-6E5BFF?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
  <a href="https://www.linkedin.com/in/angel-garcia-dev">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <img src="https://img.shields.io/badge/Bogotá,%20Colombia-1F2233?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Bogotá, Colombia">
</p>

<br>

## About

I build software end to end — from the database and the business logic up to the
interface and the deployment environment. Most of my work has lived in that full
vertical: relational design and stored procedures on one side, APIs and
interfaces on the other.

What I care about is the part that doesn't show up in a demo: whether the system
still makes sense six months later, whether someone else can pick it up without
asking me what it does, and whether the decisions behind it were written down or
just happened.

Right now I'm building an intelligent cyber range as my degree project, which
has pushed me into infrastructure, virtualization and detection engineering —
territory I didn't expect to enjoy as much as I do.

<br>

---

## Featured work

### CyberRange — Intelligent cybersecurity training lab

An instructor describes a training scenario in plain language. The system turns
it into a validated definition, provisions it as real virtual machines, runs an
emulated attack chain against it, and the participant has to interpret what the
SIEM actually managed to detect.

The design decision I'd defend first: every scenario leaves at least one stage
deliberately uncovered by any correlation rule. An exercise where everything gets
detected teaches nothing about the gap between what happens and what a monitoring
stack can see.

- **Two interchangeable execution engines** behind one interface — real virtual
  machines, or a synthetic engine that reproduces the log byte for byte from a seed
- **Ports-and-adapters architecture**: the domain layer has no idea whether it's
  running on real hardware, which is what makes both modes possible from one script
- **Emulated techniques mapped to MITRE ATT&CK**, never real malware, on an
  isolated network with no outbound access
- **A language model that translates intent into a scenario** — from a closed
  catalog, schema-validated, and fully disableable so the system works offline

Degree project, in active development: the interface layer and the synthetic
engine run today with 66 tests; the orchestrator is specified and being built.

`Python` · `FastAPI` · `Pydantic` · `React` · `TypeScript` · `Wazuh` · `Proxmox VE` · `Ansible`

<a href="https://github.com/Angeltthx/Cyberrange"><b>View repository →</b></a>

<br>

### Territorios Vivos AR — Augmented reality in the browser

Point a phone at an illustrated map of Nuquí, Chocó and four 3D icons appear over
it, each anchored to an animal and each with its own synthesized sound. No app to
install, no paid licences, and it has to work on iPhone — which is what ruled
WebXR out and made the tracking engine a decision rather than a default.

Hexagonal architecture, and here it earns its keep: the domain never imports
Three.js or MindAR, so the tracking engine hangs off a single port and can be
replaced the day Safari ships WebXR. No 3D assets and no audio files either —
the geometry and the timbres are generated from a declarative profile, which is
why marker alignment can be verified in a plain browser page, with no camera and
no phone.

`TypeScript` · `Three.js` · `MindAR` · `Web Audio` · `Vite`

<a href="https://github.com/Angeltthx/WebApp-Territorios-vivos-AR"><b>View repository →</b></a>

<br>

### Distriaves — Document package verifier

A salesperson reviews a client onboarding package before submitting it, and the
tool measures what can actually be measured: blank pages, washed-out scans, a
missing signature, empty fields, data that has to match the tax document. Every
finding is drawn as a box over the page itself, where the problem is.

The thresholds aren't guesses — they were calibrated against 34 pages from five
packages that had already been approved. And the README reports the weak part
instead of hiding it: fewer than a third of pages get field-level precision, the
rest get a band. A box in the wrong place destroys trust faster than a correct
one builds it, so the bias is toward saying "not sure".

`Node.js` · `Express` · `SQLite` · `pdf.js` · `JavaScript`

<a href="https://github.com/Angeltthx/WebApp-Automatizacion-Distriaves"><b>View repository →</b></a>

<br>

### Bucaramanga Seismic Nest — 26 years of catalog data

An analysis of one of the most active intermediate-depth earthquake zones in the
world: 1,264 events pulled from the USGS API, loaded incrementally into SQLite
and explored through a dashboard.

Two of the findings are about the data rather than the geology, which is the part
I found worth writing down: the catalog is truncated from below — 90% of events
are magnitude 2.5 or greater, the opposite of what Gutenberg-Richter predicts —
and the drop in events between 2009 and 2013 looks like a catalog artifact, since
the annual count falls to a quarter while mean depth stays flat.

`Python` · `pandas` · `SQLAlchemy` · `SQLite` · `Streamlit`

<a href="https://github.com/Angeltthx/Proyecto-analizador-Nido-Sismico"><b>View repository →</b></a>

<br>---

## Tech stack

**Languages**

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white"/>
</p>

**Backend & APIs**

<p>
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>
  <img src="https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/PL%2FSQL-F80000?style=for-the-badge&logo=oracle&logoColor=white"/>
</p>

**Frontend**

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white"/>
</p>

**Databases**

<p>
  <img src="https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white"/>
</p>

**Infrastructure & Tools**

<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
</p>

<br>

---

## How I work

**Decisions get written down, not just code.** Every architectural choice in my
current project has a short record: the context, the alternatives I discarded and
what each one costs. It makes the reasoning defensible instead of implicit.

**Tests protect promises, not lines.** A test earns its place when it guards
something the system claims to do. Reproducibility is the claim my current project
lives or dies by, so that's the test that runs on every change.

**"I'm not sure" is cheap in week one.** Finding out that a licence expires or a
dependency changed its terms costs almost nothing early and a great deal late.

<br>

---

## Currently

- Building the orchestrator layer of the CyberRange project — provisioning,
  execution lifecycle and SIEM integration
- Going deeper into detection engineering and log analysis
- Open to **internship and entry-level opportunities** in backend development,
  cloud, or security engineering

<br>

---

<h3 align="center">Let's connect</h3>

<p align="center">
  <a href="mailto:angelotthx@gmail.com">angelotthx@gmail.com</a><br>
  <sub>Bogotá, Colombia · open to remote</sub>
</p>

<p align="center">
  <a href="mailto:angelotthx@gmail.com">
    <img src="https://img.shields.io/badge/Email-6E5BFF?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/[verifica-tu-usuario]">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://github.com/Angeltthx">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
</p>
