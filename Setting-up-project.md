First off you'll need to install maven
This link should do: [https://maven.apache.org/install.html](https://maven.apache.org/install.html)
You'll need maven because we are using Ebean ORM and it requires us to run some "mvn" commands in order to make everything work.

After installing maven open intelIj and create new project from version control -> Github -> use this link https://github.com/Ejdems666/CarPort.git and open newly created project.

When the project opens the IDE will prompt you with two configuration alerts. Here just click on "Add as Maven Project" and "Configure". If the alerts disappear you can access them by clicking on a bubble icon in a down right corner.

![](https://github.com/Ejdems666/CarPort/blob/master/wiki-resources/Screen%20Shot%202017-04-13%20at%2020.15.47.png?raw=true)

When this is done open console (alt+f12) and run "mvn clean test" which will generate all the generic resources of Ebean.

That said, you need to mark the generated directory as a generated sources root like this:
![](https://github.com/Ejdems666/CarPort/blob/master/wiki-resources/Screen%20Shot%202017-04-13%20at%2019.55.00.png?raw=true)

Now it should be possible to compile the code (no code marked with red color)

Now we'll create a tomcat configuration. if you press alt+shit+f10 (open all current run options) click on edit configurations in the opened window. Then add new configuration by clicing on a plus icon in top left corner. Choose tomcat.
![](https://github.com/Ejdems666/CarPort/blob/master/wiki-resources/Screen%20Shot%202017-04-13%20at%2019.58.54.png?raw=true)

Choose your tomcat install directory from the dropdown and click on a "fix" button in the bottom to specify what will be deployed.
![](https://github.com/Ejdems666/CarPort/blob/master/wiki-resources/Screen%20Shot%202017-04-13%20at%2019.59.03.png?raw=true)

That should open a window where you can add a new artifact, choose web app exploded -> from modules -> carport and "ok".
![](https://github.com/Ejdems666/CarPort/blob/master/wiki-resources/Screen%20Shot%202017-04-13%20at%2019.59.11.png?raw=true) 

Now we'll add maven command that the IDE will run every time we'll deploy.
To do that click on a plus icon in the "before launch" window and choose maven goal.
Then type "package -DskipTests". It's super important to run this before building artifact, so make sure the maven goal is shown before the build artifact step, just like it is on the picture (to change order just drag and drop the steps).
![](https://github.com/Ejdems666/CarPort/blob/master/wiki-resources/Screen%20Shot%202017-05-16%20at%2020.02.00.png)

Optionally we can add an Ebean plugin (not necessary though), you can download it by going to settings->plugins->browse repositories
and searching for Ebean:
![](https://github.com/Ejdems666/CarPort/blob/master/wiki-resources/Screen%20Shot%202017-04-13%20at%2020.43.58.png?raw=true)

Then you'll have to restart after that don't forget to enable the plugin in build tab:
![](https://github.com/Ejdems666/CarPort/blob/master/wiki-resources/Screen%20Shot%202017-04-13%20at%2020.02.31.png?raw=true)


You should be good to go now.
to run the whole thing simply press alt+shift+f10 and choose your tomcat configuration.

Hint if you have tomcat running you can access it quickly with alt+4 or cmd+4 on Mac

To run the thing you will also need a database. We use db migrations that are coming with ebeans so, just run the main method in tests/main/ApplyMigrations.java (first delete all tables from database if there are already some)

To configure the name of the database and username and password go to resources/ebean.properties in main or resource/test-ebean.properties in the test directory.

To test that everything is working you can either try to make the app use database, for instance by going to the store page.
![](https://github.com/Ejdems666/CarPort/blob/master/wiki-resources/Screen%20Shot%202017-04-13%20at%2020.52.13.png?raw=true)

 



