# Chapter 8 Exercises: Questions 1, 2 and 3
## Question 1: Noun–verb analysis and a UML class diagram

### 1. Nouns → candidate classes

| Noun | Decision | Reason |
|---|---|---|
| member | **Class `Member`** | A person with state (loans, holds, late fee) and behaviour. |
| item | **Abstract class `Item`** | Common parent of books and DVDs. |
| book, DVD | **Classes `Book`, `DVD`** | Kinds of item with different loan periods. |
| librarian | **Class `Librarian`** | A person with different powers from a member. |
| hold | **Class `Hold`** | Must be remembered over time (who, which item, when). |
| catalogue | **Class `Catalogue`** | Holds the collection of items; librarians add to it. |
| loan ("on loan") | **Class `Loan`** | Records a borrowing: which item, which member, due date. |
| library | Rejected | The whole system, not one object inside it. |
| title, catalogue number | Rejected → attributes | Simple values describing an `Item`. |
| three weeks, one week | Rejected → attribute values | Each kind of item's loan period (`getLoanPeriodDays()`). |
| reference-only | Rejected → attribute | A yes/no property of an item (`referenceOnly : boolean`). |
| member number | Rejected → attribute | Identifies a user (`id`). |
| late fee | Rejected → attribute | An amount stored on `Member` (`lateFee : double`). |

I also added **`User`**, which is not a noun in the specification, as a common
supertype for `Member` and `Librarian` (see step 3).

### 2. Verb phrases → responsibilities

| Verb phrase | Responsibility | Class |
|---|---|---|
| members borrow items | `borrow(item) : Loan` | `Member` (asks `Item.isBorrowable()`) |
| each item has a title and catalogue number | `getTitle()`, `getCatalogueNumber()` | `Item` |
| can be borrowed for three weeks / one week | `getLoanPeriodDays()` | `Book`, `DVD` |
| reference-only items cannot be borrowed | `isBorrowable()` | `Item` |
| members log in with a member number | `logIn(id, password)` | `User` |
| place a hold on an item | `placeHold(item) : Hold` | `Member` |
| item is currently on loan | `isOnLoan()`, `addHold(hold)` | `Item` |
| librarians add new items to the catalogue | `addItem(...)` | `Librarian` → `Catalogue` |
| librarians waive a member's late fee | `waiveLateFee(member)` | `Librarian` → `Member.clearLateFee()` |

### 3. Inheritance and interfaces

- **Book and DVD are subclasses of an abstract `Item`.** The loan period is a
  rule about the *kind* of item, so each subclass implements the abstract
  `getLoanPeriodDays()`. *Alternative:* a `loanPeriodDays` field on a single
  `Item` class. That is simpler and lets new item types be added without new
  classes, but nothing stops a book being given the wrong period.
- **Reference-only is a `boolean` field, not a subclass or interface.** It is
  independent of Book/DVD (a reference book is still a book). A
  `ReferenceItem` subclass would need multiple inheritance, and a `Borrowable`
  interface on `Book` would make reference-only books impossible. *Trade-off:*
  `borrow` has to check `isBorrowable()` at run time instead of the type
  system preventing it.
- **`Member` and `Librarian` share an abstract `User`** with `id`, `name` and
  `logIn()`. *Caveat:* the specification only says that *members* log in; I
  assumed librarians do too. If they don't, `User` would only hold `name`, and
  it might not be worth having.
- **No interface was needed.** No single behaviour is shared by unrelated
  classes.

### 4. UML class diagram

See [`plantuml/exercises/library-uml-starter.puml`](../plantuml/exercises/library-uml-starter.puml).
## Question 2: Scenario walk-through

**Scenario:** A member places a hold on an item that is currently on loan.

### Pass 1
1. `Member` asks to place a hold on an `Item`.
2. `Member` needs to check that the item is currently on loan. **Gap:** loans are stored on `Member`, so `Item` has no way to know whether it is on loan; we would have to search every member's loans.
   **Fix:** add `currentLoan : Loan` and `isOnLoan()` to `Item`. Restart.

### Pass 2
1. `Member` calls `item.isOnLoan()` and gets `true`.
2. `Member` creates a `Hold` (member, item) and adds it to its own `holds` list.
3. When the item is returned, something must know that a member is waiting for it. **Gap:** only `Member` knows about the hold; `Item` does not.
   **Fix:** add `holds : Queue<Hold>` and `addHold(hold)` to `Item`. Restart.

### Pass 3 (stable)
| Step | Responsible class | Collaborates with |
|---|---|---|
| 1. Check the item is on loan (`item.isOnLoan()`) | `Member` | `Item` |
| 2. Create the hold | `Member` | `Hold` |
| 3. Record the hold (own `holds` list) and queue it on the item (`item.addHold(hold)`) | `Member` | `Item` |

No new gaps, so the design is stable. (These additions are already in the class diagram from Question 1.)

### Who should know whether an item is on loan?
- **`Item` (a `currentLoan` field).** This is my choice. It is a fast, direct lookup, and the walk-through needs it.
  *Trade-off:* the loan is recorded in two places (`Member.loans` and `Item.currentLoan`), so borrowing and returning must update both or they will disagree.
- **`Member` (search its `loans`).** Each loan is stored in only one place.
  *Trade-off:* answering "is this item on loan?" means searching every member's loans, which is slow and awkward. This is why Pass 1 failed.
- **A separate `Circulation` (loan registry) class.** It keeps all loans in one place, which makes it easy to answer questions like "all overdue loans."
  *Trade-off:* it adds another class, and `Member` and `Item` must go through it for every loan operation.

---

## Question 3: From a user story to a use case

**Use Case: Reserve a Study Room**

**Primary actor:** Student

**Preconditions:**
- The student is signed in.
- The student has selected a room, date, and time.

**Trigger:** The student asks the system to reserve the selected room for the selected time.

**Success outcome:** A reservation for that room and time is recorded under the student's name, no other reservation for that room overlaps it, and the student is shown a confirmation.

**Main success scenario:**
1. The student asks to reserve the selected room for the selected time.
2. The system checks that the room is still available at that time.
3. The system records the reservation for the student.
4. The system displays a confirmation showing the room, date, and time.

**Extensions:**
- **2a. The room is no longer available** (another reservation was made after the student selected it).
    1. The system tells the student that the room is no longer available at that time.
    2. No reservation is recorded. The student may choose another room or time, and the use case ends.
- **3a. The system cannot record the reservation.**
    1. The system tells the student that the reservation was not made and that they may try again.
    2. *The user sees:* an error message and no confirmation. *System state:* unchanged, with no reservation recorded.

### Review
- **One user goal?** Yes. It only covers reserving a room. Searching for rooms and cancelling a booking would be separate use cases.
- **Preconditions are facts, not hidden steps?** Yes. Signing in and selecting a room happen before this use case starts.
- **Each step is an actor action or an observable system response?** Yes.
- **Alternative and failure paths are separate from the main path?** Yes. They are in the extensions, tied to steps 2 and 3.
- **Testable success outcome?** Yes. Check that the reservation exists, that nothing overlaps it, and that a confirmation was shown.
- **No UI widgets, classes, methods, or database details?** Yes. (Design note for later: steps 2 and 3 must happen as one unit, or two students could both pass the check in step 2 and book the same room.)