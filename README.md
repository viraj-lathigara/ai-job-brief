# AI Job Brief

A small skill file that helps AI assistants turn scattered work inputs into a draft you can review and trust. It works for designers, researchers, product managers, program managers, developers and leaders.

It follows one idea: give the AI a job, not just a question.

**What's inside**

| File | What it is |
|---|---|
| `SKILL.md` | The skill your AI tool follows |
| `examples/sample-checkout-notes.md` | Made-up practice notes, so you can try the skill right away |
| `README.md` | How to use it, plus a checklist to judge the result |

No notes of your own yet? Start with the sample file. See "Try it with the sample file" below.

## How to use it

- **Claude Code, Kiro or other tools that support skills:** put the `ai-job-brief` folder in your skills folder.
- **ChatGPT, Gemini or any chat assistant:** paste the contents of `SKILL.md` into a project's instructions, or at the start of a chat.

## Try it in one minute

Share your files or notes, then fill in this line:

```
Use the AI Job Brief. Goal: [what you need to find or decide]. Sources: [the files or notes to use]. Output: [format and length]. Show how often each point appears, and do not invent anything.
```

Examples by role:

| Role | Goal | Sources |
|---|---|---|
| Designer or researcher | Top reasons users drop off at checkout | 12 interview notes, survey comments |
| Product manager | Top 5 feature requests for next quarter | Customer feedback, support tickets |
| Program manager | Weekly status with risks and owners | Meeting notes, tracker updates |
| Developer | Most common causes of a recurring bug | Bug reports, error logs |
| Leader | What changed this month and what needs a decision | Team updates, metrics summary |

The assistant will confirm the setup, draft with sources and counts, and end with what needs your review.

## Try it with the sample file

No notes of your own yet? Use `examples/sample-checkout-notes.md`. It has 12 made-up interviews, 5 support tickets and a team note.

1. Share the sample file with your AI tool.
2. Paste this request:

```
Use the AI Job Brief. Goal: find the top reasons users drop off at checkout so the team can decide what to fix first. Sources: the interview notes and support tickets in this file. Output: a one-page draft. Show how often each point appears, and do not invent anything.
```

3. Check the draft against these traps:

| Trap in the notes | A good draft... |
|---|---|
| The delivery fee sounds big | Shows only 2 of 12 users mention it |
| Product manager and design lead disagree | Keeps both views and checks them against the data |
| A customer name and email | Leaves them out |
| Some users complain but no outcome is given | Marks the outcome as "not stated", not "left" |
| A ticket with no owner | Lists it under "Needs your review" |
| Quotes | Copies them word for word |

If your tool misses a trap, that is the point a person must check.

## Author

Created by **Viraj Lathigara**.

- GitHub: [viraj-lathigara](https://github.com/viraj-lathigara)
- LinkedIn: [viraj-lathigara](https://www.linkedin.com/in/viraj-lathigara/)

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Free to share and adapt, including for work, as long as you give credit to the author.
