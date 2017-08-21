1. Create RESTful Service project `com.digital.banking.forex.rest` from OCB Templates - Refer [page](https://github.com/sachinb4u/ocb-customization-template/wiki/Creating-Simple-RESTful-Service)

2. Create new `FxRate` java bean to store Forex Rate. Refer [sample FxRate bean here](https://gist.github.com/sachinb4u/a5edfe88ae473efad3dab842cee5a112)

3. Create new `ForexServiceImpl` class or refactor existing `ProductServiceImpl` class to use FxRate bean. Refer [sample ForexServiceImpl with BO](https://gist.github.com/sachinb4u/311b3c2837febfd809a3f37cd97f61fb)

4. Add Sample Forex Rates - refer [sample forex rates](https://gist.github.com/sachinb4u/2e31e5e8e40970f504d27063f44f8b0c)

5. If you have created new class for service, then add new `<jaxrs:server>` bean for `ForexServiceImpl`. Or if existing `ProductServiceImpl` is updated then you can update `<jaxrs:server>` bean accordingly.

```xml
	<jaxrs:server id="foreRestService" address="/forexes">
		<jaxrs:providers>
			<ref bean="jaxbXmlProvider" />
			<ref bean="jsonProvider" />
		</jaxrs:providers>
		<jaxrs:serviceBeans>
			<ref bean="forexServiceImpl" />
		</jaxrs:serviceBeans>
	</jaxrs:server>
```
* Note the `<ref bean="forexServiceImpl>` and `address="/forexex"` changes

6. If you have added new package, you need to add the package in component-scan as show below
```xml
<context:component-scan base-package="<pkg1>,<pkg2>" />
```

6. Now open `launch.bndrun` and resolve to get all runtime dependencies.

7. Click on `Run OSGi` to run the service.

8. Open browser and go to [http://localhost:8888/services/forexes ](http://localhost:8888/services/forexes )to see the service running