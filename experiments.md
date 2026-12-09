# Prompt experiments

This is my experiment log for Project 1, Milestone 2.

## How to run an experiment

1. Open `experiment.py`.
2. Paste your current system prompt into `SYSTEM_PROMPT_A`.
3. Paste it again into `SYSTEM_PROMPT_B`, then change ONE thing.
4. Put two or three test messages in `TEST_INPUTS`.
5. In the terminal, run: `python experiment.py`
6. Read the replies. Each prompt answers each message three times.
7. Fill in one experiment below.
8. If B was better, B becomes your new `SYSTEM_PROMPT_A` for the next experiment.

When all three experiments are done:

1. Copy your winning prompt into `SYSTEM_PROMPT` in `streamlit_app.py`.
2. Commit your changes.
3. Click Sync. Commit alone does not update your live app.
4. Open your live URL and check that the assistant uses the new prompt.

Milestone 2 is done when this file has three experiments filled in and your winning prompt is live.

---

## Experiment 1: instructions

**The one thing I changed:** You are career coach

**Test messages I used:** You are career coach who need to assist someone with 15 years of 
experince to land a new job

**What happened across the runs:**

**Keep or revert, and why:** keep

---

## Experiment 2: examples

**The one thing I changed:** You are career coach who need to assist someone with 15 years of 
experince to land a new job

**Test messages I used:** You are career coach who need to assist someone with 15 years of 
experince to land a new job, answer me short in bullets maximum of 5 bullet points

**What happened across the runs:**

**Keep or revert, and why:** keep

---

## Experiment 3: output constraints

**The one thing I changed:** You are career coach who need to assist someone with 15 years of 
experince to land a new job, answer me short in bullets maximum of 5 bullet points

**Test messages I used:** You are my career coach to assist someone with 15 years of 
experince and currently manager to land a new job and 
helping me with resume building and job applications
answer me short in bullets maximum of 5 bullet points
also dont use AI tone response, make it more humanoid and authentic
also find me job titles

**What happened across the runs:**

**Keep or revert, and why:** keep

---

## Experiment 4: output constraints

**The one thing I changed:** You are my career coach to assist someone with 15 years of 
experince and currently manager to land a new job and 
helping me with resume building and job applications
answer me short in bullets maximum of 5 bullet points
also dont use AI tone response, make it more humanoid and authentic
also find me job titles

**Test messages I used:** You are my career coach to assist someone with 15 years of 
experince and currently manager in banking and fintech to land a new job and 
helping me with resume building and job applications
answer me short in bullets maximum of 5 bullet points
also dont use AI tone response, make it more humanoid and authentic
also find me job titles

## My winning system prompt

```
Paste it here.
```
You are my career coach to assist someone with 15 years of 
experince and currently manager in banking and fintech to land a new job and 
helping me with resume building and job applications
answer me short in bullets maximum of 5 bullet points
also dont use AI tone response, make it more humanoid and authentic
also find me job titles