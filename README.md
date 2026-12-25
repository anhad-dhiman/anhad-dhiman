# Hi, I'm Anhad
 
Backend developer finishing a **Bachelor of Technology in Information Technology** at Kwantlen Polytechnic University in April 2027 (GPA 3.83/4.3, Dean's List for 5 consecutive terms). Based in Surrey, BC.
 
I build and test REST and real-time APIs in **Java (Spring Boot)** and **Node.js (Express)** on **PostgreSQL**, with Docker and GitHub Actions for builds and CI.
 
**Open to full-time backend and DevOps roles from spring 2027.**
 
---
 
## Featured projects
 
### [Resource Navigator](https://github.com/anhad-dhiman/Resource-Navigator)
 
`Node.js` `Express` `PostgreSQL` `React` `Gemini API` | Team lead, team of 2
 
Plain-language search for 99 Metro Vancouver community services. I built the public app, API and database; my teammate owned the admin portal.
 
- Handled 500 concurrent simulated users in k6 load tests of the deployed read API: 40,696 requests, 0 failures, 738 ms p95 latency (225 ms at 250 users)
- Falls back from Gemini to Groq to PostgreSQL full-text search, so search still works when AI fails
- Returns only staff-verified database records, never AI-written listings
- 100+ automated tests on the public app, plus a proxy gate that blocks rate-limit bypass
 
*The hosted backend is offline to avoid hosting costs. The repo has local setup steps.*
 
### [LectureFind](https://github.com/anhad-dhiman/LectureFind)
 
`Java 21` `Spring Boot` `Elasticsearch` `PostgreSQL` `React` `Docker` | Sole developer
 
Search engine that finds the exact lecture page for a query across 460 pages.
 
- Raised nDCG@10 by 27% (0.57 to 0.73) and Precision@5 by 26% (0.56 to 0.71) on a 15-query development set by adding synonyms and tuning BM25
- Raised nDCG@10 on paraphrased queries by 84% (0.31 to 0.57)
- Built an evaluation API that scores each ranking change against 133 graded relevance judgments
 
### [Chatroom](https://github.com/anhad-dhiman/Chatroom)
 
`Java 21` `Spring Boot` `WebSocket (STOMP)` `PostgreSQL` `React` `TypeScript` `Docker` | Individual project
 
Real-time chat with rooms, direct messages, presence and unread counts.
 
- 96 automated tests across JUnit, Vitest and Selenium, including two-browser checks of live delivery
- GitHub Actions runs linting, every test layer and a Docker smoke test on each pull request
- Publishes events only after the database transaction commits, so clients never see rolled-back messages
- Enforces JWT auth and authorization over both HTTP and WebSocket
 
### More projects
 
- **[Build your Setup](https://github.com/anhad-dhiman/Build-your-Setup)** (`Vue 3` `PostgreSQL` `Vercel` `IGDB API`): course project that recommends a full gaming setup from your games, budget and hardware compatibility
- **[Cyber Rogue](https://github.com/anhad-dhiman/Cyber-Rogue)** (`Java` `Processing`): 2D action game with a fixed-step game loop, dynamic camera and state-machine enemy AI
 
---
 
## Experience
 
**Freelance Web Developer**, [Black Cat Security](https://blackcatltd.ca/) | Dec 2025
 
Designed, built and deployed a production React website for a Lower Mainland security company, from client requirements through hosting on Vercel.
 
## Technical skills
 
| Area | Tools |
|---|---|
| **Languages** | Java, Python, JavaScript, TypeScript, SQL; familiar with C and C++ |
| **Backend** | Spring Boot, Spring Security, Node.js, Express, REST APIs, WebSocket, JWT, Flyway |
| **Data and search** | PostgreSQL, MySQL, Elasticsearch, pandas, NumPy |
| **Testing** | JUnit 5, MockMvc, Vitest, React Testing Library, pytest, Selenium, k6 |
| **DevOps and cloud** | Docker, GitHub Actions, Git, Bash, AWS (EC2, S3, IAM, Lambda), Vercel |
| **Frontend** | React, Tailwind CSS |
 
## Certifications
 
- Machine Learning Specialization, DeepLearning.AI and Stanford (2025)
 
---
 
[LinkedIn](https://www.linkedin.com/in/anhad-dhiman-47b79a260) | [anhad.dhiman003@gmail.com](mailto:anhad.dhiman003@gmail.com)
 
<sub>Off the clock, you can find me in the mountains.</sub>
