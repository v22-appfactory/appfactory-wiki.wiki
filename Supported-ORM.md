Switch to a supported ORM
As of writing this Sequelize does not support Oracle DB and there are not any viable npm packages to solve this problem. So it will be necessary to switch to a different ORM if using an Oracle DB.

Before switching out the Sequelize ORM it may be helpful to install the new ORM and remove Sequelize one database call at a time, adding each with the new ORM.

There are several Object Relational Mappers (ORM) that will work with Oracle DB, but only two of them have the popularity and support needed to be viable options. They are:

[Knex.js](https://knexjs.org/)
[TypeORM](https://typeorm.io/)
Knex is the more mature and popular of the two, but TypeORM offers better support for typescript (if needed in the future). Both of these ORMs seem like they would work well so this decision may just come down to developer preference. It is worth noting that the developer community seems to prefer the documentation of TypeORM vs Knex. More research into which one is the better fit for this project may be needed.

The majority of the work involved in switching ORMs will be in replacing every Sequelize usage throughout the Services project. It will be necessary to go through every file, mainly focused in controllers, and helper files, to find each usage and replace it with the new ORMs database call. All the data models will have to be changed into the format the works for the new ORM.

Its not known if the functions and methods that currently use Sequelize will need to be refactored due to an incompatibility in the returned data types from a new ORM. More research will be needed in this area after an a new ORM is selected.