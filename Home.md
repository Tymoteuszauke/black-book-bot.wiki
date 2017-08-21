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

**DEMO 22.08.2017**

| Area | Pessimistic | Realistic | Optimistic |
|:-------------:|:-------------:|:------:|:---:|
|**Environment:** |Realistic from previous demo |Optimistic from previous demo | |
|**Database:**    |Realistic from previous demo |Optimistic from previous demo | |
|**Crawler:**     |Realistic from previous demo |Optimistic from previous demo | |
|**WebApp:**      |Realistic from previous demo |Optimistic from previous demo | |
|**REST API:**    |Realistic from previous demo |Optimistic from previous demo | |
