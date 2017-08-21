## Create Forex Integration Test Project

1. Let's see how we can write Integration Test for Forex RESTful service

2. Go to `File > New > Bnd Project` and select `Integration Test Project` in OCB Project templates and create project with name `com.digital.banking.forex.it`

3. Open bnd.bnd file of the project and switch to `Run` view and add a project which you want to run as part of Integration test so add `com.digital.banking.forex.it` to run requirements list.

4. After adding run requirements, click on resolve to get all run bundles and save the result.

5. There is `ExamplIntegrationTest` created which actually expect Sevlet to be available with the filter criteria.

6. To run the Integration Test, you can right click on the `ExampleIntegrationTest`, select `Run As > Bnd OSGi Test Launcher (JUnit)` to run the test case

7. This will run the testcases with all runtime dependencies and provide you the result.