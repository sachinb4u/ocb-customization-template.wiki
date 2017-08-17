Create ForexRate Provider project

1. Go to `File > New > Bnd OSGi Project`. This will show dialog to select Project Template

2. Select Provider project, click next. Give project name as `com.digital.banking.forexrate.provider` (any name ending preferably '.provider'), click next and Finish.

3. This would create project `com.digital.banking.forexrate.provider` in your workspace.

4. Project contains below resources:
    * Spring xmls
        * /resources/META-INF/spring/bundle-context-osgi.xml
        * /resources/META-INF/spring/bundle-context.xml
    * Example POJO

5. Rename the Example class with ForexRateServiceImpl

6. Open bnd.bnd Build view and add com.digital.banking.forexrate.api as build dependency.

6. Now implement the ResourceService interface in ForexRateServiceImpl

7. Provide the implementation for the method. You can refer sample implementation at [this link](http://todo-gist-url). Give type T as FxRate and K as String, on error clicl implement all unimplemented methods.

8. PRovide the working implementation of the ResourceService API

9. Now open launch.bndrun from the `com.digital.banking.forexrate.provider` project. In `Run Requirements` view add com.digital.banking.forexrate.provider project. Click on Resolve, it will take some time and will show all the required runtime bundles, click Finish

10. Now you got all the runtime requirements to run ForexRate service, you can click `Run OSGi` to run the framework. If everything is done fine, you would see message `Application context successfully refreshed (OsgiBundleXmlApplicationContext(bundle=com.digital.banking.forexrate.provider, config=osgibundle:/META-INF/spring/*.xml))` in the console.

11. Now let's try exposing ForexRate RESTful service from `com.digital.banking.forexrate.api` bundle

