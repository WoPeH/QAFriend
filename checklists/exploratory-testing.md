# Exploratory testing checklist (mobile)

Start with the main functionality and "All app types", then use the section for your type of app:

- **Native:** built for the OS and installed from a store
- **Hybrid:** installed app that shows some or all screens as web pages
- **Mobile web:** opened in the phone's browser

Pick the lines that fit the feature. Don't run them all.

## Session
- **Goal:** explore _(feature)_ with _(condition)_ to find _(risk)_
- **Time box:** 45–90 minutes
- **App type, build, device, OS (and browser for web):**
- **Notes:** what I tried / what I saw / questions / bugs

## Main functionality first
- [ ] The main scenario from start to finish, as a real user would do it
- [ ] Each acceptance criterion, with your own data instead of the examples
- [ ] Other ways to reach the same result (another entry point, order or button)
- [ ] Create, view, edit, delete: is the change visible everywhere, and still there after a restart?
- [ ] Wrong input and refused actions: is the message clear, and can the user continue?
- [ ] Values at the limits, just inside and just outside
- [ ] Each user role or account type
- [ ] Compared with the design: texts, layout, states
- [ ] Compared with similar features in the app: does it behave the same way?
- [ ] As a first-time user: is anything confusing or slow?
- [ ] The app's other key flows still work (login, main screen, the most used feature)

## All app types

**Interruptions**
- [ ] Leave in the middle of an action and return: after 5 seconds, and after 10+ minutes
- [ ] Call, alarm or notification during an action
- [ ] Screen locked and unlocked

**Network**
- [ ] Offline before the action, and lost during it
- [ ] Slow connection; Wi-Fi to mobile data
- [ ] Retry after failure: is anything sent or saved twice?

**Input and gestures**
- [ ] Double tap on every button that saves, sends or pays
- [ ] Back at every step
- [ ] Empty, very long, emoji, pasted text, leading and trailing spaces
- [ ] Keyboard open: is everything still visible and tappable?

**Screen and settings**
- [ ] Rotation, smallest and largest supported screen
- [ ] Largest font size, dark mode, another language, right-to-left if supported

**Data**
- [ ] No items, one item, hundreds of items
- [ ] Same account changed on another device

## Native and hybrid apps
- [ ] App killed by the user or the system in the middle of an action
- [ ] Permission denied, then revoked in system settings
- [ ] Push notification or deep link opened with the app closed, in background, and open
- [ ] Fresh install, and update over the previous version with existing data
- [ ] Split screen or foldable, if supported
- [ ] Low storage, battery saver, changed time or time zone
- [ ] Biometrics, camera, files, sharing: works, cancelled, not available
- [ ] Oldest and newest supported OS version

## Hybrid apps only
First find out where the web screens come from: a **server** or **inside the app**. Lines marked (server) don't apply to the second kind.

- [ ] Moving between web and native screens: Back, title, loading, scroll position
- [ ] Login and session are the same in both parts
- [ ] (server) Web content fails to load: is there an error and a retry, or a blank screen?
- [ ] (server) Web content updated while the installed app is old
- [ ] External links, file upload and download inside the web part
- [ ] Android: old and new WebView version
- [ ] Keyboard, text selection and zoom inside the web part feel like the rest of the app

## Mobile web only
- [ ] Safari on iOS and Chrome on Android, plus other browsers your users have
- [ ] Browser Back, Forward and Refresh in the middle of a flow, especially after submitting
- [ ] Address bar showing and hiding: does it cover or move buttons?
- [ ] The same flow in two tabs
- [ ] Private mode, cookies blocked or cleared
- [ ] Tab reloaded by the browser after a long time in the background
- [ ] Autofill, password manager, correct keyboard type for each field
- [ ] Opened from a link inside another app (its built-in browser)
- [ ] Browser permission prompts: allowed, blocked, dismissed
- [ ] If it can be added to the home screen: start, offline, update

## Tricky cases: combine two conditions
Many hard-to-find bugs need two conditions at once.
- [ ] Interruption + unsaved input
- [ ] Network loss + app killed (native, hybrid) or tab reloaded (web)
- [ ] Permission revoked + app in background (native, hybrid)
- [ ] Session expired + action in progress
- [ ] New feature + an unrelated old one (see `change-impact.md`)

## After the session
- [ ] Bugs logged, open questions sent
- [ ] What was covered, what was not, and whether another session is needed
- [ ] Short debrief with the team
