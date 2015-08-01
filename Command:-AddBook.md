### Description
The AddBook command adds a [[Book|Entity: Book]] to the [[System|System]].

### Properties
* **Id**; [[UUID|UUID]]; _The newly generated identity for the [[Book|Entity: Book]]._
* **Authors**; [[AddAuthor|Command: AddAuthor]][]; _An array of [[AddAuthor|Command: AddAuthor]] commands that define the [[Author|Entity: Author]]s of the [[Book|Entity: Book]]._
* **Title**; string; _The title of the [[Book|Entity: Book]]._
* **ISBN**; string; _The ISBN of the [[Book|Entity: Book]]._
