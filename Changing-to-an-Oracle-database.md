This is an analysis of the work required to change from Postgres to Oracle

## Purpose:
Due to uncertainty in the eventual deployment environment of Appfactory, there has been discussion about possibly needing to switch to a different database engine. This page attempts to record what information has been gathered so far about the work needed to facilitate a change in databases.
##
## Challenges:
Before discussing the specifics of the work required it will be helpful to discuss some of the challenges that will be faced when setting up a development environment.

Currently, Oracle does not provide support for their database on ARM (aarch64) based CPUs (i.e. M1 MacBook). It may possible to emulate an Intel CPU (x86) using a software such as Rosetta 2 or QEMU but this has not been tested and will almost certainly result in a big penalty to performance. The best solution would be to use a machine with an Intel CPU for development until Oracle provides database support to ARM.

There is another possible option for devs on ARM CPUs, and that would be to use Oracle Instant Client to connect a node.js application to connect to an Oracle DB cloud instance. Oracle offers a free instance of their cloud database that could be used to test querys and database functions for development. However, only Oracle Database latest version is available to use and this may cause issues if the production environment is using an older version.

## Areas of focus:
The following list represents where the majority of the work needed will happen.
* node-oracledb (npm package)
* Switch to a supported ORM
* Rewrite database functions
* Migrate existing data
* More research


