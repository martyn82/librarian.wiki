## Terminology

* [[Author|Entity: Author]]
* [[AddAuthor|Process: AddAuthor]]
* [[AddBook|Process: AddBook]]
* [[Book|Entity: Book]]
* [[CheckOutBook|Process: CheckOutBook]]
* [[System|System]]

## Entities

### Book
**Description**:
The Book is a model of a real-world book in its most basic form.

**Properties**:
* Authors
* Title

**Relations**:
* Author (1..n), [Book :: written-by :: Author]

## Processes

### AddBook
**Description**:
AddBook is the process of adding a Book to the System.

**Command**:
* AddBook; adds a Book to the System.

**Event**:
* BookAdded; raised when the Book was successfully added to the System.

### AddAuthor
**Description**:
AddAuthor is the process of adding an Author to a Book.

**Command**:
* AddAuthor; add an Author to a Book.

**Event**:
* AuthorAdded; raised when an Author was added to a Book.

### CheckOutBook
**Description**:
CheckOutBook is the process of checking out a Book.

**Command**:
* CheckOutBook; checkout a Book. The Book must be Available.

**Event**:
* BookCheckedOut; raised when the Book was successfully checked out. Book became Unavailable.
