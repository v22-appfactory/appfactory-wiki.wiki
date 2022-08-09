This is an analysis of the work required to change from Postgres to Oracle


## Purpose:
Due to uncertainty in the eventual deployment environment of Appfactory, there has been discussion about possibly needing to switch to a different database engine. This page attempts to record what information has been gathered so far about the work needed to facilitate a change in databases.
##


## Challenges:
Before discussing the specifics of the work required it will be helpful to discuss some of the challenges that will be faced when setting up a development environment.

Currently, Oracle does not provide support for their database on ARM (aarch64) based CPUs (i.e. M1 MacBook). It may possible to emulate an Intel CPU (x86) using a software such [[colima | https://github.com/abiosoft/colima]] but this has not been tested and will almost certainly result in a big penalty to performance. The best solution would be to use a machine with an Intel CPU for development until Oracle provides database support to ARM.

Below is a link to an article with information on running Oracle Express DB on an M1 Mac but this still needs to be tested.

[[Running Oracle Express on M1 Mac | https://stackoverflow.com/questions/67395995/how-to-install-oracle-database-express-on-mac-m1/70719164#70719164]]

There is another possible option for devs on ARM CPUs, and that would be to use Oracle Instant Client to connect a node.js application to connect to an Oracle DB cloud instance. Oracle offers a free instance of their cloud database that could be used to test queries and database functions for development. However, only Oracle Databases latest version is available to use and this may cause issues if the production environment is using an older version.

Also, to use Oracle Instant Client on an M1 Mac it will be necessary to run it as a Docker container using [[colima | https://github.com/abiosoft/colima]] because it does not run on the Mac OS natively.
##


## Areas of focus:
The following list represents where the majority of the work needed will happen.
* node-oracledb (npm package)
* Switch to a supported ORM
* Rewrite database functions
* Migrate existing data
* More research


