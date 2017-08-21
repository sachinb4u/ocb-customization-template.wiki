## Check OCB Database connectivity check

1. Prerequisite for this step is that you already got OCB `platform-web.war` and you copied bundles and `.cfg`, `keyfile.properies` files  as per the instructions.

2. Now, go to `services-run` project, open `persistence.bndrun` file

3. Now click on `Run OSGi` button ( Top-Right corner in `Run` view)
    * If you get error dialog, close it and click on `Run OSGi` button again.
    * Open the console view from `Window > Show View > Console`

4. If Database connectivity is successful, you should get successful log statement as shwon below
    * _Application context successfully refreshed (OsgiBundleXmlApplicationContext(bundle=com.sap.banking.persistence ..._
    * _INFO: bundle://14.0:1_configPersistence login successful_

5. After successfully completing this, you can connect to OCB and run/export OCB services locally