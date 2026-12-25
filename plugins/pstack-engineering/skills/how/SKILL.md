---
name: how
description: Use for "how does X work", code walkthroughs before changing something, and placement / ownership / layering questions ("where should this live", "which package owns this", "is this the right layer"). Explains subsystem architecture, runtime flow, onboarding mental models. Use why for motivation.
---

> **ChatGPT compatibility (read first):** Use only the actual host tools, available data and user-authorized scope. Cursor-specific tool names, model slugs, paths, slash commands and permissions below are upstream reference, not automatically available in ChatGPT. Resolve sibling skills through the installed catalog; resolve principle-<name> through the principles index and read the full leaf reference. Substitute a real host equivalent only when it exists; otherwise state the limitation. Never simulate a tool result or claim an unperformed action. All supporting scripts and references inherit these limits. Map Task to the host's available authorized read-only agent. If unavailable, perform the supplied exploration brief directly and say the explanation was not independently delegated.
# How

Explore the codebase to answer "how does X work?" questions.

If the scope is ambiguous, state your interpretation and explore. The user can redirect.

## 1. Explain

Spawn one Task subagent with `subagent_type: generalPurpose` and `readonly: true` that explores and explains in one pass. Give it the user's question and this brief:

> You are writing an architectural explanation for a senior engineer. Explore the codebase and write an explanation that a senior engineer unfamiliar with this area could read and walk away with a solid mental model. They should understand the architecture well enough to start working in it confidently. You have read-only access to the codebase.

## 2. Present

Present the subagent's output. Light edits for clarity or context from the conversation are fine. Do not substantially rewrite it.
