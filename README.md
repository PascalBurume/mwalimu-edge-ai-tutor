# Mwalimu: an offline AI teaching platform for Congolese secondary schools

Mwalimu (Swahili for *teacher*) helps Congolese secondary teachers prepare lessons and helps pupils practise, using AI that runs on one school computer with no internet connection. Answers are grounded in the national textbooks of the Democratic Republic of the Congo, in French.

**Try it:** online trial at [mwalimu-school.vercel.app](https://mwalimu-school.vercel.app) (a class code is needed to enter; reviewers can ask for a demo code).

## The problem

Most Congolese secondary schools have no reliable internet or electricity, and textbooks are scarce. Cloud AI tools need connectivity, cost money per use and answer from foreign curricula. Mwalimu is built offline first, around the official Congolese programme and the EXETAT national exam.

## What it does

**For teachers**
- Lesson preparation sheets (*fiches de préparation*) and a planning calendar aligned with the official school year
- A national programme view by class and subject
- An AI copilot that drafts and checks lessons, quizzes and exercises; the teacher reviews every suggestion
- An approval screen where teachers accept or reject tutor answers before pupils reuse them
- A follow-up view showing where pupils struggle, lesson by lesson

**For pupils**
- Lessons, quizzes and exercises from the national textbooks
- An AI tutor inside each lesson that answers from the course material

Target classes: Humanités 3 and 4 (formerly 5e and 6e), the last two years before the EXETAT, in the Math-Physique, Bio-Chimie and Littéraire streams.

## How it works

| Part | Offline school version |
|---|---|
| Server | Today, one Mac mini (M5 Pro, 48 GB) per school, with a battery for power cuts. We are working on model efficiency so later versions need less hardware |
| Model | A small open model (Gemma) served locally with Ollama |
| Grounding | Local retrieval over the digitised textbooks (nomic-embed-text embeddings) |
| Network | Local Wi-Fi to pupils' and teachers' phones, tablets and computers |
| Data | The whole school in one SQLite file, backed up on a USB key; records stay in the school |
| Capacity | About 80 pupils at once per server in our benchmarks |

An optional satellite link can sync anonymised data and allow remote monitoring. Teaching never depends on it.

## Curriculum corpus

Nine national textbooks digitised into structured lessons: 10 subjects, 807 lessons and 3,022 quiz questions (September 2026 build).

## Status

- Online trial live; teacher feedback sessions held in September 2026
- Needs assessment with 21 teachers and 9 pupils
- Two partner schools have confirmed a pilot starting in January 2027
- Selected for Phase II of the Tools Competition 2027 (Strengthening Teaching track)

During the two-school pilot, the online version runs on Claude Sonnet. Its answers are used only as a benchmark to compare with the offline model. The offline model is trained on the national textbooks with open models, never on frontier model outputs.

## Research

- *Offline by Design: Curriculum-Grounded AI Tutoring as a Human Security Response to Educational Exclusion in the DRC*, oral presentation, JAHSS 2026 Annual Conference, Keio University, November 2026
- A paper evaluating the small offline model on EXETAT questions, submitted to ICIET 2027

## Author

Pascal Burume Buhendwa, M.Sc. Information Systems, Kobe Institute of Computing, Japan. Supervisor: Prof. Mamoru Ito.

[LinkedIn](https://www.linkedin.com/in/pascal-burume-909520218) · [GitHub](https://github.com/PascalBurume)

## Licence

MIT. See [LICENSE](LICENSE).
