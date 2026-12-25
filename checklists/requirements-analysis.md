# Requirements analysis checklist (mobile)

Use it before development starts. Every "no" or "unclear" becomes a question for the analyst.

## Quality of the requirement

### ISTQB Foundation (CTFL v4.0.1, section 3.1)
| Quality | Question |
|---|---|
| Readable | Would a new team member understand it without asking? |
| Complete | Is anything missing: conditions, states, limits, error texts? |
| Correct | Does it describe what the user or business really needs? |
| Consistent | Do the text, designs, API description and other stories agree? |
| Testable | Does each criterion have a clear pass or fail? |
| Unambiguous | Could two people read it differently? Replace "fast", "recent", "etc." with values. |
| Not duplicated | Is the same rule written elsewhere, perhaps differently? |

### User story: INVEST (section 4.5.1)
- [ ] **Independent:** can be built and tested without waiting for another story
- [ ] **Negotiable:** says what is needed, leaves room for how
- [ ] **Valuable:** clear who benefits and why
- [ ] **Estimable:** the team knows enough to size it
- [ ] **Small:** fits in one sprint
- [ ] **Testable:** has acceptance criteria you can check

### Also useful (ISO/IEC/IEEE 29148, not ISTQB)
- [ ] **Necessary:** something would be missing without it
- [ ] **Singular:** one requirement per statement, not three joined with "and"
- [ ] **Feasible:** possible within the platform, time and budget

## Missing states
- [ ] Loading, empty, error, partial data
- [ ] First use compared with a returning user
- [ ] Cancel or leave halfway: what is kept?
- [ ] Exact text for every error message

## Rules and limits
- [ ] Minimum, maximum, format, allowed characters
- [ ] Roles, permissions, logged-out users
- [ ] Two actions at once, or the same data on two devices

## By app type

**All types**
- [ ] Offline and slow network behavior
- [ ] User leaves in the middle and comes back
- [ ] Supported screen sizes and orientation
- [ ] iOS and Android: the same, or different on purpose?

**Native and hybrid**
- [ ] Supported OS versions
- [ ] App killed; opened from a notification or link
- [ ] System permission denied or revoked
- [ ] Older app versions still in use: what do they see?
- [ ] Store rules that apply (payments, account deletion, privacy)

**Hybrid only**
- [ ] Which screens are web and which are native?
- [ ] Do the web screens load from a server, or ship inside the app?
- [ ] From a server: what happens if they do not load?
- [ ] From a server: which app versions must the new content work with?

**Mobile web only**
- [ ] Supported browsers and versions
- [ ] Browser Back and Refresh during the flow
- [ ] Cookies blocked, private mode, session length
- [ ] Differences from the desktop version: on purpose?

## Impact on existing features
- [ ] Which existing screens, data or components does it change or reuse?
- [ ] What should stay exactly as it is? Is that written down?
- [ ] What happens to existing users' data after the update?
- [ ] Feature flag: who gets it, and what if it is turned off again?

## Often forgotten
- [ ] Accessibility: screen reader labels, font size, contrast, tap area
- [ ] Analytics events, translations, privacy and logging of personal data
