Create ForexRate Provider project

1. Go to `File > New > Bnd OSGi Project`. This will show dialog to select Project Template

2. Select Provider project, click next. Give project name as `com.digital.banking.forex.provider` (any name ending preferably '.provider'), click next and Finish.

3. Project contains below resources:
    * `src` contains
        * `ExampleImpl` java class which can implement the API interface
    * Spring xml
        * `resources/META-INF/spring/bundle-context.xml`

4. Let's impement the Forex business logic to provide the business layer for forex

5. Rename the `ExampleImpl` class with `ForexBOImpl` 

6. Open `bnd.bnd` file and switch to `Build` view and add `com.digital.banking.forex.api` as build dependency

7. You can move `FxRate` bean from `com.digital.banking.forex.rest` project to `com.digital.banking.forex.api` project's `com.digital.banking.forex.api.beans` package. 

8. After this, you need to give `com.digital.banking.forex.api` build dependency to `com.digital.banking.forex.rest` same way in #6

6. Now implement the `Service` interface in `ForexBOImpl`

7. Provide the implementation for the method. Give type T as `FxRate` and K as `String` and implement all unimplemented methods. You can refer sample implementation at [this link](http://todo-gist-url). 

8. Provide the working implementation of the Service API

9. //TODO Camel integration demo. You can refer [sample ForexBOImpl](https://gist.github.com/sachinb4u/067914ae9e7329cf8640b18cbc67bf7b)

10. Expose OSGi service for Service interface which can be used by `com.digital.banking.forex.rest project`
```java
	<osgi:service ref="forexBOImpl">
		<osgi:interfaces>
			<value>com.digital.banking.forex.api.Service</value>
		</osgi:interfaces>
		<service-properties>
		        <!-- define name to distinguish multiple implementations-->
			<entry key="servuce-name" value="forex"/>
		</service-properties>
	</osgi:service>
```

9. Now open `launch.bndrun` from the `com.digital.banking.forex.provider` project. Click on Resolve, it will take some time and will show all the required runtime bundles, click Finish. Now run it using `Run OSGi`.

10. You can now see the OSGi console running. You can check if service is registered using below commands
    * `lb forex` - to list all bundles name containing forex
    * `inspect capability service <bundle-id>` - where bundle-id is `com.digital.banking.forex.provider` bundle from above result

11. Now let's integrate this OSGi service in Forex REST service. You can open `com.digital.banking.forex.rate` , `bundle-context.xml` and add the osgi reference for Forex BO service.
```xml
<!-- Get Forex BO osgi reference-->
<osgi:reference id="forexBOImpl" interface="com.digital.banking.forex.api.Service" 
                      filter="(service-name=forex)"/>
```

12. Now, autowire `forexBOImpl` bean to `ForexServiceImpl` 
```java
	@Autowired
	private Service<FxRate, String> forexBO;
```

13. Now use forexBO to delegate the calls for business operations. Refer [sample ForexServiceImpl change](https://gist.github.com/sachinb4u/102794d80cfbdb6c09b8aaaef58e8a77)

14. Let's now go to `launch.bndrun` and resolve dependencies again, as we are referring OSGi reference from other bundle. Click on resolve and see if it brings `com.digital.banking.forex.provider` bundle.

15. Click on `Run OSGi` to run the service with all dependencies and go to [http://localhost:8888/services/forexes](http://localhost:8888/services/forexes)

Now you got all the runtime requirements to run ForexRate service, you can click `Run OSGi` to run the framework. If everything is done fine, you would see message `Application context successfully refreshed (OsgiBundleXmlApplicationContext(bundle=com.digital.banking.forexrate.provider, config=osgibundle:/META-INF/spring/*.xml))` in the console.

11. Now let's try exposing ForexRate RESTful service from `com.digital.banking.forexrate.api` bundle

12. Add javax.ws.rs-api dependency in build path by searching in Repository view. Create ForexRateResource class in the package com.digital.banking.forexrate.provider. You can provide the implementation in the class as shown on [this link](http://rest-service-impl-gist). 

13. Make below code changes
    * Add beans as shown in [this link](http://xml-path) for ForexRateResource, jaxbXmlProvider, jsonProvider, destinationRegistry, cxfServlet
    * Register cxfServlet as OSGi service to work with HTTP whiteboard

14. Now test if it registers REST service, open launch.bndrun file, add below run requirements, click Resolve and save
    * org.apache.felix.http.jetty
    * org.apache.felix.http.whiteboard
    * org.apache.felix.webconsole
    * org.apache.felix.http.jetty

15. Run the service clicking Run OSGi in launch.bndrun. Now go to browser and open [http://localhost:8888/system/console](http://localhost:8888/system/console). It will ask for username / password (Default is admin/admin)

16. You would see all the bundles running in framework. Go to `Main > Http Service`, it will show you all the services registerd.

17. You can open the to test your REST WADL [http://localhost:8888/wfsampleservices/forexrateservices?_wadl](http://localhost:8888/wfsampleservices/forexrateservices?_wadl)