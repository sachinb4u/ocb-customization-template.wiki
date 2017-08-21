## Create ForexRate API project

1. Go to `File > New > Bnd OSGi Project`. This will show dialog to select Project Template

2. Select `API Project`, click next. Give project name as `com.digital.banking.forexrate.api` (any name ending preferably '.api'), click next and Finish.

3. This would create project `comm.digital.banking.forexrate.api` in your workspace.

4. Project contains below resources:
    * General purpose `Service` to provide CRUD operation
    * Sample java bean `SampleBean`
    * Business exception `BusinessException`
    * Bundle exports below packages with `1.0.0` version
         * `com.digital.banking.forexrate.api`
         * `com.digital.banking.forexrate.api.beans`
         * `com.digital.banking.forexrate.api.exception`

5. Project should build automatically and create `com.digital.banking.forexrate.api.jar` in `generated` folder. You can open to see the contents of this bundle.