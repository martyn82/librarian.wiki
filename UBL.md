# Librarian project Ubiquitous Language

## Nouns

### Book
**Description**:
The Book entity is a model of a real-world book in its most basic form.

**Relations**:
* Author (1..n), [Book :: written-by :: Author]

### Author
**Description**:
The Author entity is a model of a real-world book author.

**Relations**:
* Book (1..n), [Author :: is-author-of :: Book].

## Processes

### RegisterBook
**Description**:
The RegisterBook process is the process of registering a Book in the system.

**Commands**:
* RegisterBook

**Events**:
* BookRegistered; raised when book was successfully registered.
