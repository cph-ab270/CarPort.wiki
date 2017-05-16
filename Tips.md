# Tests

Best way to run tests is to use inbuild IntelIj test runner.
To run all tests right click directory /tests/java/org.cba and select run all tests and select NG test runner![](https://github.com/Ejdems666/CarPort/blob/master/wiki-resources/Screen%20Shot%202017-05-16%20at%2020.05.50.png)

To make sure that entity beans are enhanced every time open the test runner config by alt+shift+f10 and selecting "Edit..":
![](https://github.com/Ejdems666/CarPort/blob/master/wiki-resources/Screen%20Shot%202017-05-16%20at%2020.06.14.png)

Then add this mvn goal "package -DskipTests" to launch config:![](https://github.com/Ejdems666/CarPort/blob/master/wiki-resources/Screen%20Shot%202017-05-16%20at%2020.06.27.png)

And you're good to go, optionally you can rename the test runner. And save the configurations again through alt+shit+f10

###  If the tests don't pass:
1. there are some tables in your test database, that are not mapped in the form of entity beams, if this is the case, simply delete all tables from your testing database. Read the log, if it throws SQLExceptions it's probably this
2. There is a logical error in tests, so they don't pass for real