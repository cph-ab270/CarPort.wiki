We use db migrations that are coming with ebeans.

So, to have db up to date just run the main method in tests/java/main/ApplyMigrations.java (first delete all tables from database if there are already some).

To change database don't do anything in phpMyAdmin but modify the entities instead and than run tests/java/main/MainDbMigration.java with new version number and description of change. this will create sql script with changes and if you than run ests/java/main/ApplyMigrations.java it will apply all the changes accordingly to the actual database.

**Don't forget** to add the generated migration files in main/resources/dbmigrations to git so we all have them.

**If the migrations fail** it's probably because the changed entities are not enhanced so just run mvn package -DskipTests in the console to enhance them.

This video demonstrates everything:
[https://www.youtube.com/watch?v=n7VXOFwM2og&feature=youtu.be](https://www.youtube.com/watch?v=n7VXOFwM2og&feature=youtu.be)