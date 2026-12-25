---
name: architect
description: Sketch types, signatures, and module structure before code, then stay in the loop while implementation fills in. Use for /architect, 'architect this', 'design this', or non-trivial work where jumping to code would lock in the wrong shape.
---

> **ChatGPT compatibility (read first):** Use only the actual host tools, available data and user-authorized scope. Cursor-specific tool names, model slugs, paths, slash commands and permissions below are upstream reference, not automatically available in ChatGPT. Resolve sibling skills through the installed catalog; resolve principle-<name> through the principles index and read the full leaf reference. Substitute a real host equivalent only when it exists; otherwise state the limitation. Never simulate a tool result or claim an unperformed action. All supporting scripts and references inherit these limits.
# Architect

Before writing code, trace every system the change touches, then sketch two different shapes for it (types, signatures, module boundaries) and pick the one where each piece of state has one owner, each task has one way to do it, and callers need to know least. Redesign instead of patching if workarounds repeat.

For a large or contested design, run the **arena** skill instead of sketching alone.
