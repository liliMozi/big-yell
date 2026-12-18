# Big Yell, version 0.1

**English** · [简体中文（大口喷理论）](README.zh-CN.md)

A skill that turns a bold ask ("make this 100x faster!") into a goal an agent can actually reach.

The Big Yell Theory: a big, loud goal makes an agent stop patching and start rethinking. A yell alone thrashes, though. The skill gives the yell what it needs, in five stages:

1. **Floor.** Compare the current number with the physical limit. A huge gap means there is room. A small gap means stop.
2. **Delusional goal.** One bold number, sized by that gap.
3. **Map.** The field's own expert words, so the effort has somewhere to aim.
4. **Barrier.** Tests green before and after, one end-to-end test aimed at the corners this exact change could break, and paired goals so chasing one number cannot wreck the others.
5. **Measure and retry.** Real numbers before and after. If it falls short: what stopped it, pick a new route, go again.

## Layout

```text
big-yell/
  SKILL.md        the five stages and the flight plan (always loaded)
  examples.md     three worked flight plans (loaded when needed)
  README.md       this file (never needs loading)
  README.zh-CN.md Chinese documentation (大口喷理论)
  LICENSE         MIT License
```

## Install

### Codex, Antigravity, Cursor, OpenCode (`~/.agents/skills`)

```sh
# User-wide (available across every project)
git clone https://github.com/liliMozi/big-yell.git ~/.agents/skills/big-yell

# Or project-scoped (inside a single workspace)
git clone https://github.com/liliMozi/big-yell.git .agents/skills/big-yell
```

### Claude Code (`~/.claude/skills`)

```sh
# Personal skill
git clone https://github.com/liliMozi/big-yell.git ~/.claude/skills/big-yell

# Or project skill
git clone https://github.com/liliMozi/big-yell.git .claude/skills/big-yell
```

Or copy the `big-yell` folder directly into your agent's skills directory.

## Works with Pathfinder

Stage 3 uses the [Pathfinder](https://github.com/liliMozi/pathfinder) skill when it is installed, to pull the precise terms of the field. Without Pathfinder the skill still works: the agent writes the terms down itself.

## Status

Version 0.1. Not yet tested across models or on real codebases. Bold targets may land much better on some model families than on others, so try the same task on yours and compare.

## Credits

The name is a pun on the Big Bang theory: the big yell is the bold, loud prompt that starts everything. It nods to two things from late 2026: @poteto's post that prompts for coding agents "should feel a little delusional", and xQc's vibe-coding streams. Neither is affiliated with this skill or endorses it.

The floor stage borrows the "idiot index" (how much more a finished thing costs than its raw materials) described in Walter Isaacson's biography of Elon Musk.

## License

Released under the [MIT License](LICENSE).
