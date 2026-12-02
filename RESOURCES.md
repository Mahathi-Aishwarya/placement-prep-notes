# Resource Guide: where to read and practice

**Optional.** I teach every topic fully in chat and in the [lessons](lessons/) folder, so you do not need anything below. Use this list only if you want a second explanation or extra practice.

**If you do use it:** pick **one main resource per topic** and finish it. Hopping between ten courses is the most common reason people stay stuck. Resources are in two levels: **Start here** (foundation and working level) and **Go deeper** (interview edge).

> Sections 1 to 9 were written from my own knowledge, so a link may be dead or a course outdated. Sections 10 to 15 were researched on 2 Dec 2026 with web searches. Many of the pages found were blogs and course vendors, so I say where a claim is weak. Check prices and availability on the official site before you commit time or money. Most things here are free. Paid items are marked **(paid)** and are optional.

---

## Start here: one main resource per track

Status marks: **Seen** = the resource appeared in a web search on 2 Dec 2026 (still open the site before you rely on it). **Known** = from my own knowledge, not re-checked today.

| Track | Start with | Status |
|---|---|---|
| Aptitude | The aptitude lessons here, plus IndiaBix for volume | Known |
| English | The English lessons, BBC 6 Minute English, one editorial a day | Known |
| DSA (Python) | The Python lessons, then HackerRank Python and LeetCode Easy | Known |
| Linux | The Linux lessons, then OverTheWire Bandit | Known |
| SQL | SQLBolt first, then Kaggle Learn (Intro to SQL); Mode later | Seen |
| Excel and dashboards | Chandoo.org free data analyst course | Seen |
| Product | The Product Folks beginner list; SVPG articles; GitLab product handbook | Seen |
| Consulting and case | The business lesson, then practice cases from firm websites | Partly seen (section 12) |
| AI | Anthropic Academy (AI Fluency), Google Intro to Generative AI, later LLM Zoomcamp | Seen |

---

## 1. Aptitude

