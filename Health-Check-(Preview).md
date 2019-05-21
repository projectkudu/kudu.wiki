## Overview

The Health Check feature is used to exclude the unhealthy instance(s) from serving requests and improve reliability.  You can specify the endpoint of your application that represents the health of your web app. Our service will ping the health check path on all instances every 2 mins. If an instance does not respond within 10 minutes (5 pings), the instance is determined to be "unhealthy" and our service will stop routing requests to it.

> This feature is currently in preview. You are welcome to use the feature and provide feedback to Jason\<dot>Freeberg\<at>Microsoft\<dot>com.

## Behavior

When Health Checks are enabled, 

## Usage

### Enabling

To enable the feature, open the App Service Resource explorer from the App Service blade in the portal under "Development Tools". The resource explorer will open to the top-level view of your App Service. Expand the "config" section and click the "web" tab. Add an element with the name, `"healthCheckPath"`, and whose value is the path of your application that our service will ping.

![](https://user-images.githubusercontent.com/1088218/57802803-a0585580-770b-11e9-9779-a4068c54e21d.PNG)

### The Health Check Path

The health check path should check the critical components of your application. For example, if you application depended on a database and a messaging system, the health check endpoint should perform a (minimal) database query and send a quick message. 

The path must be unauthenticated and respond within two minutes with a status code between 200 and 299 (inclusive). If the path is authenticated, does not respond within two minutes, or returns a status code outside the range, then the instance is considered "unhealthy". Health Check integrates with [Easy Auth](https://docs.microsoft.com/en-us/azure/app-service/overview-authentication-authorization) so our service will be able to ping the endpoint if Easy Auth is enabled. However if you are using your own authentication system, the health check path must be unauthenticated.

## Limitations

As of now, the instance will be excluded from serving requests.   Once the health check succeeds, it will be put back in the rotation.  User may get alert (TBD) and monitoring (TBD) of those events.  User is advised to incorporate an auto-heal to try to recover the instance.

For the next release (Jun'19), the unhealthy instance will be replaced with new one.  There will be limit on number of worker replacement per hour and per day.
