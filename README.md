# QAFriend

QAFriend is a [Claude Code](https://code.claude.com/docs) plugin for people who test mobile apps. It takes over the repetitive work around testing, starting with one question: **a change is ready for testing, so what should I test?**

It has one command so far, `/qafriend:impact`, and three checklists that also work without AI.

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

### How to use it

You need Claude Code and a copy of this repository. There is no API key to set up: it runs on your Claude Code plan.

1. Open a terminal in the project you test.
2. Start Claude Code with the plugin:
   ```
   claude --plugin-dir <path to QAFriend>
   ```
3. Run the command with what you have:
   ```
   /qafriend:impact feature/my-branch
   ```
   For the best result, paste the text of the ticket after the branch. Either one is enough on its own. With only a ticket and no code for it, the report says that the result is weaker.

The skill sets no model, so it runs on the one you have chosen in Claude Code.

It only reads. Claude's file editing tools are turned off while it works, and it is told to use only shell commands that read, such as `git diff`. Claude Code may ask you to approve some of them.

### Tell it about your project

What to test on depends on the project, so it isn't fixed in the skill. Write it in a small file in the project you test, `.qafriend/project.md`:

```
- **App type:** hybrid (web screens inside an Android app)
- **Test on:** Android phones, Android 9 and later
- **Don't test:** the desktop version, iOS, cloud storage such as Google Drive
```

This is the [file for FevLock](examples/fevlock/.qafriend/project.md), the app QAFriend was tried on. Without such a file, the skill covers every platform the project supports.

You can also keep a list of what broke what before in `.qafriend/breakage-map.md`. The table to copy is in the [change impact checklist](checklists/change-impact.md). The skill reads the file if it exists, but this part hasn't been tested yet.

## Does it work better than plain Claude?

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

## Checklists

Plain Markdown, usable on their own:

- [Change impact](checklists/change-impact.md): what a change could break elsewhere. The skill reads this one.
- [Requirements analysis](checklists/requirements-analysis.md): gaps to find in a story before development starts.
- [Exploratory testing](checklists/exploratory-testing.md): the main functions first, then interruptions, network, permissions and more.

They separate what applies to every app from what is specific to native, hybrid and mobile web apps.

## License

[MIT](LICENSE)
