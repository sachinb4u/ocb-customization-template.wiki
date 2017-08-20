## Get OCB Components to Eclipse workspace

1. Copy `platform-web.war` from the given link _(will be shared in coding lab)_ to `~/ocb/release`

2. Unzip the `platform-web.war` to `~/ocb/release/platform-web`. Now open/go to the Eclipse IDE.

3. Open explorer and go to `~/ocb/release/platform-web/WEB-INF/osgi/bundles`
   * Select all jars in this folder and drag and drop to **Eclipse Workspace > Repository View > OCB Release** repsoitory
   * It shows dialog with all the bundles identified, click ok
   * This would several minutes to add all those bundles to repository

4. Now browse to `~/ocb/release/platform-web/WEB-INF/lib`
   * Select all jars in this folder and drag and drop to **Eclipse Workspace > Repository View > OCB Release** repsoitory
   * It shows dialog with all the bundles identified, click ok
   * This would add all those bundles to repository

5. Now browse to `~/ocb/release/platform-web/WEB-INF/osgi/config`
   * Copy all `.cfg` file to workspace `cnf/config` folder. You can drag and drop to the Eclipse workspace folder

6. Copy `keyfile.properties` file from the given link to local directory e.g. `~/ocb`
   * Copy kefile.properties path from your local machine. e.g. C:/ocb/keyfile.properties and update in Eclipse workspace file `com.sap.banking.common_encryption.cfg ` which you just copied as shown below. (Path will be as per your keyfile.properties local path)
   * `KeyFileName=C:/OCB/keyfile.properties`

