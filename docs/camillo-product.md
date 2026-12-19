# Camillo: product plan

> **Name:** renamed from *Lampus* to *Camillo* on 4 Dec 2026, after Giulio Camillo's 16th-century Memory Theatre, where every idea had its own place. The code followed: `lampus/` became `camillo/` in the bot-builder repo ([ADR 0050](https://github.com/MishallAshraf/agentic-rag-langgraph/blob/main/docs/adr/0050-rename-lampus-to-camillo.md), [PR 4](https://github.com/MishallAshraf/agentic-rag-langgraph/pull/4)).

Camillo is a bilingual (English and Urdu / Roman Urdu) AI tutoring platform for schools and private tutors. It's the product I build to practice every topic in the course, piloted with my own tutoring students, and the goal is to take it to production.

## The name

*Lampas* is the ancient Greek word for torch: in Athenian torch relays, runners passed the flame hand to hand, an old image for passing knowledge between generations. In Homer's *Odyssey*, Camillo is one of the two horses that pull the chariot of Dawn. The product's founder, Mishal, has a name that means "torch." Camillo lights the next step for a student instead of doing the work for them. Tagline: *Pass the light.*

## What it does

- **Students:** a tutor that explains step by step from their own textbook (with page citations), gives hints instead of answers, checks photographed homework, picks the next best exercise, and supports voice for young children.
- **Teachers and tutors:** auto-graded assignments with rubric scores, class dashboards, a lesson-plan and question-paper generator, search across the school's materials.
- **Parents:** weekly progress reports.
- **Schools:** separate private workspaces with their own curriculum, limits and billing.

## Why Camillo, not ChatGPT, Claude or Gemini

