## Ubiquitous Language

## Terminology

### System
**Description**:
The System is the whole of all components, objects, processes, and actors in the project. Any action on an object in a component by an actor through a process is also considered an action on the System.

## Entities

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

### AddBook
**Description**:
AddBook is the process of adding a Book to the System.

**Command sequence**:
* AddBook; adds a Book to the System.
* AddAuthor; adds an Author to the Book.

**Event sequence**:
* AuthorAdded; raised when author was successfully added to the Book.
* BookAdded; raised when the Book was successfully added to the System.
