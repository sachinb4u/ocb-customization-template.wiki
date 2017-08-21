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



