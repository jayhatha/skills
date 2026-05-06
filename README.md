# Skills

Custom AI skills for GitHub Copilot and Claude.

## Installation

Copy or symlink any skill folder into your agent skills directory:

```bash
# Symlink a single skill
ln -s /path/to/skills/assess-architectural-philosophy ~/.agents/skills/assess-architectural-philosophy

# Or symlink all skills at once
for skill in /path/to/skills/*/; do
  ln -s "$skill" ~/.agents/skills/"$(basename "$skill")"
done
```

The default skills directory is `~/.agents/skills/`. Skills will be available immediately — no restart required.

## Compatibility

These skills work with **GitHub Copilot** and **Claude** (and any AI assistant that supports skill/instruction loading via structured markdown).

## Skills

| Skill                                                                         | Description                                                                                                                               |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| [assess-architectural-philosophy](./assess-architectural-philosophy/SKILL.md) | Analyze a codebase for architectural coherence, stylistic consistency, historical design influences, and competing software philosophies. |
