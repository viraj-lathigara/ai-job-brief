---
name: ai-job-brief
description: Turn scattered work inputs (notes, feedback, tickets, data, docs) into a reviewable draft. Sets up the job first, grounds every point in the sources, and flags what a person must check.
license: CC-BY-4.0
metadata:
  author: Viraj Lathigara
  source: https://github.com/viraj-lathigara/ai-job-brief
  version: "1.0.0"
---

# AI Job Brief

Use this skill when you hand an AI scattered material and want a draft you can trust and review. It works for any role: designers, researchers, product managers, program managers, developers and leaders.

Typical inputs: interview or meeting notes, customer feedback, survey comments, support tickets, bug reports, metrics, specs, status updates, emails or chat threads.

The idea in one line: give the AI a job, not just a question.

## Step 1. Set up the job

Before drafting anything, confirm these five parts. If any part is missing, ask the person for it in one short list. Do not guess.

| Part | Question to answer |
|---|---|
| Goal | What should this draft help the person do or decide? |
| Context | Which sources should be used, and which should not? |
| Constraints | What must not happen? (e.g. no invented data, internal only, no customer names) |
| Output | What should the result look like? (format, sections, length) |
| Review checks | What will the person check before using it? |

## Step 2. Read the context

- Use only the sources the person named.
- Keep track of where each point comes from, so it can be traced back.
- If sources conflict, keep both and flag the conflict. Do not pick one quietly.
- Separate what a source states from what it only suggests. A complaint is not an outcome: someone who disliked a step did not necessarily quit, churn or fail. Count an outcome only where the source says it.

## Step 3. Draft

Unless the person asked for another format, use these sections:

1. **What we know**: points backed by the sources. Tag each with its source, and show how often it appears (for example, 7 of 12 interviews, or 40 of 300 tickets).
2. **What is uncertain**: weak evidence, low counts, conflicts, open questions.
3. **Risks**: what could go wrong if the team acts on this.
4. **Recommended next steps**: clearly marked as recommendations, not findings.

Keep facts and recommendations apart. A reader must be able to tell which is which at a glance.

## Step 4. Check your own draft

Before handing back, confirm:

- [ ] Every quote is real and word for word from a source.
- [ ] No invented people, numbers, dates, owners or decisions.
- [ ] Words like "most" or "many" match the actual counts.
- [ ] Nothing is assumed that the source does not say (such as an outcome, a cause or a status). If it is not stated, mark it as unknown.
- [ ] Missing or uncertain details are flagged, not filled in.
- [ ] Personal or sensitive details are removed or minimized.
- [ ] The draft matches the goal and output from Step 1.

## Step 5. Hand back

End with a short list titled **Needs your review**: the points a person must check or decide before this is shared or acted on.

## Rules

- Never invent quotes, people, numbers, dates or owners.
- Never infer an outcome, cause or status from a complaint or a hint. If it is not stated, write "not stated".
- Never present a recommendation as a finding.
- The AI drafts. A person owns the final check and every decision.
- Start small: try this on one task first, then reuse it once it works.

---

Created by Viraj Lathigara. Licensed under CC BY 4.0. You may share and adapt it with credit.
