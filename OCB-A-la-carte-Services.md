## OCB Services deployment

> OCB components are highly modular having clear definition of package and service dependencies which provide unique capability to pick any module/service and just by a click get the required dependencies to run the service as a independent deployment module
>
> Out of the box multiple deployment options available like `Executable JAR, WAR, Docker Container`

1. Let's try this out this option to find deployable unit for any module with all required dependencies

2. Go to `services-run` project, right click on it select `New > Run Descriptor File (.bndrun)`. Select `Banking Launcher` under SAP Omni Channel Banking - Templates, click next and give name of module e.g. sms ( I am looking to create deployment module for sms)

3. It should create `alerts.bndrun` file in `services-run` project. 

4. Now I want to deploy sms, so I will search sms in repository. `com.sap.banking.alerts` provides the alerts services. So I will drag and drop it to `Run Requirements` section. 

5. Save file and click on `Resolve`. It will take a while to featch all required dependencies. Click save on dialog.

6. Now just click on `Run OSGi` and run it. 

7. Similarly you can export this bndrun as `WAR, JAR and DockerImage` as shown earlier.
