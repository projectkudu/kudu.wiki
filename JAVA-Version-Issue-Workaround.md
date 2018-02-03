**Note:** The below mitigation is for an issue that has now been **resolved**. If you applied these mitigation steps to your site, please revert the workaround soon so you don't continue to have a hard-coded path to a Java version remaining. That might break in the future.

Microsoft has identified an ongoing issue that is affecting Java applications that are running on Azure App Service. 
The symptoms are that visits to these application will return a 500 Server and the Java.exe process will not start.
In addition you will see an issue if you try and change the Java Version via the Application Settings blade in the Azure Portal. You will see an error like this:

```javascript
 {
     "Code": "InternalServerError",
     "Message": null,
     "Target": null,
     "Details": [{
         "Message": null
     }, {
         "Code": "InternalServerError"
     }, {
         "ErrorEntity": {
             "Code": "InternalServerError",
             "Message": null
         }
     }],
     "Innererror": null
 }
```

There is a mitigation that will allow your Java Sites to start but does not mitigate the issue with App Settings updates.

The Microsoft engineers have investigated and this issue is occurring because the Java environment variables (`JAVA_HOME` OR `JRE_HOME`) are pointing to an incorrect version. 

The suggested migitation is as follows:

1. Switch off the Java version in the application settings. 
2. Remove the `JRE_HOME` or `JAVA_HOME` application settings variables if any are specified.
3. Create a web.config with a `JRE_HOME` environment variable pointing to the required Java version. Please ensure you don’t use any environment variables like `%programfiles%/java/bin/jdk…`.
4. Stop and start the application again.
5. Please see below a sample web.config, please adjust the JRE path to the required Java version.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <handlers>
      <remove name="httpPlatformHandlerMain" />
      <add name="httpPlatformHandlerMain" path="*" verb="*" modules="httpPlatformHandler" resourceType="Unspecified"/>
    </handlers>
    <httpPlatform processPath="%programfiles(x86)%\apache-tomcat-8.0.23\bin\startup.bat" requestTimeout="00:04:00" startupTimeLimit="60" startupRetryCount="3" stdoutLogEnabled="true">
        <environmentVariables>
            <environmentVariable name="CATALINA_OPTS" value="-Xms1024m -Xmx1024m -Dport.http=%HTTP_PLATFORM_PORT% -Dsite.logdir=d:/home/LogFiles/"  />
           <environmentVariable name="JRE_HOME" value=d:\Program Files\Java\jdk1.8.0_73  />
        </environmentVariables>
      </httpPlatform>
  </system.webServer>
</configuration>
```