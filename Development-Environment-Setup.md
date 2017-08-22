>### Software Prerequisites
>   1. JDK 1.8
>   2. Gradle   
>   3. Eclipse IDE with Bndtools and Docker Editor plugin
>   4. Apache Tomcat


### 1. JDK Setup
  * If JDK 8 is not installed on your machine, you can [Download SAP JVM 8](https://tools.hana.ondemand.com/#cloud) as per your OS environment
  * Copy and unzip it to `~/ocb/softwares/` 
  * SAP JVM should be available at `~/ocb/softwares/sapjvm_8`
  * Set `JAVA_HOME` environment variable and add `%JAVA_HOME%\bin` to your `PATH` variable.
  * Verification - Open command and run `java -version` to see if it's configured properly.

### 2. Gradle Setup
* Download [Gradle 2.13](https://services.gradle.org/distributions/gradle-2.13-bin.zip) and unzip it to  `~/ocb/softwares/gradle-2.13`
* Set `GRADLE_HOME` to `~/ocb/softwares/gradle-2.13` and add gradle bin directory `%GRADLE_HOME%/bin` to `PATH` variable
* Run the command `gradle -version`

### 3. Eclipse IDE Setup
   * If you are using windows OS, then you can download pre-configured eclipse IDE zip from [this link](https://mdocs.sap.com/mcm/public/v1/open?shr=6TncSddcvA_JPhmtv238rmd4lyuI7MZia7_LOFoZ_A4)
   * Copy and unzip it to location `~/ocb/softwares`
   * Eclipse should be available in `~/ocb/softwares/eclipse-java-oxygen-win`
   * Open eclipse.exe and select workspace to `~/ocb/workspace`


> Eclipse IDE Setup - (for OS other than Windows)
>  * Download Eclipse IDE for Java Devlopers from [Eclipse Downloads](https://www.eclipse.org/downloads/eclipse-packages/)
>  * Copy and unzip it to location `~/ocb/softwares/eclipse-java-oxygen-R-XXXXXXX`
>  * Open `eclipse.exe`
>  * Select workspace to `~/ocb/workspace`
>  * Go to eclipse marketplace and install below plugins
>     * [Bndtools 3.4.0 REL](https://marketplace.eclipse.org/content/docker-editor?mpc=true&mpc_state=)
>     * [Docker Editor 1.0.0](https://marketplace.eclipse.org/content/docker-editor?mpc=true&mpc_state=)

### 4. Apache Tomcat
* Download [Tomcat 8.5.20](http://mirrors.gigenet.com/apache/tomcat/tomcat-8/v8.5.20/bin/apache-tomcat-8.5.20.zip)
* Unzip and copy Database drivers from `cnf/db-drivers` to Tomcat lib directory