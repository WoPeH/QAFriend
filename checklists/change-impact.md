# Change impact checklist

Use it when a feature or fix is ready for testing, to find what it could break **elsewhere**.
Features rarely break each other directly. They break through something they share.

## 1. Ask the developer for facts, not predictions
"What can this affect?" gets a guess. These have exact answers:
- [ ] Link to the pull request, or the list of changed files
- [ ] Anything changed that was not in the ticket (refactoring, library update, cleanup)?
- [ ] Is it behind a feature flag? What happens with the flag off?

## 2. Find what is shared

### A. With repository access
Let Claude trace it (later: `/qafriend:impact`), then check the result yourself.
- [ ] Which files, components and functions changed?
- [ ] Where else is each of them used? Which screens is that?
- [ ] Which stored data, shared state, API calls or permissions does the change touch, and who else uses them?
- [ ] Every suspected screen comes with the file that links it to the change. No link, no claim.

Code search misses some links: overlays, focus, timing, and anything decided on the server. Do part B too.

### B. Without repository access
Use what you can see in the app, and what broke before.

| Look for | Retest |
|---|---|
| **All app types** | |
| The same data shown somewhere else | Lists, details, counters, search, widgets |
| The same-looking element on another screen (button, sheet, toast, list) | Two of those screens, one on a small device |
| Something new that appears on top of the screen | Tap every control while it is visible |
| A keyboard or input field | Other controls, with the keyboard open and after closing it |
| A change to login, lock or timeout | Log out and in; let the session expire |
| Areas that broke together before | See the breakage map |
| **Native and hybrid** | |
| A new or moved permission request | Older features that use the same permission |
| Any release that updates an installed app | Update over the old version with real data in it |
| **Hybrid only** | |
| A website release, even with no new app version (if web screens load from a server) | The web screens inside the installed app, current and older versions |
| A change on one side of a web and native handover | Login, Back and data passed in both directions |
| **Mobile web only** | |
| A change made for the desktop site | The same pages on a phone |
| Shared styles or scripts | Other pages, in Safari on iOS and Chrome on Android |

### Breakage map
Keep one per project. Add a line each time something "unrelated" breaks, and read it before every regression.

| Changed | Broke | Why (if known) | Times |
|---|---|---|---|
| | | | |

## 3. Try the combinations
- [ ] New feature, then an old one, without restarting the app
- [ ] Old feature started, new one used in the middle, old one finished
- [ ] New feature cancelled halfway, then the rest of the app
- [ ] The same data changed in both places
- [ ] Something it needs is gone: file deleted, access refused, app closed halfway

## 4. Decide
A shared link alone doesn't make an area important. Weigh **how bad** a failure would be and **how likely** this change is to cause it.

- [ ] **Must:** the main flow of the change, and anything it could realistically break that would lose data, expose private data, lock users out or stop a main feature. Not released without it.
- [ ] **Critical:** an important feature could realistically break, with no easy way around it
- [ ] **Major:** a feature could work wrongly, but it is used less or there is a way around it
- [ ] **Minor:** shares something with the change, but a failure is unlikely or cosmetic. Check it if there is time
- [ ] **Skipping:** write down what and why

If a problem needs several unlikely things at once, lower it by one or two levels, even if the result would be bad.

## Real examples (FevLock)
| What broke | What was shared |
|---|---|
| The "copied" toast covered bottom sheets, so Copy password could not be tapped (D-03) | Overlay |
| After a search and Back, tapping a favorite heart opened the keyboard (D-01) | Focus |
| After a restore, the list showed old entries while the count was already new (D-12) | State |
