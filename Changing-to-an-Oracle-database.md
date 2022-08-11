This is an analysis of the work required to change from Postgres to Oracle
***


## Purpose:
Due to uncertainty in the eventual deployment environment of Appfactory, there has been discussion about possibly needing to switch to a different database engine. This page attempts to record what information has been gathered so far about the work needed to facilitate a change in databases.
***

## Challenges:
Before discussing the specifics of the work required it will be helpful to discuss some of the challenges that will be faced when setting up a development environment.

Currently, Oracle does not provide support for their database on ARM (aarch64) based CPUs (i.e. M1 MacBook). It may possible to emulate an Intel CPU (x86) using a software such [[colima | https://github.com/abiosoft/colima]] but this has not been tested and will almost certainly result in a big penalty to performance. The best solution would be to use a machine with an Intel CPU for development until Oracle provides database support to ARM.

Below is a link to an article with information on running Oracle Express DB on an M1 Mac but this still needs to be tested.

[[Running Oracle Express on M1 Mac | https://stackoverflow.com/questions/67395995/how-to-install-oracle-database-express-on-mac-m1/70719164#70719164]]

There is another possible option for devs on ARM CPUs, and that would be to use Oracle Instant Client to connect a node.js application to connect to an Oracle DB cloud instance. Oracle offers a free instance of their cloud database that could be used to test queries and database functions for development. However, only Oracle Databases latest version is available to use and this may cause issues if the production environment is using an older version.

Also, to use Oracle Instant Client on an M1 Mac it will be necessary to run it as a Docker container using [[colima | https://github.com/abiosoft/colima]] because it does not run on the Mac OS natively.
***


## Areas of focus:
The following list represents where the majority of the work that is needed will happen.
* node-oracledb (npm package)
* Switch to a supported ORM
* Rewrite database functions
* Migrate existing data
* More research

### node-oracledb
This module will be necessary to install to allow the node.js application to communicate with the Oracle DB. It can be installed through npm if using an Intel CPU.

When using an M1 Mac this package will need to be downloaded and compiled manually using the following instructions:

[[Install node-oracledb | https://oracle.github.io/node-oracledb/INSTALL.html#github]]

In addition, it may be necessary to run the Services project in containers after installing this module because it is not natively supported on Mac OS but further testing would be necessary to verify this.

### Switch to a supported ORM
As of writing this Sequelize does not support Oracle DB and there are not any viable npm packages to solve this problem. So it will be necessary to switch to a different ORM if using an Oracle DB.

Before switching out the Sequelize ORM it may be helpful to install the new ORM and remove Sequelize one database call at a time, adding each with the new ORM.

There are several Object Relational Mappers (ORM) that will work with Oracle DB, but only two of them have the popularity and support needed to be viable options. They are:
* [[Knex.js | https://knexjs.org/]]
* [[TypeORM | https://typeorm.io/]]

Knex is the more mature and popular of the two, but TypeORM offers better support for typescript (if needed in the future). Both of these ORMs seem like they would work well so this decision may just come down to developer preference. It is worth noting that the developer community seems to prefer the documentation of TypeORM vs Knex. More research into which one is the better fit for this project may be needed.

The majority of the work involved in switching ORMs will be in replacing every Sequelize usage throughout the Services project. It will be necessary to go through every file, mainly focused in controllers, and helper files, to find each usage and replace it with the new ORMs database call. All the data models will have to be changed into the format the works for the new ORM.

Its not known if the functions and methods that currently use Sequelize will need to be refactored due to an incompatibility in the returned data types from a new ORM. More research will be needed in this area after an a new ORM is selected.

### Rewrite database functions
It will be necessary to take all the functions and stored procedures that are in use in the Postgres DB and rewrite them in Oracles procedural language dialect, PL/SQL.

More research will be needed in this area to determine how difficult/time consuming this step will be.

### Migrate existing data
All the tables, schemas, and data need to be migrated to Oracle.

More research will be needed in this area.

### More research
This list of required work is not complete and as the topic of switching databases is further explored, this list is expected to grow with new requirements.

***

## Next steps:
* Determine if the version of Oracle DB used in production can support the virtual tables used in Appfactory
* Determine if it is necessary to run Services in a container with node-oracle module installed
* Continue research in needed areas
* Test the performance of Oracle Express DB instance running in colima

***

## TBD
* Details of Oracle support for JSON columns.  What version supports this (for comparison to Oracle versions in customer network)
* Examples of converting Postrgesql to Oracle procedures.  Where do the differences exist.
* Examples of converting Sequelize to Knex.js.
  * Comparison of Sequelize calling a SQL procedure to Knex calling a procedure.
  * Comparison of Sequelize model queries to Knex model (if it exists)
  * Discussion of where the changes would take place.  Are the controllers being replaced?  Are the models being replaced and how different would that be?  Can the database calls be further modularized so that the controllers only need to make calls to a layer that gets replaced rather than touching every controller?

__NOTE:__ I wouldn't try to do this in one page.  I would create an overview page with links to discussions of each of the bullets above.
