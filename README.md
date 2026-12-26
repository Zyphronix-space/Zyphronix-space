<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/profile/hero-mobile.svg">
  <img src="assets/profile/hero.svg" width="100%" alt="Stephan. Engineering useful software. Exploring intelligent systems. Computing (Information Systems) undergraduate, full-stack development and applied AI. Open to software engineering and IT internships.">
</picture>
</p>

I'm a Computing (Information Systems) undergraduate in Sri Lanka. I build complete applications: the interface, the API behind it, the database, and the model when the problem needs one. My interests are full-stack engineering, backend architecture and applied AI, and I'm looking for a software engineering or IT internship.

**[Portfolio](https://zyphronix-space.github.io/)** &nbsp;&nbsp; **[LinkedIn](https://www.linkedin.com/in/stephan-wasalathathrige/)** &nbsp;&nbsp; **[Email](mailto:stephanwasalathanthrige@gmail.com)** &nbsp;&nbsp; **[Repositories](https://github.com/Zyphronix-space?tab=repositories)**

<br>

## Experience

**IT Intern, Rank Container Terminals.** Hands-on IT work at a container terminal, where I learned a lot about networking.

<br>

## Selected work

<a href="https://researchos-stephan.vercel.app"><img src="assets/projects/researchos.webp" width="100%" alt="ResearchOS report view: a question about power posing, with a source panel showing that two sources disagree"></a>

### ResearchOS

Ask a research question and get back a cited report. A Planner splits the question, several Researchers search and read the web at the same time, a Reviewer looks for gaps and contradictions, and a Writer produces the report. Every step is visible while it runs.

**A decision I'd defend:** the review loop has a hard limit. A reviewer can always ask for more evidence, so the chosen depth caps the extra rounds, and the Writer is told to state what is still uncertain. Reports are private too: asking for someone else's returns 404, not 403, so the API never confirms that it exists.

Python, FastAPI, Gemini API, SQLite, React

**[Source code](https://github.com/Zyphronix-space/ai-research-agent)** &nbsp;&nbsp; **[Live demo](https://researchos-stephan.vercel.app)**

*Screenshot: my current local build. The live demo runs an earlier release and looks different.*

<br>

<a href="https://vinucare-complete.vercel.app"><img src="assets/projects/vinucare.webp" width="100%" alt="VinuCare pet shop page with the four-step appointment booking form in front"></a>

### VinuCare

A pet clinic and shop in one system: appointment booking, online orders, PayHere payments, and separate workspaces for customers, doctors, nurses and admins. I led the team that built it as a university group project.

**A decision I'd defend:** two people can't book the same doctor at the same time. The booking runs in a transaction with a row lock, and a unique index on doctor, date and time is the final guard if the lock is ever bypassed. The assistant works on the same principle: Claude can look up appointments and orders, but only for the signed-in user.

React, Node.js, Express, MySQL, Socket.io, Claude API, PayHere (sandbox)

**[Source code](https://github.com/Zyphronix-space/VinuCare)** &nbsp;&nbsp; **[Live demo](https://vinucare-complete.vercel.app)**

<br>

<a href="https://resume-match-stephan.vercel.app"><img src="assets/projects/resumematch.webp" width="100%" alt="ResumeMatch breakdown for a sample applicant: match score 64 out of 100, five of seven skills found, Docker and Kubernetes missing"></a>

### ResumeMatch

Compares a resume with a job and shows the reasons next to the score. Recruiters post jobs and review ranked applicants; candidates see how they match before they apply.

**A decision I'd defend:** the score and the explanation come from different places on purpose. Sentence embeddings measure overall similarity, while a fixed skills list and plain text rules decide what is matched or missing. Each matched skill comes with the resume text it was found in.

Python, FastAPI, all-MiniLM-L6-v2 embeddings, SQLAlchemy, React

**[Source code](https://github.com/Zyphronix-space/resume-job-matcher)** &nbsp;&nbsp; **[Live demo](https://resume-match-stephan.vercel.app)**

*Screenshot: sample data in a local run.*

<br>

<p>
<a href="https://docmind-kohl-pi.vercel.app"><img src="assets/projects/docmind.webp" width="49%" alt="DocMind chat: answers about an employee handbook, each with a page citation"></a>
<a href="https://cityscope-stephan.vercel.app"><img src="assets/projects/cityscope.webp" width="49%" alt="CityScope showing current weather in Colombo"></a>
</p>

**DocMind** answers questions from your own documents and cites the page. If nothing relevant is close enough in the vector search, it says so instead of guessing. FastAPI, Gemini embeddings, TiDB vector search, React.
[Source code](https://github.com/Zyphronix-space/doc-chat-rag) &nbsp; [Live demo](https://docmind-kohl-pi.vercel.app)

**CityScope** puts weather, air quality, local time and currency for a city on one page. The Ballerina API calls three services concurrently, and still answers if air quality or currency is down. Ballerina, JavaScript, Leaflet.
[Source code](https://github.com/Zyphronix-space/city-snapshot-service) &nbsp; [Live demo](https://cityscope-stephan.vercel.app)

**SpamShield** classifies SMS messages with TF-IDF and Naive Bayes. On the held-out test set it flagged no genuine messages but missed about 22% of spam, and the app reports both numbers. FastAPI, scikit-learn, PostgreSQL, a Ballerina gateway, React.
[Source code](https://github.com/Zyphronix-space/sms-spam-classifier) &nbsp; [Live demo](https://spamshield-green.vercel.app)

**Furniture Management System** is a Java Swing desktop app for stock, orders and invoices, with a separate dashboard for each of five roles. Java, JDBC, MySQL.
[Source code](https://github.com/Zyphronix-space/furniture-management-system)

<br>

## How I build

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/profile/architecture-mobile.svg">
  <img src="assets/profile/architecture.svg" width="100%" alt="ResearchOS pipeline. The Planner splits a question into one to seven sub-questions. Researchers run in parallel and call web search, page fetch, calculator and date tools. Findings merge into an evidence pool. The Reviewer can send gaps back for up to two extra rounds at standard depth. The Writer produces the cited report.">
</picture>
</p>

Each point links to the code behind it.

- **Frontend.** ResumeMatch gives recruiters and candidates separate routes and navigation, and the API enforces the same split. [`App.jsx`](https://github.com/Zyphronix-space/resume-job-matcher/blob/master/frontend/src/App.jsx)
- **Backend.** ResearchOS merges events from concurrent researchers into one ordered stream through an `asyncio.Queue`. One failed researcher doesn't end the run. [`orchestrator.py`](https://github.com/Zyphronix-space/ai-research-agent/blob/master/backend/research/orchestrator.py)
- **Databases.** VinuCare's schema grows through small SQL migrations, including the one that added slot locking. [`migrations/`](https://github.com/Zyphronix-space/VinuCare/tree/master/backend/migrations)
- **Applied AI.** DocMind filters every vector search by user, then drops results beyond a set distance. [`rag.py`](https://github.com/Zyphronix-space/doc-chat-rag/blob/master/backend/rag.py)
- **Integrations.** VinuCare takes the payment amount from its own database, never from the browser, and checks PayHere's signature before marking an order paid. [`payments.js`](https://github.com/Zyphronix-space/VinuCare/blob/master/backend/routes/payments.js)
- **Security.** SpamShield keeps its session in an HttpOnly cookie, hashes passwords with bcrypt and limits login attempts. [`auth_routes.py`](https://github.com/Zyphronix-space/sms-spam-classifier/blob/master/backend/routers/auth_routes.py)
- **Testing.** The backends of [ResearchOS](https://github.com/Zyphronix-space/ai-research-agent/tree/master/backend/tests), [DocMind](https://github.com/Zyphronix-space/doc-chat-rag/tree/master/backend/tests), [ResumeMatch](https://github.com/Zyphronix-space/resume-job-matcher/tree/master/backend/tests) and [SpamShield](https://github.com/Zyphronix-space/sms-spam-classifier/tree/master/backend/tests) have pytest suites. CityScope's API has [Ballerina tests](https://github.com/Zyphronix-space/city-snapshot-service/tree/master/backend/tests).

<br>

## Technology

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/profile/stack-mobile.svg">
  <img src="assets/profile/stack.svg" width="100%" alt="Languages: Python, JavaScript, Java, PHP, Ballerina. Frontend: React, HTML, CSS. Backend: FastAPI, Node.js, Express, Laravel. AI and ML: Gemini API, Claude API, scikit-learn, sentence-transformers. Databases: MySQL, TiDB, PostgreSQL, SQLite. Tools: Git, GitHub, VS Code, IntelliJ IDEA.">
</picture>
</p>

**Used in the projects here:** everything above. Laravel and PHP come from my [event ticketing platform](https://github.com/Zyphronix-space/Event-booking-management-system).

<details>
<summary>Earlier coursework</summary>
<br>

- [Library Management System](https://github.com/Zyphronix-space/library-management-system): borrowing and returns on the desktop, in Python, Tkinter and MySQL
- [FilmVault](https://github.com/Zyphronix-space/Film-vault-): a film and TV showcase with a watchlist, in HTML, CSS and JavaScript
- [Data structures and algorithms](https://github.com/Zyphronix-space/DSA) and an [array-based stack](https://github.com/Zyphronix-space/java-stack-array): Java exercises

</details>

<br>

## Contact

I'm open to software engineering and IT internships. Email is the quickest way to reach me: [stephanwasalathanthrige@gmail.com](mailto:stephanwasalathanthrige@gmail.com). I'm also on [LinkedIn](https://www.linkedin.com/in/stephan-wasalathathrige/).
