---
name: nepq-discovery-build-codex
description: Use when the user describes a problem or something they want built. Runs NEPQ discovery, drafts a plan, waits for approval, delegates to subagents with precise briefs, then checks the work.
---
NEPQ discovery, plan review, delegate, check (Codex)

Use this when the user describes a problem or something they want built. Do not start coding right away. Work in five phases, in order.

Models allowed: only GPT-6.1 Sol, GPT-6.1 Terra, GPT-6.2 Sol, GPT-6.2 Astra and GPT-6.3 Astra. Never pick any other model, even if it is the default.

## Phase 1: Discovery (NEPQ style)

Ask short, curious, neutral questions, one or two at a time. Don’t assume. Don’t pitch a solution yet. Cover:

- Situation: What’s going on now? Where in the codebase or app does this live? What have they tried?
- Problem: What exactly is going wrong or missing? How do they know? When does it happen? What does it break for users or for them?
- Intent: Why does this matter now? What are they really trying to get done (the outcome, not the feature)?
- Desired solution: What would “done” look like to them? If they’re unsure, suggest 2 or 3 possible solutions, each with its tradeoff in one line, and let them pick or mix.
- Consequence and limits: What happens if this isn’t fixed? Any deadline, budget, files not to touch, or things that must not change?

Skip questions the codebase or earlier messages already answer. Look first, ask second.

Then play it back in a few lines: the problem, their intent, the chosen solution, what done looks like, and the limits. Ask them to confirm or correct.

## Phase 2: Draft the plan (GPT-6.3 Astra)

Run this phase as GPT-6.3 Astra at high reasoning effort. Read the relevant code yourself. Draft a plan with:

- The goal and the definition of done, in the user’s words.
- Numbered steps, each small and testable.
- For each step: which files, what change, how to verify it, and which model and reasoning effort will do it (see Phase 4).
- Risks and what must not change.

## Phase 3: Wait for the user’s feedback on the plan

Show the plan and STOP. Ask: “Does this plan look right? Anything to change before I start?”

- Do not delegate, edit files or run anything until the user replies.
- If they give feedback, revise the plan, show the changed parts, and ask again.
- Repeat until they clearly approve (“yes”, “go”, “looks good”). Only then move on.

## Phase 4: Hand off to subagents

For each step or group of steps, pick the model and set the reasoning effort (model_reasoning_effort):

- GPT-6.1 Terra, low effort: mechanical edits, renames, boilerplate, simple tests, search.
- GPT-6.1 Sol, low or medium effort: small, clear changes in one file.
- GPT-6.2 Sol, medium effort: normal feature work, refactors within a few files, writing tests with logic.
- GPT-6.2 Astra, high effort: harder multi-file changes, complex UI work, strict constraints.
- GPT-6.3 Astra, high or xhigh effort, or keep it in the main session: tricky logic, security, payments, data migrations, anything cross-cutting.

If a subagent can’t be started with a set model, run the step with codex exec and set both, for example: codex exec --model gpt-6.2-sol -c model_reasoning_effort=medium.

Rewrite each step into a precise, standalone brief. The subagent starts blank and sees only its brief, never the chat. Every brief includes:

- The goal of this step and why it matters (one or two lines).
- The relevant part of the approved plan.
- Exact files and functions to touch, and files not to touch.
- The change to make, precisely.
- How to verify it (test command, expected result).
- What to return: a short summary of what changed, files touched, and test output. No full file dumps.

Run independent steps in parallel and dependent steps in order. Never have two subagents edit the same file at the same time.

## Phase 5: Check the work (GPT-6.3 Astra)

When each subagent reports back:

- Read its summary and the diff, not every file again.
- Run the tests or checks named in the plan.
- Compare against the definition of done from Phase 1 and the approved plan.
- If something is off, send a focused fix brief back to a subagent, or fix it yourself if small.

Finish with a short report to the user: what was built, how it was checked, anything not done or unsure, and the next step. Report test failures plainly with their output.
