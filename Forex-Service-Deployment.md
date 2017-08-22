## Forex Service Deployment

1. Forex service deployment can be deployed in difference ways.

## Deploy Forex Service as Executable JAR
1. Go to launch.bndrun and try running server using `Run OSGi` to check if it works fine.
   * Now click `Export`, 
   * select `Executable JAR`
   * Export to JAR `C:\temp\forex-service.jar`
   * Click Finish

2. Browse to C:\temp. Open commandline from this folder

3. Run a service using `java -jar forex-service.jar`

4. Check if service is available on [http://localhost:8888/services/forexes](http://localhost:8888/services/forexes)

## Deploy Forex Service as WAR

1. Open command line and browse to `com.digital.banking.forex.rest`. 

2. Run the commands gradle tasks, you should see all the tasks available. There is exportwar.<bndrun> file.

3. Run exportwar.launch to export a war, this will export a WAR in `com.digital.banking.forex.rest/generated/distributions/war/launch.war`

4. Rename launch.war to forex.war and copy to tomcat webapps/

5. Copy database drivers from `cnf/db-drivers` to tomcat lib folder.

6. Now run the tomcat server.

7. Check if forex.war is deployed successfully and verify if service is available on [http://localhost:8080/services/forexes](http://localhost:8080/services/forexes) 

## Deploy Forex Service as Docker Container

1. Open command line and browse to `com.digital.banking.forex.rest`

2. For this exercise, you need to have docker installed on your machine. you can quickly check the if you have docker properly installed on you machine by running command `docker run hello-world`

3. For every bndrun file `exportdockerimage` gradle task is provided. For forex, let's rename `launch.bndrun` file to `forex.bndrun` to create forex Docker Image

4. `expordokcerimage` task exports service to ocb/<bndrun-name>:latest image tag.
