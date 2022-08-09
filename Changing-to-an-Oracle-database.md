This is an analysis of the work required to change from Postgres to Oracle

## Purpose:
Due to uncertainty in the eventual deployment environment of Appfactory, there has been discussion about possibly needing to switch to a different database engine. This page attempts to record what information has been gathered so far about the work needed to facilitate a change in databases.

## Areas of focus:
The following list represents where the majority of the work needed will happen.
* node-oracledb (npm package)
* Switch to a supported ORM
* Rewrite database functions
* Migrate existing data
* More research

## Challenges:
