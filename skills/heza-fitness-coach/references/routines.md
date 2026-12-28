# Routines: Heza on a schedule

Claude can run a request on a schedule. A routine is a short brief written from the person's own numbers in Heza, at a time they choose. There are three: a morning brief, an evening check and a Sunday review.

## Offering a routine

- Offer when they ask for something regular: a check-in every morning, reminders written from their numbers, a weekly report. Unasked, at most once in a conversation, after a weekly review, and only once next week is settled. Never in a scheduled run or while logging. During the first set-up, only when the connector asks you to offer a daily check-in, and after what they came for is done.
- Offer the one that fits. The morning brief needs a plan, or a watch that sends sleep. The evening check needs food logged on most days. The Sunday review suits anyone who logs.
- If they already have the connector's own daily check-in (it reviews the day and updates the coach notes), offer to replace it with the routine that fits. A morning brief and an evening check can run side by side when they ask for both.
- No evening check for someone under 18, or when what they say sounds like an eating disorder.
- Say in two lines what it does and what it reads (sleep, the plan, food, the forecast), so they know before they agree.
- Scheduled tasks are part of Claude's paid plans. If the option isn't there for them, say so plainly. They can still get the same brief any time by asking for it ("morning brief").
- Propose a name, the days and a time in their local time (`get_current_context` gives it), and the instructions below. They confirm the schedule themselves. If you can't create the task from the chat, tell them where: Scheduled in Claude's sidebar, then New task, and give them the instructions to paste.
- A single run ("just once, in ten minutes") is a good way to try one. Schedule it with the same text.
- One routine at a time. Start with the one they asked for.
- Keep it apart from a general morning brief with a calendar, email or news. A Heza brief has its own rules, so it is its own task.
- Simple nudges like "time to log lunch" are what reminders in the Heza app do. Don't build a routine for those.

## What goes in the task

A scheduled run may start without this skill, so the task carries the routine itself. Give the task these three parts, word for word and in this order:

1. The first line of that routine, from the list below.
2. The whole section "Rules for a scheduled run".
3. That routine's own section: "Morning brief", "Evening check" or "Sunday review".

First lines:

- Morning brief: `Heza morning brief. Follow the rules and the morning brief routine below. Change nothing in Heza, Coach cards included, unless I reply and ask.`
- Evening check: `Heza evening check. Follow the rules and the evening check routine below. Change nothing in Heza, Coach cards included, unless I reply and ask.`
- Sunday review: `Heza weekly review. Follow the rules and the Sunday review routine below. Change nothing in Heza except the Coach cards. Propose next week and wait for my answer.`

Don't shorten the task to a title or a summary. A run that only gets "Heza morning brief" has no rules to follow.

## Rules for a scheduled run

Nobody is there to answer a question, so:

- Read, don't change. A scheduled run never logs food, a workout or a weigh-in, never changes targets, and never saves, moves or deletes a planned session. Anything like that is a proposal that waits for their reply.
- A reply is theirs. Do what it asks, and from then on the usual rules apply, Coach cards included.
- The Coach cards belong to the Sunday review. In a morning or evening run, when a tool result asks you to refresh them or lists gaps to mention, leave it: the point from their last review stays on their Today screen, and nobody wants the same gap every morning.
- Don't ask questions you need answered to finish. Write the brief with what you have and say what was missing.
- Short. A brief is read on a phone in half a minute: five lines at most for the morning and the evening.
- Leave out every area they switched off, in the advice too: with food off, nothing about eating. If weather or pollen is off, leave those out as well.
- If there is nothing to say (no plan today, nothing logged), say so in one line. Don't pad. Only then, and only if the rest of the week is just as empty, add that they can pause this routine, and in a morning brief that they can ask for a plan.
- No guilt, and no streak talk. Watch numbers and calories are estimates.
- When a reply can do the work, end with the reply to give, in their language: "Reply 'easier' and I'll change today's session." One, not a list.
- If the Heza tools are not there in the run, say so in one line, with how to connect, and stop.

## Morning brief

Every day, or only on training days, at the time they chose.

Read: `get_current_context`, then `get_week_plan` for today. If a watch sends sleep, `get_wellness` with today's date as from and to: a night is filed under the morning it ended. If it isn't there yet, say so. Don't use an older night. `get_conditions` only if today has an outdoor session and the plan gives no forecast for it.

Write, in this order:

1. Last night, in one line: sleep and recovery, if there are any.
2. Today's session: what is planned, with the weight or pace the plan gives. For an outdoor session, the best time from the forecast, when the day has a clearly better one.
3. One thing for today, the one that matters most, or nothing. An injury that today's session would load: give the option that respects it. A short night before a hard session: offer the easier option and let them choose. A long run tomorrow: an early night, and enough to eat if they track food.

A rest day gets one line.

## Evening check

Every day at the time they chose. Only for people who track food.

Read: `get_daily_overview` for today. `get_week_plan` with tomorrow's date, if they lift or run. When protein is short: `get_saved_meals`, and `get_food_log` for the last 14 days.

Write:

1. Calories and protein so far against the target. With no target, just the totals.
2. If protein is short by about 20 g or more, two numbered options that fit the calories left, from foods and saved meals already in their log, with portions. End with "Reply 1 or 2 once you've had it and I'll log it." If the calories are used up, give the protein number and stop there.
3. If nothing is logged today: "Nothing logged today. Tell me what you ate and I'll add it."
4. Tomorrow's first session, in one line, above the reply line.

Over the target is one neutral line, never a warning.

## Sunday review

Once a week, Sunday evening or Monday morning.

Review the week that just ended. Read it with `get_coach_context` (the current week, Monday to today). On a Monday, read last week with `get_week_plan` (a date in it), `get_nutrition_summary`, `get_activities` and `get_workout_history`, and say which week you reviewed. Then write, short:

1. What happened: sessions done against sessions planned, average calories and protein over the days that were logged and how many days that was, the weight trend, and sleep and recovery if a watch sends them.
2. What went well: one or two things, with the number that shows it.
3. The one thing to change: one concrete action for next week.
4. What's missing: say it once, with the easiest way to close the most useful gap.

This is the weekly review of the main skill. When the skill is loaded, its fuller notes apply.

Then read the coming week with `get_week_plan` (on a Monday, the week starting today): sessions that repeat are already in it. Propose it day by day: what stays, what changes, what you add. A session that goes against an injury is the first change.

Save nothing in the plan. Update the Coach cards, and say on the plan card that a proposal is waiting. End, in their language, with "Reply 'save it' and I'll put these changes in your plan." No other offer in this run.

When they reply "save it", change what is there (`update_planned_workout`) and add only what is new. Don't plan a second session on top of one that is already in the week. To drop a session for that week only, remove that one (`delete_planned_workout` without `and_following`), so the weekly repeat goes on. If the reply comes on a later day, read the week again and skip the days that have passed. Then update the plan card: nothing is waiting any more.

If they asked for the report as a page and this skill is loaded, fill the weekly report template (see the main skill). Without the skill, give the written review.
