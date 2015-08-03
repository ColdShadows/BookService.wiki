Q1. What are the names of your controller methods?

A. For the Author controller, the methods are "GetAuthors", "GetAuthor", "PutAuthor", "PostAuthor" and "DeleteAuthor", "Dispose", and "AuthorExists". For the Book controller, the methods are "GetBooks", "GetBook", "PutBook", "PostBook" and "DeleteBook", "Dispose", and "BookExists".

Q2. How many tables will your database contain?

A. As of this moment, there will be 2 tables in our database.

Q3. What model types did you create, and what do they store?

A. For "Author", there is an int for an id, and a required string for a name. For "Book", there is an int for an is, a required string for a title, an int for year, decimal for price, and a string for genre, an int AuthorID for use as a foreign key, and an Author named Author.