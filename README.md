# Anti-AI Design (Lite)

An agent skill that stops Claude Code, Codex and Grok Build (formerly Cursor) from shipping the same AI-looking web page: the cream background with one italic serif word, the pill badge above a centered headline, three icon cards, 01 / 02 / 03 labels.

It does two things. It makes the agent start from references and a real visual idea, and it names the 19 default styles coding agents fall back on, each with what to do instead. Removing the defaults alone gives you a lifeless page, so the skill also holds the agent to a quality bar.

[Русская версия](README.ru.md)

![Same brief, two fresh Claude agents: 11 recognizable AI tells without the skill, 0 with it](docs/coffee-before-after.png)

Same brief, word for word, two fresh Claude agents, HTML, CSS and SVG only. The right one had the skill installed (the Pro edition; the red marks come from its in-browser audit). [Second example](docs/devtool-before-after.png).

## Install

**Claude Code.** Install it as a plugin:

```
/plugin marketplace add Brenneise/anti-ai-design
/plugin install anti-ai-design@anti-ai-design
```

Or copy the `anti-ai-design` folder to `~/.claude/skills/` (all projects) or to `.claude/skills/` in one project.

**Codex.** Copy the folder to `~/.codex/skills/` and add the lines from `install/AGENTS.md-snippet.md` to your `AGENTS.md`.

**Grok Build (formerly Cursor).** Copy the folder to `.cursor/anti-ai-design/` in your project and put `install/anti-ai-design.mdc` into `.cursor/rules/`.

Then ask: "Build <page> with the anti-ai-design skill and show me four directions first."

For the Russian edition, use `ru/anti-ai-design` instead.

## What's in Lite, what's in Pro

| | Lite (this repo) | [Pro](https://brenneise.gumroad.com/l/anti-ai-design?utm_source=github&utm_medium=readme&utm_campaign=launch) |
| --- | --- | --- |
| Workflow: references, four directions, token plan, critique loop | Yes | Yes |
| Quality bar (`quality.md`) | Yes | Yes |
| 19 recognizable tells with what to do instead | Yes | Yes |
| 86 rule cards: what it looks like, where to find it in the code, what to do, when it's acceptable, how to verify | | Yes |
| `scan-code.mjs`: scans your source for 60+ rules and prints file and line | | Yes |
| `audit-page.js`: in-browser audit of contrast, loaded fonts, type and radius scales, hidden content, phone overflow and lifeless pages, with marked rule IDs | | Yes |
| Example page with 20+ flagged patterns, sources for every rule, updates | | Yes |

Lite works on its own: the agent counts the tells by eye and runs the critique loop. Pro adds the cards and the scripts that check the result for it.

## License

MIT, see `LICENSE`. The Pro edition has its own license.
