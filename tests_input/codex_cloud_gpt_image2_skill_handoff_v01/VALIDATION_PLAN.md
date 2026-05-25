# Validation Plan

Codex should validate the skill package without invoking external APIs.

## Required checks

```bash
test -f .agents/skills/gpt-image-2-image-generation/SKILL.md
find .agents/skills/gpt-image-2-image-generation -maxdepth 3 -type f | sort
python - <<'PY'
from pathlib import Path
root = Path('.agents/skills/gpt-image-2-image-generation')
skill = root / 'SKILL.md'
text = skill.read_text(encoding='utf-8')
assert text.startswith('---'), 'SKILL.md should start with YAML frontmatter'
assert 'name:' in text, 'Missing name frontmatter'
assert 'description:' in text, 'Missing description frontmatter'
assert 'gpt-image-2' in text, 'Missing gpt-image-2 reference'
assert 'input_fidelity' in text, 'Missing input_fidelity block'
assert 'transparent' in text, 'Missing transparent background block'
assert (root / 'references' / 'PARAMETER_POLICY.md').exists(), 'Missing parameter policy reference'
assert (root / 'references' / 'EVALUATION_TESTS.md').exists(), 'Missing evaluation tests reference'
print('basic skill package validation passed')
PY
```

## Optional checks

Run markdown linting if the repo already has it configured.

Do not install new dependencies unless the repo’s own setup instructions require it and the task explicitly allows it.
