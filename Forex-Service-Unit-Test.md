1. Let's see how we can write unit tests for ForexServiceImpl in `com.digital.banking.forex.rest` project

2. There is already ExampleTest class created, you can rename it to `ForexServiceImplTest`

3. Let's add new testcase `testAddFx`. Write a unit test to test `add(FxRate)` call on `ForexServiceImpl`

4. Here is the [sample junit testcase](https://gist.github.com/sachinb4u/cffa498630e77686f717fb36463f90a8) written 

5. You need to add below build dependencies to `com.digital.banking.forex.rest` project by updating `bnd.bnd`
```bnd
-buildpath: \
	org.slf4j.api,\
	javax.ws.rs-api;version=2.0,\
	org.springframework.context,\
	com.digital.banking.forex.api;version=latest,\
	org.springframework.beans,\
	org.apache.cxf.cxf-rt-bindings-xml,\
	org.apache.cxf.cxf-rt-frontend-jaxrs,\
	org.apache.cxf.cxf-rt-transports-http,\
	org.apache.cxf.cxf-api,\
	org.apache.servicemix.specs.jsr339-api-m10
```

6. Run the testcase and coverage using Run options.