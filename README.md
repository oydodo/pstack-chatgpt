# PStack for ChatGPT

An unofficial native ChatGPT/Codex skills-only port: 21 skills and 21 engineering principles. No additional MCP server or credentials are needed. Tools and agents required by some workflows depend on the host.

## Install and receive updates

Workspace administrators: open **Admin > Plugins > Add > Import marketplace**, enter `https://github.com/oydodo/pstack-chatgpt` as Source, leave Path empty (repository root), and use branch `main`. Authorize GitHub if prompted. Open the imported plugin and set its installation policy. The workspace marketplace checks for updates daily; **Sync now** can request a refresh.

The repository contains a separate catalog at `workspace-sync` for migrating the maintainer's existing workspace plugin without creating a duplicate. Other workspaces should import the root catalog instead. The migration ID is a resource identifier, not an access grant.

## Source and maintenance

- 18 portable skills: [finografic/pstack](https://github.com/finografic/pstack/tree/629dc5ea1c816031125231ca1c647afbc57d2e63).
- Three additional skills (in-your-own-words, reframe, sharpen): [Cursor PStack](https://github.com/cursor/plugins/tree/3f7f415a493a0d5d42c8a178469f0146e8e7f6a1/pstack).
- Original work: Lauren Tan / poteto; portable fork: Justin Rankin. MIT license retained in each skill directory.

All original skill bodies and principle files are retained; the compatible 18-skill edition adds limited host-specific notes where needed. Explicit-only invocation flags are represented in native OpenAI agent metadata.

To update, review upstream changes, preserve or revise compatibility notes as needed, keep license notices, bump both manifest versions together, validate the skill inventory and merge to main. ChatGPT syncs this repository, not the two upstream repositories directly. Upstream changes should be reviewed before merging. See OpenAI's [marketplace sync guide](https://learn.chatgpt.com/docs/enterprise/plugin-management).
