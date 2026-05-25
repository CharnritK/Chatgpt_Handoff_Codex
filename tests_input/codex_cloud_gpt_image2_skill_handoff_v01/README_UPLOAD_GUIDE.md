# Codex Cloud Upload Guide — GPT Image 2 Skill Handoff v0.1

This ZIP is designed as a Codex Cloud handoff package.

## Recommended flow

1. Create or open a GitHub repo where you want the skill to live.
2. Create a new branch, for example:
   `feature/gpt-image-2-skill`
3. Upload or unzip this package into the repo root, or attach it as context to a Codex Cloud task if your UI supports attachments.
4. Start a Codex Cloud task using `CODEX_CLOUD_TASK_PROMPT.md`.
5. Let Codex create the target skill directory:
   `.agents/skills/gpt-image-2-image-generation/`
6. Review the diff manually.
7. Run/inspect validation results.
8. Merge only after review.

## Important boundary

This package is for **skill packaging and scaffold implementation**, not for production API execution.

Do not ask Codex to:
- call OpenAI image APIs;
- add API keys or secrets;
- deploy anything;
- publish anything;
- create production writes;
- claim tests passed unless it actually ran them.

## Package contents

- `source_package/` — the full Markdown source package produced by ChatGPT.
- `target_skill/` — a prepared Codex skill folder that Codex can copy into the repo.
- `CODEX_CLOUD_TASK_PROMPT.md` — paste-ready task prompt for Codex Cloud.
- `VALIDATION_PLAN.md` — checks Codex should run or report.
- `EXPECTED_OUTPUT_TREE.md` — expected final repo tree.
- `MANIFEST.json` — file list and hashes.
