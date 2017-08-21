1. Create RESTful Service project from OCB Templates - Refer [page](https://github.com/sachinb4u/ocb-customization-template/wiki/Creating-Simple-RESTful-Service)

2. Create new `FxRate` java bean to store ForexRate. Refer [sample FxRate bean here](https://gist.github.com/sachinb4u/a5edfe88ae473efad3dab842cee5a112)

3. Create new `ForexServiceImpl` class or refactor existing `ProductServiceImpl` class to use FxRate bean

4. If you have created new class for service, then add new `<jaxrs:server>` bean for `ForexServiceImpl`. 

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
Note the `<ref bean="forexServiceImpl>` and `address="/forexex"` changes

5. If you have added new package, you need to add the package in component-scan as show below
```xml
<context:component-scan base-package="<pkg1>,<pkg2>" />
```