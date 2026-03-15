# Skills

Custom instructions written to `~/.claude/skills/{name}/SKILL.md` on container start. Claude Code discovers them automatically.

Each skill has a `description` and a `content` body (the SKILL.md text). Skills can also include additional `files` (base64-encoded) written alongside the SKILL.md in the skill directory — useful for scripts or configs the skill references. Removed skills have their directories cleaned up on the next container start.
