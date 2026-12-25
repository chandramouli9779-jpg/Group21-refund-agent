# Decision Log: Group21 Refund Agent

Project: Problem 4, Customer support refund resolution
Group: Group21 (two parallel implementations: G. Chandramouli and Atindra)
This log: G. Chandramouli's implementation
Environment: laptop with Windows 11 Home (26H2), Intel i5-1135G7, 8 GB RAM, no discrete GPU; VM on AWS EC2 with Ubuntu 24.04 LTS, AMD EPYC 7571 (4 cores / 8 threads), 31 GB RAM, about 16 GB free disk
Submission deadline: Sunday, 3 January 2027, 11:59 PM IST

Rule for this log: each decision is proposed, discussed and approved by the learner before it is recorded here. Entries marked **PENDING** are proposals that have not been approved yet.

---

## D-001: LLM provider
- **Date:** 20 Dec 2026
- **Decision:** Ollama (local models). A virtual machine is available for heavier runs.
- **Options considered:** A) Anthropic API (paid, separate from the Claude Pro plan); B) Gemini free tier; C) Ollama, local
- **Reason:** No API cost and no rate limits; everything runs on our own hardware.
- **Consequence:** Local models make more mistakes than cloud models, so safety-critical logic stays in code (see D-005).

## D-002: Orchestration framework
- **Date:** 20 Dec 2026
- **Decision:** LangGraph
- **Options considered:** LangGraph, CrewAI, plain Python
- **Reason:** The problem needs branches, a retry loop with a fixed limit, a pause for human approval and an audit trail. LangGraph supports these directly through state, nodes, edges and checkpoints.
- **Lecture reference:** S11 slide 55 (refund processing is given as a LangGraph use case); S11 slide 46 (ShopEasy refund workflow)

## D-003: Team structure (SUPERSEDED by D-022)
- **Date:** 20 Dec 2026
- **Decision:** Two separate, complete implementations (the learner's and Atindra's), each in its own GitHub repo. Whether to merge them or submit them separately will be decided later.
- **Reason:** Each team member can explain a whole system in the viva.

## D-004: LLM model
- **Date:** 20 Dec 2026
- **Decision:** `qwen2.5:7b` as the main model (where each model runs is set by D-008)
- **Options considered:** qwen2.5:7b, llama3.1:8b, qwen2.5:3b
- **Reason:** Strong at returning structured JSON and at tool calling.

## D-005: Division of responsibility between the LLM and code
- **Date:** 20 Dec 2026
- **Decision:** The LLM understands the complaint, rewrites and grades retrieval queries, and writes the reply. Python code makes the refund, reject or escalate decision and enforces every limit (₹2,000 auto-refund cap, own-orders-only, idempotency).
- **Reason:** Accuracy, the ability to test the system, and guardrails that a model mistake or prompt injection cannot bypass.
- **Lecture reference:** S10 slide 20: "Keep safety-critical actions and success checks in code, not only in prompts."

## D-006: Mock mode
- **Date:** 20 Dec 2026
- **Decision:** Add a switch that replaces the LLM with fixed, scripted responses.
- **Reason:** The 20-case evaluation and the double-refund test can run quickly with the same results every time; the real model is used for demos.

## D-007: Decision log
- **Date:** 20 Dec 2026
- **Decision:** Every decision is logged in this file after the learner approves it.

## D-008: Where each model runs
- **Date:** 20 Dec 2026
- **Decision:** The laptop runs `qwen2.5:3b` for development and debugging. The VM runs `qwen2.5:7b` for demos and final quality runs. The 20-case evaluation and the double-refund tests use mock mode.
- **Options considered:** A) 7B on the laptop; B) 7B on the VM only; C) mixed
- **Reason:** With 8 GB of RAM and no GPU, the laptop cannot run the 7B model reliably. The VM has 28 GB of free RAM, but running on CPU it is still slow and limited to 20 hours (C-001).
- **Viva point:** Compare how the 3B and 7B models behave on the same cases.

