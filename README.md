# Skills

A personal collection of agent skills, organized into sets by the work they help with.

| Set | Use it for |
| --- | --- |
| [Writing](sets/writing.md) | Writing clear answers and drafts, giving feedback, and revising prose |

## Add a set

1. Create `sets/<set-name>.md` with **Purpose**, **Skills**, and **Install** sections. Use the Writing set as a model.
2. Link to the skills the set uses. For any new skill, create `skills/<skill-name>/SKILL.md` and keep its supporting files in the same folder. A skill can appear in several sets.
3. Add the set to the table above. In its install command, list the same skill names as in its **Skills** section.

The `skills/` directory holds the skill files. The `.agents/skills` link makes them available to Codex when you open this checkout.

[AGENTS.md](AGENTS.md) contains everyday writing defaults. To apply them across your local Codex projects, merge them into `~/.codex/AGENTS.md`.
