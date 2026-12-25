# Test case template

Use these fields, in this order, with these names. The same names every time let a tester compare two sets of cases and let a tool import them.

| Field | What goes in |
|---|---|
| **ID** | The story's ID and a number: `US-05-TC-01`. No story ID: `TC-01` |
| **Title** | What is checked and under which condition, in one line |
| **Requirement** | The criteria it covers: `AC 3`. For a requirement outside the criteria, the part of the story: `Description`, `Notes`. For a mobile check, its name: `Mobile: rotation` |
| **Priority** | Must, Critical, Major or Minor, or the project's own scale |
| **Labels** | Only the project's own labels. None defined: `-` |
| **Preconditions** | The state before step 1, with the test data. None: `-` |
| **Steps** | Numbered, one user action each |
| **Expected result** | One for each step |

**Two kinds of expected result**
- **On the way:** a few words about what happens on the screen, so the tester doesn't get lost.
- **Checked:** starts with the criterion in bold and is written in full, with the exact texts.

If the story doesn't give the main result, the checked result starts with **Needs answer** and the number of the question, and quotes the words of the story.

## Layout of the questions

| No. | Ask | Question | Blocks |
|---|---|---|---|
| Q1 | BA/PO | What does the user see when they tap **Undo** without a connection? The story says only that this "is handled" | TC-02 |

## Layout of a case

### US-05-TC-01: Undo brings back a removed item
**Requirement:** AC 2, AC 3 | **Priority:** Critical | **Labels:** -
**Preconditions:** The list "Groceries" has the items Milk, Bread and Eggs, in this order.

| # | Step | Expected result |
|---|---|---|
| 1 | Open "Groceries" | The three items are shown |
| 2 | Swipe Bread to the left | **AC 2:** Bread is gone from the list. The message "Item removed" appears with the button **Undo** |
| 3 | Tap **Undo** | **AC 3:** Bread is back between Milk and Eggs |

### US-05-TC-02: Undo without a connection
**Requirement:** AC 4 | **Priority:** Major | **Labels:** -
**Preconditions:** As in TC-01, with airplane mode on.

| # | Step | Expected result |
|---|---|---|
| 1 | Swipe Bread to the left | Bread is gone from the list |
| 2 | Tap **Undo** | **AC 4: Needs answer (Q1).** The story says only that this "is handled" |
