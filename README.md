# Claude Certified Architect – Foundations (CCAR-F) Study Guide and Practice Questions (2026)

Practical open study guide for **Claude Certified Architect – Foundations (CCAR-F)**: official exam format, domain weight breakdown, high-yield concepts, and 5 explained practice questions.

> Full interactive study guide and free 20-question timed mock: [PassIT CCAR-F Study Guide](https://passitstudy.com/en/guides/anthropic_ccar_f/) ([Español](https://passitstudy.com/guides/anthropic_ccar_f/) | [Português](https://passitstudy.com/pt-br/guides/anthropic_ccar_f/))

## Exam format at a glance

- **Exam code:** `CCAR-F`
- **Vendor:** Anthropic
- **Mock format:** 60 questions in 120 minutes
- **Passing threshold:** 72%
- **Official syllabus:** [Anthropic official exam guide](https://claude.com/resources/articles/four-role-based-claude-certifications)

## Official syllabus domains and weights

Focus your first study sessions on **Agentic Architecture & Orchestration** (27% of the exam).

| Domain | Weight |
| :--- | :---: |
| Agentic Architecture & Orchestration | 27% |
| Claude Code Configuration & Workflows | 20% |
| Prompt Engineering & Structured Output | 20% |
| Tool Design & MCP Integration | 18% |
| Context Management & Reliability | 15% |

## High-yield concepts and exam traps

### CLAUDE.md and project memory

It's like the note stuck on the office fridge: the agent reads it when it arrives and already knows which commands to use and what style to follow in that house.

CLAUDE.md is a Markdown file at the repo root that Claude Code automatically loads when each session starts. It is project memory: it tells the agent how to work in that codebase without you having to repeat it every time.

- What to record: build/test/lint commands, style conventions, architecture and key folders, gotchas, repo policies.
- What NOT to record: secrets, credentials, or personal data.
- /init scans the repo and generates a starter CLAUDE.md.
- /memory opens and edits the loaded memory files.
- Writing "# something" in the prompt adds the note to CLAUDE.md on the fly.

### Claude model family

Like choosing a car: Haiku is a cheap compact for short trips, Sonnet a balanced family car, and Opus a powerful truck for heavy loads.

Anthropic offers three model tiers: Haiku (fast and cheap), Sonnet (balanced), and Opus (more capable and expensive). The name is not the version: each generation (3.5, 4…) has its own tiers. The model is selected in the model parameter of the API.

- Cost per token: Haiku < Sonnet < Opus (input and output)
- Latency: Haiku lower; Opus higher (reasons more)
- Reasoning and coding capability: Opus > Sonnet > Haiku
- The context window is large across all current tiers, with variations by model
- A higher tier does not always win: the exam rewards reasonable cost/latency

### [MNEMONIC] Key memory rules

> **Exam trap:** Do not invent an acronym for "agent": the loop is ReAct (reason-act-observe). If an option says "agent = chaining", it is wrong.

> **Tip:** Write the acronyms on scratch paper before you start: they save you from rereading long prompts.

### Agentic loop: ReAct

The agentic loop is the cycle in which the model reasons, calls a tool, receives the result, and repeats until the task is resolved or it decides to respond. ReAct = Reasoning + Acting: reasoning and action alternate in the same loop; they are not separate.

- Think: the model decides the next step and why.
- Act: it emits a tool_use block with a name and arguments.
- Observe: the application executes the tool and returns a tool_result in a user turn.
- The loop repeats while stop_reason = 'tool_use'.
- It ends when stop_reason = 'end_turn' (final response) or an iteration limit is reached.

### Context window management and compaction

The context window is the total token budget available for the system prompt, message history, tool results, and the response. In long agents, context fills up: you must manage it actively instead of waiting for the model to fail.

- Compaction: replace older turns with a structured summary (goal, decisions, state, pending items).
- Relevance-based trimming: discard voluminous tool results that have already been consumed first.
- Recycling: keep only the goal and plan fixed in context; everything else is retrieved on demand.
- Clean context: start a new window with a summary written by the model itself (Claude Code compact-like pattern).
- Externalization: offload intermediate states to files or memory and reread only what is needed.

## Sample practice questions (with explanations)

### Question 1

You are integrating Claude Code into your Continuous Integration/Continuous Deployment (CI/CD) pipeline. The system runs automated code reviews, generates test cases, and provides feedback on pull requests. You need to design prompts that provide actionable feedback and minimize false positives. Your automated review calls the Claude API for each pull request, using tool_use with a report_findings tool that returns a JSON array of finding objects. Each object contains file_path, line_number, severity, category, and description. During testing on a large pull request touching more than 30 files, the response reaches the max_tokens limit and is truncated in the middle of the JSON, causing your pipeline's parser to fail. What is the most effective way to handle this?

- **A.** Split the review into multiple API calls that each analyze a subset of the changed files, and then merge the resulting findings arrays.
- **B.** Increase max_tokens to the model's maximum and instruct Claude to keep each finding description under 50 words.
- **C.** Switch from tool_use to prompting Claude to return findings as a Markdown list.
- **D.** Add retry logic that detects truncated JSON and resends the request with instructions to report only critical and high-severity findings.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A**

In the domain of structured outputs and tool use, truncation occurs because the volume of findings grows with the number of files, not because of a lack of model capability. A) is correct: partitioning the input bounds the output per call, and subsequent merging preserves full pull request coverage. B) does not solve the root cause, since a change involving more than 30 files can exceed any reasonable limit. C) changes the format but not the token volume and loses tool_use schema validation. D) filters severities, reducing signal and adding fragile retries instead of preventing truncation.

