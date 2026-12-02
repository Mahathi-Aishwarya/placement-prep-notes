# Business Lesson 1: What these roles do, how they test you, and structured thinking

This track is for product, consulting, analyst and solutions roles. It teaches you to think in a way interviewers can follow. You do not need to code for it.

## 1. What each role does (plain language)

| Role | What you actually do | What gets tested |
|---|---|---|
| **System engineer / IT support** | Keep systems running, fix incidents, deploy and monitor | Aptitude, basic technical fundamentals, communication |
| **Business analyst (BA)** | Turn a business need into clear requirements; work between business teams and tech teams | Structured thinking, writing, basic SQL/Excel, communication |
| **Data / product analyst** | Pull data, find patterns, answer "why did this metric move?" | SQL, Excel, reasoning with numbers, a clear story from data |
| **Associate product manager (APM)** | Decide what to build next and why; work with design and engineering; track results | Product sense, metrics, guesstimates, prioritisation |
| **Technology / IT consulting analyst** | Help client companies with technology and process change; build slides, models and plans | Aptitude, group discussion, case-style problems, communication |
| **Solutions / pre-sales consultant** | Understand a customer's problem and show how the product fixes it | Communication, technical basics, demos, listening |
| **Implementation / customer success** | Set up the product for a customer and make sure it works for them | Patience, communication, basic technical skill |

Hiring routes differ. Service and consulting companies hire many freshers through campus drives. Product management roles at product companies are usually hired through interviews, often off-campus.

## 2. How these companies usually test you

Candidate-reported accounts (which change by year and city) describe this pattern:

1. **Online assessment:** aptitude (quant, logical, verbal), sometimes technical MCQs or easy coding.
2. **Group discussion** (some companies, mostly consulting and services).
3. **Interview:** technical plus HR, often combined. Some add a short case or a project discussion.
4. **For product roles:** product sense, an analytics or metrics round, guesstimates, and behavioural questions.

> Honest note: these are patterns, not any company's official process. Check the company's careers page for the current round structure.

## 3. Structured thinking: the one skill behind all of it

Interviewers do not need you to be right at once. They need to see **how you think**. A structure makes your thinking visible.

**The 4-step method for any open question**
1. **Clarify:** repeat the question and ask 1 or 2 short questions (who, where, what time period, what goal?).
2. **Structure:** split the problem into parts (see MECE below). Say the parts aloud before you dive in.
3. **Analyse:** go through the most important parts with numbers or reasons.
4. **Conclude:** give your answer first, then the 2 or 3 reasons, then a next step.

### MECE: Mutually Exclusive, Collectively Exhaustive
- **Mutually exclusive:** the parts do not overlap.
- **Collectively exhaustive:** together, the parts cover everything.

Example: "Why did a shop's profit fall?" Profit = Revenue - Cost, so the first split is **revenue** or **cost**. That split is MECE, because every reason falls in exactly one of them.
- Revenue = number of customers x average spend. So: fewer customers? Lower spend per customer?
- Cost = fixed cost + variable cost. So: did rent or salaries rise? Did material costs rise?

Draw it as a tree (an **issue tree**), with the question at the top and the parts below it:

```
Profit fell
 |-- Revenue fell
 |    |-- Fewer customers
 |    |-- Lower spend per customer
 |-- Costs rose
      |-- Fixed costs up
      |-- Variable costs up
```

**A MECE test:** ask "Can one item sit in two boxes?" (then it is not mutually exclusive) and "Is there anything missing?" (then it is not exhaustive).

**Common structures you can reuse**
| Situation | Structure |
|---|---|
| Profit problem | Revenue (price x volume) and costs (fixed, variable) |
| Should we do X? | Market, customers, competition, our ability, risks, cost versus benefit |
| A metric dropped | Check data first, then split by time, region, user type, product, channel; then internal and external causes |
| Choosing between options | Criteria first (cost, speed, risk, impact), then score each option |

## 4. Guesstimates (estimation questions)

