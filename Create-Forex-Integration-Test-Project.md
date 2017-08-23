## Create Forex Integration Test Project

1. Let's see how we can write Integration Test for Forex RESTful service

2. Go to `File > New > Bnd Project` and select `Integration Test Project` in OCB Project templates and create project with name `com.digital.banking.forex.it`

3. Open bnd.bnd file of the project and switch to `Run` view and add a project which you want to run as part of Integration test so add `com.digital.banking.forex.it` to run requirements list.

4. After adding run requirements, click on resolve to get all run bundles and save the result.

5. There is `ExamplIntegrationTest` created which actually expect Sevlet to be available with the filter criteria.

6. To run the Integration Test, you can right click on the `ExampleIntegrationTest`, select `Run As > Bnd OSGi Test Launcher (JUnit)` to run the test case

7. This will run the testcases with all runtime dependencies and provide you the result.

8. Forex GET  [http://localhost:8888/services/forexes/12](http://localhost:8888/services/forexes/12) gives you FxRate with id 12. Let's write a testcase to see if GET is working. Here is the sample code for the test case
```java
	@Test
	public void testGetFxRate() {

		List<Object> providers = new ArrayList<>();
		JacksonJaxbJsonProvider provider = new JacksonJaxbJsonProvider();
		providers.add(provider);

		// execute
		WebClient client = WebClient.create("http://localhost:8888/services", providers).path("forexes/12")
				.accept(MediaType.APPLICATION_JSON);
		
		FxRate fxRate = client.get(FxRate.class);

		// verify
		Assert.assertTrue("FxRate should be not null", fxRate != null);
		Assert.assertEquals("FxRate should be 50.98", fxRate.getRate(), BigDecimal.valueOf(50.98));
	}
```

9. You need to add build dependencies as shons below to compile `com.digital.banking.forex.it` project
```
	-buildpath: \
		osgi.core;version=6.0,\
		org.apache.servicemix.bundles.junit;version=4.11,\
		org.apache.felix.dependencymanager;version=4.4,\
		org.amdatu.testing.configurator;version=4.0,\
		javax.servlet;version=3.0,\
		javax.ws.rs-api,\
		org.apache.cxf.cxf-rt-frontend-jaxrs,\
                org.apache.cxf.cxf-api;version=2.7,\
		com.fasterxml.jackson.jaxrs.jackson-jaxrs-json-provider;version=2.7,\
		com.digital.banking.forex.api;version=latest
```

10. Now right click on `com.digital.banking.forex.it`, select `Run As > Bnd OSGi Test Launcher (JUnit)` to run the test case. It should pass 2 testcases