## Create ForexRate API project

1. Go to `File > New > Bnd OSGi Project`. This will show dialog to select Project Template

2. Select `API Project`, click next. Give project name as `com.digital.banking.forexrate.api` (any name ending preferably '.api'), click next and Finish.

3. This would create project `comm.digital.banking.forexrate.api` in your workspace.

4. Project contains below resources:
    * `ResourceService` interface - general pupose interface to provide CRUD operation
    * Bundle exporting package `com.digital.banking.forexrate.api` with version `1.0.0`

5. Project should build automatically and create `com.digital.banking.forexrate.api.jar` in `generated` folder. You can open to see the contents of this bundle.