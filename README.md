# NSU Canvas skill for Claude

Ask Claude about your **North South University Canvas** in plain language:

- "Any upcoming quizzes?"
- "What's due this week?"
- "What are my grades, and what do I need on the final?"
- "Catch me up on announcements."
- "When is the CSE273 final, according to the syllabus?"

Every deadline question also checks course **announcements**, because NSU instructors often announce quizzes, exams and date changes there instead of creating Canvas items.

## What you need

- The **Claude desktop app** (Mac or Windows), with the built-in browser available.
- Skills turned on in your Claude account.
- Your NSU Canvas account (`@northsouth.edu`).

## Install

1. Download **[`nsu-canvas.zip`](https://github.com/Aaban-Saad/nsu-canvas-skill/raw/main/nsu-canvas.zip)**. Don't unzip it.
2. In Claude, open the Skills section of your settings and upload `nsu-canvas.zip`.
3. In the Claude desktop app, ask: **"any upcoming quizzes?"**
4. The first time, Claude opens Canvas in its built-in browser. Sign in there with your NSU Google account when asked. You only need to do this once, until the session expires.

To update to a newer version later, upload the new ZIP the same way.

## Privacy and safety

- **No access token.** The skill uses your normal Canvas sign-in in the Claude app's built-in browser. You never create or paste a token or password.
- **Your data stays yours.** Canvas data goes only between your browser and your own Claude conversation. Nothing is sent to the author of this skill or anywhere else.
- **Read-only.** It never submits work, posts, replies, deletes, marks items done or changes settings, and it never opens or starts a quiz attempt. It asks before downloading files.
- Type your password only on the Google sign-in page in the browser pane, never in the chat.

## Troubleshooting

| Problem | Fix |
|---|---|
| Claude asks you to sign in | Your Canvas session expired. Sign in again in the browser pane. |
| The browser pane is hidden | In the desktop app, press Cmd+Shift+B (Mac) or Ctrl+Shift+B (Windows). |
| It doesn't work from your phone | The skill runs through the desktop app's browser, so your computer must be on, online, with the Claude desktop app open. |
| Old semesters show up | The skill keeps only courses whose term hasn't ended. Ask about a past term by name if you want it. |
| A course shows a 404 for quizzes or files | That course has the area turned off. This is normal. |

## Using it at another university

Edit `nsu-canvas/SKILL.md`: replace `northsouth.instructure.com` with your school's Canvas address and `Asia/Dhaka` with your time zone, then zip the `nsu-canvas` folder and upload it.

## Files

```
nsu-canvas/
  SKILL.md        the skill Claude follows
nsu-canvas.zip    the same folder, zipped and ready to upload
```

## License

[MIT](LICENSE). Unofficial; not affiliated with North South University or Instructure. Uses the public [Canvas LMS REST API](https://developerdocs.instructure.com/services/canvas).
