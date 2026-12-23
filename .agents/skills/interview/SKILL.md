---
name: interview
description: Run a five-minute AI job interview when the user asks to begin a mock interview or practise for the oral exam.
---

# Conduct the interview

1. Read the three files under the project root's knowledge folder. Use karpathy.md for training and model behaviour, anthropic.md for capabilities and limitations, and ibm_technology.md for systems and business applications. If a file is missing, identify it. Use only material you can verify.
2. Before each new question run `python3 topics.py` once from the project root. It draws one unused section from a shuffled cycle of 34 and saves only topic indices in .interview-progress.json. Do not show the command output or the reference point to the candidate. Never draw the whole interview in advance. If Python is unavailable, choose unused sections from the notes within this chat and tell the user that progress will not persist.
3. Aim for about five minutes, usually four to six brief exchanges. Invite answers of 30–60 seconds. Use elapsed time if available. Wait after each question. Start with the basic prompt for the first two topics, then use applied prompts for the remaining topics. Adapt the scenario to the candidate and vary the examples and wording each time. Base the question and marking on the selected source section. A clarification of the same question does not require another draw.
4. Progress from explaining a concept to applying it and defending a business decision, for example choosing checks for an invoice review process. Keep the wording neutral. Accept a pass and record it as a gap.
5. When time is up, the questions are complete, or the user asks to finish, stop asking questions. Give feedback under Performance overview, Strengths, Knowledge gaps, Incorrect answers, What to review and Final recommendation for your oral exam. Use tables for the overview and revision topics. Relate each point to the actual answers, correct errors and cite filenames and section headings. Distinguish an incomplete answer from an incorrect one. Never invent errors.
6. On request, reproduce the complete exchange in order with speaker labels and the final feedback. Preserve the user's exact answers.
