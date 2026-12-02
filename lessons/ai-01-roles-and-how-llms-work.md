# AI Lesson 1: AI roles for non-developers, and how language models work

## 1. Where the jobs are (honest picture)

- AI skills are now named across many fresher job descriptions, not only AI jobs. One recruiting platform reports AI/ML proficiency in 60 to 70 percent of fresher postings, but that platform sells recruiting services, so treat the number as indicative.
- Roles whose title is mainly "AI" are still a small share of fresher hiring. One report put it at about 4 percent, up from about 1 percent a year earlier. Check the original before you quote it.
- Hiring in 2026 is selective. Reports describe offers delayed and big IT firms taking in fewer freshers, while demand for AI and data skills stays stronger.

Sources to open and read yourself:
- [Naukri Campus: AI jobs in India](https://www.naukri.com/campus/career-guidance/ai-jobs-in-india)
- [Deloitte India: campus talent trends and AI in hiring](https://deloitte.com/in/en/about/press-room/india-s-campus-talent-landscape-pivots-to-skill-based-hiring-as-86-percent-of-employers-adopt-ai-in-recruitment--deloitte-india.html)
- [Business Today: IT hiring and AI talent demand (June 2026)](https://www.businesstoday.in/technology/story/it-hiring-falls-to-28-month-low-but-demand-for-ai-talent-remains-strong-535469-2026-06-08)

**What this means for you:** do not wait for a perfect "AI job". Add AI skills to the roles you already target. That is the safest and most useful way in.

## 2. AI-related roles and what each one involves

| Role | What it involves | Skills to build |
|---|---|---|
| **Data analyst (with AI tools)** | Analyse data, build dashboards, use AI to speed up cleaning and summaries | Excel, SQL, Power BI or Tableau, basic Python |
| **AI / product analyst, AI product manager** | Decide where AI helps users, define success metrics, test quality | Product sense, metrics, evaluation, communication |
| **AI business analyst / AI consultant** | Find processes where AI saves time or cost, and write the requirements | Structured thinking, business knowledge, AI literacy |
| **AI solutions / implementation specialist** | Set AI tools up for customers, connect them to company data, train users | Communication, APIs at a basic level, cloud basics |
| **AI automation specialist** | Build workflows with no-code or low-code tools that use AI | Process thinking, prompt design, tool knowledge |
| **AI operations / support** | Monitor AI products, review quality, handle issues | Attention to detail, evaluation, writing |
| **MLOps / LLMOps (later in a career)** | Deploy and monitor models in production | Cloud, Docker, CI/CD, Python. Reports differ on whether freshers get it directly; many say it comes after 1 to 2 years |
| **AI / ML engineer** | Build and train models and AI features | Heavy programming and maths. This lesson does not go into it in depth. |

Your advantage: DevOps and cloud skills plus AI understanding plus communication is a rare mix. It leads to AI solutions, implementation and operations roles.

## 3. The vocabulary (learn these definitions exactly)

| Term | Meaning |
|---|---|
| **Artificial intelligence (AI)** | The broad field of making machines do tasks that normally need human intelligence. |
| **Machine learning (ML)** | A part of AI where systems learn patterns from data instead of following hand-written rules. |
| **Deep learning** | ML that uses neural networks with many layers. It powers image, speech and language models. |
| **Generative AI** | Models that create new content: text, images, code, audio. |
| **Large language model (LLM)** | A very large neural network trained on huge amounts of text to predict what text comes next. Chat assistants are built on top of LLMs. |
| **Token** | A small piece of text (a word or part of a word). Models read and write tokens, and usage limits and cost are counted in tokens. As a rough rule, one token is about three-quarters of an English word. |
| **Context window** | The maximum amount of text (in tokens) the model can consider at once, including your question and its answer. It differs by model. |
| **Training vs inference** | Training is when the model learns from data (slow, costly, done by the provider). Inference is when you use it to get answers. |
| **Prompt** | The instructions and context you give the model. |
| **Hallucination** | A confident answer that is wrong or made up. |
| **Embedding** | A list of numbers that represents the meaning of text, so that similar meanings are close together. |
| **RAG (retrieval-augmented generation)** | Find relevant text from your own documents first, put it in the prompt, then let the model answer using that text. |
| **Fine-tuning** | Extra training of a model on your own examples, so it changes how it behaves. |
| **Agent** | An LLM set up to take steps and use tools (search, a database, an API) towards a goal. |
| **Temperature** | A setting for randomness: lower gives more predictable answers, higher gives more varied ones. |

## 4. How an LLM works (no maths)

1. The text is split into **tokens**.
2. The model has learned, from huge amounts of text, which tokens tend to follow which.
3. Given your prompt, it computes the **most likely next token**, adds it, and repeats until the answer is complete.

So an LLM is a very powerful **pattern predictor**. It does not look facts up the way a search engine does. This is why:
- it can be fluent and wrong at the same time (hallucination),
- it does not know recent events unless it is given them,
- better context in the prompt gives better answers.

### Three ways to get a model to do what you want
| Method | What it is | Use when |
|---|---|---|
| **Prompting** | Write clear instructions and examples | Always start here. It is the cheapest and fastest. |
| **RAG** | Give the model your documents at question time | The answer must come from your own, changing data |
| **Fine-tuning** | Train it further on your examples | You need a consistent style or format that prompting cannot give |

### What a good prompt contains
1. **Role:** "You are a support agent for a bank."
2. **Task:** exactly what to do.
3. **Context:** the facts it needs.
4. **Format:** "Answer in 3 bullet points, under 60 words."
5. **Examples:** one or two samples of good output (few-shot).
6. **Limits:** "If the answer is not in the text, say you do not know."

**Weak prompt:** "Summarise this."
**Better prompt:** "You are a project coordinator. Summarise the meeting notes below for a manager in 5 bullet points. List decisions first, then action items with owners. If an owner is not named, write 'owner unclear'."

### RAG in one picture
```
Your documents --> split into chunks --> turn into embeddings --> store (a vector database)
Question --> embedding --> find the closest chunks --> put chunks + question in the prompt --> model answers (with sources)
```
Why teams use it: answers can cite your own documents, it stays up to date without retraining, and it reduces hallucination (it does not remove it).

## 5. Limits and risks

| Risk | What it means | What to do |
|---|---|---|
| **Hallucination** | Wrong answers stated confidently | Provide sources, ask for citations, verify important facts, keep a human reviewer |
| **Outdated knowledge** | The model only knows its training data | Use RAG or tools that fetch current data |
| **Bias** | Outputs can reflect unfair patterns in data | Test with varied examples, review outputs |
| **Privacy** | Prompts may contain sensitive data | Never paste confidential or personal data into tools your organisation has not approved |
| **Over-trust** | People accept answers without checking | Human-in-the-loop for decisions that matter |
| **Cost and speed** | Longer prompts and bigger models cost more and take longer | Measure tokens and latency |

### How do you know an AI feature is good? (evaluation)
1. Make a **test set**: 20 to 50 real questions with the correct answers.
2. Run the system on them and record the results.
3. Check **correctness** (is it right?), **groundedness** (is the answer supported by the sources?), and **safety** (does it refuse what it should?).
4. Review failures, change the prompt or the data, and run the same test set again.
5. Track the score over time.

This habit, **measure before and after a change**, is what separates a demo from a product.
