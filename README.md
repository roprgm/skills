# skills

A small collection of personal Agent Skills, MIT-licensed.

Skills follow the open [Agent Skills](https://agentskills.io) format (a `SKILL.md` file with `name` + `description` frontmatter), so they work with any agent runtime that reads that format.

## Available skills

- [`full-review`](skills/full-review/) runs three independent reviews, checks fixes and prepares an open PR with evidence. Invoke explicitly with `$full-review` or `$full-review and merge`. Requires a host that can delegate to three models, isolate competing fixes across providers and manage PRs. No other skill is required.
- [`design`](skills/design/) — an opinionated, dense, neutral design language for React + Tailwind UIs. Encodes tokens, type scale, surface model, table and form conventions, and a starter `globals.css` (OKLCH, dark-first with light variant).
- [`clean-web-development`](skills/clean-web-development/) — clean, minimal, human-readable TypeScript React architecture and code style. Covers stack selection (Next.js, Vite, Vite + Convex), folder structure, imports, dependencies, and the patterns that keep a codebase pleasant to read.

## Install

### Claude Code

```sh
/plugin marketplace add roprgm/skills
/plugin install design@roprgm-skills
```

### Codex CLI

Codex reads `.agents/skills/` natively, so a manual copy is the simplest path (see *Manual* below). The repo also ships a `.codex-plugin/plugin.json` so the marketplace flow works:

```sh
codex plugin marketplace add roprgm/skills
codex plugin install roprgm-skills
```

(Check `codex plugin --help` for the exact subcommands in your version.)

### Manual (any agent that reads `.agents/skills/`)

Project-scoped:

```sh
mkdir -p .agents/skills/design
cp skills/design/SKILL.md .agents/skills/design/
```

User-global:

```sh
mkdir -p ~/.agents/skills/design
cp skills/design/SKILL.md ~/.agents/skills/design/
```

For `full-review`, copy only the skill and its invocation policy. Set `dest` to the desired installation directory.

```sh
dest="$HOME/.agents/skills/full-review"
mkdir -p "$dest/agents"
cp skills/full-review/SKILL.md "$dest/"
cp skills/full-review/agents/openai.yaml "$dest/agents/"
```

Keep personal `settings.json` files in your user installation. If you create one in a project, add its path to that project's `.gitignore` first. Invoke explicitly with `$full-review` or override defaults per run with `$full-review attempts=2 min-score=9`.

## License

[MIT](LICENSE)
