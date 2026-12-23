# AI job interview simulator

Open this folder as the project root in Codex. Start a new chat and type **Start an interview.** Answer each question in about 30–60 seconds. Type **End interview** to finish early and receive feedback.

The interview takes about five minutes. It draws on the Karpathy, Anthropic Academy and IBM Technology notes in `knowledge/`. The project instructions are in `AGENTS.md` and the procedure is in `.agents/skills/interview/SKILL.md`.

## Topic rotation

Python 3 selects one section before each question. The 34 sections cover all 24 IBM topics, six Anthropic sections and four Karpathy sections. The two prompts per section are starting points for the interviewer. The local file `.interview-progress.json` records only topic indices and is excluded from Git. Delete it to start a fresh cycle.

Save the complete interview and feedback as a PDF for your records.
