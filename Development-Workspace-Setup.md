>### Software Prerequisites
>   1. JDK 1.8
>   2. Eclipse IDE with Bndtools and Docker Editor plugin

### 1. JDK Setup
  * If JDK 8 is not installed on your machine, you can [Download SAP JVM 8](https://tools.hana.ondemand.com/#cloud) as per your OS environment
  * Copy and unzip it to _~/ocb/softwares/_. 
  * SAP JVM should be available at _~/ocb/softwares/sapjvm_8_
  * Set JAVA_HOME environment variable and add _%JAVA_HOME%\bin_ to your PATH variable.
  * Verification - Open command and run _java -version_ to see if it's configured properly.

### 2. Eclipse IDE Setup
   * If you are using windows OS, then you can download pre-configured eclipse IDE zip from [this link](http://todo)
   * Copy and unzip it to location _~/ocb/softwares_
   * Eclipse should be available in _~/ocb/softwares/eclipse-java-oxygen-win_
   * Open eclipse.exe and select workspace to _~/ocb/workspace_


> Eclipse IDE Setup - (for OS other than Windows)
>  * Download Eclipse IDE for Java Devlopers from [Eclipse Downloads](https://www.eclipse.org/downloads/eclipse-packages/)
>  * Copy and unzip it to location _~/ocb/softwares/eclipse-java-oxygen-R-XXXXXXX_
>  * Open eclipse.exe
>  * Select workspace to _~/ocb/workspace_
>  * Go to eclipse marketplace and install below plugins
>     * [Bndtools 3.4.0 REL](https://marketplace.eclipse.org/content/docker-editor?mpc=true&mpc_state=)
>     * [Docker Editor 1.0.0](https://marketplace.eclipse.org/content/docker-editor?mpc=true&mpc_state=)