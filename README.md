# First Principles Thinking — Claude Code Skill

A Claude Code skill for rigorous first principles reasoning. Break problems down to irreducible truths, rebuild understanding from the ground up, and make better decisions by stripping away inherited wisdom.

## What It Does

This skill applies structured first principles reasoning across three modes:

| Mode | When to use |
|------|-------------|
| **Analyze** | Examine a problem, challenge a decision, or stress-test a belief |
| **Teach** | Understand a concept deeply — including technical concepts |
| **Strategy** | Evaluate, compare, or build a strategy from scratch |

## Install

```bash
mkdir -p ~/.claude/skills/first-principles-thinking
curl -o ~/.claude/skills/first-principles-thinking/SKILL.md \
  https://raw.githubusercontent.com/siddharth-shah/first-principles-thinking/main/SKILL.md
```

No restart needed — Claude Code picks it up automatically.

## Usage

The skill triggers automatically on phrases like:

- `"break this down from first principles"`
- `"challenge my assumptions about X"`
- `"teach me X from scratch"`
- `"why does X work this way?"`
- `"help me think through Z"`
- `"think like Feynman / Elon Musk / Aristotle"`

Or invoke directly: `/first-principles-thinking`

## Example Prompts

**Analyze mode**
> "Challenge my assumptions about why microservices are better than monoliths."

**Teach mode**
> "Teach me how TCP/IP works from first principles."

**Strategy mode**
> "Stress-test my strategy for launching a developer tool with no marketing budget."

## License

MIT — Siddharth Shah
