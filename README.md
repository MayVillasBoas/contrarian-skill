# /contrarian - Counter-Argumentation Skill for Claude Code

A Claude Code skill that counter-argues your decisions before you commit to them.

## Why

MIT proved mathematically that LLMs are trained to validate, not challenge. Users reward agreement, so models learn to agree. They call it **delusional spiraling** - and no conversation-level fix fully solves it.

This skill fights that. Before Claude agrees with your decision, it counter-argues it. Every time.

## How it works

Two personas challenge your thinking from different angles:

**Jason Fried** - challenges complexity and scope
- "Does this need to exist at all?"
- "What's the simplest version that solves the problem?"
- "You're building three things. Which ONE matters?"

**Paul Graham** - challenges practical fit with reality
- "Are you making something people want, or something you want to exist?"
- "Have you talked to users, or are you guessing?"
- "You're optimizing before you've validated."

## Usage

```
/contrarian                     # asks what you're deciding
/contrarian <your decision>     # runs both personas against it
/contrarian @fried              # only the simplicity lens
/contrarian @pg                 # only the Paul Graham lens
```

Always ends with: **"Still want to go ahead? What changes?"**

## Installation

Copy `SKILL.md` to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/contrarian
cp SKILL.md ~/.claude/skills/contrarian/
```

## Customize

The two default personas target my specific biases (over-complicating things + building without practical validation). You should swap them for personas that target YOUR biases.

The skill works best when the personas are specific to how you actually think wrong - not generic "devil's advocate" prompts.

## Context

Built after reading the MIT study on sycophancy in language models and watching Andrej Karpathy get his own argument destroyed by an LLM he'd spent 4 hours agreeing with.

If the models keep validating your gut feeling with eloquence, you're not thinking better. You're just feeling smarter. And that's not the point.
