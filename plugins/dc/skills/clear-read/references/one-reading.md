# One reading only: ambiguous values and their proof

This file belongs to clear-read (`SKILL.md`, Rule 10). Read it when a value can be read two ways. The rule: write the form that has one reading, because clarity beats suspicion, and it beats assumption.

## The cases, and the form with one reading

- **A date.** "4/6/2026" is 6 April in the United States and 4 June in Brazil, so never write a date with slashes.
- **A date in a table, a list, a record or a file name.** Year, month, day: "2026-06-04".
- **A date in a sentence.** The month as a word: "4 June 2026", "4 de junho de 2026". When the user prefers one form everywhere, use that form.
- **A relative day.** Not "next Friday", but "Friday, 5 June 2026". Say whether a deadline includes its last day.
- **A time.** Not "at 3", but "at 15:00, Berlin time".
- **An amount of money.** Not "$500", but "500 Canadian dollars (CAD)".
- **A separator.** "1.234" is a thousand in Brazil and a little over one in the United States. Use the separator of the reader's language, and add words when the size matters: "1,234 (about twelve hundred)".
- **A change in percent.** Not "up 5%", but "up from 10% to 15%".
- **A frequency.** Not "biweekly", but "every two weeks".
- **A version.** Not "the new file", but "the file of 2026-06-04".

Key point: if two careful readers can read two values, rewrite the value.

## Resolve the doubt, then show the proof

When the source is ambiguous, try to settle it before you pass the doubt to the reader. Then name the state, in the reader's language:

| State | When to use it | What the reader gets |
|---|---|---|
| "verified by AI" ("verificado por IA") | You opened the source, and it settles the question | The value, and the proof |
| "inferred by AI" ("deduzido por IA") | There are signs, but no source confirms them | The value, the signs, and what is missing |
| "not resolved" ("não resolvido") | There is no source, or the sources disagree | Both readings, and who can answer |

Never write "verified by AI" without a source that another person can open, because the reader takes the words as certainty.

The proof is a short numbered list at the end of the text, and it leads from the claim back to the source. It names the file or page, the exact place in it, the original value, and the reason it has one reading. Example:

> The contract starts on 4 June 2026 (verified by AI, see "Proof of the start date").
>
> **Proof of the start date**
> 1. Open `contracts.csv`, column "start". Row 8 says "4/6/2026".
> 2. Row 12 of the same column says "25/6/2026". No month 25 exists, so row 12 writes the day first.
> 3. The export settings of the file name one date format for the whole column: day, month, year.
> 4. So row 8 is 4 June 2026.

Without step 3, the state is "inferred by AI", because one column can mix two formats.

Give a proof only for a value that was ambiguous or that changes a decision, because a proof for every number becomes a wall. Keep private data out of web searches. When the reader cannot open the source, say so.

Key point: the state says how sure the value is, and the proof lets the reader check it.

## In rewrite mode

The original value stays visible in the proof, so nobody takes your conclusion for the author's words. When nothing settles the value, keep it as the source wrote it, give both readings, and say who can answer.

Key point: the author's words and your conclusion stay apart.
