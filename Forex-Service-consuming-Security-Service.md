Let's see how we can integrate OCB service running independently to newly created Forex Service

1. If you have create security.bndrun then you can just export it as WAR and run it in tomcat.

2. Now you want to check if user is alredy authenticated based on the request headers which get passed in cased of authenticated user, we call security URL and if authenticated we allow to see forex rates, otherwise return unauthorized resposne code.

3. You need to write ContextRequestFilter to intercept request before getting server. Refer the [sample AuthenticationFilter implementation](https://gist.github.com/sachinb4u/c09f44fe02307d318419f368061ca41c)

4. You need to update the buildpath as shown below to compile the changes
```
-buildpath: \
	org.slf4j.api,\
	javax.ws.rs-api;version=2.0,\
	org.springframework.context,\
	org.apache.cxf.cxf-rt-frontend-jaxrs,\
	org.apache.cxf.cxf-api;version=2.7,\
	com.fasterxml.jackson.jaxrs.jackson-jaxrs-json-provider,\
	com.fasterxml.jackson.jaxrs.jackson-jaxrs-base,\
	com.fasterxml.jackson.core.jackson-databind,\
```

5. You can configure the filter as shown below:
```xml
	<jaxrs:server id="forexRestService" address="/forexes">
		<jaxrs:providers>
			<ref bean="jaxbXmlProvider" />
			<ref bean="jsonProvider" />
			<ref bean="authenticationFilter"/>
		</jaxrs:providers>
		<jaxrs:serviceBeans>
			<ref bean="forexServiceImpl" />
		</jaxrs:serviceBeans>
	</jaxrs:server>
```

6. Now resolve the bndrun and run it.

7. Browser to [http://localhost:8888/services/forexes](http://localhost:8888/services/forexes), it should return unauthorized response

8. Now login to OCB using url
```
GET http://localhost:8080/security/odata/ns/authenticationservice/SecureUsers?action=init

Accept:application/json
Content-Type:application/json
```
Response - should contain tokenkey with other details.

9. Now again hit the same [http://localhost:8888/services/forexes](http://localhost:8888/services/forexes)
