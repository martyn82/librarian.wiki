### Description
The Book is a model of a real-world book. The Book entity is the [[Aggregate|Aggregate]] of Book and [[Author|Entity: Author]].

### Properties

* **Authors**; Author[]; _[[Set|Set]] of [[Author|Entity: Author]]s._
* **Available**; boolean; _Flag that indicates whether the Book is Available for check out._
* **Title**; string; _The Book title._
* **ISBN**; string; _The Book international standard book number._

### Relations
* **[[Author|Entity: Author]]**; 1-to-many; written-by
