## Check OCB Database connectivity check

1. We have setup OCB database for you, we need to check the connectivity for everyone

2. Go to `services-run` project, open `persistence.bndrun` file

3. Now click on `Run OSGi` button ( Top-Right corner in `Run` view)
    * If you get error dialog, close it and click on `Run OSGi` button again.
    * Open the console view from `Window > Show View > Console`

4. If Database connectivity is successful, you should get successful log statement as shwon below
    * _Application context successfully refreshed (OsgiBundleXmlApplicationContext(bundle=com.sap.banking.persistence ..._

5. Persistence bundle create Datasource, if successful then you can now connecto OCB database using other services as well.
