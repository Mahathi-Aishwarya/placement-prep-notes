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

## 10. SQL, Excel and dashboards (seen in search, 2 Dec 2026)

| | Resource | Notes |
|---|---|---|
| **SQL, start here** | [SQLBolt](https://sqlbolt.com) | Browser lessons with exercises, from SELECT to subqueries. Suggested as the best start for complete beginners. |
| | W3Schools SQL, SQL-Practice.com | More exercises with instant feedback. SQL-Practice.com has a dated design and some ads. |
| **SQL, next** | [Kaggle Learn: Intro to SQL](https://www.kaggle.com/learn) | Real datasets, with a certificate at the end. |
| | [Mode SQL tutorial](https://mode.com/sql-tutorial) | Aimed at intermediate learners, includes window functions. |
| | SQLZoo | Many exercises, but the difficulty rises quickly. Not a first site. |
| **SQL, interview practice (later)** | LeetCode, HackerRank, DataLemur | Better once you know joins and subqueries. |
| **Excel** | [Chandoo.org free data analyst course](https://chandoo.org/dac) | Covers SQL basics, Excel functions, pivot tables, Power Pivot with DAX and charts, and ends with an Excel portfolio project. |
| | Microsoft's free Excel learning materials | Formulas, PivotTables, lookups, cleaning, basic dashboards. |
| **Structured path** | [Dataquest: Business Analyst with Power BI](https://www.dataquest.io/path/business-analyst) | 15 courses and 10 projects, self-paced. I could not confirm which parts are free. |

Order suggested by one fresher-focused post: Excel, then SQL, then Power BI. Sources disagree on the order, so do not worry about it. They agree on this: **build 3 to 5 real projects and explain the problem, the analysis, the insight and the recommendation.** Employers value projects more than certificates.

## 11. Product management (seen in search, 2 Dec 2026)

- **Interview shape** (per prep guides): a recruiter screen, one or two product-sense rounds, an analytics or execution round, and a behavioural round. Guesstimates carry extra weight for freshers and associate roles in India. They fall into four types: population-based, usage-based, revenue-based and event-based.
- **How long to prepare** (per several guides): about 6 to 8 weeks at 1 to 2 hours a day, with 5 to 8 mock sessions and 2 or 3 product teardowns you can discuss in depth.
- **Free reading:** [SVPG](https://www.svpg.com) (product thinking), [GitLab's product handbook](https://handbook.gitlab.com/handbook/product/) (how a real company documents its product work), and [The Product Folks' free beginner list](https://www.theproductfolks.com/product-management-blog/the-ultimate-list-of-free-product-management-resources-for-beginners), which includes a piece on guesstimates.
- **Names mentioned in a newsletter, links not verified:** "Guesstimates in Indian Context" (PDF) and "Case Interview Cracked".
- **A caution on "free":** one 2026 roundup (UXCam) reports that Coursera now lets you preview only the start of a course for free (since Aug 2025), and that Product School ended its free micro-certifications in spring 2026. Verify before you plan around either.
- Many results were paid mentor profiles and vendor blogs. Treat them as advertising, not evidence.

## 12. Consulting and company hiring processes (reported, varies by year)

- **Accenture** (blogs and candidate accounts): aptitude test, group discussion, then a technical and HR interview. Off-campus registration was described as going through an assessment platform (AON Cocubes, per one source).
- **Deloitte** (blogs and candidate accounts): resume shortlisting, an online assessment of about 90 minutes (quant, reasoning, verbal; sometimes technical or coding), then technical and HR interviews. Some reports mention a group discussion. The process is reported to take about 3 to 6 weeks. The Analyst role is typically in the US-India (USI) offices, which hire separately from Deloitte India.
- **EY, KPMG, PwC:** I did not find reliable current details. Check each firm's careers page.
- **Case practice:** consulting firms publish practice cases and test examples on their own websites (known, not re-checked). Use the business lesson for the method.
