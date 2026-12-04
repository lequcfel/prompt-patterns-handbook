# Learning & Research Prompt Patterns

Practical before-and-after prompt patterns for understanding new subjects, studying effectively, and comparing options objectively.

---

## 1. Layered Explanation of a Complex Topic

### Before (Weak Prompt)
> Explain how neural networks work.

**Why it struggles:** You often get a dense textbook overview that's either too technical or too shallow.

### After (Strong Prompt)
> Explain how neural networks work in three short layers:
> 1. **Everyday analogy** (2-3 sentences, zero math)
> 2. **How it works in practice** (1 short paragraph using plain language)
> 3. **One common misconception** beginners have about them
>
> **Constraint:** Keep the entire response under 250 words.

### Reusable Template
```text
Explain [topic] in three short layers:
1. Everyday analogy (2-3 sentences, no jargon)
2. How it works in practice (1 short paragraph)
3. One common misconception beginners have
Keep the total response under [word count] words.
```

---

## 2. Realistic Beginner Study Plan

### Before (Weak Prompt)
> Make me a study plan to learn Python.

**Why it struggles:** Without your schedule, goal, or current level, the plan is usually unrealistic and hard to stick to.

### After (Strong Prompt)
> Build a 4-week beginner study plan for learning the basics of spreadsheets (formulas, sorting, and simple charts).
>
> **Context:** I am starting from zero and can study 30 minutes a day, 4 days a week.
> **Format:** Week-by-week table with: Topic, Hands-on Practice Task, and How to Know I've Learned It.
> **Constraint:** Focus on practical exercises rather than passive reading.

### Reusable Template
```text
Build a [duration] study plan to learn [topic/skill].
Context: My current level is [level], my goal is [goal], and I have [hours/minutes] per week.
Format: Week-by-week table with Topic, Practical Exercise, and Checkpoint.
Constraint: Prioritize hands-on practice over theory.
```

---

## 3. Honest Side-by-Side Comparison

### Before (Weak Prompt)
> Which is better, Notion or Obsidian?

**Why it struggles:** "Better" depends on how you work—without criteria, the AI gives a generic pros-and-cons list.

### After (Strong Prompt)
> Compare Notion and Obsidian for a student who wants to organize class notes offline and keep things simple.
>
> **Format:** A comparison table covering: Offline access, Learning curve, Free tier limits, and Best fit.
> **Then:** Give a 2-sentence recommendation explaining when to pick each one.
> **Constraint:** Stay neutral and avoid marketing buzzwords.

### Reusable Template
```text
Compare [Option A] and [Option B] for [specific user/use case].
Format: A comparison table covering [criteria 1, criteria 2, criteria 3, criteria 4].
Then add a 2-sentence summary of when to choose each option.
Constraint: Stay objective and note key limitations of both.
```

---

## 4. Stress-Testing Your Own Idea (Assumption Check)

### Before (Weak Prompt)
> Is my idea good? [paste idea]

**Why it struggles:** AI tools tend to be overly polite and agreeable unless you explicitly ask for constructive critique.

### After (Strong Prompt)
> I'm considering starting a weekly newsletter summarizing free AI tools for teachers.
>
> **Task:** Play the role of a thoughtful skeptic. List the 4 biggest risks or hidden assumptions in this idea, and suggest one low-effort way to test each assumption before investing a lot of time.
> **Tone:** Honest, practical, and constructive.

### Reusable Template
```text
Here is my plan/idea: [brief description].
Act as a thoughtful skeptic. List the [number] biggest risks or hidden assumptions in this plan, and suggest one practical way to test or reduce each risk.
Keep the tone honest and constructive.
```
