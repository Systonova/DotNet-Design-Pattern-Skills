# .NET Design Patterns Claude Skill Package

This repo is a Claude Code skill package + plugin: 27 deterministic skills for the
Gang-of-Four and related design patterns in C# 13 / .NET 10, mirroring the
[DotNetTutorials Design Patterns course](https://dotnettutorials.net/course/dot-net-design-patterns/).

## Ground rules for editing skills

- Every skill obeys [docs/DOTNET-PATTERN-ADAPTATION-SPEC.md](docs/DOTNET-PATTERN-ADAPTATION-SPEC.md).
  Read it before changing any skill.
- C# only, C# 13 / .NET 10. Every code example must mentally compile (correct usings,
  access modifiers, types). Prefer modern idiom: `record`, `sealed`, file-scoped
  namespaces, primary constructors, nullable reference types, pattern matching.
- Teach BOTH the classic GoF form AND the idiomatic-.NET form, and recommend the
  idiomatic one where it supersedes the textbook form.
- Cover EVERY dotnettutorials sub-topic for the pattern (see the spec §7). Do not drop
  Simple Factory, Fluent Interface, Shallow/Deep Copy, the Singleton variants, the
  seven Proxy kinds, IoC, or Generic Repository.
- SKILL.md < 500 lines; heavy content in `references/{methods,examples,anti-patterns}.md`.
- Frontmatter: folded scalar `>`, starts with "Use when", includes a `Keywords:` line
  that mixes the pattern name, intent phrases, and problem-shapes a user types without
  knowing the pattern.
- Skills live flat in `skills/<name>/` so the Claude Code plugin auto-discovers them.

## Structure

```
skills/dotnet-pattern-<category>-<pattern>/
  SKILL.md
  references/{methods,examples,anti-patterns}.md
.claude-plugin/{marketplace.json, plugin.json}
docs/DOTNET-PATTERN-ADAPTATION-SPEC.md
INDEX.md  README.md  INSTALL.md  CHANGELOG.md  package.json  agents/openai.yaml
```

## Catalogs to keep in sync when adding/removing a skill

`package.json` (`agents.skills[]`), `.claude-plugin/marketplace.json`, `INDEX.md`,
`README.md` counts, `agents/openai.yaml`.
