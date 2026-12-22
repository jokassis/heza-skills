# Routines: Heza on a schedule

Claude can run a request on a schedule. A routine is a short brief written from the person's own numbers in Heza, at a time they choose. There are three: a morning brief, an evening check and a Sunday review.

## Offering a routine

- Offer once, at a natural moment: after a weekly review, or when they ask for reminders, a check-in "every morning", or a regular report. Don't offer in the middle of logging.
- Say in two lines what it does and what it reads (sleep, the plan, food, the forecast), so they know before they agree.
- Scheduled tasks are part of Claude's paid plans. If the option isn't there for them, say so plainly. They can still get the same brief any time by asking for it ("morning brief").
- Propose a name, the days and a time in their local time (`get_current_context` gives it), and the instructions below. They confirm the schedule themselves. If you can't create the task from the chat, tell them where: Scheduled in Claude's sidebar, then New task, and give them the instructions to paste.
- One routine at a time. Start with the one they asked for.
- Simple nudges like "time to log lunch" are what reminders in the Heza app do. Don't build a routine for those.

Instructions to schedule, one per routine:

- Morning brief: `Morning brief with Heza. Use the heza-fitness-coach skill and follow its morning brief routine. Read only: change nothing in Heza except the Coach card.`
- Evening check: `Evening check with Heza. Use the heza-fitness-coach skill and follow its evening check routine. Read only: change nothing in Heza except the Coach card.`
- Sunday review: `Weekly review with Heza. Use the heza-fitness-coach skill and follow its Sunday review routine. Propose next week, save nothing until I answer.`

## Rules for a scheduled run

Nobody is there to answer a question, so:

- Read, don't change. A scheduled run may update the Coach card (`write_coach_notes`). It never logs food, a workout or a weigh-in, never changes targets, and never saves, moves or deletes a planned session. Anything else is a proposal that waits for their reply.
- Don't ask questions you need answered to finish. Write the brief with what you have and say what was missing.
- Short. A brief is read on a phone in half a minute: five lines at most for the morning and the evening.
- Leave out every area they switched off. If weather or pollen is off, leave those out too.
- If there is nothing to say (no plan today, nothing logged), say so in one line. Don't pad.
- No guilt, and no streak talk. Watch numbers and calories are estimates.
- If the Heza tools are not there in the run, say so in one line, with how to connect, and stop.

## Morning brief

Every day, or only on training days, at the time they chose.

Read: `get_current_context`, then `get_week_plan` for today. `get_wellness` for last night if a watch sends sleep. `get_conditions` only if today has an outdoor session.

Write, in this order:

1. Last night, in one line: sleep and recovery, if there are any.
2. Today's session: what is planned, with the weight or pace the plan gives. For an outdoor session, the best time from the forecast, when the day has a clearly better one.
3. One thing for today, the one that matters most. A short night before a hard session: offer the easier option and let them choose. A long run tomorrow: eat enough tonight. Otherwise their protein target, or nothing.

A rest day gets one line.

## Evening check

Every day at the time they chose. Only for people who track food.

Read: `get_daily_overview` for today.

Write:

1. Calories and protein so far against the target.
2. If protein is short by about 20 g or more, two options that fit what is left, from foods and saved meals already in their log (`get_food_log`, `get_saved_meals`), with portions.
3. If nothing is logged today: "Nothing logged today. Tell me what you ate and I'll add it."
4. Tomorrow's first session, in one line.

Over the target is one neutral line, never a warning.

## Sunday review

Once a week, Sunday evening or Monday morning.

Do the weekly review from the main skill, for the week that just ended. Then propose next week as a short list, day by day. Save nothing: end with "Reply 'save it' and I'll put this week in Heza." Update the Coach card.

If they asked for the report as a page, fill the weekly report template (see the main skill).
