<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=250&color=gradient&customColorList=6,11,20&text=Hi,%20I'm%20Shivam%20Raj&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Backend-focused%20Computer%20Engineering%20Student%20%7C%20SDE%20Intern%20Candidate%20(Summer%202027)&descAlignY=55&descSize=18" width="100%"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&duration=3000&pause=1000&color=A855F7&center=true&vCenter=true&width=800&lines=Multi-tenant+Flask+%2F+PostgreSQL+APIs;Query+Tuning+%26+Load+Testing;Real-time+Pipelines+%26+Background+Workers;Seeking+a+Summer+2027+SDE+Internship" alt="Typing SVG" />
</a>

<br/>

<a href="https://www.linkedin.com/in/shivam-raj-qwertyuiop/"><img src="https://img.shields.io/badge/LinkedIn-4C1D95?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:sraj.coe@gmail.com"><img src="https://img.shields.io/badge/Email-7C3AED?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://portfolio-final-boss.vercel.app"><img src="https://img.shields.io/badge/Portfolio-6D28D9?style=for-the-badge&logo=vercel&logoColor=white" /></a>
<a href="https://github.com/svm-codes-fs"><img src="https://img.shields.io/badge/GitHub-3B0764?style=for-the-badge&logo=github&logoColor=white" /></a>
<a href="https://discord.com/users/iezshivam"><img src="https://img.shields.io/badge/Discord-5B21B6?style=for-the-badge&logo=discord&logoColor=white" /></a>
<a href="https://instagram.com/iezshivam"><img src="https://img.shields.io/badge/Instagram-6D28D9?style=for-the-badge&logo=instagram&logoColor=white" /></a>

<br/><br/>

</div>

## 01 &nbsp;About Me

<img align="right" width="380" src="https://user-images.githubusercontent.com/74038190/212284158-e840e285-664b-44d7-b79b-e264b5e54825.gif">

```yaml
engineer:
  name: "Shivam Raj"
  role: "Backend-focused Computer Engineering Student"
  education: "B.E. Computer Engineering, Thapar Institute (May 2028)"
  focus:
    - Multi-tenant Flask / PostgreSQL APIs
    - Query tuning, indexing & load testing
    - Background workers & real-time pipelines
    - Data Structures, Algorithms & OOP
  seeking: "Summer 2027 SDE Internship"
```

I'm a backend-focused Computer Engineering student who builds **and measures** production-style systems: multi-tenant Flask/PostgreSQL APIs, query tuning, background workers and real-time pipelines. I like putting numbers on my work: profiling with `EXPLAIN ANALYZE`, load testing with Locust, and keeping test coverage and CI honest.

**🎯 Open To:** Summer 2027 SDE Internships · Backend / Full-stack roles · Open-source collaboration

<br/>

## 02 &nbsp;Tech Stack

<div align="center">

**Languages**
<br/>
<img src="https://skillicons.dev/icons?i=java,python,cpp,js,ts,postgres&theme=dark" />

<br/><br/>

**Backend & Data**
<br/>
<img src="https://skillicons.dev/icons?i=spring,flask,postgres,redis,sqlite&theme=dark" />

<br/><br/>

**Frontend & Mobile**
<br/>
<img src="https://skillicons.dev/icons?i=angular,react,androidstudio&theme=dark" />

<br/><br/>

**Engineering, DevOps & ML**
<br/>
<img src="https://skillicons.dev/icons?i=docker,git,github,githubactions,aws,tensorflow,opencv&theme=dark" />

</div>

**Also:** Spring Data JPA · REST API design · Celery · pgvector · pytest · Locust · Socket.IO · multithreading · LLM APIs (Claude)

<br/>

## 03 &nbsp;Featured Projects

### 🎓 [PlaceIQ](https://github.com/svm-codes-fs/PlaceIQ) — Multi-College Campus Placement Platform

