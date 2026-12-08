# Slopsight

![Slopsight: 30 patterns that make a site look AI-made, and what to build instead](assets/banner.svg)

A skill for Claude Code (and other agents that read `SKILL.md` files) that keeps generated websites from looking AI-made.

It gives the agent a checklist of 30 patterns that have become signs of a "vibecoded" site, such as purple gradients, emoji icons, rows of three feature cards, fake testimonials and glowing blobs. For each one it says what to do instead. The agent applies the list while building and checks the result before handing it over.

## What it covers

- **Visual:** gradients, icon overuse, pure white backgrounds, rainbow colors, shadows, glassmorphism, default fonts, bento grids, uniform rounded corners, orbs, dot grids, neon and pastel palettes, hover effects, loading states.
- **Copy:** em dashes, fake testimonials, "It's not X, it's Y", vague checkmark bullets, reflexive three-tier pricing.
- **Completeness:** real product screenshots or demos, Terms of Service, Privacy Policy.

The full list is in [skills/slopsight/SKILL.md](skills/slopsight/SKILL.md).

## Install

### Claude Code plugin (easiest)

Run these two commands inside Claude Code:

```
/plugin marketplace add faisaln-source/slopsight
/plugin install slopsight@slopsight
```

Or from any terminal (this also works if you use Claude Code inside VS Code, where `/plugin` is not available):

```sh
claude plugin marketplace add faisaln-source/slopsight
claude plugin install slopsight@slopsight
```

### Claude Code, manual copy for all your projects

```sh
git clone https://github.com/faisaln-source/slopsight.git
mkdir -p ~/.claude/skills
cp -r slopsight/skills/slopsight ~/.claude/skills/
```

On Windows (PowerShell):

```powershell
git clone https://github.com/faisaln-source/slopsight.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse slopsight\skills\slopsight "$HOME\.claude\skills\"
```

### Claude Code, for one project

Copy `skills/slopsight` into `.claude/skills/` inside that project and commit it, so everyone on the team gets it.

### Other agents

`SKILL.md` is plain Markdown. Paste it into your agent's rules file (for example `AGENTS.md`, `.cursorrules` or a system prompt).

## Use

The skill loads by itself when you ask for a website, landing page, dashboard or screen. You can also call it directly:

```
/slopsight review the landing page in src/pages/index.tsx
```

## Contributing

Open an issue or pull request to add a pattern, or to argue one off the list. Each entry needs two things: what to avoid and what to do instead.

## License

MIT. See [LICENSE](LICENSE).
