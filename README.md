# Heza skills for Claude

Four free skills that teach Claude to track your calories, log your lifting, coach your running and review your week. They work with [Heza](https://heza.app), a free tracker that keeps your food, weights, runs, sleep and recovery in one place.

Heza keeps the log. Claude does the reading, the estimating and the talking. The skills are the method in between: how to log a plate from a photo without missing the oil, when to ask how hard a set felt, why next week should start from the week you really had.

## The skills

| Skill | You say | What happens |
|---|---|---|
| `heza-calorie-tracker` | "Lunch was a chicken wrap and an apple juice" | Each food is logged with calories and macros, and you get what's left for the day. Tonight's dinner or tomorrow's meals can go in ahead |
| `heza-workout-tracker` | "Squat 80 kg: 8, 8, 7. What's next?" | Your sets are logged as you go, and Heza suggests your next weight from your own history |
| `heza-running-coach` | "Half marathon in April, I can run three days a week" | A week of runs built from what you have really been running, with the forecast for the days ahead |
| `heza-fitness-coach` | "Review my week", "Send me a Heza brief every morning" | Food, lifting, runs, sleep and weight read together, one thing to change, and next week planned. As a page if you like, or on a schedule (scheduled tasks need a paid Claude plan) |

## What you need

1. A free Heza account from [my.heza.app](https://my.heza.app). No subscription needed.
2. The Heza connector in your assistant. In Claude, open [Heza in Claude's connector directory](https://claude.ai/plugins/id/plugin_019xmTtuZ6sEpEGG239nX3iH) and add Heza with the button at the top. It works on Claude's free plan. In another assistant, add `https://my.heza.app/api/mcp` as a custom connector.

Without the connector the skills still load, and they will tell you how to add it.

## Install

### Claude

Each skill is one ZIP file in the [latest release](https://github.com/jokassis/heza-skills/releases/latest). Download the ones you want. Anthropic's guide shows where to add a skill in Claude: [how to use skills](https://claude.com/docs/skills/how-to).

### Claude Code

```sh
claude plugin marketplace add jokassis/heza-skills
claude plugin install heza-skills@heza
```

This adds the four skills and the Heza connector together. You sign in to your own Heza account before the connector can read or save anything.

### Other assistants

The skills follow the [Agent Skills](https://agentskills.io) format: each one is a folder with a `SKILL.md` file, in [skills/](skills). A tool that reads that format can load them from there. Add `https://my.heza.app/api/mcp` as a connector in that tool as well.

## What data they send

The skills are plain text instructions, plus one page template for the weekly report. The template draws the page on your own screen. Nothing in the skills sends anything anywhere.

The Heza connector is what reads and writes data: your own Heza account, after you sign in and allow it. Your assistant sees only your account. How Heza handles your data is on [heza.app/privacy](https://heza.app/privacy).

## Good to know

- Calories, portions from photos and watch numbers are estimates. The skills say so.
- They are not medical advice. For pain that doesn't settle, an illness or an eating disorder, please talk to a professional.
- Heza has no AI of its own and adds no AI fee. You use the assistant you already have.

## Questions and ideas

Write to us at team@heza.app, or open an issue here. We read every message.

We're a small team, building Heza with Claude's help.

Train hard. Let your AI overthink it.

## License

MIT. See [LICENSE](LICENSE).
