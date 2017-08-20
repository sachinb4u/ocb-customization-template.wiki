1. Open eclipse and select workspace directory as `~/ocb/workspace` 

2. Switch to Bndtools perspective - Go to `Window > Perspective > Open Perspective > Other..`, and select `Bndtools`

3. Get OCB workspace template
    * Go to `Window > Preferences > Bndtools > Workspace Template`
    * In Github Repositories, Add Repository with below details
        * Repository Name : `sachinb4u/ocb-customization-template` 
        * Branch : `master`
    * Apply and close preferences

4. Create new OCB Workspace
    * Go to `File > New > Bnd OSGi Workspace`
    * Select option, Create in current Eclipse Workspace
    * Click Next
    * Select `sachinb4u/ocb-customization-template` and click Next, it will retrieve the workspace files
    * Select All and click Finish

5. After successful workspace creation, you should see below things in your workspace
    * `cnf` project in Package Explorer view
    * `services-run` project containing bndrun files providing OCB services
    * `Build, Release, OCB Release, Dependencies` repositories in Repositories view
