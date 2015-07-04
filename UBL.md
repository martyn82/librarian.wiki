## Ubiquitous Language

## View Models

### Book
**Description**:
The Book is a model of a real-world book in its most basic form.

**Properties**:
* Authors
* Title

**Relations**:
* Author (1..n), [Book :: written-by :: Author]

### Author
**Description**:
The Author is a model of a real-world book author.

**Properties**:
* Books
* First name
* Last name

**Relations**:
* Book (1..n), [Author :: is-author-of :: Book].

## Processes

### RegisterBook
**Description**:
RegisterBook is the process of registering a Book in the system.

**Command sequence**:
1. RegisterBook; registers a Book in the system.
2. AddAuthor; adds an Author to the Book.

**Event sequence**:
* AuthorAdded; raised when author was successfully added to the Book.
* BookRegistered; raised when the Book was successfully registered.