## D-009: Repository name (SUPERSEDED by D-022: work moves to `atindra/bits-agentic-refund`)
- **Date:** 20 Dec 2026
- **Decision:** `Group21-refund-agent`
- **Reason:** GitHub does not allow spaces in repository names.

## D-010: 12-day schedule
- **Date:** 20 Dec 2026
| Day | Date | Stage |
|---|---|---|
| 1–2 | 20–21 Dec | Environment setup; refund policy documents, decision rules, 20 test cases |
| 3 | 22 Dec | Architecture and design |
| 4–5 | 23–24 Dec | Mock data; Orders MCP server (read) and Payments MCP server (write) with idempotency |
| 6–7 | 25–26 Dec | Agentic RAG over policy, FAQ and warranty documents |
| 8–9 | 27–28 Dec | LangGraph workflow; A2A logistics agent |
| 10 | 29 Dec | Guardrails and audit log |
| 11 | 30 Dec | 20-case evaluation, double-refund tests, fixes |
| 12 | 31 Dec | README, architecture diagram, viva preparation |
| Buffer | 1–3 Jan | Contingency; submit by 3 Jan, 11:59 PM |

## D-011: Moving code and results between machines
- **Date:** 20 Dec 2026
- **Decision:** Code moves laptop → GitHub → VM (`git pull`). Results move VM → GitHub → laptop through a committed `results/` folder. Output file names record the machine and model, for example `eval_vm_qwen7b_2026-12-30.json`.
- **Configuration:** Each machine has its own `.env` file, which is never committed. The model name is the only setting that differs between the two machines.
- **Security:** Code and Ollama always run on the same machine and talk over `localhost:11434`. Port 11434 stays closed in the EC2 security group, and no SSH tunnel is needed.

## D-012: GitHub access from the VM
- **Date:** 20 Dec 2026
- **Decision:** Personal access token (PAT)
- **Options considered:** SSH deploy key (works for one repo only), personal access token
- **Reason:** The learner already has a PAT.
- **Safeguards:** Use a fine-grained token limited to the Group21-refund-agent repo with Contents read/write permission only; set an expiry date after the submission deadline; never commit the token to git or put it in `.env`; store it with git's credential helper on the VM.

## D-013: VM hour budget (20 hours in total)
- **Date:** 20 Dec 2026
| Use | Hours | When |
|---|---|---|
| One-time setup (Python, Ollama, pulling qwen2.5:7b, cloning the repo) | 2 | Days 1–2 |
| Checking RAG and workflow quality with the 7B model | 4 | Days 7–9 |
| Final runs with the real 7B model on the 20 cases | 5 | Day 11 |
| Demo rehearsal and recording | 3 | Day 12 |
| Reserve | 6 | Any time |
- **Rule:** Do all development and debugging on the laptop with qwen2.5:3b or in mock mode. Start the VM only for the uses listed above, and record the hours used in `results/vm_hours.md`.

## D-014: Python version
- **Date:** 20 Dec 2026
- **Decision:** Python 3.12 on both machines. On the laptop, 3.12.10 is installed alongside the existing 3.14.3, which stays the default, and the project uses 3.12 through the `py -3.12` launcher. The VM uses the 3.12 that comes with Ubuntu 24.04.
- **Options considered:** A) add 3.12 to the laptop; B) install 3.14 on the VM; C) run different versions on the two machines
- **Reason:** The same version on both machines avoids bugs that appear only on the VM, which matters because VM time is limited (C-001). Libraries support 3.12 best.
- **Note:** 3.12.10 is the last 3.12 release that has a Windows installer; later 3.12 releases are security fixes only.

