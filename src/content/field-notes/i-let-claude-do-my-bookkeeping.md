---
title: "I let Claude do my bookkeeping"
description: "My mentors always told me to write down my achievements. My notebook did not survive. So I built a weekly task with Claude that keeps track of my work for me, and it turned out to help my 1:1s too."
date: 2026-11-29
tags: [AI workflows, career, automation]
---

From my mentors, I have always heard that I should be writing down my achievements and tracking the impact of my work. Before AI, I used a notebook, but it got messy, I got lazy, or I simply forgot. Then, when I needed to look back or remind myself of what I was proud of, I had no idea. Somewhere in that notebook there is probably a great story about something I shipped in April, next to a grocery list.

And what is a better use case for AI than a regular, slightly boring task that I keep failing at?

So I built a task with Claude that does the bookkeeping for me.

## Deciding what to keep track of

Before building anything, I tried to figure out what is actually worth remembering. My first list was: compliments, feedback, GitHub activity, technical decisions, interpersonal wins, and ideas that were accepted or rejected. The rejected ones felt strange to include, but I wanted them in, because "I proposed this and we decided not to do it" is also a decision I was part of.

I am also moving towards product management, so I looked into how people define success for a product manager online. Most of what I read came back to the same few things: owning a problem end to end, making a call and closing the loop, and having a number to show for it. That gave me a second filter. A line that says "fixed a bug" is fine, but a line that says what changed for which users is much better.

## How it works

The system runs every Monday morning, and it takes me about 10 minutes to review. It collects the week from three places:

- **GitHub.** It lists the pull requests I merged in the last seven days and reads the title, the description and the diff. The diff is important because my PR titles are often too modest, or too vague, or written at 7 pm.
- **My email.** A lot of my non-technical work leaves a trail in my inbox: follow-ups after a meeting, outreach after an event, a proposal I sent to a partner, a thread where we decided something.
- **My weekly done list.** Some things leave no trail at all, like helping a colleague or a good conversation at an event, so I keep a short list during the week and the task picks it up.

I kept the logging as simple as possible. Every entry is one line:

```
date | tags | what happened, in one plain line | evidence | stage
```

Honestly, my log is not super readable. It is a long list of lines with pipes in them. But that was on purpose, because when I need it for a review or a conversation, Claude can format it for me. The reason I chose this was to keep the log objective and data focused. If I write the nice version right away, I start selling to myself, and then I cannot trust my own log anymore.

A few rules make it work. Tags are things like `swe`, `product`, `data/measurement`, `ops` and `process`. The "stage" is where honesty comes in: shipped, groundwork, partial, reverted. And Claude is not allowed to invent an outcome. If a line has no "so what", it asks me instead of making one up. It also deletes the word "just" every time I write "I just fixed...", which I apparently do a lot.

## The part I did not plan: measuring things later

After a few weeks I noticed a pattern. I would ship something, write "will check the numbers in a month", and of course never check. So I added a small section to my PR descriptions:

```
## Follow-ups
- [ ] action: run the backfill once this is in prod
- [ ] measure: generation failure rate | posthog: generation events | baseline: 4 weeks | check: +6 weeks
```

A second Monday task reads these sections. It finds out when each PR actually reached production by looking for the first published release that mentions it, and when a measurement is due, it queries our analytics for a window before and a window of the same length after. It writes down the sample size and whether something else could explain the change, like another release or a holiday, because I learned quickly that a nice-looking number from 40 people is not a result.

Then it posts the result as a comment on the PR and ticks the checkbox. The comment starts with a hidden marker, so the task knows what it already reported and does not spam the PR every week. I also kept its permissions small: it can comment on my PRs, tick a box and email me, and that is it. I did not want to wake up on a Monday to find it had merged something.

## The unexpected win: my 1:1s

In the long run, the goal was to remember everything. That works. But an unexpected positive outcome was that I always come into my 1:1 with my manager with a fresh, impact-focused memory of the week.

The task also writes two or three spoken sentences about the most interesting themes, with no PR numbers and nothing technical, because my manager does not need to hear about my migrations. Something like: "Last week I finished the lesson creation improvements, so creating a lesson now checks what the learner wants first. I also fixed how recommendations work, so people see lessons that fit them better." Before this, I used to start my 1:1s with "hmm, what did I do last week?", which is not a great look.

## What surprised me

When I counted the tags, my work was split almost evenly between product and engineering. I thought I was mostly writing code. Adding the email and done-list lines (partner meetings, events, case studies) made the product side even bigger, and none of it would have shown up if I only looked at GitHub.

I am still changing this system almost every month, so it is definitely not finished. But for the first time, when I ask myself "what am I proud of from this autumn?", I actually have an answer, and it is not on page 34 next to a grocery list.
