> OCB provides capability to export any bndrun as 
>    * Executable JAR
>    * WAR
>    * Docker Image
>
> There are no extra coding efforts that you need to make to support these deployment options. This comes out of the box from OCB

Let's see how we can use these deployment options for Forex Service.

First rename `launch.bndrun` in `con.digital.banking.forex.rest` project to `forex.bndrun`. All export options use `bnrun` filename to export it as JAR, WAR, DockerImage

## Deploy Forex Service as Executable JAR
1. Open `forex.bndrun` in Eclipse IDE and try running it by clicking `Run OSGi` to check if it works fine.
   * 
2. Now click `Export` then select `Executable JAR` and Export to JAR `C:\temp\forex-service.jar`

3. Open command and go to `C:\temp` from this folder and run a service using `java -jar forex-service.jar`

4. Now open browser and visit [http://localhost:8888/services/forexes](http://localhost:8888/services/forexes).

## Deploy Forex Service as WAR

1. Open command line and browse to `com.digital.banking.forex.rest`. 

2. Run the commands `gradle tasks`, you should see all the tasks available. There is exportwar.<bndrun> file.

3. Run exportwar.forex to export a forex.war, this will export a WAR in `com.digital.banking.forex.rest/generated/distributions/war/forex.war`

4. Copy `forex.war` to tomcat `webapps` folder

5. Copy database drivers jars from `cnf/db-drivers` to tomcat lib folder.

6. Now run the tomcat server.

7. Check if forex.war is deployed successfully and browse to [http://localhost:8080/services/forexes](http://localhost:8080/services/forexes)

## Deploy Forex Service as Docker Container

1. Open command line and browse to `com.digital.banking.forex.rest`

2. For this exercise, you need to have docker installed on your machine. you can quickly check the if you have docker properly installed on you machine by running command `docker run hello-world`

3. For every bndrun file `exportdockerimage` gradle task is provided. For forex, let's rename `launch.bndrun` file to `forex.bndrun` to create forex Docker Image

4. `expordokcerimage.forex` task exports service to `ocb/forex:latest` image tag.

5. Check if Docker Image has been built by running `docker images` and it should show like this
```
REPOSITORY                                         TAG                 IMAGE ID            CREATED             SIZE
ocb/forex                                          latest              6a34e535a0d6        About an hour ago   308MB
```
6. Now run docker container with command `docker run -p 8787:8888 ocb/forex`. This would provide forex service on url [http://localhost:8787/services/forexes](http://localhost:8787/services/forexes)
