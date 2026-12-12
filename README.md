## Shivam Raj

Computer Engineering student at Thapar Institute (B.E., graduating May 2028). Most of what I build is backend work: Flask and PostgreSQL APIs, query tuning, background jobs and real-time pipelines. I'm looking for a Summer 2027 SDE internship.

[Portfolio](https://portfolio-final-boss.vercel.app) · [LinkedIn](https://www.linkedin.com/in/shivam-raj-qwertyuiop/) · [Email](mailto:sraj.coe@gmail.com)

### Projects

**[PlaceIQ](https://github.com/svm-codes-fs/PlaceIQ)**: campus placement platform for several colleges on one deployment. Flask, PostgreSQL + pgvector, Celery, Redis, Socket.IO, React, Docker, Claude API.

- Each college's data is kept separate by SQLAlchemy session hooks on every query, with a PostgreSQL trigger as a second check
- Fixed N+1 queries and added pagination, taking the admin applications endpoint from 1,081 ms to 26 ms; composite indexes made the busiest query 38× faster (checked with `EXPLAIN ANALYZE`)
- Load-tested with Locust on 5,000 students and 20,000 applications: 100 concurrent users at 47 req/s, p95 250 ms, no errors
- Job matching with local embeddings in pgvector: 0.95 precision@5 on a labelled synthetic set (0.89 with skills alone). I dropped an HNSW index after it measured 0.26 recall under the per-college filter
- 58 tests at 89% coverage, run on SQLite and PostgreSQL in GitHub Actions

**[Alerta](https://github.com/svm-codes-fs/Alerta)**: driver drowsiness detection, built on an open-source base. Python, OpenCV, TensorFlow/Keras, Flask.

- OpenCV face and eye detection feeds a CNN eye-state classifier; a Flask dashboard streams the video and shows alarms
- The camera loop and alert sending run on separate threads, so a slow network call never stalls detection
- Alarm escalates at 1 s, 2 s and 3 s of closed eyes, with blink tracking, a no-face alert, per-driver calibration and Telegram/Gmail alerts

**[KYC Portal](https://github.com/svm-codes-fs/kyc-portal)** (team project): Spring Boot REST API with an Angular dashboard. I built the KYC search, the update flow and the recent-activity log.

**[LoanLens](https://github.com/svm-codes-fs/LoanLens)**: loan approval prediction with policy checks, a logistic regression model and per-factor explanations, served from Flask. [Live demo](https://loan-lens-black.vercel.app)

**[PresentPlus](https://github.com/svm-codes-fs/svm-codes-fs-PresentPlus)**: Android attendance app (Java, PHP + MySQL backend) for students, teachers, HODs and admins. Diploma capstone; I led the team of three, and it took 2nd place at a district-level hackathon.

### Experience

**Android Application Development Intern**, Code Infosystem Pvt. Ltd. (June to July 2024, on-site)

- Shipped 5+ features in Java (Activities, Intents, XML layouts) to a live client app
- Integrated REST APIs, with network calls on background threads
- Fixed 15+ runtime crashes and opened 10+ pull requests through the team's review process

### Certifications

- Oracle Certified Foundations Associate, Agentic AI (August 2026)
- AWS Academy Graduate, Cloud Foundations (September 2026)

### Skills

Java, Python, C++, SQL, JavaScript, TypeScript · Spring Boot, Flask, PostgreSQL, pgvector, Redis, Celery · React, Angular, Android · Docker, GitHub Actions, pytest, Locust
