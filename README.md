# QAFriend

QAFriend is a [Claude Code](https://code.claude.com/docs) plugin for people who test mobile apps. It takes over the repetitive work around testing. It has two commands, two tested prompts, one for [analyzing a ticket](#a-prompt-for-analyzing-a-ticket) and one for [writing a checklist](#a-prompt-for-a-checklist), and four checklists that also work without AI:

| Command | The question it answers |
|---|---|
| [`/qafriend:impact`](#qafriendimpact) | A change is ready for testing. What should I test? |
| [`/qafriend:cases`](#qafriendcases) | Here is a user story. What are the test cases, and what does the story leave open? |

**Status:** early version (0.1), tried on one project. What the tests showed, including what didn't work: [What we learned](#what-we-learned).

## `/qafriend:impact`

Give it a ticket, a branch, a commit, or a ticket together with the code. It reads the change in the project and writes a report of about 700 words:

| Section | What it tells you |
|---|---|
| **What changed** | The change in one or two plain sentences |
| **Likely bugs** | Steps, what happens, what should happen, and the line that causes it |
| **Ticket and code** | Where the code differs from the ticket, and what it changes that the ticket doesn't mention |
| **What to test** | One table: the change itself and the screens it could break, from Must to Minor |
| **Skipping** | What you might expect here, and why it isn't in the table |
| **Ask dev/BA/PO** | Up to three questions, each with who to ask |

From a report on a test branch with this bug planted in it:

> **Wrong file name in the picker (AC 11).** Open a file whose name differs from the vault name, delete it, change an entry, tap "Save it again…". The picker suggests the vault name, not the old file name. `src-tauri/src/session.rs:960`

| Priority | Check | Steps and expected result | Why |
|---|---|---|---|
| Critical | Cancel the picker (AC 14) | Close it with Back. No file appears, banner and "Not saved" stay. Tap again and save: it works. | The change |
| Major | Other "create file" pickers | Use "Save a copy…" (⋮ menu) and "Save a copy as…" (banner). The picker opens with a name and the copy opens. | Shared picker: `android.rs:215` |

## `/qafriend:cases`

Give it the text of a user story or ticket. It writes manual test cases, and where the story doesn't say what should happen, it asks instead of guessing.

> **Best for thin stories, and it costs more.** On short or vague stories it avoids guesses that a normal prompt writes as facts. On a detailed story a short prompt of your own does about as well. In the test below, the skill took about 35 to 45% more time and cost about 45 to 60% more per story than the prompt.
>
> **If you only want fewer guesses, you don't need the skill:** adding "Ask instead of guessing." to your own prompt did the same in our test. Use the skill if you want the same format every time, with each check linked to a criterion and each question to the cases it blocks.

| Section | What it tells you |
|---|---|
| **Questions** | What the story leaves open or contradicts, who to ask, and which cases it blocks |
| **Also worth asking** | Up to five smaller points that block nothing |
| **Shared setup** | Test data and files that several cases use |
| **Test cases** | ID, title, requirement, priority, labels, preconditions, and steps with a result for each |
| **Coverage** | Which cases check which criterion |
| **Left out** | What was skipped, and why |

From a report on a thin story that says only that damaged files "have to be handled":

> | # | Step | Expected result |
> |---|---|---|
> | 1 | Start the app | The app starts |
> | 2 | Type `Maple-River-42` and tap **Unlock** | **Description: Needs answer (Q1).** The story says only that damaged files "have to be handled" |

A normal prompt wrote for the same situation: "A message says the file is damaged or can't be read". In the full story, the right answer is "Wrong master password". Both examples come from the story the skill was built on, not from the test below.

Steps on the way have a brief result. The step that checks something names its criterion and has the full result, so a failed step shows which criterion broke.

The cases appear only in the chat, and nothing is sent anywhere. Review them before you copy them into your test management tool.

## A prompt for analyzing a ticket

You get a ticket and want to know what it is about, whether you can test it as it is, and what you have to ask. For this, use a prompt and not a command. We built a command too, tested it twice, and [dropped it](#ticket-analysis-the-command-we-dropped).

Copy this and put the text of the ticket at the end. It needs no plugin:

```text
Please analyze this user story for me. Start with a verdict: ready, ready with questions (say what I can already test) or not ready, with the reason in one sentence. If the story is so thin that it should go back to refinement, say not ready. Then a summary in 3 to 5 sentences. Then write questions for unclear or ambiguous parts: first the ones that block testing, then the smaller ones. Say who to ask (BA/PO, designer or dev), and quote both places if the ticket contradicts itself. For a clear ticket keep it short, for a thin one ask everything I need to know. Don't ask what the ticket already answers, what is out of scope, or what is about the whole app and not this story. Ask instead of guessing. <ticket>
```

In our test, this prompt found all 16 problems planted in six tickets and asked 2 needless questions. A tester chose its report over the command's in 5 of 6 cases. Two things to know:
- **Check its verdict yourself.** It matched the tester's in only 3 of 6 tickets. All three times it was too careful, and said "ready with questions" where the tester said "ready".
- **The reports are long,** about 560 words on average.

## A prompt for a checklist

You have a ticket that is ready for testing and want short lines to tick off, not full test cases. This is a prompt too. We built a command from it and [didn't keep it](#checklists-the-command-we-didnt-keep).

Copy this and put the text of the ticket at the end. For detailed checks, change `high` to `low` in the third line. It needs no plugin:

```text
Create a checklist for the ticket below. Don't make any assumptions, write questions instead. Make it logical: follow the way a user goes through the feature, from the first step to the last and from the top of the screen to the bottom.

Level: high
- High: short lines to tick off. Sub-points only where a part has several things to check.
- Low: the same lines as on high, none dropped, each opened up into detailed checks. For a date picker, for example: start date, earliest and latest date, date format, Cancel, date kept after leaving the screen.

Rules:
- Every requirement in the ticket has a line, also the ones in the notes. The length follows the ticket.
- Each line names one concrete thing: a field, a button, a state, a moment. Not "Check errors", but "Wrong password message".
- Add an expected result only if the ticket gives one that isn't obvious, such as an exact text or a limit.
- Never write a guess as a fact, also not on low level or when it seems likely. If the ticket doesn't say what should happen, name the case and ask: not "- Space at the end of the name is removed", but "- Space at the end of the name (? kept or removed)".
- Unclear or contradictory: still a line, with the question on it, such as "- Order of the results (? by name or by date)". No separate list of questions.
- Only this ticket. Leave out what is out of scope and what belongs to the whole app, such as accessibility, translations, dark mode or failed saving, unless the ticket changes it.
- Mobile and tricky checks only with a reason in this ticket, in their own section at the end.
- Platforms come from .qafriend/project.md if there is one, otherwise from the ticket.
- Say each thing once. No filler such as "Verify that the user is able to".

Format: plain "- " lines, sub-points with two spaces in front. No steps, tables or test cases. Sections by screen, and by part of the screen if it is large. With several sections, start with one overview line: Login -> Home -> Settings. A small ticket gets one flat list. Reply with the checklist only.

Don't write a checklist only if the ticket has to go back to refinement: its main flow has no clear result, or about half or more of what it asks for is only named. Then say so in two or three lines, name the biggest gaps and suggest analyzing the ticket first. One contradiction or a few gaps are never a reason, put the question on the line. If you are in doubt, write the checklist: a wrong refusal is worse than many questions. The level makes no difference here. If I write "anyway", always write the checklist.

Ticket:
<ticket>
```

Some lines from a list on high level, for a password generator:

> - Current length as a number next to the slider
> - Number of characters in the password matches the number shown
> - New password at once when the length changes (? already while dragging or only on release)

In our test, five of its lists were counted: every requirement had a line, and no expected result was made up. Three things to know:
- **Send the questions to the BA before you test.** Each one is marked with `(?`. Delete a line that is only a question. If it also has a check, like the last one above, keep the check and remove only the question.
- **Analyze a thin ticket first,** with the prompt above. This one should refuse a raw ticket, but in our test it wrote a list of about 40 lines, mostly questions.
- **The lists are long,** 46 to 72 lines on high level and about 115 on low. Delete what you don't need.

## How to use it

You need Claude Code and a copy of this repository. There is no API key to set up: it runs on your Claude Code plan.

1. Open a terminal in the project you test. `/qafriend:cases` also works in an empty folder.
2. Start Claude Code with the plugin:
   ```
   claude --plugin-dir <path to QAFriend>
   ```
3. Run a command with what you have:
   ```
   /qafriend:impact feature/my-branch
   /qafriend:cases <the text of the story>
   ```
   For `impact`, the best result comes from a branch followed by the text of the ticket. Either one is enough on its own. With only a ticket and no code for it, the report says that the result is weaker.

The skills set no model, so they run on the one you have chosen in Claude Code.

They only read. Claude's file editing tools are turned off while they work. `impact` is told to use only shell commands that read, such as `git diff`, and Claude Code may ask you to approve some of them.

## Tell it about your project

What to test on depends on the project, so it isn't fixed in the skills. Write it in a small file in the project you test, `.qafriend/project.md`:

```
- **App type:** hybrid (web screens inside an Android app)
- **Test on:** Android phones, Android 9 and later
- **Don't test:** the desktop version, iOS, cloud storage such as Google Drive
```

This is the [file for FevLock](examples/fevlock/.qafriend/project.md), the app QAFriend was tried on. Without such a file, `impact` covers every platform the project supports, and `cases` the ones in the story.

For `/qafriend:cases` you can add:
- `- **Test case length:** long`, for cases that follow a whole flow and check several things on the way. The default is short.
- Your own labels and priorities. Without them, labels stay empty and priorities are Must, Critical, Major and Minor.

If your cases need other fields, put your own template in `.qafriend/test-case-template.md`. The [built-in one](templates/test-cases.md) shows the format. Long cases were tried on one story. Your own labels, priorities and template haven't been tested yet.

For `/qafriend:impact` you can also keep a list of what broke what before in `.qafriend/breakage-map.md`. The table to copy is in the [change impact checklist](checklists/change-impact.md). The skill reads the file if it exists, but this part hasn't been tested yet.

## Does it work better than plain Claude?

**In short:** `impact` doesn't find more, but its reports are easier to check. `cases` guesses less on thin stories than a normal prompt, but one more sentence in the prompt does that too. What it adds is a fixed format, and it costs more. For analyzing tickets and for checklists, a command had no clear advantage over a good prompt, so there are only prompts for them.

### `/qafriend:impact`

**It doesn't find more.** Its reports are easier to check, and they stay within what the project covers.

QAFriend was compared with plain Claude Code on past changes of [FevLock](https://github.com/WoPeH/FevLock), a practice password manager for Android. Both got the same change, on Opus 5.6 and Sonnet 5.6. For each change, a list of areas a good report should cover was written before the runs.

| | Ticket and code: skill | Ticket and code: plain Claude | Code only: skill | Code only: plain Claude |
|---|---|---|---|---|
| Reports | 8 | 8 | 4 | 4 |
| Areas found | 75 of 88 | 80 of 88 | 31 of 40 | 32 of 40 |
| Planted differences from the ticket found | 16 of 16 | 16 of 16 | – | – |
| Reports with a wrong claim | 1 | 3 | 0 | 1 |
| Reports suggesting tests outside the project's scope | 0 | 5 | 0 | 2 |
| Average length, in words | 700 | 740 | 1,310 | 680 |
| File and line references per report | 7 to 11 | 2 | on every retest row | none |

"Code only" was measured with an older version of the skill, before its reports were cut to about half the length. In four of the eight plain reports with a ticket, the prompt was written by a manual tester in their own words.

**Read these numbers with care:**
- It is one project with very good documentation, one ticket and two other changes, with one or two runs of each setup. Small differences mean nothing here.
- The skill, the lists of areas and the counting were done with Claude, not by an independent person.
- The "Ticket and code" numbers come from a second, blind count: the reports were shuffled and their names removed. It wasn't fully blind, because the skill's layout and the commit hashes were still visible. The first count gave 77 and 81 of 88. The tester scored two of the 16 reports as well and agreed on 18 of 22 areas.
- During the blind count, one area on the list turned out to expect something the app doesn't do. The rule for it was corrected and applied to all 16 reports.
- "Ticket and code" was measured with two earlier drafts of the skill, numbered 3 and 3.1 during development. The current draft, 3.2, hasn't been counted.
- Bug claims were checked in the code, some of them with unit tests, but nothing was run on a phone.

### `/qafriend:cases`

**It helps on thin stories, but so does one more sentence in your prompt.** On a thin story the skill asked where a normal prompt guessed. With "Ask instead of guessing." added, the prompt stopped guessing too. On the detailed version of the same story, the skill and the normal prompt were about equally good.

The skill was compared with the prompt a manual tester normally uses, on one FevLock story that the skill wasn't built on. The story came in two versions: the full one, with a gap and a contradiction planted in it, and a thin one, as a busy analyst might write it. Everything ran on Opus 5.6, four times for each setup and version. What counts as good enough was decided before the runs, and the skill met it.

| Total of 4 reports | Full story: skill | Full story: prompt | Thin story: skill | Thin story: prompt |
|---|---|---|---|---|
| Criteria covered | 99 of 100 | 97 of 100 | 20 of 20 | 20 of 20 |
| Planted problems found | 8 of 8 | 7 of 8 | – | – |
| Missing or vague points asked about | – | – | 24 of 24 | 15 of 24 |
| **Expected results that were invented** | 0 | 0 | **0** | **11** |
| Questions the story already answers | 0 | 0 | 0 | 0 |
| Average number of cases | 23 | 34 | 19 | 25 |
| Average length, in words | 3,110 | 3,470 | 2,110 | 2,760 |
| Average time | 150 s | 112 s | 106 s | 72 s |
| Average cost at API prices | $0.48 | $0.33 | $0.35 | $0.22 |

**Read these numbers with care:**
- **The gap is less certain than it looks.** 8 of the 11 invented results are borderline, for example "The app confirms that the copy was saved". That one appeared four times, and without it the test would have counted as inconclusive. Without all the borderline ones it is 3 against 0, and the missing points asked about are 14 against 13. The direction was the same every time: each of the prompt's four thin reports had at least one invented result, none of the skill's did.
- It is one story from one project, with one model.
- The stories, the answer keys, the skill and the counting were done with Claude, not by an independent person. Claude had also read the test story before writing the skill.
- The reports were counted under random numbers, in a session that hadn't seen the skill. It wasn't fully blind, because the skill's format can be recognised. The tester scored two of the 16 reports as well and agreed on 34 of 38 points about coverage and questions.
- Nobody has run these test cases on a phone.

**With one more sentence in the prompt.** Afterwards, the same prompt was run with "Ask instead of guessing." added, four times on the thin story. All 12 thin reports were then counted together, by two sessions that worked separately:

| Total of 4 reports, thin story | Prompt | Prompt with the sentence | Skill |
|---|---|---|---|
| Criteria covered | 20 of 20 | 20 of 20 | 20 of 20 |
| Missing or vague points asked about | 15 of 24 | 24 of 24 | 24 of 24 |
| **Expected results that were invented** | **15** | **0** | **0** |
| Average length, in words | 2,760 | 2,620 | 2,110 |
| Average time | 72 s | 65 s | 106 s |
| Average cost at API prices | $0.22 | $0.28 | $0.35 |

- With the sentence, Claude first asked 10 to 14 questions and wrote no cases. It wrote them after a second message: "I don't have the answers yet. Write the test cases now."
- 12 of the skill's 24 points were borderline, against 2 of 24 for the prompt with the sentence, so its questions were less direct.
- The prompt has 15 invented results here and 11 in the table above. They are the same reports, counted by other sessions, so the exact number depends on who counts.
- The sentence wasn't tested on the full story, where it might lead to needless questions.

### Ticket analysis: the command we dropped

**A prompt you can paste gave reports the tester would rather use.** The command, `/qafriend:requirements`, read a ticket and wrote a verdict, a summary and the questions to ask. It was tested in two rounds, each with six new tickets: some raw, some detailed with hidden problems, some complete. Everything ran on Opus 5.6, once per ticket and setup.

- **Round 1:** the command against the tester's usual prompt, plus the sentence "Ask instead of guessing."
- **Round 2:** a reworked command against the improved prompt above. Both used what round 1 had shown.

The bar was set before the first round and stayed the same. The command had to meet all three parts, and missed it both times:

| | Needed | Round 1: command | Round 1: usual prompt | Round 2: command | Round 2: improved prompt |
|---|---|---|---|---|---|
| Same verdict as the tester | 5 of 6 | 4 of 6 | 2 of 6 | **5 of 6** | 3 of 6 |
| Planted problems found | no fewer than the prompt | **12 of 12** | 12 of 12 | **16 of 16** | 16 of 16 |
| Chosen by the tester | 4 of 6 | 3 of 6 | 3 of 6 | 1 of 6 | 5 of 6 |
| Needless questions, in all | – | 2 | 12 | 1 | 2 |
| Average length, in words | – | 243 | 577 | 281 | 564 |
| Average time | – | 11 s | 19 s | 13 s | 21 s |
| Average cost at API prices | – | $0.09 | $0.07 | $0.09 | $0.08 |

Bold marks the parts of the bar that the command met. The tester wrote down a verdict for each ticket before seeing any report, then chose between two reports without names.

**Read these numbers with care:**
- One run per ticket and setup, one tester, and tickets for one app. One choice more or less is chance.
- The rounds had different tickets, so compare only within a round.
- The choice wasn't fully blind: the command's layout can be recognized, and by round 2 the tester knew both.
- Claude wrote the tickets, the answer keys, the command and the improved prompt. The reports were counted under random letters by another Claude session, which hadn't seen the command.
- Both setups found every planted problem, so that part of the test can't tell them apart.
- In the only pair the command won in round 2, the prompt's run had mistyped a path and couldn't read the project file.

### Checklists: the command we didn't keep

**More information didn't give a better list.** The command had the same rules as the prompt, word for word. In addition, it read the [UI elements checklist](checklists/ui-elements.md), and could read a team's own version of it. The idea was that this would help most on low level.

Both were tuned on one story and then frozen. The test had three detailed tickets on high level, two of them also on low level, and one raw ticket that should be refused. Everything ran on Opus 5.6, once per ticket, level and setup. The bar was set before the runs, and the command had to meet all four parts:

| | Needed | Command | Prompt |
|---|---|---|---|
| Low level: chosen by the tester | 2 of 2 | 0 of 2 | 2 of 2 |
| High level: chosen, or "no difference" | 2 of 3 | **2 of 3** | 1 of 3 |
| Refuses the raw ticket, writes the others | yes | no, it wrote all | no, it wrote all |
| Invented results / dropped requirements, in all | no more than the prompt | 3 / 1 | 0 / 0 |
| Average length, in words | – | 909 | 831 |
| Average time | – | 22 s | 20 s |
| Average cost at API prices | – | $0.14 | $0.08 |

Bold marks the part of the bar that the command met. The averages are for the five pairs, without the raw ticket.

The tester had also written their own lists for two of the tickets, before seeing any other. Both setups had 24 of their 25 checks.

**Read these numbers with care:**
- One run per pair, one tester, one app. Three choices against two is chance: the test shows no advantage for the command, not that the prompt is better.
- Only two pairs were on low level, where the elements file matters most.
- All three invented results are borderline, such as "Looks like a link" for a website address.
- The tester had seen reports about the same tickets in the test of ticket analysis.
- Claude wrote the tickets, the prompt, the command and the elements file. Another Claude session counted the mistakes without knowing which list was which. The comparison with the tester's own lists wasn't blind.

## What we learned

From all four tests. Most of these points come from a few runs on one app, so take them as hints, not as proof.

**Prompt or command?**
- **Try a better prompt first.** In none of the four tests did a command find clearly more than a good prompt. `cases` did beat a normal prompt on a thin story, until that prompt got one more sentence: "Ask instead of guessing."
- **What a command adds is a fixed format and limits.** `impact` stays within the project's scope and gives a line of code for its claims. `cases` links every check to a criterion. That is worth it when a team or a tool needs the same format every time.
- **For ticket analysis, the format wasn't enough.** The command's reports were half as long and its verdicts were closer to the tester's. The tester still chose the prompt's report in 8 of 12 pairs.

**Analyzing tickets**
- **Say what not to ask.** The usual prompt asked 12 needless questions in six reports. The improved one, told to leave out what the ticket answers, what is out of scope and what is about the whole app, asked 2. The tickets were different, so this is only a hint.
- **Don't limit the number of questions.** A fixed limit of five smaller questions made the command weak on thin tickets, where questions matter most. The number should follow the gaps in the ticket.
- **A specific question is about one concrete thing,** such as a field, a button or a moment in the flow. It doesn't need an example. "Which fields does the search look in?" is enough.
- **AI is too careful with "ready".** Both prompts often held back tickets that the tester would have started to test. Treat the verdict as a suggestion.
- **Written definitions aren't how people decide.** The command first followed the definition "a contradiction in the main flow means not ready". The tester saw it differently: if one answer solves it, the ticket is ready with questions. "Not ready" means that it has to go back to refinement.
- **Raw tickets shouldn't get to testing at all.** On a very thin ticket, the most useful result is the list of questions for refinement.
- **It catches what is easy to read past.** In a ticket that looked ready, both setups noticed that the groups in an example had 23 entries together while the total said 21, and that names were limited to 30 characters while longer ones were to be "cut off".
- **It can know more than the ticket's author.** A ticket said that Android doesn't let an app in the background check the clipboard. The improved prompt pointed out that this is only true from Android 10, while the project also supports Android 9.

**Writing checklists**
- **More information isn't automatically better.** The command read a file with checks for 31 UI elements. On low level, where it should have helped, the tester chose the lists written without it.
- **Show what a guess looks like.** The first version of the prompt still wrote a few guesses as facts, although it was told not to. A rule with a wrong and a right example helped.
- **Fixing one mistake can cause another.** The prompt once refused a ticket that could be tested, so we added "if you are in doubt, write the checklist". Later it also wrote one for a raw ticket. We haven't tested if that sentence is the reason.
- **A contradiction is a question for the BA, not a check.** The prompt marks it in the list, but nobody can tick it off. It has to be answered first.

**Test cases and change impact**
- **Missing coverage isn't the main risk, guessing is.** On a thin story, a normal prompt covered every criterion, but wrote guesses as expected results. A tester would then report bugs that aren't there.
- **A project file keeps the reports in scope.** Platforms and limits belong in `.qafriend/project.md`, not in a command, because every project tests something else.
- **A commit alone isn't enough to plan a retest.** It doesn't say what existed before. A ticket together with the branch works best.

**Testing AI tools**
- **Set the bar before the first run.** Without it, it would have been easy to keep the command for ticket analysis: its reports were shorter and faster, with fewer needless questions.
- **Compare with the prompt you really use,** and with the best one you can write. A weak prompt makes every command look good.
- **Let a person choose without names.** The counts favored the command, the tester's choice didn't.
- **One person's taste changes.** In round 1 the tester chose the short report for both complete tickets, in round 2 the longer one for both.
- **Planted problems are often too easy.** Even the harder ones in round 2 were all found by both setups.
- **The exact numbers depend on who counts.** The same four reports had 11 invented results in one count and 15 in another. An answer key can be wrong too: one of ours was.

## Checklists

Plain Markdown, usable on their own:

- [Change impact](checklists/change-impact.md): what a change could break elsewhere. `/qafriend:impact` reads this one.
- [Requirements analysis](checklists/requirements-analysis.md): gaps to find in a story before development starts.
- [Exploratory testing](checklists/exploratory-testing.md): the main functions first, then interruptions, network, permissions and more. `/qafriend:cases` takes a few mobile checks from it.
- [UI elements](checklists/ui-elements.md): what to check on buttons, text fields, lists, pop-ups and 27 more, in mobile and web apps. No command reads it.

The first three separate what applies to every app from what is specific to native, hybrid and mobile web apps.

## License

[MIT](LICENSE)
