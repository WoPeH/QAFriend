# UI elements checklist (mobile and web)

What to check on common elements. Take the lines that fit your ticket, an element rarely needs all of them.
What should happen comes from the ticket or the design, not from this list.
"Web" lines are for apps in a browser. On a phone, skip the ones about mouse and keyboard.

Does your app have its own elements? Copy this file into your project and add them there.

- **Actions:** Button, Link, Menu
- **Input:** Text field, Code field, Number stepper, Slider, Date picker, File picker
- **Choosing:** Switch, Checkbox, Radio buttons, Dropdown, Chips, Search, Filters and sorting
- **Content:** List, Table, Expandable section, Carousel, Image, Video and audio, Map, Chart, Badge
- **Messages:** Pop-up, Short message, Tooltip, Loading indicator
- **Moving around:** Navigation bar, Tabs

## Any element
Not repeated below.
- Position, size and alignment as in the design
- Wording, and the longest text it can get
- When it is shown, hidden or disabled
- Not covered by the keyboard

On web, also:
- Mouse over it, and the right pointer
- Narrow and wide window

## Actions

### Button
- What a tap does, and where it leads
- What enables it, and what disables it again
- Tap while disabled
- Double tap: the action happens once
- Loading state while a slow action runs
- Icon without text: clear what it does, easy to hit

### Link
- Where it leads
- Opens in the app, in the browser or in a new tab
- Looks like a link, also inside a text
- Target missing or no longer there
- Email and phone links open the right app
- Going back to the same place
- Web: middle click, copying the address

### Menu
Side menu, three dots, long press, right click.
- What opens it
- Items and their order
- Which items are missing or disabled, and when
- Each item
- Closing: tap outside, Back, swipe
- Near the edge of the screen: not cut off
- More items than fit
- Web: submenu opens and stays open with the mouse

## Input

### Text field
- Label, placeholder, prefilled value
- Keyboard type: text, number, email, phone
- Shortest and longest value, one character more
- Pasting text that is too long or has the wrong format
- Allowed and not allowed characters, emoji
- Required: empty, only spaces
- Spaces at the start and end
- Error: text, when it appears, when it goes away
- Focus when the screen opens, Next and Done on the keyboard
- Password: hidden, show and hide
- Several lines: line breaks, scrolling inside the field
- Web: browser autofill and password manager

### Code field
For codes from an SMS, email or authenticator app.
- Number of digits, moves on to the next one
- Pasting the whole code
- Code filled in from the SMS
- Deleting and correcting a digit
- Sent by itself after the last digit, or with a button
- Wrong, expired and already used code
- Send again: waiting time, old code no longer works
- Leaving the app to read the code and coming back

### Number stepper
- Start value
- Smallest and largest value, buttons disabled there
- Step
- Fast tapping, holding the button
- Typing a number, empty, zero, decimal, negative
- What is calculated from it, such as a total

### Slider
- Track, handle and value label
- Start value
- Smallest and largest value
- Step
- Drag, and tap on the track
- Value label changes while dragging
- An exact value is easy to set
- Dragging doesn't scroll the screen or trigger Back
- Value kept after leaving the screen
- Web: arrow keys

### Date picker
- Start date
- Earliest and latest date, one day outside
- Days that can't be chosen
- Date format, first day of the week
- Going to another month, and to a year far away
- Cancel: old date stays
- Clearing the date, if allowed
- Range: end before start, start and end on the same day
- With time: 12 or 24 hours, time zone
- End of month, 29 February
- Web: date typed by hand, also a wrong one

### File picker
- Sources: camera, gallery, files
- Allowed file types, and what happens with others
- Largest size, a bit more
- Empty file
- One or several files, the largest number
- Cancel: nothing changes
- Name and preview of the chosen file, long file name
- Removing or replacing the file, choosing the same one again
- Permission denied
- Large file: progress, cancelling
- Web: drag and drop, also a wrong file

## Choosing

### Switch
- Start state
- Tap on the switch, and on its label
- Takes effect at once, or only after Save
- What it shows, hides or enables
- Switched on and off quickly
- State kept after leaving the screen, and after a restart

### Checkbox
- Start state
- Tap on the box, and on its label
- What it enables, such as a button
- Required: error if it isn't ticked
- Select all: all, none, only some
- Link inside the label opens without ticking the box

### Radio buttons
- Selected at the start, or nothing
- Only one can be selected
- Tap on the button, and on its label
- Can it be undone, if nothing was selected at the start
- Other fields that depend on the choice
- Required: error if nothing is selected

### Dropdown
- Start value or placeholder
- All options, and their order
- Selected option is marked
- Closed without choosing: old value stays
- Long list scrolls, long option is readable
- Back to "nothing selected", if allowed
- Other fields that depend on the choice
- Search inside the options, if there is one
- Web: choose with the keyboard, typing jumps to an option

