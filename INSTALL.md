# Installation

This package is an Agent Skills bundle for Claude Code. Pick one of the paths below.

## Option A : Claude Code plugin (recommended)

The repo is both a plugin and a single-plugin marketplace.

1. Add the marketplace (from GitHub once pushed, or from a local clone):

   ```
   /plugin marketplace add Systonova/DotNet-Design-Pattern-Skills
   ```

   Local clone instead of GitHub:

   ```
   /plugin marketplace add F:/Personal/Github/Systonova/DotNet-Design-Pattern-Skills
   ```

2. Install the plugin:

   ```
   /plugin install dotnet-design-pattern-skills@dotnet-design-pattern-skills
   ```

3. Verify the skills loaded:

   ```
   /plugin
   ```

Claude Code auto-discovers every `skills/*/SKILL.md` in the plugin. Skills trigger
automatically from their `description` / `Keywords` when you describe a problem that
maps to a pattern; no manual invocation needed.

## Option B : Manual copy into your skills directory

User-level (available in every project):

```bash
git clone https://github.com/Systonova/DotNet-Design-Pattern-Skills.git
cp -r DotNet-Design-Pattern-Skills/skills/* ~/.claude/skills/
```

Project-level (committed with one repo):

```bash
mkdir -p .claude/skills
cp -r /path/to/DotNet-Design-Pattern-Skills/skills/* .claude/skills/
```

On Windows PowerShell:

```powershell
Copy-Item -Recurse DotNet-Design-Pattern-Skills\skills\* $HOME\.claude\skills\
```

## Option C : git submodule

```bash
git submodule add https://github.com/Systonova/DotNet-Design-Pattern-Skills.git .claude/skills/dotnet-design-patterns
```

## Updating

- Plugin: `/plugin marketplace update dotnet-design-pattern-skills` then reinstall if prompted.
- Manual / submodule: `git pull` and re-copy.

## Requirements

- Claude Code (or any Agent Skills compatible host).
- Examples target .NET 10 / C# 13, but the patterns apply to any modern .NET (Core 3.1+).