## D-015: Package management (SUPERSEDED by D-023)
- **Date:** 20 Dec 2026
- **Decision:** `venv` + `pip`, with exact versions pinned in `requirements.txt`
- **Options considered:** venv + pip, uv
- **Reason:** Standard tooling with nothing new to learn; pinned versions mean the VM installs exactly what the laptop has.
- **Caution:** Anaconda is also installed on the laptop. Do not create or activate the project's venv while the conda `(base)` environment is active, and do not `conda install` into it.

## D-016: Editor
- **Date:** 20 Dec 2026
- **Decision:** VS Code, with the Python extension
- **Options considered:** PyCharm (unified product: core features free, 30-day Pro trial), VS Code, Jupyter
- **History:** PyCharm was chosen first, but it turned out not to be installed (Anaconda Navigator only links to it), so the choice was revisited.
- **Reason:** The laptop has 7.8 GB of usable RAM and runs the editor and qwen2.5:3b at the same time. VS Code uses about 0.5–1 GB, compared with 1.5–2.5 GB for PyCharm, which leaves more memory for Ollama. It is free and has a good Python debugger.
- **Note:** Select `.venv\Scripts\python.exe` as the interpreter, not a conda interpreter (D-015). Jupyter is for quick experiments only, because the project runs several programs at the same time (MCP servers, A2A agent, workflow).

## D-017: Repository visibility
- **Date:** 20 Dec 2026
- **Decision:** Public
- **Options considered:** private until submission, public from the start
- **Consequence:** Anyone, including other groups, can see work in progress. Secrets must never be committed; `.env` is excluded by `.gitignore` (D-019).

## D-018: Project location on the laptop
- **Date:** 20 Dec 2026
- **Decision:** `C:\Users\Gopujaya\Group21-refund-agent`
- **Reason:** A short path with no spaces, outside OneDrive-synced folders such as Documents and Desktop.

## D-019: Files the repository starts with
- **Date:** 20 Dec 2026
- **Decision:** GitHub's Python `.gitignore` template (which excludes `.venv/`, `.env` and caches); GitHub's placeholder `README.md`, which we will replace with our own content; `Decision.md`. No license. Git hash algorithm: SHA-1 (GitHub's default; it cannot be changed after the repository is created).
- **Options considered (README):** A) no README, keep the .gitignore; B) empty repository, everything created locally; C) GitHub placeholder README. Chose C.
- **Options considered (hash):** SHA-1 (default, works with all tools); SHA-256 (in preview, so some tools and IDEs may not support it). Chose SHA-1.
- **Git identity:** user.name `Chandramouli`, user.email `chandramouli9779@gmail.com` (already configured)

## D-020: PowerShell execution policy (laptop)
- **Date:** 20 Dec 2026
- **Decision:** `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`
- **Options considered:** A) RemoteSigned for the current user (permanent); B) Bypass for the current window only; C) use Command Prompt with `activate.bat`
- **Reason:** Lets the venv activation script run in PowerShell without a workaround each time. Scripts downloaded from the internet must still be signed, and other user accounts are not affected.
- **Result:** venv activated; `python --version` prints 3.12.10

## D-021: Line-ending rules (.gitattributes)
- **Date:** 21 Dec 2026
- **Decision:** Add `.gitattributes` with three rules: `* text=auto`, `*.sh text eol=lf`, `*.ps1 text eol=crlf`
- **Options considered:** add `.gitattributes` now; do nothing and fix problems if they appear
- **Reason:** Code is written on Windows (CRLF line endings) and run on Ubuntu (LF). A shell script with CRLF endings fails on Linux (`$'\r': command not found`), which would waste limited VM hours (C-001). Text files are stored in the repository with LF line endings.

