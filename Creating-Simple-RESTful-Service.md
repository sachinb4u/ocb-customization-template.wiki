1. We can quickly create simple Products service exposing it as RESTful service

2. Go to File > New > Bnd OSGi Project. Select RESTful Service Project in OCB banking projects templates

3. Click next and give some name to your project. e.g. com.digital.banking.product.service and click Finish.

4. It should create com.digital.banking.product.service project in your workspace.

5. This project contains below things.
    * `src` contains `ProductServiceImpl` POJO with `JAX-RS` annotations defining different operations for Product resource
    * `resources/META-INF/bundle-context.xml` - contains spring beans and OSGi service definitions to expose ProductService as RESTful service
    * `launch.bndrun` - file to run service with all its dependencies.

6. Go to `launch.bdnrun` and click on Resolve to resolve all runtime dependencies for service. It will show dialog and click Finish.

7. Now click on Run OSGi to run the service. It will show you logs with all bundles and application context created for the bundle

8. Go to browser and open http://localhost:8888/system/console which is webconsole showing all the bundles, services in running OSGi framework. Enter username/password as admin/admin

9. Go to `Main > Http Service` to see if RESTful service is registered. It will show you one servlet registered on `/services/*` servlet pattern.

10. Now open http://localhost:8888/services in your browser, it will show you one RESTful service registered.

11. You can test a service with below URLs in Postman 

     ``GET http://localhost:8888/services/products``

     ``GET http://localhost:8888/services/products/123``

     ``PUT http://localhost:8888/services/products/`` 
       
       ``{
         "name": "Home Loan Product",
         "category": "LOAN"
       }``

      ``DELETE http://localhost:8888/services/products/456``

