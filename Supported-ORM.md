# Define the problem:
The ORM that is currently being used in the project, Sequelize, does not support Oracle database at this time. A different ORM or query builder will be needed and every database call made by Sequelize will need to be replaced.

# Our options:
There are two viable options to replace Sequelize, [Knex.js](https://knexjs.org/) and [TypeORM](https://typeorm.io/).

## TypeORM:
### Pro's:
* Is a full ORM, allowing for Modeling of database objects.
* Slightly simpler syntax for some database calls
* Can define relations between objects

### Con's:
* TypeORM is intended for projects that are using TypeScript
* Hard to find documentation on using TypeORM in a javascript project beyond the most basic uses
* Installing TypeScript would present a new set of challenges

## Knex.js:
### Pro's:
* Easy to install in our project
* Works well with Oracle
* Good documentation

### Con's:
* Not an ORM, but is a query builder
* Does not use object models
* Queries may be slightly longer and more complex
* Slightly longer development time

# Recommendation:
While TypeORM is a full ORM like Sequelize, and provides all the same features and functionality, it would not be a great fit for our project because it is intended for use with TypeScript projects. We would miss out on all the benefits of using TypeScript, not have good documentation and it would take longer to implement.

Knex.js is the better choice for our project. There are no significant challenges to using it in our project and will allow for faster development time vs TypeORM.