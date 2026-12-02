# Projects that help you get hired

Projects are proof of work. The aim is not many projects, it is a few that you can explain from start to finish.

## 1. Principles

- **2 to 4 deep projects beat 10 shallow ones.** One practitioner article on first cloud and DevOps jobs makes the same point: two or three projects that together show the range of skills are enough.
- **One repository per project, with a good README:** the problem, a diagram, how to run it, results, what you would improve next, and a link to a live demo or a short video.
- **Reuse one app where you can.** A single app can be deployed (Project 1), containerised with a pipeline (Project 2), and extended with an AI feature (Project 4). That saves time and tells one clear story.
- **Be ready to explain every choice.** In an interview, "why did you use X?" matters more than the tool list.
- **Measure something.** Response time, accuracy on a test set, cost per month, time saved. A number makes a project credible.

## 2. The project map

| # | Project | Type | Best for roles | Time (about) |
|---|---|---|---|---|
| **P1** | Deploy an app on a cloud VM | Tech | System engineer, cloud support, junior DevOps | 2 weekends |
| **P2** | Containerise it and add CI/CD | Tech | Cloud, DevOps, solutions | 2 weekends |
| **P3** | Business analysis with SQL and a dashboard | Data | Business, data and product analyst, consulting | 2 weekends |
| **P4** | An AI assistant (RAG) with evaluation | AI | AI solutions, AI analyst, AI product, DevOps for AI | 3 weekends |
| **N1** | Two product teardowns | Writing | Product, consulting, BA | 1 weekend |
| **N2** | One case-study deck | Writing | Consulting, BA | 1 weekend |

## 3. P1: Deploy an app on a cloud VM

**Build:** take a small web app (your own, or a simple Flask or Node app) and run it on a Linux server in the cloud.
**Steps:** create a cloud account and set a billing alarm; launch a small Linux VM; connect with SSH; install the runtime; run the app as a service; put Nginx in front; add HTTPS; write a Bash script that redeploys in one command; add basic logging and a health check.
**Deliverables:** a live URL, the deploy script, an architecture diagram, a README.
**Show in interviews:** "What happens when I type your URL?" (DNS, TCP, TLS, Nginx, app), how you fixed one real error from the logs, and what you would add for security (firewall rules, no root login, updates).
**Done means:** someone else can follow your README and get the same result.

## 4. P2: Containerise it and add CI/CD

**Build:** the same app in a Docker image, with an automated pipeline.
**Steps:** write a Dockerfile; run the container locally; add Docker Compose if there is more than one service; create a GitHub Actions workflow that on each push runs tests and lint, builds the image, and pushes it to a registry; then deploys to your VM or a managed service.
**Deliverables:** Dockerfile, workflow file, a green pipeline badge in the README, a short note on how a failed build is handled.
**Show in interviews:** container versus VM, image layers, why the pipeline is ordered the way it is, how you store secrets safely (never in the repo), and how you would roll back a bad release.

## 5. P3: Business analysis with SQL and a dashboard

**Build:** pick a public dataset (for example from Kaggle or India's open government data portal) about something you understand, such as sales, ride demand, student results or app reviews.
**Steps:** write 3 business questions first; clean the data; answer each with SQL; build a dashboard in Excel or Power BI with 4 to 6 charts; write a one-page summary with findings and recommendations.
**Deliverables:** the SQL file, the dashboard (screenshots and the file), and the one-page summary.
**Show in interviews:** the question, the method, one surprising finding, and the decision someone could take from it. Say what the data could not tell you.

## 6. P4: An AI assistant (RAG) with evaluation (the flagship)

**Build:** a question-answering assistant over a set of documents (a college handbook, product manuals, or your own notes) that answers with sources.
**Steps:** split documents into chunks; create embeddings and store them in a vector store; retrieve the best chunks for a question; ask the model to answer only from them and to say "I do not know" otherwise; wrap it in a small API; containerise it (P2); deploy it (P1).
**The part that makes it stand out, evaluation:** write 20 to 30 test questions with correct answers; score correctness and whether each answer is supported by its sources; record the failures; change one thing (chunk size, prompt, number of chunks); re-run and compare.
**Deliverables:** the repository, an evaluation table (before and after), a short "failure analysis", a cost and latency note, a privacy note (what data goes to which service), and a short demo video.
**Show in interviews:** how you reduced hallucination, how you know it is better, and what you would do before putting it in front of real users.

## 7. N1: Two product teardowns

Pick two apps you use. For each, write 2 pages: who the users are; the main job the app does for them; 3 problems you found (with screenshots); one improvement, with why, how you would measure success (one main metric and one guardrail metric), and the risks.

## 8. N2: One case-study deck

Pick a realistic business problem (a retailer's falling margin, a delivery company's rising cost, a bank's low app usage). Build 6 to 8 slides: the question, an issue tree, 2 or 3 numbers that matter (with your assumptions stated), your recommendation, risks, and next steps. Practise presenting it in 5 minutes.

## 9. Stretch goals (only after the first drives begin)

- Add **Terraform** to P1 (the same server, described as code).
- Run P2 on **Kubernetes** with Minikube.
- Add **monitoring** (metrics and alerts) to P1 or P4.
- **MLOps basics:** version your model, data and experiments.
- A cloud **certificate** (for example Cloud Practitioner or an AI Practitioner exam). It is optional and is no substitute for projects. Check the current fee on the provider's page.

## 10. How to present the projects

- Pin the 3 or 4 best repositories on your GitHub profile.
- Put one line per project on your resume: what you built, which tools, and one number.
- Prepare a 90-second spoken summary for each project (problem, your part, result).
- Keep every repository clean. Remove secrets, large files and half-finished experiments.
