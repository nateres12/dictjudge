# DictJudge

![DictJudge: judgments, in your own words](DictJudge-Poster.png)

**Watch the demo** (3 min 26 s, with sound)

https://github.com/user-attachments/assets/5697da95-18db-43ed-b603-ac305133db21

[Download the full-quality version](https://github.com/nateres12/dictjudge/raw/main/DictJudge-Full-Demo.mp4) (54 MB)

DictJudge is a tablet app for writing court judgments by voice. The judge speaks, and the words appear on the page in court format, ready to correct, format and finish.

It is built for Nigerian courts, where a judgment can run past a hundred pages and take several days to write.

## What it does

**Dictation.** Words appear in the judgment as they are spoken, wherever the cursor is. Text still being transcribed is grey and turns black once it settles. Punctuation and new paragraphs can be spoken or typed.

**A real court page.** The judgment is laid out as A4 pages in court style, with the caption, parties and counsel filled in from a short guided set-up. It edits like a word processor, and the finished text can be copied into Word with its formatting.

**Formatting as you go.** Dates, parties, exhibits, statutes and case names are set in bold automatically. Issues and reliefs become properly indented, lettered or numbered lists. Saying "new heading" makes a heading, and one tap on ID indents, bolds and numbers a spoken list. It knows when a passage should not be numbered, such as a quoted holding.

**Case-law research.** The judge asks a question of law in plain words, beside the judgment. AI reads the cases and keeps the ones that answer it, with the most cited first. Each result opens at the passage that matters, and one tap puts the citation into the sentence being written.

**Citations.** After dictation, spoken citations are checked against a library of decided cases, and clear matches are put into standard form. Where the match is uncertain, the app offers a choice. Where none is found, it says so.

**Exhibits and names.** Exhibits are saved with the judgment and recognised when they are mentioned again. When the judge corrects a misheard word, the app can remember the correction.

**Command.** A separate button takes instructions, spoken or typed:

> "Take me to where I discussed payment."
>
> "Change defendant to respondent throughout."

It can find, edit, format, reorganise, summarise and suggest wording. Its edits appear as tracked changes, and none reaches the judgment until the judge accepts it.

## Principles

**The judgment belongs to the judge.** The assistant is instructed to work only from the judgment and what the judge gives it. It is told never to supply law or citations from memory.

**Rules before AI.** Anything a plain rule can do reliably is done by a rule, so the result is the same every time. AI is kept for the parts that need judgement about language.

**No quiet losses.** Work saves continuously. Words that cannot be sent on a bad connection are kept on the tablet and sent later. If the same paragraph is changed on two tablets, both versions are shown.

**Mistakes can be taken back.** Undo shows the dictated words it is about to remove before it removes them, and Redo brings them back.

**Private by account.** Each judge has a separate account and sees only their own work. Service credentials stay on the server, never on the tablet.

## How it is built

| Part | Technology |
| --- | --- |
| Editor | A web app in plain JavaScript, with a custom paginated editor |
| Tablet app | Android, in Kotlin |
| Server | TypeScript on Node.js, with live audio over WebSockets |
| Citation checking | Python and SQLite |

The hardest part is not the speech. It is that dictation, typing, saving and several checks all act on one document at once, over a connection that may drop. Most of the engineering goes into making sure that a late answer never overwrites a newer correction.

## Testing

An audit in December 2026 tested how well the app protects a judge's words. These are the results with the audit's fixes in place:

| Check | Result |
| --- | --- |
| Automated tests | 179 passed, 3 skipped |
| Random sequences of dictation, editing and undo | 10,002 run, none failed |
| Server stopped at random moments while saving | 25 times, no confirmed save lost |
| Complete judge workflows, on four screen sizes | 24 of 24 passed |

These checks used simulated speech.

## Status

In development, and released to real legal practitioners for testing.

DictJudge is a drafting tool. It does not give legal advice, and every judgment, including its citations, should be proofread before it is delivered.

## About this repository

The application's source code is private and is not included here. This repository holds the product demo.

© Nathan Olu-Adegoke. All rights reserved.