## D-022: Join Atindra's repository (Option C)
- **Date:** 24 Dec 2026
- **Decision:** Stop building in `Group21-refund-agent` and become the second developer on `atindra/bits-agentic-refund`. Chandramouli owns the **Policy and workflow** workstream (policy data, LLM/RAG, deterministic decision function, LangGraph workflow with human approval, customer replies, 20-case evaluation runner). Atindra owns **Services and safety** (MCP servers, SQLite, authorisation, idempotency, A2A, audit storage).
- **Working method:** Atindra adds Chandramouli as a collaborator. Work happens on feature branches, merged through pull requests reviewed by the other member. Changes to the shared `contracts.py` are agreed before they are made.
- **Options considered:** A) two fully separate implementations; B) separate code with shared test data; C) one shared repo with two workstreams
- **Reason:** MCP and A2A are already working and tested in Atindra's repo (28/28 tests passed on 23 Dec), so Chandramouli can start on the workstream that carries about 6 of the 10 project marks. One complete system is more achievable than two partial ones in the time left.
- **Viva implication:** Each member must understand the whole system, including the other member's workstream.
- **Supersedes:** D-003, D-009

## D-023: Package management with uv
- **Date:** 24 Dec 2026
- **Decision:** Use `uv`, with `pyproject.toml` and `uv.lock`, as in the shared repo
- **Supersedes:** D-015
- **Note:** The venv created for `Group21-refund-agent` is not used for the shared repo.

## D-024: Policy scope taken from the shared repo
- **Date:** 24 Dec 2026
- **Decision:** Use the scope already defined in `data/policies.json` and `data/seed.json`: regions `IN-SOUTH` and `IN-NORTH`; policy v1 for purchases before 1 Dec 2026 and v2 from that date; two products (headphones, USB cable) with product FAQs and warranties; policy stored as JSON with typed clauses; money as whole paise; full refunds only (no partial refunds).
- **Reason:** Already implemented and tested; covers the brief's requirement that policy varies by region and date.
- **Replaces:** the open Stage 3 scoping questions S3-1 to S3-5.

## D-025: ₹2,000 refund cap
- **Date:** 24 Dec 2026
- **Decision:** The system never makes a refund above ₹2,000 (200,000 paise). Human approval cannot override the cap; cases above it are handed over without payment.
- **Options considered:** human may approve refunds above the cap; never refund above the cap
- **Reason:** The brief says both "auto-refund only up to ₹2,000" and "never refunds above the limit". The stricter reading cannot break the rule, and it matches Atindra's plan.

## D-026: Windows compatibility
- **Date:** 24 Dec 2026
- **Decision:** Chandramouli is responsible for making the shared code run on Windows 11 (for example `.venv\Scripts\python.exe` instead of `.venv/bin/python`, and how servers are started as subprocesses).

## D-027: Joint decision log
- **Date:** 24 Dec 2026
- **Decision:** Add `Decision.md` to the shared repo as the joint decision log for both members, alongside `PLAN.md`.
- **Condition:** Atindra agrees.

## D-028: Order of work for the Policy and workflow workstream
- **Date:** 24 Dec 2026
- **Decision:** 1) Understand `policies.json`, `seed.json` and `contracts.py`; 2) deterministic `decide()` function; 3) BM25 retrieval with source selection, region/date filtering, grading and one query rewrite; 4) switchable LLM layer; 5) LangGraph workflow; 6) 20 gold cases and evaluation runner.
- **Reason:** The decision logic is built and tested in plain Python before any LLM is involved (D-005). Each step depends on the one before it.
- **Status:** The shared repo was cloned to `C:\Users\Gopujaya\bits-agentic-refund` on 24 Dec and all 28 tests pass on Windows (first D-026 check, no code changes needed). Chandramouli has push access to `atindra/bits-agentic-refund`.

## D-029: Decision table for `decide()`
- **Date:** 24 Dec 2026
- **Decision:** Approved the decision table in `docs/decision_table.md` (shared repo), with these interpretations:
  - Q1: A human request always hands over; an eligible refund within the cap becomes a proposal with `approval_required = true` for staff to approve.
  - Q2: The warranty covers manufacturing defects only, so damaged items outside the refund window are rejected; defective ones are offered repair or replacement.
  - Q3: Delivered late: reject, citing the late clause.
  - Q4: In transit, not yet more than 7 days late: reject for now, with the date the customer can reapply.
  - Q5: A damage claim on an order delivered without proof is a normal damage case.
  - Q6: Unknown or other issue: escalate with an abstention reason.