### Chips
Also tags.
- One or several can be selected
- Selected chip is marked
- Adding, removing, the same one twice
- Largest number
- More than fit: next line or scrolling

### Search
- Which fields it looks in
- Starts while typing, or after a tap
- Fewest characters needed
- Part of a word, several words
- Upper and lower case, accents
- Spaces at the start and end
- Nothing found
- Order of the results
- Fast typing: results match the last text
- Clearing the text
- Together with filters
- Open a result and go back: text and results are still there
- Suggestions and recent searches
- Web: search text in the address, link can be shared

### Filters and sorting
- Filter and order at the start
- Each filter alone, several together
- Active filters are visible, with their number
- Number of results
- No results
- Reset one, reset all
- Each order, up and down
- Kept after opening an item and going back
- New item appears only if it matches
- Web: filters in the address, kept after refresh

## Content

### List
- What a row shows, and what it shows if a value is missing
- Order, also for two equal values
- No items, one item, many items
- How many at first, loading more, end of the list
- Loading more: no row twice, none skipped
- Added, changed and deleted item
- Tap, swipe and long press on a row
- Pull to refresh
- Scroll position after opening an item and going back

### Table
- Columns and their order
- Sorting by column: text, numbers, dates
- Alignment of numbers, units, rounding
- Empty cell
- More columns than fit: scrolling, fixed header
- Pages: rows per page, first, last
- Selecting rows, also across pages
- Total matches the rows

### Expandable section
- Open or closed at the start
- Tap on the title, and on the arrow
- Arrow shows the state
- Opening one closes the others, or not
- Long content
- Typed text is kept after closing
- State kept after going back

### Carousel
- First item, and how many
- Swiping, arrows, dots
- After the last one: stops or starts again
- Moves by itself: speed, stops on touch
- Tap opens the item that is shown
- One item only
- Swiping doesn't scroll the page or trigger Back

### Image
- While loading, and if it is missing or broken
- Wide, tall and very small image: not stretched, cropped as designed
- Sharp, not pixelated
- Phone photo is the right way up
- Replaced image: the new one is shown everywhere
- Tap: full screen, zoom, close
- Several images: order, swiping, first and last

### Video and audio
- Starts by itself or after a tap, with or without sound
- Play, pause, jumping, volume
- Length and current time
- Full screen and back, rotation
- Phone on silent, headphones unplugged
- Call or another app with sound
- Leaving the screen or the app while it plays
- Subtitles
- Can't be loaded
- End: replay, next one

### Map
- Place and zoom at the start
- Moving, zooming with fingers and buttons
- Pins: right place, tap, many close together
- My location: allowed, denied, switched off
- Search for an address
- Map inside a page: scrolling the page still works

### Chart
- Values match the data
- Axes, units, legend
- Tap or hover shows the value
- Changing the period
- No data, one value, zero, negative, very large
- Colors can be told apart

### Badge
- What it counts
- Zero: hidden or shown
- Large number, such as 99+
- Goes up and down at the right moment
- Same number everywhere

## Messages

### Pop-up
Also dialogs and bottom sheets.
- What opens it
- Title, text, buttons
- Each button
- Other ways to close it: X, Back, tap outside, swipe down
- What is kept after each way of closing
- Screen behind it can't be used
- Content longer than the screen scrolls, buttons stay reachable
- Opened again: old or fresh content
- Double tap opens it once
- Web: Esc closes it, page behind doesn't scroll

### Short message
Also toasts, snackbars and banners.
- What triggers it
- Text, icon, color for success and error
- How long it stays, closing it
- Button inside it, such as Undo
- Several in a row
- Doesn't cover buttons
- After moving to another screen

### Tooltip
- What opens it: tap, long press, hover
- How it closes
- Near the edge of the screen: not cut off
- Doesn't cover what it explains

### Loading indicator
- When it appears, also for very short waiting
- Progress is real, reaches the end
- Goes away after success, error and cancel
- What can be used meanwhile
- Very long waiting: message or cancel

## Moving around

### Navigation bar
Top or bottom bar.
- Title, icons and their order
- Current place is marked
- Each item, and tapping the current one again
- Back: in the bar, and of the phone
- Long title
- Stays or hides while scrolling
- Place in each section kept when switching
- Web: narrow window turns it into a menu

### Tabs
- Tab selected at the start
- Selected tab is marked
- Order, and the content of each tab
- Tap, and swipe if supported
- More tabs than fit on the screen
- Tab without content
- Scroll position and typed text after switching tabs
- Back after switching tabs
- Counter on a tab
- Web: refresh and shared link open the same tab

## Whole app
Only if the ticket changes it or the project asks for it.
- Screen reader: name, role and state of the element
- Large text
- Dark mode, contrast
- Other languages, right to left
- Smallest and largest screen, rotation
- Offline, slow network, saving fails
- Web: keyboard only (Tab order, visible focus, Enter and Space), browser zoom, alternative text for images
- Web: supported browsers, Back, Forward and Refresh, the same page in two tabs