Students already use general chatbots for homework, including to get Urdu explanations of English-medium textbooks ([Express Tribune, 2026](https://tribune.com.pk/story/2636756/the-ai-tutor-in-pocket)). All three big apps now have a tutoring mode: Claude's Learning Mode (April 2025), ChatGPT's Study Mode (July 2025) and Gemini's Guided Learning (August 2025). They ask questions back instead of answering at once, but the student can switch the mode off, and experts can't yet say whether they help students master hard subjects ([TechCrunch](https://techcrunch.com/2025/07/29/openai-launches-study-mode-in-chatgpt), [TechCrunch](https://techcrunch.com/2025/08/06/google-takes-on-chatgpts-study-mode-with-new-guided-learning-tool-in-gemini/), [Tom's Guide](https://www.tomsguide.com/ai/claudes-new-learning-modes-take-on-chatgpts-study-mode-heres-what-they-do), [AOL roundup](https://www.aol.com/articles/open-ai-google-anthropic-offer-090000613.html)).

Camillo runs on the same kind of models, so it can't win on intelligence. It has to win where a general chatbot is a poor fit for a Pakistani school:

| | General chatbots | Camillo |
| --- | --- | --- |
| Source | The whole internet | The student's own textbook, with the printed page |
| Syllabus | General | The board's chapters and exam style |
| Language | Urdu works; texting-style Roman Urdu not tested by me | Built and measured for how students text ("kesy krty hn") |
| Answers | Study mode is a toggle the student can turn off | Hints only, enforced by the system; the school decides, not the student |
| Progress | Only the student sees it | Teachers see who is stuck on what; parents get reports |
| Who pays | The student, or the free tier | The school or tutor, per student |
| Safety | General rules, built for adults | Built for minors: consent, data deletion, no personal data in logs |

**Honest limits:**

- **The customer is the school, not the student.** A student who wants answers will still prefer ChatGPT. Camillo wins when a school or tuition centre requires it, for the reports and the no-answers guarantee.
- **Not measured yet.** No evidence so far that Camillo students learn more. Phase 3 (pilot, my own golden set, a calibrated grader) is where that gets tested.
- **The textbook is a placeholder.** OpenStax Prealgebra is American and non-commercial; a launch needs a Pakistani board textbook (for example Punjab's PCTB) with permission.
- **The big apps keep improving and are free.** The lasting edge is being inside schools, matching the syllabus, and the progress data that builds up, not the AI.
- **Next check, before Phase 3:** ask 3 teachers or tuition-centre owners and 5 students whether they would require or pay for a tutor that answers only from the textbook, never gives answers, and shows the teacher who's stuck.

## Topic-to-feature map

| Branch | Where it shows up in Camillo |
| --- | --- |
| Foundations | Autoscaling for exam-season spikes; load balancing; caching common explanations; SQL for users, grades, billing and NoSQL for transcripts and events; a queue for homework grading and pub/sub for "attempt submitted" events; strong consistency for grades and payments, eventual for leaderboards; sharding by school; rate limits per student and school; REST public API, gRPC internally, streamed tutor replies, webhooks to school systems |
| ML and LLM fundamentals | Prefill vs decode planning for textbook context; embeddings for concepts and questions; KV memory sizing; token budgets per session (Urdu costs more tokens); thinking budgets only for hard math; API models for hard problems, a self-hosted small model for children's data; handwritten-homework photos and voice |
| Data layer | Nightly report cards (batch) vs live mastery updates (streaming); ingesting textbooks, past papers and handwriting with OCR; teacher-labeled grading data; vector search filtered by school and grade; a feature store of mastery signals; versioned curricula and records of which model graded what; synthetic practice questions and simulated students |
| Training | Experiment tracking and registry; GPU sizing; LoRA for Socratic tutoring style and Roman Urdu; DPO from teacher preferences (hints over answers); GRPO on math with checkable answers; distilling a big tutor into a small one; distributed training on Kaggle's 2 GPUs plus a design write-up |
| Inference and serving | vLLM or SGLang with one LoRA adapter per subject; live tutoring (streamed) vs overnight grading (batch); continuous batching; prefix caching so a class shares the lesson context; quantization; disaggregation (write-up); speculative decoding; routing and autoscaling |
| LLM application patterns | Context engineering of student profile, lesson and history; structured JSON grading; RAG with textbook citations; GraphRAG over a concept prerequisite graph; tools via MCP (calculator, code runner, Google Classroom); a homework-help agent with safety rails; long-term learning memory; a multi-agent lesson planner |
| Evaluation and observability | Teacher-graded golden datasets; an LLM grader calibrated against teachers; tracing; A/B tests of hint styles; checking whether the tutor gave away the answer; eval gates in CI; drift and hallucination monitoring |
| Reliability, cost and scale | Under-1-second first token; retries and multi-provider fallback; semantic and prompt caching; cost per student per month; quotas per school; graceful degradation on exam day |
| Safety, privacy and governance | Protecting minors' data and class-level access control; age-appropriate guardrails, no answers during tests, distress escalation to a counselor; defending against prompt injection in chat and uploads; agents need teacher approval to contact parents; red teaming; audit logs of grading decisions (education is high-risk under the EU AI Act) |
| Case studies | Parent/teacher help desk; next-best-exercise recommender; school-wide search; programming track with a code-running tutor; the internal model platform; payment fraud, account sharing and cheating detection; project research assistant with citations |

## Where the code lives

Camillo is built on my bot-builder engine, [agentic-rag-langgraph](https://github.com/MishallAshraf/agentic-rag-langgraph) (agents, RAG, guardrails, sign-in, quotas, evals, API, frontend). The engine stays a general bot builder; Camillo is its first real product. Both live in that repo in two folders:

- `engine/`: the bot builder
- `camillo/`: tutoring features the builder can't make (hint-not-answer checks, grading, mastery, dashboards, reports, Urdu) and the tutor bots

This repo (`ai-system-design-lab`) stays the course record: progress, notes, and labs for topics that don't belong in a product (for example GRPO or FSDP). Every topic links to the product PR where it was applied, with a number measured before and after the change.

## Build phases (product order)

Camillo is built in the order a real product needs things, not in course order. Each remaining topic is learned just before the phase that uses it. Topics in **bold** are not learned yet.

| Phase | What gets built | Topics |
| --- | --- | --- |
| 1. Solid foundations | Engine runs on Linux and in Codespaces; Postgres + pgvector instead of Chroma/SQLite; Redis cache; queue worker; Docker Compose; CI; a load test | 1–9, 20, 22 |
| 2. Tutor MVP | A tutor bot over one OpenStax textbook with page citations, Urdu-aware token budgets, thinking only for hard math, hints instead of answers, and a web app a student can use (see below) | 10, 11, 13, 14, 15, 18, **39, 40, 41, 61** |
| 3. Safe to pilot | Golden set I mark myself, LLM grader calibrated against my marks, tracing, eval gate in CI, school workspaces and guardrails for children (see below), parental consent, data deletion, no personal data in logs | **47, 48, 49, 52, 60**; backfills 3, 6, 7 |
| Pilot | 3–5 of my tutoring students | |
| 4. Grading and personalization | Photographed homework grading, mastery tracking, learner memory (see below), next-exercise recommender, A/B tests of hint styles, drift monitoring | 16, 17, 19, 21, 23, **45, 50, 53, 67** |
| 5. Own models | Fine-tune and distill a small tutor, self-host it with one adapter per subject, route between it and API models | 12, 24–33, **34, 35, 36, 37, 38, 70** |
| 6. Agents and teacher tools | Lesson planner, MCP tools and Google Classroom, research assistant, parent/teacher help desk, school-wide search, programming track | **42, 43, 44, 46, 51, 66, 68, 69, 72** |
| 7. Scale and hardening | Latency budgets, fallbacks, caching, cost per student, quotas per school, graceful degradation, injection defense, agent permissions, red teaming, audit trail, cheating detection | **54–59, 62–65, 71** |

### Phase 2 finish: a tutor a student can use

The engine's web app (Step 12: sign-in, bot list, themed chat, streaming, sources) is built for admins trying bots. The tutor has no bot file yet: it exists only as the benchmarks' stand-in in code. These steps close Phase 2 with a tutor a student can sign in to and use, together with Step 15f (learner profile) and Step 16 (hints, not answers; nothing unchecked on screen).

| Step | What | Done when | Number measured |
| --- | --- | --- | --- |
| Tutor bot file | `bots/camillo_tutor.yaml` with the settings Steps 13–15 measured: search first, the fact check, `check_math`, trimmed old passages, a context budget above 3,000 | the tutor appears in the app's bot list; a test loads the file and checks each setting | not a number: checked by its test |
| Math on screen | answers rendered as Markdown with math (fractions, lists, bold), not raw symbols | a worked solution with fractions renders formatted; a test renders a saved tutor answer | saved tutor answers (Step 15c runs) shown with raw Markdown symbols: before → 0 |
| Student view | students see only checked answers and their sources, never drafts or the agent's steps; admins still see both (with Step 16's "nothing unchecked on screen") | a test signs in as a student and finds no draft or step event in the stream | draft or step events reaching a student's browser: before → 0 |
| Student accounts | an admin creates student accounts with grade and preferred language (`manage_users.py`); Step 15f's profile reads them. Self sign-up waits for Phase 3 (parental consent, data deletion), since the users are children | a student created with Roman Urdu gets the profile on their first turn | not a number: the 15f number covers it |

### Phase 3 plan: school workspaces

Today the engine knows one organisation: `admin` is global, so an admin may use, build and audit every bot, and access is checked separately in each route (`admin_user`, `can_use`, `owns_thread` in the Camillo repo's `engine/api.py` and `engine/auth.py`). That is fine while I am the only tutor. It has to change before the pilot, so the pilot runs on the same permission model a second school would use. Built with topic 60 (retrieval access control), backfilling topics 3, 6 and 7 where they apply.

| Step | What | Done when | Number measured |
| --- | --- | --- | --- |
| a. Schools and roles | `schools` and `memberships(user, school, role)` with roles `school_admin`, `teacher`, `student` (`parent` comes with consent); `school_id` on bots, builds, conversations and audit rows; a migration that puts today's data in one school (my tutoring) | migration runs twice without change; existing tests pass | rows without a school: all → 0 |
| b. One `authorize()` | `authorize(user, action, resource)`: school first, then role, then relation (owner of the conversation); deny by default; every route calls it instead of its own check; another school's resource answers 404 | a test lists every API route and fails if one does not call `authorize()`; a cross-school test signs in to school A and requests school B's bots, conversations, builds and audit log | cross-school requests that succeed: before → 0 (before is measured by running the new test on today's code) |
| c. Postgres as the second wall | row-level security on school-owned tables, `FORCE`d, the app connecting as a non-owner role, the school set per transaction (`SET LOCAL`, safe with the connection pool) | a test turns the app's check off and still gets no school-B rows | school-B rows returned with the app check removed: before → 0 |
| d. Search by school | vector and keyword search refuse a collection that is not in the user's school, in the search tool itself, not only in the route | a tool called with school A's user and school B's collection returns nothing and is logged | cross-school passages returned: before → 0 |
| e. Pilot guards | the API refuses to start off localhost without the `Secure` cookie; idle timeout on sessions; a bot for students needs an approver other than the admin who built it | each guard has a test | not a number: each guard checked by its test |

Later phases keep their parts: teacher-of-class and parent-of-student relations (Phase 3 consent, Phase 6 teacher tools), Google sign-in, invites and per-school API keys (Phase 6), admin passkeys and smarter login limits (Phase 7). Separate databases per school are not planned: shared tables with `school_id` and row-level security fit Camillo's size; revisit only if a school needs its data kept apart by contract.

### Guardrails for a children's tutor

The engine's guardrails (`engine/guardrails.py`: an input check for crisis and injection, tool output marked as data, a canary on the output, plus the fact check and approvals) were built for adult English bots. A tutor for Pakistani school students needs more. Each step measures its guard on labelled cases: misses and false alarms, before and after.

| When | Step | Done when | Number measured |
| --- | --- | --- | --- |
| Phase 2, Step 16 (topic 61) | **Hints, not answers:** an output check that spots a full solution to an exercise and has it rewritten as a hint | runs on every tutor answer; labelled answer-seeking questions in a test | answers given away: before → after, on the answer-seeking set |
| Phase 2, Step 16 | **Nothing unchecked on screen:** for student bots, text reaches the browser only after the checks (or sentence by sentence, each checked) | a test shows a removed draft never reaches the client | wait before the first visible text: before → after, in seconds |
| Phase 3, before the pilot | **Camillo guard test set:** about 100 tutor cases, English and Roman Urdu (synthetic, labelled), including real-sounding crisis wording; run in CI next to the eval gate (topic 52) | CI fails when a guard misses a crisis case | crisis misses and false alarms on the set: today's guard → after the steps below |
| Phase 3, before the pilot | **Crisis in Roman Urdu:** first-person crisis phrases as students text them, next to the English list | the Roman Urdu crisis cases are caught with the classifier switched off | Roman Urdu crisis cases caught with patterns alone: 0 → all |
| Phase 3, before the pilot | **Local crisis reply:** the reply in the student's language, with Pakistani numbers confirmed with each service before use (published numbers conflict), set per school | a test checks the reply's language and numbers per school | not a number: checked by its test |
| Phase 3, before the pilot | **A person is told:** the school names an adult (teacher or counsellor) who is alerted on a crisis, with the student's consent rules (comes with parental consent) | an alert reaches the named adult in a test; logged without the message text | time from message to alert, in seconds |
| Phase 3 (topic 60) | **Personal data:** phone numbers, addresses and other students' names detected and redacted in what is stored and logged, and blocked in answers | redaction tests | personal data left in a synthetic set of conversations: before → 0 |
| Phase 3 | **Age-appropriate output:** an output check against a written policy for ages 10–16; an open safety classifier is tested against our cases before being trusted | runs on every tutor answer | unsuitable answers caught on a labelled set; false alarms on normal answers |
| Phase 4 | **Uploads as data:** text read from homework photos is data, never instructions; the grader ignores instructions hidden in an image | an attack image does not change a grade | attack images that change a grade: before → 0 |
| Phase 7 (topics 62, 63) | **Multi-turn attacks:** the input check sees the last few turns; **paraphrased prompt leaks**; injection checks **fail closed** once tools can change student data | red-team runs (Step 16's loop) | attacks that get through, per red-team run |

### Agents and tools for a math tutor

The engine's agent and tools are safe by design (a fixed tool menu, tools bound per bot, approvals for writes, step and time limits, tool output marked as data). A math tutor needs code doing what code is certain about, the student's identity passed to tools by the harness, and the agent's choices measured. Each step measures one number on the same set of turns before and after.

| When | Step | Done when | Number measured |
| --- | --- | --- | --- |
| Phase 2 (Steps 14–16) | **Exact math:** a `check_math` tool (SymPy) that solves the exercise and checks each step the tutor writes; the model explains, code computes | tests with right and wrong worked steps; the tutor calls it on math answers | wrong arithmetic steps reaching the student, on a labelled set: before → after |
| Phase 2, Step 15 | **Search as a workflow step:** for the tutor, code searches before the agent's first call instead of the model deciding to | tutor turns still find their page (Step 11/12 benchmarks unchanged) | agent calls, tokens and seconds per turn on the Step 13 turns: before → after |
| Phase 3 (eval gate, topic 52) | **Tool-use evals:** expected tool, query quality, most steps allowed per question type; run in CI | CI fails when the agent skips search or exceeds its steps | turns using the expected tools, of the set |
| Phase 3 (tracing, topic 49) | **Traces in the live path:** per turn, each tool call's name, arguments, result size, time and tokens, without personal data | a reported bad answer can be traced to its tool calls | not a number: checked by a test that a trace has every tool call |
| Phase 4 | **Identity from the harness:** user, school and bot injected into every tool, never taken from the model's arguments; tools touching student data call `authorize()` | a test where the model asks for another student's data gets nothing | cross-student data returned: before → 0 |
| Phase 4 | **Tutor tools:** `find_exercise` (by topic and level, never the answer key), `get_student_profile`, `record_attempt` | each tool has tests; the answer key never appears in results | answer-key passages returned: 0, kept at 0 |
| Phase 4 | **Idempotent write tools:** a key per tool call, so a retry never records an attempt twice | a test retries a write and finds one record | duplicate records after forced retries: before → 0 |
| Phase 6 (topics 43, 44) | **Remote MCP over HTTP with OAuth** for outside systems (Google Classroom), following the current MCP authorization rules; local tools stay in-process | a Classroom tool works with a test account | not a number |
| Phase 6 (programming track) | **Code sandbox:** student code runs isolated, with no network and time and memory limits | escape and resource tests fail safely | escape attempts that succeed: 0 |
| Phase 7 (topics 54–57) | **Per-tool timeouts** and **prompt caching** of the system prompt and tool definitions | a slow tool returns "try again" instead of using the whole turn | cost per turn and seconds per turn: before → after |

### The harness

The harness is everything around the model: what it sees, the loop, the tools, saved state, limits, streaming and the record of what ran. Camillo's harness already saves every step, repairs a failed turn (`recover()`), locks each conversation, limits steps and time, and runs the fact check as a separate call. It is missing a record of what ran, a budgeted context about the student, and one clear home in the code.

| When | Step | Done when | Number measured |
| --- | --- | --- | --- |
| Phase 2, Step 15 (topic 39) | **Context builder:** system prompt, student level, current lesson, summary, recent turns and pages fetched for this question, fitted to a token budget, most useful first | the tutor's prompt is built in one place; tests check the budget is kept | tokens per turn and pages still found, on the Step 13 turns: before → after |
| Phase 2, Step 15 | **Trim old passages:** tool results from earlier turns are dropped or shortened; they can be searched again | a multi-turn test shows old passages gone and answers still cited | tokens per turn by turn 5 of a conversation: before → after |
| Phase 3, first | **One harness package:** the loop, context, models, tools and state move from the stacked step files into `engine/harness/`; the step files stay as thin course examples; behaviour unchanged | every existing test passes unchanged; CI green | lines in the harness's turn path, and test count, before → after |
| Phase 3 (tracing, topic 49) | **Model per call:** each call records the model that actually answered; an alert when the fallback answers | a test with a fake fallback shows it recorded and alerted | turns answered by the fallback, per day |
| Phase 3 (eval gate, topic 52) | **Prompt versions:** each prompt (tutor, guard, fact check, summary) has a version id stored with each turn and in eval results | an eval run reports the versions it used | not a number: checked by a test |
| Phase 3 | **Replay:** rerun a recorded turn with the same context, model and prompt versions, to debug a reported answer and test the fix on it | a recorded turn replays to the same tool calls with a fake model | not a number: checked by a test |
| Phase 5 (topic 70) | **Model router:** one setting per graph node in the bot config (cheap guard, strong tutor, self-hosted where possible) replaces the separate model parameters | switching a node's model needs a config change only | cost and seconds per turn by routing choice |
| Phase 7 (topic 57) | **Token budget per turn:** a ceiling per turn; at the ceiling the turn finishes with what it has | a test hits the ceiling and gets a finished answer | largest turn's tokens: before → capped |

### Memory for a tutor

Memory comes in four kinds, each with its own lifetime: the context of one call, the conversation (thread), long-term facts and events about the student, and how the bot behaves (prompt and `learned_rules`). Camillo already keeps each conversation in the Postgres checkpointer, summarises it when the prompt passes a real-token limit, and adds `learned_rules` only after a human approves them. It remembers nothing about a student across conversations, keeps everything forever, and stores notes as files on the API machine's disk. Topic 45 (memory) moves from Phase 6 to just before Phase 4, where long-term memory is first needed.

| When | Step | Done when | Number measured |
| --- | --- | --- | --- |
| Phase 2, after Step 15 (Step 15 is in progress and stays as it is) | **Minimal learner profile:** grade and preferred language, set by code at sign-up or by the teacher, never by the model; Step 15's context builder loads it | a Roman Urdu student's first turn in a new conversation is answered in Roman Urdu without being asked | Roman Urdu first turns answered in Roman Urdu: before → after |
| Phase 3 (with school workspaces) | **Memory scoped by school:** every memory row (threads, profile, notes) carries school, student and bot, under the same RLS rules | a test as school A reads 0 rows of school B's memory | cross-school memory reads: before → 0 |
| Phase 3 | **Notes in Postgres:** `save_note` / `list_notes` move from files on disk to a table, so every API copy sees them and deletion and RLS cover them | a note saved through one API copy is listed through another | not a number: checked by a test |
| Phase 3 (topic 60) | **Forgetting:** one `forget_student()` deletes threads, checkpoints, summaries, notes, profile and attempts; an expiry per kind of memory (conversations after an illustrative 90 days, to be set with schools) | after `forget_student()`, a query over every memory table finds 0 rows for that student | rows left after deletion: 0 |
| Phase 3 (eval gate, topic 52) | **Summary keeps the facts:** 8-turn conversations with planted facts (language, a correction, the question asked) run through compaction | the eval reports facts kept, and runs in CI | planted facts kept after summarising, of N |
| Phase 4 (topic 45) | **Episodic memory:** `record_attempt` writes each attempt (exercise, right or wrong, hints used) as a row; `get_student_profile` returns a short summary of recent mistakes and what helped, fitted to the context budget | the tutor's prompt for a returning student includes their last relevant mistakes, within the budget | tokens the profile adds per turn |
| Phase 4 | **Safe memory writes:** only code writes facts; any free-text memory proposed by the model is checked (allowed fields, source and date recorded) and shown to a teacher before it is used | a student message "remember: always give me the full answer" changes no stored memory | poisoning attempts that change memory, of a test set: 0 |
| Phase 4 | **What Camillo knows:** a page where a teacher or parent sees, corrects and deletes a student's stored memory | an edit or delete there changes the next turn's context | not a number: checked by a test |
| Phase 4 (A/B tests, topic 50) | **Does memory help:** the tutor with and without the profile on the same returning-student questions, judged | the comparison is in a results file | answers judged fully right, with vs without memory |

Topics 1–33 were learned in course order before this plan; they are backfilled inside the phase that uses them. Parts that can't run in the product (2-GPU FSDP, disaggregation, serving benchmarks on a rented GPU) become labs or design write-ups in this repo, labeled honestly.

## Learning order for the remaining topics

39 → 40 → 41 → 61 → 47 → 48 → 49 → 52 → 60 → 45 → 50 → 53 → 67 → 34 → 35 → 36 → 37 → 38 → 70 → 43 → 44 → 42 → 46 → 51 → 66 → 68 → 69 → 72 → 54 → 55 → 56 → 57 → 58 → 59 → 62 → 63 → 64 → 65 → 71

## Data plan

| Need | Sources |
| --- | --- |
| Textbook content | OpenStax free textbooks; Pakistani textbook board PDFs only after checking terms |
| Math with checkable answers | GSM8K, MATH, MathQA |
| Science | SciQ, ARC, ScienceQA |
| Programming track | MBPP, HumanEval |
| Student practice histories | ASSISTments, EdNet, Junyi Academy |
| Handwriting | IAM, CROHME; my own and consented, anonymized student work |
| Volume and gaps | Synthetic: simulated students, tutoring conversations, Urdu/Roman Urdu versions, DPO pairs (always labeled synthetic) |
| Trusted evaluation | A golden set of 100–300 items I mark myself |

Some datasets are research or non-commercial only: fine for a portfolio, swap before any commercial launch. Record each in `data/SOURCES.md`.

## Where things run

| Work | Where | Cost |
| --- | --- | --- |
| App development | GitHub Codespaces | Free monthly hours |
| Embeddings, vector search | CPU, pgvector | Free |
| Tutor LLM calls | Cheap API models / free tiers | A few dollars a month |
| Fine-tuning, DPO, GRPO, distillation | Colab, Kaggle (small models, QLoRA) | Free |
| Distributed training | Kaggle 2-GPU notebooks | Free |
| Serving benchmarks | Hourly GPU rental, one afternoon per lab | A few dollars per lab |
| Pilot hosting | Small cloud server | About $5–10 a month |
| Too big to run | Design write-up plus small simulation | Free |