| | Resource | Notes |
|---|---|---|
| **Start here** | [IndiaBix](https://www.indiabix.com) | Free topic-wise practice. Good for volume |
| | R.S. Aggarwal: *Quantitative Aptitude* and *A Modern Approach to Verbal & Non-Verbal Reasoning* **(paid book)** | The standard first book. Read concepts, then do examples |
| | [PrepInsta](https://prepinsta.com) | Company-wise pages (TCS, Infosys, Wipro, Accenture, Cognizant...) with sample questions and pattern notes |
| | [GeeksforGeeks aptitude section](https://www.geeksforgeeks.org) | Free explanations with shortcuts |
| **Go deeper** | Arun Sharma: quantitative aptitude books **(paid)** | Harder variants. Use only for topics where you stay below 85% |
| | Previous papers from TCS NQT, Infosys, Wipro, Accenture and Cognizant | Search each company's name + "previous year questions". Check the pattern is current |
| **Daily mental maths** | Tables to 20, squares to 30, cubes to 15, fraction-percent table (1/8 = 12.5%, 1/6 = 16.67%...) | 10 minutes a day makes everything faster |

**Method for going deep:** solve each important question **two ways** (normal method and shortcut). If you can't explain why a shortcut works, you don't own it yet.

## 2. English

| | Resource | Notes |
|---|---|---|
| **Listening** | BBC Learning English (6 Minute English), TED talks | Turn off subtitles after week 4 |
| **Reading** | The Hindu or Indian Express editorials | 5 new words a day, each in your own sentence |
| **Grammar** | Raymond Murphy: *English Grammar in Use* **(paid book)** | Do the exercises, not just the explanations |
| **Speaking** | Record, listen, fix; shadow one TED talk speaker for 3 minutes daily | Replace "uh" with a short silent pause |
| **Test practice** | Versant-style sample tests (search "Versant English Test practice") | Needed for some companies |
| **With me** | Weekly mock HR and GD; daily 5-sentence writing | I correct and explain every mistake |

## 3. DSA and Python

| | Resource | Notes |
|---|---|---|
| **Python basics** | [Python for Everybody](https://www.py4e.com) (free course and book) | Good for a true start |
| | [Python tutorial](https://docs.python.org/3/tutorial/) (official docs) | Reference |
| **Practice** | [HackerRank](https://www.hackerrank.com) Python domain; [LeetCode](https://leetcode.com) Easy problems | Start with HackerRank, move to LeetCode in week 3 |
| **Patterns** | [NeetCode roadmap](https://neetcode.io) | Shows which problems teach which pattern |
| **Explanations** | [GeeksforGeeks DSA](https://www.geeksforgeeks.org) | Free |
| **Go deeper** | For each solved problem write: pattern, time complexity, space complexity, one alternative | This is what interviewers actually ask |

## 4. Linux

| | Resource | Notes |
|---|---|---|
| **Start here** | [Linux Journey](https://linuxjourney.com) | Free, clear, step by step |
| | [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) | Free command-line game. Learn by doing, inside your Ubuntu |
| | *The Linux Command Line* by William Shotts ([linuxcommand.org](https://linuxcommand.org)) | Free book. Read parts 1 to 4 |
| **Go deeper** | *How Linux Works* by Brian Ward **(paid book)** | Boot process, processes, filesystems, networking |
| | [Julia Evans' zines and blog](https://jvns.ca) | Very clear explanations of strace, networking, permissions |
| | [Brendan Gregg's Linux performance page](https://www.brendangregg.com) | How to find why a server is slow. Advanced, read later |

## 5. Networking

| | Resource | Notes |
|---|---|---|
| **Start here** | [Cisco Networking Academy: Networking Basics](https://www.netacad.com) | Free course, certificate on completion |
| | Subnetting practice: do 20 problems by hand until it is automatic | A frequent infra interview question |
| **Go deeper** | *Computer Networking: A Top-Down Approach* (Kurose and Ross) **(paid book)** | Standard textbook |
| | [High Performance Browser Networking](https://hpbn.co) (free online book) | TCP, TLS, HTTP in depth |
| | [Wireshark](https://www.wireshark.org) | Capture and read real packets: SYN, SYN-ACK, ACK |

## 6. Git and GitHub

| | Resource |
|---|---|
| **Start here** | [Learn Git Branching](https://learngitbranching.js.org) (interactive) |
| | [Pro Git](https://git-scm.com/book) (free book) |
| **Practice** | [GitHub Skills](https://skills.github.com) (hands-on courses inside GitHub) |

## 7. Cloud (AWS shown; Azure alternative below)

| | Resource | Notes |
|---|---|---|
| **Start here** | [AWS Skill Builder](https://skillbuilder.aws): *Cloud Practitioner Essentials* | Free digital course |
| | AWS Free Tier account | **Set a billing alarm first.** Delete resources after each lab |
| **Practice exams** | Tutorials Dojo practice exams **(paid, cheap)** | Useful before the certificate exam |
| **Go deeper** | AWS Well-Architected Framework (free docs) | The way interviewers think about design |
| | [Cloud Resume Challenge](https://cloudresumechallenge.dev) | A known portfolio project: static site + API + CI/CD on cloud |
| **Azure instead** | [Microsoft Learn](https://learn.microsoft.com) AZ-900 learning path | Free |

Check the current exam name and code on the official AWS certification page before you book.

## 8. Docker, Kubernetes, CI/CD, Terraform, Monitoring

| Topic | Start here | Go deeper |
|---|---|---|
| **Docker** | [Docker Get Started](https://docs.docker.com/get-started/); [Play with Docker](https://labs.play-with-docker.com) | Multi-stage builds, image security, how namespaces and cgroups work |
| **CI/CD** | [GitHub Actions docs](https://docs.github.com/actions); GitHub Skills | Caching, environments with approvals, rollback, blue/green and canary |
| **Terraform** | [HashiCorp Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials) | Remote state, modules, drift. Book: *Terraform: Up & Running* **(paid)** |
| **Kubernetes** | [kubernetes.io tutorials](https://kubernetes.io/docs/tutorials/); [Killercoda](https://killercoda.com) (free interactive labs) | Scheduling, RBAC, troubleshooting. Book: *Kubernetes in Action* **(paid)** |
| **Monitoring** | [Prometheus docs](https://prometheus.io/docs/); Grafana tutorials | Google's SRE book (free online at sre.google/books): SLIs, SLOs, alerting |

## 9. Whole-path guides and interview banks

- [roadmap.sh/devops](https://roadmap.sh/devops): the complete map; tick off what you've done.
- *90 Days of DevOps* (Michael Cade, on GitHub): a daily-structured path to cross-check against ours.
- *DevOps Exercises* (bregman-arie, on GitHub): thousands of interview questions with answers, grouped by topic. Use from week 9.
- YouTube: freeCodeCamp (full courses) and TechWorld with Nana (Docker, Kubernetes, CI/CD explained clearly).
- Reading for interview talk: *The Phoenix Project* (a novel about DevOps) and *The DevOps Handbook*.
