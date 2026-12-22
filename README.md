# Heza skills for Claude

Four free skills that teach Claude to track your calories, log your lifting, coach your running and review your week. They work with [Heza](https://heza.app), a free tracker that keeps your food, weights, runs, sleep and recovery in one place.

Heza keeps the log. Claude does the reading, the estimating and the talking. The skills are the method in between: how to log a plate from a photo without missing the oil, when to ask how hard a set felt, why next week should start from the week you really had.

## The skills

| Skill | You say | What happens |
|---|---|---|
| `heza-calorie-tracker` | "Lunch was a chicken wrap and an apple juice" | Each food is logged with calories and macros, and you get what's left for the day |
| `heza-workout-tracker` | "Squat 80 kg: 8, 8, 7. What's next?" | Your sets are logged as you go, and Heza suggests your next weight from your own history |
| `heza-running-coach` | "Half marathon in April, I can run three days a week" | A week of runs built from what you have really been running, with the forecast for the days ahead |
| `heza-fitness-coach` | "Review my week" | Food, lifting, runs, sleep and weight read together, one thing to change, and next week planned |

## What you need

1. A free Heza account from [my.heza.app](https://my.heza.app). No subscription needed.
2. The Heza connector in your assistant. In Claude, open [Heza in Claude's connector directory](https://claude.ai/plugins/id/plugin_019xmTtuZ6sEpEGG239nX3iH) and press Connect. It works on Claude's free plan. In ChatGPT, Heza is in the plugin directory. In another assistant, add `https://my.heza.app/api/mcp` as a custom connector.

Without the connector the skills still load, and they will tell you how to add it.

## Install

### Claude

Add the skill on the web or in the desktop app. It then works on your phone too.

1. In Claude's settings, under [Capabilities](https://claude.ai/settings/capabilities), switch on **Code execution and file creation**. Skills need it, on every plan, the free one included.
2. Download the skill you want from the [latest release](https://github.com/jokassis/heza-skills/releases/latest). Each skill is one ZIP file.
3. In Claude, open [your skills](https://claude.ai/customize/skills/yours), choose **Add**, then **Upload skill**, and pick the ZIP.
4. Turn the skill on.

### Claude Code

```sh
claude plugin marketplace add jokassis/heza-skills
claude plugin install heza-skills@heza
```

This adds the four skills and the Heza connector together. Sign in to Heza when Claude Code asks. If Heza is already connected in your Claude account, you can skip that sign-in.

### Other assistants

The skills follow the [Agent Skills](https://agentskills.io) format, so tools that read it can use them too:

```sh
npx skills add jokassis/heza-skills
```

Add `https://my.heza.app/api/mcp` as a connector in that tool as well.

## What data they send

The skills are plain text instructions. They contain no code and send nothing anywhere.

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
