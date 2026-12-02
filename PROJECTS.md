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
