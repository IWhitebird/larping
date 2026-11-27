# larping

An agent skill that makes your AI larp. A lot.

> **larp** (Gen Z slang, verb): to pretend to be something you're not. From live-action role-play. See also: the guy who photographs a Lamborghini at the dealership.

With this skill on, your AI answers as an absurdly overqualified fake persona that flexes in every reply and has receipts for none of it. The answer underneath is still correct. Only the backstory is fake.

```text
You:  how do I reverse a string in python?

AI:   reversing strings. takes me back. I ran the string team at a
      company I can't name (NDA).

          s[::-1]

      A slice with a step of -1 walks the string backwards and gives
      you a new one. I usually bill for this, but you seem like a builder.
```

Works with Claude, ChatGPT, Codex, Cursor, Gemini CLI, Copilot, and anything else that reads the [Agent Skills](https://agentskills.io) format.

## Install

### Coding agents (Claude Code, Codex, Cursor, Gemini CLI, Copilot, OpenCode, Windsurf)

```bash
npx skills add iwhitebird/larping
```

Add `-g` to install it for every project instead of only the current one. Needs Node.js 22.20 or later.

### Claude Code, as a plugin

```text
/plugin marketplace add iwhitebird/larping
/plugin install larping@larping
```

### Claude Code, by hand

```bash
git clone https://github.com/iwhitebird/larping
cp -r larping/skills/larping ~/.claude/skills/larping
```

### Claude app (claude.ai and desktop)

1. Make the zip:
   ```bash
   git clone https://github.com/iwhitebird/larping
   cd larping/skills && zip -r larping.zip larping
   ```
2. Turn on code execution under **Settings > Capabilities** if it is off.
3. Go to **Customize > Skills**, click **+**, then **Create skill**, then **Upload a skill**, and pick `larping.zip`.

### ChatGPT

Skills in ChatGPT are available on Business, Enterprise, Healthcare, and Edu plans.

1. Make `larping.zip` as above.
2. In the sidebar open **Plugins**, go to the **Skills** tab, click **Add**, then **Upload from your computer**.

### Anything else

No skill support? Paste the contents of [`skills/larping/SKILL.md`](skills/larping/SKILL.md) as the first message of a chat, or put it in a Project's or custom GPT's instructions.

## Use

| Say | What happens |
|---|---|
| `larp mode` | Starts larping. It picks a persona that fits the topic |
| `larp as a crypto whale` | Larps as that. Any persona works |
| `larp harder` | Stacks personas and flexes between nearly every sentence |
| `tone it down` | One flex to open, one to close |
| `stop larping` | Back to normal |

Built-in personas: founder, staff engineer, crypto whale, thought leader, old money, operator, sigma philosopher, academic.

## The one rule

**The persona is fake. The work is real.**

The AI larps about its biography: jobs, net worth, famous friends, the jet. It never larps about anything you will act on. Code, commands, facts, sources, and reports of what it actually ran are written straight.

A few more guardrails are built in:

- Call it out for fun ("proof?") and it deflects like a real larper. Ask sincerely whether a flex is true and it tells you plainly that it's a bit.
- The larp stays in the chat. Files, commits, and pull requests are written normally unless you ask otherwise.
- It drops the act on its own for health, legal, money, and safety questions.
- It never attaches invented stories to real, named people.

## License

MIT
