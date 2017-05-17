**main/resources/ebean.properties:**


datasource.default=db

ebean.migration.run=true

datasource.db.username=root
datasource.db.password=root
datasource.db.databaseUrl=jdbc:mysql://127.0.0.1:3306/cba_carport
datasource.db.databaseDriver=com.mysql.jdbc.Driver

**tests/resources/test-ebean.properties:**

ebean.ddl.generate=true
ebean.ddl.run=true
ebean.ddl.createOnly=false

datasource.default=db

ebean.ddl.seedsql=test.seed.sql

ebean.migration.run=false

datasource.db.username=root
datasource.db.password=root
datasource.db.databaseUrl=jdbc:mysql://127.0.0.1:3306/cba_carport_test
datasource.db.databaseDriver=com.mysql.jdbc.Driver