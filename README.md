# Skills

A collection of skill files for coding assistants (e.g., GitHub Copilot). Each skill provides domain-specific knowledge, workflows, and best practices that guide the assistant to produce higher-quality, more accurate outputs in specialized areas.

## Structure

```
skills/
  <skill-name>/
    SKILL.md   # The skill instructions loaded by the assistant
```

The `SKILL.md` frontmatter declares the skill's `name` and `description`, which the assistant uses to decide when to apply it.

## Available Skills

| Skill | Description |
|---|---|
| [`ml-instructor`](ml-instructor/SKILL.md) | Reviews ML/deep learning code for correctness, cross-references implementations against research papers, and explains issues without modifying code. |

## Adding a New Skill

1. Create a new folder under `skills/` named after the skill (e.g., `my-skill/`).
2. Add a `SKILL.md` file with a YAML frontmatter block:
   ```yaml
   ---
   name: my-skill
   description: >
     One or two sentences describing when this skill applies.
   ---
   ```
3. Write the skill body: domain knowledge, step-by-step workflows, rules, and examples.
4. Register the skill in the assistant's configuration so it knows when to load it.
5. Add a row to the table above.
