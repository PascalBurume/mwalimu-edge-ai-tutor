# Mwalimu: an offline AI teaching platform for Congolese secondary schools

Mwalimu (Swahili for *teacher*) helps Congolese secondary teachers prepare lessons and helps pupils practise. It is designed to run on one school computer with no internet connection. Answers are grounded in the national textbooks of the Democratic Republic of the Congo, in French.

**Try it:** online trial at [mwalimu-school.vercel.app](https://mwalimu-school.vercel.app). A class code is needed to enter; reviewers can ask for a demo code. The online trial is not the offline version: its tutor runs on Claude Sonnet through the Anthropic API (see [Online and offline versions](#online-and-offline-versions)). The trial runs the current main branch, last deployed on 27 November 2026.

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
- EXETAT past-paper questions to answer, with the official answer keys
- An AI tutor inside each lesson that answers from the course material

Target classes: Humanités 3 and 4 (formerly 5e and 6e), the last two years before the EXETAT, in the Math-Physique, Bio-Chimie and Littéraire streams.

## How the offline version works

| Part | Offline school version |
|---|---|
| Server | One computer per school. Development and benchmarks so far ran on an Apple M5 Pro computer with 48 GB of memory. The pilot school computer has not been chosen yet. |
| Model | `gemma4:e2b`, a small open model served locally with Ollama |
| Grounding | Local retrieval (RAG) over the digitised textbooks: 8,709 indexed passages, `nomic-embed-text` embeddings |
| Network | Local Wi-Fi to pupils' and teachers' phones, tablets and computers |
| Data | The whole school in one SQLite file, backed up on a USB key; records stay in the school |

The offline model is **not fine tuned**. It answers from the textbooks through retrieval: the relevant passages are found locally and placed in the prompt. Fine tuning an open model on the textbooks is future work.

An optional satellite link can sync anonymised data and allow remote monitoring. Teaching never depends on it.

### Capacity

Measured 21 to 24 September 2026 on the 48 GB Apple M5 Pro computer, with `gemma4:e2b`, reasoning off, 8 parallel model slots and simulated pupils asking curriculum questions with 1,500 tokens of lesson text attached. Targets: first word within 5 s and full answer within 40 s for 95% of questions.

| Situation | Result |
|---|---|
| A lesson where each pupil asks about every 1 to 3 minutes | **80 pupils** within target (first word 2 s, full answer 17 s, no errors). At 100 pupils the first word took about 11 s. |
| Everyone asks at the same moment | 20 pupils already miss the target (full answer about 25 to 60 s); 80 at once took about 90 s |

These are synthetic tests of the model server, not of a full classroom. On the pupil side, the tutor is the only part of the app that loads the model; reading lessons and taking quizzes do not.

## Online and offline versions

| | Online trial | Offline school version |
|---|---|---|
| Tutor model | Claude Sonnet (Anthropic API) | `gemma4:e2b` (Ollama, on the school computer) |
| Textbook retrieval | Not yet available online | Yes, local |
| Data | Hosted database; names and ids are masked before any prompt leaves | Stays in the school |
| 3D anatomy atlas | Not included | Included |

During the two-school pilot, pupils using the online version receive Claude Sonnet answers. The code includes a research tool that replays the same pupil questions to the other model and lets a rater score the two answers blind, without knowing which model wrote which. No comparison with Sonnet has been run yet. Sonnet outputs are not used to train any model.

## Curriculum corpus

Ten national textbooks digitised into structured lessons:

- *Maîtriser les Maths 5* (scientific edition) and *Maîtriser les Maths 5.2*
- *Maîtriser les Maths 6* and *Maîtriser les Maths 6.2*
- *Notions de Chimie 5* and *Notions de Chimie 6*
- *Exercices de Physique 5e et 6e HP: Électricité*
- *Exercices de Géométrie Descriptive* (Dessin scientifique 6)
- *Trigonométrie* (Lespinard and Pernet)
- *Exemplaire Sciences 1: Préparation à l'Examen d'État* (EXETAT)

| Content (database snapshot, October 2026) | Count |
|---|---:|
| Subjects | 10 |
| Modules | 100 |
| Lessons from the textbooks | 792 |
| Quizzes | 463 |
| Questions | 3,022, of which 1,933 are EXETAT past-paper items |
| Textbook exercises reconstructed with worked solutions | 276 |
| Figures redrawn as SVG | about 1,000 |

## Status

- Online trial live
- Two partner schools have confirmed a pilot starting in January 2027
- Selected for Phase II of the Tools Competition 2027 (Strengthening K-12 Teaching track)

## Research

- *Offline by Design: Curriculum-Grounded AI Tutoring as a Human Security Response to Educational Exclusion in the DRC*, oral presentation, JAHSS 2026 Annual Conference, Keio University, November 2026
- A paper evaluating the small offline model on EXETAT questions, submitted to ICIET 2027

## Content, assets and licences

- **Code:** MIT. See [LICENSE](LICENSE).
- **Textbook content:** the lessons, exercises and EXETAT items are derived from the textbooks listed above, which remain the property of their authors and publishers. They are not covered by the MIT licence.
- **3D anatomy models:** generated with Tripo AI and post-processed with glTF-Transform. They are illustrative, not anatomically validated, ship only with the offline school version, and are not covered by the MIT licence.
- **Demo data:** the seed script creates a sample school (classes, pupils and teachers) for demonstration only.

## Author

Pascal Burume Buhendwa, M.Sc. Information Systems, Kobe Institute of Computing, Japan. Supervisor: Prof. Mamoru Ito.

[LinkedIn](https://www.linkedin.com/in/pascal-burume-909520218) · [GitHub](https://github.com/PascalBurume)
