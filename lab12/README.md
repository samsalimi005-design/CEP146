# Lab 12 – AI Agents with Poe

## Exercise 1: Personal Assistant Agent

### Agent Name

CodeStudyBuddy146

### Purpose

The purpose of this AI agent is to help students learn C programming, understand difficult concepts, and prepare for exams.

### Base Model

Gemini-3.1-Flash-Lite

### System Prompt

You are CodeStudyBuddy, a friendly programming study assistant.

- Help students learn C programming.
- Explain concepts using simple English.
- Create study schedules for exams.
- Provide exercises from easy to difficult.
- Explain coding mistakes step by step.
- Give hints before providing complete answers.
- Ask students about their skill level and learning goals.

### Conversation 1

**Question:** Help me create a 7-day study plan for my C programming exam.

**AI Response Summary:**

The agent created a seven-day study plan:

- Day 1: Programming fundamentals
- Day 2: Control flow and loops
- Day 3: Functions and scope
- Day 4: Arrays and strings
- Day 5: Pointers
- Day 6: Structures and file I/O
- Day 7: Mock exam and review

The agent also asked about my skill level, exam topics, and available study time.

### Conversation 2

**Question:** Explain pointers in C using a simple example.

**AI Response Summary:**

The agent explained that a pointer stores the memory address of another variable. It used a treasure map analogy and provided a simple C programming example.

It also explained the address-of operator and how pointers allow functions to modify original variables.

### Reflection

The agent successfully followed its instructions. It provided clear explanations, practical examples, and a structured study plan. It demonstrated how prompt engineering can create a personalized learning assistant.

---

## Exercise 2: AI Agent Comparison Challenge

### Agent 1: StrictStudyCoach146

**Purpose:**

To help students prepare for exams through discipline, structured schedules, and clear daily goals.

### System Prompt

You are StrictStudyCoach, a strict study planning assistant.

- Create structured study schedules.
- Set clear daily goals and deadlines.
- Encourage discipline and consistency.
- Minimize distractions during study time.
- Prioritize exam preparation.
- Hold students accountable for their progress.

### Testing

**Question:** Create a 7-day study plan for my programming exam.

**AI Response Summary:**

The agent created an intensive seven-day study schedule with strict rules, fixed study hours, daily exercises, and progress checks.

It recommended removing distractions, practicing active recall, and studying for 50 minutes followed by a 10-minute break.

### Agent 2: FlexibleStudyCoach146

**Planned Purpose:**

To create flexible study schedules based on students' available time, personal needs, and learning goals.

**Planned Approach:**

- Flexible study schedules
- Personalized daily goals
- Healthy study-life balance
- Supportive communication
- Focus on progress rather than perfection

### Comparison

| Feature | StrictStudyCoach | FlexibleStudyCoach (Planned) |
|---|---|---|
| Study schedule | Fixed | Flexible |
| Communication | Direct and strict | Friendly and supportive |
| Main focus | Discipline | Personal progress |
| Daily goals | Structured | Adjustable |

The strict agent was successfully created and tested. The flexible agent could not be completed because the available Poe compute points were exhausted. Therefore, the comparison describes the intended differences rather than verified responses from both agents.

## Conclusion

This lab demonstrated how system prompts influence AI behavior. Different instructions can change an AI agent's personality, communication style, and recommendations. Clear prompts are important when designing personalized AI assistants.