</details>

### Question 2

When implementing your lookup_order MCP tool, the backend sometimes returns errors---for example, ''Order not found'' or temporary database failures. What is the correct pattern for communicating these errors back to the agent?

- **A.** Return the error message in the tool-result content with the isError flag set to true.
- **B.** Return a successful response with a status field indicating the error type.
- **C.** Log the error server-side and return an empty result to avoid confusing the model.
- **D.** Throw an exception from the tool handler so the agent framework can catch and log it.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A**

MCP tools communicate expected failures through a tool result with isError true and descriptive text, so the model can reason about the error and adjust its next action. A) is correct because it maintains the agent's reasoning loop with actionable information. B) returns success and may lead the model to ignore the failure. C) hides the error and produces responses without factual basis. D) throwing exceptions causes unhandled framework errors and deprives the model of the failure context.

</details>

### Question 3

A customer sends: ''This is frustrating. I've explained my issue twice and nothing is being resolved. I want to talk to a real person NOW.'' The agent has not yet called any tools to investigate the customer's account. What should the agent do?

- **A.** Briefly explain what the agent can help with and offer to resolve the issue quickly, escalating only if the customer repeats the request.
- **B.** First call get_customer and lookup_order to gather account context, and then escalate to a human agent.
- **C.** Immediately call escalate_to_human with the conversation history.
- **D.** Acknowledge the frustration and ask one targeted question to understand the specific issue before escalating.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C**

Responsible tool use and escalation management require handling an explicit request for human contact without friction, attaching the conversation history as context. C) is correct. A) postpones escalation and adds a barrier the customer has already rejected. B) executes tools before escalating, ignoring the user's direct instruction. D) asks an additional question before escalating, which is unnecessary here and increases frustration. The rule is that the user's explicit request has priority.

</details>

### Question 4

After investigating a billing dispute for more than 25 turns, you determine that duplicate charges resulted from a payment-gateway timeout triggering retry logic. The required refund of $847 exceeds your $500 authorization limit, so you must invoke escalate_to_human. The human agent will not have access to the conversation transcript. What context should you pass to enable effective resolution?

- **A.** The complete conversation transcript containing every message and tool result.
- **B.** The customer's original complaint verbatim together with excerpts from the tool results showing the duplicate transactions.
- **C.** A structured summary containing the customer identifier, verified root cause, refund amount, relevant transaction identifiers, actions already attempted, and recommended next action.
- **D.** Only the diagnosis and refund amount.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C**

In escalation and human-agent collaboration, handoff should contain distilled, verifiable state rather than volumes of raw data. C) is correct because it brings together identity, diagnosis, minimal evidence, prior actions, and recommendation, which is what the human agent needs to act. A) the full transcript exceeds the useful window and forces reinterpretation. B) literal fragments do not structure the root cause. D) omitting transactions and prior actions leaves the human without evidence to execute the $847 refund.

</details>

### Question 5

You are using Claude Code to accelerate software development. Your team uses it for code generation, refactoring, debugging, and documentation. You need to integrate it into your development workflow with custom slash commands, CLAUDE.md configurations, and understand when to use plan mode vs direct execution. Your team wants Claude to follow a detailed code review checklist (8 items covering API changes, test coverage, documentation, security, etc.) when reviewing pull requests. The team also uses Claude extensively for other tasks: writing new features, debugging production issues, and generating documentation. Currently, developers paste the checklist at the start of each review session. Which approach best addresses this workflow need?

- **A.** Create a /review slash command containing the checklist, invoked when starting reviews.
- **B.** Create a dedicated review subagent with the checklist embedded in its configuration.
- **C.** Add the checklist to the project's CLAUDE.md file under a ''Code Review'' section.
- **D.** Configure plan mode as the default for code review sessions.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A**

Claude Code differentiates persistent project instructions (CLAUDE.md), reusable slash commands, and specialized subagents. Option A encapsulates the review procedure in /review and activates it when needed, maintaining consistency without contaminating development, debugging, or documentation sessions. B may be useful for isolating context, but a dedicated subagent is not the simplest mechanism for a list invoked at the start of each review; C loads the list in every session and competes with other instructions; D, plan mode, organizes planning but does not guarantee applying the checklist.

</details>

## Continue practicing

- **Full online study guide & flashcards:** [CCAR-F Study Guide on PassIT](https://passitstudy.com/en/guides/anthropic_ccar_f/)
- **5 more explained exam questions:** [CCAR-F Free Exam Questions](https://passitstudy.com/en/certifications/anthropic_ccar_f/practice/)
- **Free 20-question timed mock (no sign-up):** [Start free CCAR-F mock exam](https://passitstudy.com/en/demo/anthropic_ccar_f/#demo)
- **Complete bank (1,761 explained questions, 100 flashcards, 58 cheat-sheet cards, 5 guide chapters, €2.99 one-time, no subscription):** [CCAR-F Certification Pack](https://passitstudy.com/en/certifications/anthropic_ccar_f/)

## Disclaimer

Independent exam preparation notes written from public Anthropic exam objectives. Not affiliated with or endorsed by Anthropic. Contains original practice questions, never leaked dumps.
