# My Daily Digest

A personalized morning briefing workflow created by Yuval Cohen through a Handshake project activity, using ChatGPT with connected tools and AI-assisted iteration.

[View the project case study](https://my-daily-digest-case-study.grassisspiky.chatgpt.site)

## What it does

Runs at 6 AM America/Los Angeles and puts actionable student email and calendar items first, followed by UCSB weather, sourced political news, and one daily random number evaluated against 25 pattern badges. The briefing is designed to take under three minutes to read.

## Project background

The project started with a morning planning problem. Class changes, deadlines, and opportunities can arrive in email, while the day’s events, weather, and news live elsewhere. The digest brings them together and leads with what the reader can act on. The first working run combined relevant unread messages, a class schedule, weather, linked reporting, and a real draw. A display issue with the inline rarity bar led to a simpler display, and the current workflow provides a text meter when visuals are unavailable. [Project case study](https://my-daily-digest-case-study.grassisspiky.chatgpt.site)

## Inputs and decisions

| Input | How it is used |
| --- | --- |
| Student Gmail | Review unread messages outside Spam and Trash for actionable deadlines, changes, and relevant opportunities. Show starred mail and opportunities only when applicable. |
| Google Calendar | Read events for the full local day, link back to the source, and distinguish upcoming events from finished ones. Calendar suggestions from email need confirmed details and a user click. |
| Tomorrow.io | Show the campus-area forecast for UCSB and Isla Vista, including the high, low, and precipitation chance. Check the displayed units before converting to Fahrenheit. |
| Daily Wire and Fox News | Verify publication and event dates, attribute claims, and link directly to selected current reporting. |
| Real Random | Use one integer from 1–1,000 per local date. Reuse the recorded draw on a retry when available, and report an unavailable draw if the source fails. |

The digest is posted in ChatGPT Scheduled. The self-notification contains only the date and where to find the briefing. Before sending, the workflow checks Gmail Sent for the same subject and local date.

## Repository contents

- [`workflow.md`](workflow.md) contains reusable instructions recovered from the scheduled task. The student email is replaced with `YOUR_STUDENT_EMAIL`; dated draw history is omitted.
- [`schedule.ics`](schedule.ics) records the daily recurrence at 6:00 a.m. in `America/Los_Angeles`. Configure the task schedule in ChatGPT Scheduled.

## Setup

Install and authorize the required Gmail, Google Calendar, Tomorrow.io Weather, and Real Random connections in ChatGPT. Replace `YOUR_STUDENT_EMAIL` with your verified self address in your private task configuration. Create a scheduled task using `workflow.md`, with a daily 6 AM schedule in America/Los_Angeles. News retrieval requires web access.

This repository documents a ChatGPT scheduled workflow. It is not a standalone application, and GitHub does not run the digest. Personal email, calendar contents, credentials, and generated daily briefings are excluded.

## Behavior and boundaries

The workflow uses read-only connected-source access except for one explicitly authorized self-notification email. Suggested calendar additions require the user's click and confirmation. It discloses unavailable sources, avoids duplicate notification emails, and reuses each day's existing random draw on retries. All 25 badge predicates and their populations must be checked before scoring.

## How number rarity works

The workflow checks all 25 patterns across the integers 1–1,000 before scoring and awards every pattern the draw matches. The headline goes to the pattern with the fewest matches in that range, with alphabetical order breaking ties. For a pattern matching `count` integers, the score is `100 × (1000 − count) / 999`, rounded to one decimal place. Every exact draw has a 0.1% chance.

For example, 121 earns Palindromic square, Perfect square, Eleven rhythm, and Mirror number. Palindromic square is the headline because only three integers qualify, giving it a 99.8% score. The case study’s illustrative draw of 124 earns no badges and displays Blank canvas at 0.0%.

## Review

Check a generated briefing for source links, local-date scheduling, temperature units, all 25 badge checks, and absence of duplicate random draws or notifications. For a retry check, confirm the same local date and draw are reused and at most one matching notification appears in Sent. The badge populations can be audited independently of connected accounts by enumerating the published rules over 1–1,000.
