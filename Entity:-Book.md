### Description
The Book is a model of a real-world book.

### Properties
* Authors; Author[]; [[Set|Set]] of [[Author|Entity: Author]]s.
* Available; boolean; bit that indicates whether the Book is Available for check out.
* Title; string; the Book title.
* ISBN; string; the Book international standard book number.

### Relations
#### [[Author|Entity: Author]]
* written-by
* Cardinality: 1-to-many