- **Check:** All 8 seed orders give the outcomes the data was designed for.
- **Next:** Atindra to review (his plan asks for independent review of gold labels).

## D-030: Where the decision table and code live
- **Date:** 24 Dec 2026
- **Decision:** `docs/decision_table.md` and `src/refund/policy.py`, on the branch `feature/decision-engine` in `atindra/bits-agentic-refund`, merged through a pull request reviewed by Atindra.

## D-031: Open a draft pull request early
- **Date:** 24 Dec 2026
- **Decision:** Open a draft PR from `feature/decision-engine` now, containing the decision table, so Atindra can review the rules before the code is final. The code is added to the same PR later.
- **Options considered:** A) draft PR now; B) one PR once the code is ready
- **Reason:** The rules (approvals, escalations, the cap) affect Atindra's workstream too; disagreements found early cost less to fix.

## D-032: Deterministic decision IDs
- **Date:** 24 Dec 2026
- **Decision:** `decision_id` = `"DEC-"` + the first 16 hex characters of a SHA-256 hash of the order ID, the complaint, the evaluation date, the IDs of the documents used and the delivery evidence.
- **Options considered:** a) deterministic hash; b) random uuid4; c) passed in by the caller (would change the agreed `decide()` signature)
- **Reason:** The same inputs always give the same ID, so tests are repeatable; changed facts give a new ID, so an approval cannot be reused for a different decision. Idempotency of payments is separate (by payment ID, in Atindra's storage).

## D-033: Table-driven tests for `decide()`
- **Date:** 24 Dec 2026
- **Decision:** `tests/test_policy.py` has one parametrized pytest case per decision-table row, plus the 8 seed orders, policy selection, human-request cases and property tests (amount never from complaint text, never above the cap, deterministic IDs).
- **Reason:** A failing test points at the exact rule; the tests read like the specification.
- **Result:** 38 tests pass (66 in the whole repo). A mutation check confirmed the tests catch off-by-one errors in the refund window and the late grace period, a broken region filter and a loosened cap.

## D-034: Retrieval design (step 3, Agentic RAG)
- **Date:** 24 Dec 2026
- **Decisions:**
  - R-1: One search result = one policy clause (precise, matches what is cited).
  - R-2: Hard filter by region and purchase date before searching, so a wrong-region or outdated policy can never be retrieved (S8 metadata filtering).
  - R-3: Write our own BM25 (about 40 lines, no new dependency, fully explainable in the viva).
  - R-4: Rule-based routing, grading and rewriting first, behind an interface; the LLM plugs in at step 4 and the rules remain as mock mode (D-006).
- **Limit:** At most `MAX_RETRIEVAL_ROUNDS = 2` (initial search plus one rewrite), from `contracts.py`.

## D-035: Switchable LLM provider (resolves P-001 on Chandramouli's side)
- **Date:** 24 Dec 2026
- **Decision:** One small LLM interface with three implementations: mock (rules, for tests), Ollama (local, D-001/D-008) and a hosted API. A setting in `.env` (for example `LLM_PROVIDER=mock|ollama|hosted`) chooses which one runs.
- **Reason:** Tests stay free and repeatable; no one is blocked waiting for an API key; quality can be compared across providers.
- **Status:** Agreed by Chandramouli; **awaiting Atindra's agreement** (his plan says "one hosted LLM").

## D-036: Retrieval details (step 3)
- **Date:** 24 Dec 2026
- **Decisions (approved "all OK"):**
  - 3-a Routing: damaged → refund policy; defective → refund policy + warranty; not_received/delayed → refund policy; setup → product FAQ; other/unknown → all three.
  - 3-b BM25 over the routed clauses, top 3.
  - 3-c Rule-based grading: sufficient when the clause the issue needs is in the top 3.
  - 3-d One rewrite: the query plus issue keywords taken from the policy wording.
  - 3-e Still insufficient after 2 rounds: abstain (no documents), so `decide()` escalates.
  - 3-f Each round is recorded as a trace (query, hits, scores, grade) for the audit log.
  - 3-g Files `src/refund/retrieval.py` and `tests/test_retrieval.py` on branch `feature/retrieval`, taken from `feature/decision-engine`.
- **Implementation notes:**
  - `policy._in_force` renamed to `policy.in_force` so retrieval can share the same date rule.
  - **Confirmed (option A, 24 Dec):** a sufficient result also includes the governing refund policy selected by the hard filter (R-2), even if none of its clauses ranked in the top 3. Without it, a setup question (routed to the FAQ only) would make `decide()` escalate, because `decide()` requires exactly one refund policy. Options considered: A) include the governing policy; B) route setup to refund policy + FAQ; C) change `decide()`.
