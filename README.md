# PStack for ChatGPT

Unofficial skills-only port of [Cursor PStack](https://github.com/cursor/plugins/tree/3f7f415a493a0d5d42c8a178469f0146e8e7f6a1/pstack). Version 0.3.0 includes all 36 functional skills and 24 original engineering principles, with principles consolidated into one native skill (37 skills total). All latest upstream principle files are byte-exact. The original functional instructions are retained, with a leading host compatibility note and a small set of link adjustments.

## Install and sync

For a new workspace, import this repository as a marketplace: **Admin > Plugins > Add > Import marketplace**, Source `https://github.com/oydodo/pstack-chatgpt`, Path empty, branch main. The existing maintainer workspace should use Path `workspace-sync` to migrate its existing installed plugin without duplication. The native marketplace checks the repository daily. See [official guide](https://learn.chatgpt.com/docs/enterprise/plugin-management).

## Source of truth

Cursor's `pstack/` at the commit recorded in UPSTREAM.json is the sole upstream source, replacing the older finografic fork. COMPATIBILITY.json records each skill's adaptation. All shipped script dependencies and referenced text resources are retained; upstream statechart test fixtures and documentation illustrations are linked at their source instead of bundled.

The latest upstream makes all 36 functional skills explicit-only except setup-pstack; the principles index is implicitly available. Use the named skills explicitly in chat. Cursor model-specific orchestration, local model configuration and Grok webhook routines are conditional, not guaranteed in ChatGPT. The setup-pstack and make-bot-ui skills describe the original workflow and stop when the required host capability is absent. Formal proofs require their actual runtimes. No blind external-tool installation or fabricated cross-model result.

## Update

Review upstream changes before accepting them. Refresh the pinned source, adapt host-specific instructions, validate the package, bump both manifests and merge to main. Once the workspace marketplace is connected, ChatGPT syncs this branch automatically. Upstream updates are not automatically trusted or merged.
