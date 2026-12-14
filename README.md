# AI Skills

This repository contains reusable instructions for AI agents. Each skill lives in its own folder and has a `SKILL.md` file.

## Available skills

### conventional-commits

Use this skill when you name a branch, write a commit message, or prepare a pull request. It defines naming rules based on Conventional Commits and `@commitlint/config-conventional`.

Read [conventional-commits/SKILL.md](conventional-commits/SKILL.md).

## Use instructions across projects

The root [AGENTS.md](AGENTS.md) applies to this repository. For Copilot sessions across projects on this machine, copy the instructions you want into `~/.copilot/copilot-instructions.md`.

If that file already exists, add the instructions to it instead of overwriting it. Adapt repository-specific paths and rules before you use them in other projects.

## Install a skill

If your agent reads skills from `~/.agents/skills`, copy the skill folder into that directory:

```sh
cp -R conventional-commits ~/.agents/skills/
```

## Add a skill

Add a folder for the skill. Put its instructions in a `SKILL.md` file. Give the skill a name and a short description in the file's frontmatter.
