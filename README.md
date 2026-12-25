# QAFriend

QAFriend is a [Claude Code](https://code.claude.com/docs) plugin for people who test mobile apps. It takes over the repetitive work around testing. It has two commands, and three checklists that also work without AI:

| Command | The question it answers |
|---|---|
| [`/qafriend:impact`](#qafriendimpact) | A change is ready for testing. What should I test? |
| [`/qafriend:cases`](#qafriendcases) | Here is a user story. What are the test cases, and what does the story leave open? |

**Status:** early version (0.1), tried on one project.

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

**In short:** `impact` doesn't find more, but its reports are easier to check. `cases` guesses less on thin stories than a normal prompt, but one more sentence in the prompt does that too. What it adds is a fixed format, and it costs more.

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

## Checklists

Plain Markdown, usable on their own:

- [Change impact](checklists/change-impact.md): what a change could break elsewhere. `/qafriend:impact` reads this one.
- [Requirements analysis](checklists/requirements-analysis.md): gaps to find in a story before development starts.
- [Exploratory testing](checklists/exploratory-testing.md): the main functions first, then interruptions, network, permissions and more. `/qafriend:cases` takes a few mobile checks from it.

They separate what applies to every app from what is specific to native, hybrid and mobile web apps.

## License

[MIT](LICENSE)
