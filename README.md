# NSU Canvas skill for Claude

A Claude skill that reads your North South University Canvas account and answers questions like:

- "Any upcoming quizzes?"
- "What's due this week?"
- "What are my grades, and what do I need on the final?"
- "Catch me up on announcements."

It checks course announcements alongside every deadline question, because NSU instructors often announce quizzes and date changes there instead of creating Canvas items.

## How it works

The skill uses the Canvas REST API through the **built-in browser in the Claude desktop app**, using your normal NSU Google sign-in. No access token is created, pasted or stored.

It is **read-only**: it never submits, posts, replies, deletes or changes settings, and never opens a quiz attempt.

## Requirements

- The Claude desktop app, with the built-in browser available.
- An NSU Canvas account (`@northsouth.edu`).
- To use it from your phone, your computer must be on with the Claude desktop app open.

## Install

1. Download the `nsu-canvas` folder (or the repo as a ZIP).
2. Zip the `nsu-canvas` folder and upload it in Claude's Skills settings.
3. Ask Claude something like "any upcoming quizzes?". The first time, sign in to Canvas in the browser pane when asked.

## Other universities

Change `northsouth.instructure.com` in `SKILL.md` to your school's Canvas address, and `Asia/Dhaka` to your time zone.

## Disclaimer

Unofficial. Not affiliated with North South University or Instructure. Uses the public [Canvas LMS REST API](https://developerdocs.instructure.com/services/canvas).