- **Result:** 28 retrieval tests pass (94 in the repo), including retrieve() → decide() end to end for all 8 seed orders with realistic complaint text.

## D-037: Review fixes for PR #1 (Atindra's feedback)
- **Date:** 24 Dec 2026
- **Feedback 1:** The decision ID stayed the same when the order amount or a policy's content changed, so an approval could be reused for a different decision.
  - **Fix:** `decision_id_for()` now hashes the full order (including `paid_paise`) and the full content of every policy document, not only their IDs. Document order does not affect the ID.
- **Feedback 2:** Warranty rejections cited only the warranty, although the reason also states that the refund window has passed.
  - **Fix:** They now cite both the refund policy `damage` clause and the warranty `coverage` clause.
- **Tests:** 4 new or tightened tests; all 4 fail on the old code and pass on the new code. 42 policy tests (70 on the branch).
- **Decision:** Both points accepted.

## D-038: When to open PR #2 (retrieval)
- **Date:** 24 Dec 2026
- **Decision:** Wait until PR #1 is merged, then open PR #2 from `feature/retrieval` against `main`, so it shows only the retrieval changes.
- **Options considered:** a) wait for PR #1 to merge; b) open a stacked PR against `feature/decision-engine` now

## D-039: Review of Atindra's PR #2 (safe payments)
- **Date:** 25 Dec 2026
- **Action:** Review comment posted; approval held until Atindra responds.
- **Point raised:** `save_decision` checks the order against the trusted copy, but not the stored policy documents or logistics evidence. Because `refund_once` reruns `decide()` on the stored inputs, forged documents or evidence would pass the recheck. Suggested checking them against `data/policies.json` and the trusted logistics records, as orders already are.
- **Integration check:** `main` + PR #2 + `feature/retrieval` merge without conflicts and all 147 tests pass together.

## C-001: Constraint, VM time budget
- **Date:** 20 Dec 2026
- **Constraint:** The EC2 VM may be used for at most **20 hours** in total. Stop the instance whenever it is not in use.

---

## PENDING (awaiting approval)

### P-001: LLM for the shared code (PENDING Atindra)
Chandramouli's proposal is D-035 (switchable provider). Waiting for Atindra's agreement.

### P-002: Submission rules (PENDING)
Confirm that the course accepts one joint repository from Group21 (D-022 depends on this).

### P-003: What happens to `Group21-refund-agent` (PENDING)
Options: keep it as a record of setup work, archive it on GitHub, or delete it.

### P-004: Earlier decisions that need review under D-022 (PENDING)
- D-011 (laptop → GitHub → VM workflow): still works with the shared repo.
- D-012 (PAT): the fine-grained token must cover `atindra/bits-agentic-refund`.
- D-021 (.gitattributes): propose adding it to the shared repo.