A guesstimate asks you to estimate a number you cannot look up, for example "How many cups of tea are sold in a city per day?" The interviewer wants your **method**, not the exact number.

**Four common types** (per candidate-reported prep guides): population-based, usage-based, revenue-based, and event-based.

**The method**
1. **Clarify** the exact thing and area.
2. **Split** the population into groups (age, income, location).
3. **Assume** numbers for each part. Say them aloud and keep them round (10, 20, 25, 50).
4. **Calculate** step by step.
5. **Sanity-check** the answer against common sense, and say so.

**Worked example (the numbers are illustrative assumptions, not real data):**
*How many samosas are sold in a day in a city of 1 million people?*

| Step | Assumption | Result |
|---|---|---|
| Population | 1,000,000 | 1,000,000 |
| People who buy snacks outside on a given day | 30% | 300,000 |
| Of those, the ones who buy samosas | 25% | 75,000 |
| Samosas per buyer | 2 | **150,000** |

Sanity check: that is 0.15 samosas per person per day for the whole city. It sounds plausible for a snack that many people eat only now and then.

A stronger answer also splits by **time of day** or by **type of seller** (street stalls, shops, restaurants) to show structure.

**Common mistakes:** jumping into numbers without a structure, using odd numbers like 37%, forgetting to say assumptions aloud, and no sanity check.

## 5. Product sense: a simple framework

For "How would you improve X?" or "Design a feature for Y", use this order:

1. **User:** who is it for? Pick **one** group (for example, college students).
2. **Problem:** what are they trying to do, and what blocks them? List 2 or 3 pains and choose the biggest.
3. **Solutions:** brainstorm 3 ideas. Pick one and say why (impact versus effort).
4. **Metric:** how would you know it worked? Pick one **main metric** (for example, weekly active users) and one **guardrail metric** (something that must not get worse, like complaints or app crashes).
5. **Risks and next step:** what could go wrong, and how would you test it first?

**Worked example, in brief:** *Late deliveries on a food-delivery app.*
- User: someone ordering dinner after work.
- Problem: they do not know when the food will arrive, so they cannot plan.
- Idea: show a live, honest arrival time with updates, plus an automatic credit when an order is more than 20 minutes late.
- Metric: on-time rate and repeat orders (main); support tickets per 100 orders (guardrail).
- Test: a small pilot in one area before a full launch.

## 6. Questions that repeat in these interviews

> Honest note: patterns reported by candidates, not any company's list.

1. Tell me about yourself (see English Lesson 1).
2. Why this role, and not development?
3. Guesstimate: a count, a market size or a revenue.
4. "How would you improve [a well-known app]?"
5. "A metric fell by 20%. What would you do?"
6. "Which product do you use daily, and what would you change?"
7. A short case: a falling profit, a new market, a cost cut.
8. Behavioural: a time you led, handled conflict, or dealt with an unclear task.
9. Group discussion topics: technology and society, jobs and AI, startups, current affairs.

## 7. Practice (30 minutes a day, write your answers)

**Structure (draw an issue tree for each)**
1. A restaurant's profit fell 20% in a quarter. Why?
2. A bank wants to open 10 new branches. Should it?
3. A learning app's daily active users dropped last week. What do you check?

**Guesstimates (use the 5-step method, say your assumptions)**
4. How many cups of tea are sold in a city of 2 million people in a day? (population-based)
5. How many ATMs are there in a city of 1 million people? (usage-based)
6. How many mobile recharges happen in a town of 500,000 in a month? (usage-based)
7. What is the monthly revenue of a coaching centre with 400 students? (revenue-based)
8. How many people will attend a college fest over 3 days? (event-based)

**Product**
9. Improve a video-calling app for college students.
10. Pick a feature of an app you use. Define one main metric and one guardrail metric.

**Habit:** pick one app each day. Write 5 lines: who uses it, the main problem it solves, one thing you would improve, and why.

Answers are not given here, because they are your own thinking. After you try them, check each one: did you clarify, structure, say assumptions, and conclude?