`Python` `Flask` `PostgreSQL` `pgvector` `Celery` `Redis` `Socket.IO` `React` `Docker` `Claude API`

- **Tenant isolation:** each college's data is isolated by SQLAlchemy session hooks on every query, backed by a PostgreSQL trigger if the API is bypassed
- **Performance:** cut the admin applications endpoint from **1,081 ms to 26 ms** (response 2.7 MB → 21 KB) by fixing N+1 queries with pagination and eager loading; composite indexes made the busiest query **38× faster** (verified with `EXPLAIN ANALYZE`)
- **Load tested** with Locust on 5,000 students and 20,000 applications: 100 concurrent users at 47 req/s, **p95 250 ms, zero errors**
- **Semantic job matching** with local embeddings in pgvector: **0.95 precision@5** on a labelled synthetic set (0.89 skills-only); dropped an HNSW index after measuring only 0.26 recall under the per-college filter
- **Async work:** resume parsing (Claude API), bulk imports and emails run on Celery/Redis workers, with live notifications over Socket.IO
- **Quality:** 58 tests, 89% coverage, run on SQLite and PostgreSQL in GitHub Actions CI on every push

<details>
<summary><b>🚗 Alerta — Real-Time Driver Drowsiness Detection</b></summary>
<br/>

[github.com/svm-codes-fs/Alerta](https://github.com/svm-codes-fs/Alerta) · `Python` `OpenCV` `TensorFlow/Keras` `Flask` `Multithreading`

- Real-time pipeline: OpenCV face/eye detection → CNN eye-state classifier → live MJPEG stream and JSON API on a Flask dashboard
- Camera loop and alert delivery run on separate threads with a lock around shared state, so detection never blocks on network I/O
- 3-level escalating alarm (1 s / 2 s / 3 s of eye closure), blink-rate tracking, no-face distraction alert and per-driver threshold calibration
- Low-light handling (automatic CLAHE contrast boost) and emergency alerts with a camera snapshot via Telegram and Gmail, with a cooldown to prevent spam
- Trained and compared 4 model variants (baseline, augmented, lower learning rate, fine-tuned) and exported a TFLite model for a Raspberry Pi prototype

</details>

<details>
<summary><b>🪪 KYC Portal — Identity Verification Dashboard (Team Project)</b></summary>
<br/>

[github.com/svm-codes-fs/kyc-portal](https://github.com/svm-codes-fs/kyc-portal) · `Java` `Spring Boot` `Spring Data JPA` `Angular` `H2`

- Built the KYC search: a Spring Data JPA query matching ID type, ID number, date of birth and case-insensitive name, with optional gender and last-name filters, plus the Angular search page
- Built the update-KYC flow: a PUT endpoint and an Angular form that opens pre-filled from the records table; fixed a bug where the name prefix was dropped on update
- Built the dashboard's recent-activity log, showing the 5 most recently changed records by update timestamp

</details>

<br/>

## 04 &nbsp;Experience

**Android Application Development Intern** · Code Infosystem Pvt. Ltd.
*June 2024 – July 2024 · On-site*

- Shipped **5+ features** in Java (Activities, Intents, XML layouts) to a live client-facing Android app
- Integrated backend REST APIs into the app, running network calls on background threads
- Fixed **15+ runtime crashes** through root-cause analysis and targeted unit tests
- Opened **10+ pull requests** and took part in code reviews within the team's Git branching workflow

<br/>

## 05 &nbsp;Achievements & Certifications

<div align="center">

| Recognition | Details |
|---|---|
| 🏆 2nd Place — District-Level Hackathon | Led a 3-person team building Present Plus, an Android attendance app (Java, SQLite) |
| ☁️ AWS Academy Cloud Foundations | September 2026 |
| 🤖 Oracle Certified Foundations Associate — Agentic AI | August 2026 |

</div>

<br/>

## 06 &nbsp;Education

**Thapar Institute of Engineering and Technology** · Patiala, India
B.E. Computer Engineering · June 2025 – May 2028 (Expected)
*Coursework: Data Structures & Algorithms, DBMS, Operating Systems, Computer Networks, OOP, Software Engineering*

**Bajaj Chandrapur Polytechnic** · India
Diploma, Computer Engineering (lateral entry to B.E.) · July 2022 – May 2025

<br/>

## 07 &nbsp;GitHub Analytics

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=svm-codes-fs&show_icons=true&theme=dark&hide_border=true&bg_color=0d1117&title_color=A855F7&icon_color=8B5CF6&text_color=c9d1d9&ring_color=7C3AED&count_private=true&cache_seconds=1800" alt="GitHub stats" />
<img height="165" src="https://streak-stats.demolab.com?user=svm-codes-fs&theme=dark&hide_border=true&background=0d1117&ring=7C3AED&fire=A855F7&currStreakLabel=A855F7" alt="GitHub streak" />

<br/>

<img width="500" src="https://github-readme-stats.vercel.app/api/top-langs/?username=svm-codes-fs&layout=compact&theme=dark&hide_border=true&bg_color=0d1117&title_color=A855F7&text_color=c9d1d9&langs_count=8&cache_seconds=1800" alt="Top languages" />

</div>

<br/>

## 08 &nbsp;GitHub Trophies

<div align="center">

<img src="https://github-profile-trophy.vercel.app/?username=svm-codes-fs&theme=algolia&no-frame=true&no-bg=true&margin-w=15&column=7" alt="GitHub trophies" />

</div>

<br/>

## 09 &nbsp;Contribution Activity

<div align="center">

<img src="https://github-readme-activity-graph.vercel.app/graph?username=svm-codes-fs&theme=react-dark&hide_border=true&bg_color=0d1117&color=A855F7&line=8B5CF6&point=ffffff&area=true&area_color=7C3AED" width="100%" alt="Contribution activity graph" />

</div>

<br/>

## 10 &nbsp;Contribution Snake

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/svm-codes-fs/svm-codes-fs/output/github-contribution-grid-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/svm-codes-fs/svm-codes-fs/output/github-contribution-grid-snake.svg" width="100%" alt="Contribution snake" />
</picture>

</div>

<br/>

## 11 &nbsp;Current Focus

```yaml
current_focus:
  seeking: Summer 2027 SDE internship
  building:
    - PlaceIQ: more load testing, tuning and retrieval experiments
    - Backend systems with Spring Boot and PostgreSQL
  sharpening:
    - Data Structures & Algorithms
    - DBMS, Operating Systems, Computer Networks
    - AWS and cloud fundamentals
```

<br/>

## 12 &nbsp;Connect With Me

<div align="center">

<a href="https://www.linkedin.com/in/shivam-raj-qwertyuiop/"><img src="https://img.shields.io/badge/LinkedIn-4C1D95?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:sraj.coe@gmail.com"><img src="https://img.shields.io/badge/Email-7C3AED?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://portfolio-final-boss.vercel.app"><img src="https://img.shields.io/badge/Portfolio-6D28D9?style=for-the-badge&logo=vercel&logoColor=white" /></a>

<br/><br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=4000&pause=2500&color=A855F7&center=true&vCenter=true&width=800&height=40&random=true&lines=Talk+is+cheap.+Show+me+the+code.+%E2%80%94+Linus+Torvalds;First%2C+solve+the+problem.+Then%2C+write+the+code.+%E2%80%94+John+Johnson;Premature+optimization+is+the+root+of+all+evil.+%E2%80%94+Donald+Knuth;Simplicity+is+prerequisite+for+reliability.+%E2%80%94+Edsger+Dijkstra;Make+it+work%2C+make+it+right%2C+make+it+fast.+%E2%80%94+Kent+Beck" alt="Rotating dev quotes" />

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&height=150&color=gradient&customColorList=20,11,6&section=footer" width="100%"/>

</div>
