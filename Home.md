**Welcome to the black-book-bot wiki!**

Roadmap:

**DEMO 22.08.2017**

 | Area | Pessimistic | Realistic | Optimistic |
 |:-------------:|:-------------:|:------:|:---:|
 | **Environment:** |Set-up tools for code quality (Sonar, Jacoco, Checkstyle, Finsbugs) and for CI (Jenkins, Waffle) |Same as pessimistic |Same as pessimistic |
 | **Database:**    |Incomplete DB model (one table: books) which allow to read basic data |Same as pessimistic |Full database schema with tables (books, bookstore, promotions, author) and realtions 
 | **Crawler:**     |Skeleton, which allow to using REST API | Same as pessimistic|Getting books from one store using its REST Api; 60% of test coverage
 | **WebApp:**      |Consuming and displaying one page read from REST API |Consuming and displaying one page read from REST API using partial criteria (Author, Title) |Consuming and displaying books using full critetia 
 | **REST API:**    |Getting book using partial criteria; < 50% of test coverage |Getting books by partial criteria; 60% of test coverage using h2 database and REST Assured |Getting books using full criteria; 70% of test coverage using h2 database and REST Assured 

**DEMO 05.09.2017**

 | Area | Pessimistic | Realistic | Optimistic |
 |:-------------:|:-------------:|:------:|:---:|
 | **Environment:** |Set-up tools for code quality (Sonar, Jacoco, Checkstyle, Finsbugs) and for CI (Jenkins, Waffle) |Same as pessimistic |Same as pessimistic |
 | **Database:**    |Relational schema (Books, Bookstores, BookDiscounts) |same as pessimistic |same as pessimistic |
 | **Crawler:**     |One Crawler (html scrapper) which gathers data from "matras.pl"|Two crawlers: (also scrapper) which gathers data from "matras.pl" and "czytam.pl" site | Three Crawlers ("matras.pl", "czytam.pl", google books REST API) |
 | **WebApp:**      |Displays BookDiscounts|Displays BookDiscounts with textual feature search with some criteria |Displays BookDiscounts with textual search feature with full criteria|
 | **REST API:**    |GET method which returns view of all books stored in database|GET method which returns view of books with textual search (by title or author name)|GET method which returns view of books with textual search (by title or author name) and also within set price range|
|**Persistence API:**|Allows all scrappers to save their results in shared DB|Allows all scrappers to save their results in shared DB|Same as realistic|

**DEMO 08.09.2017**

| Area | Pessimistic | Realistic | Optimistic |
|:-------------:|:-------------:|:------:|:---:|
|**Environment:** |Realistic from previous demo |Optimistic from previous demo |Add statistict from code quality tools to Jenkins |
|**Database:**    |Realistic from previous demo |Optimistic from previous demo |Relational database using MySQL, integration tests of database |
|**Crawler:**     |Realistic from previous demo |Optimistic from previous demo |>75% of test coverage; 5 crawlers, one scratching bookstore page, rest will read data from REST API |
|**WebApp:**      |Realistic from previous demo |Optimistic from previous demo |>75% of test coverage; functional UI which allow to search books stored in database using multiple filters |
|**REST API:**    |Realistic from previous demo |Optimistic from previous demo |>75% of test coverage; REST allowing to communicate with our UI, and saving data from crawlers in database |
