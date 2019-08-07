## Overview

The Health Check feature is used to exclude the unhealthy instance(s) from serving requests and improve reliability.  You can specify the endpoint of your application that represents the health of your web app. Our service will ping the health check path on all instances every 2 mins. If an instance does not respond within 10 minutes (5 pings), the instance is determined to be "unhealthy" and our service will stop routing requests to it.

> This feature is currently in preview. You are welcome to use the feature and provide feedback to Jason\<dot>Freeberg\<at>Microsoft\<dot>com.

## Behavior

When Health Checks are enabled, App Service will ping the provided path. If a successful response code is not received after 5 pings, the site is considered "unhealthy". All "unhealthy" instances will be removed from the App Service load balancer. App Service will remove instances from the load balancer until there is only 1 instance remaining (see [the roadmap](#roadmap) below) If all instances are found to be "unhealthy", we will not remove the sites from rotation.

When an instance is removed from the load balancer rotation, App Service continues to ping the health check endpoint. The site will be returned to the load balancer if a successful response code is received in future pings.

## Usage

### Enabling

To enable the feature, open the App Service Resource explorer from the App Service blade in the portal under "Development Tools". The resource explorer will open to the top-level view of your App Service. Expand the "config" section and click the "web" tab. Add an element with the name, `"healthCheckPath"`, and whose value is the path of your application that our service will ping.

![](https://user-images.githubusercontent.com/1088218/57802803-a0585580-770b-11e9-9779-a4068c54e21d.PNG)

You must have 2 or more instances for the feature to take effect. 

### The Health Check Path

The health check path should check the critical components of your application. For example, if you application depended on a database and a messaging system, the health check endpoint should perform a (minimal) database query and send a quick message. 

The path must respond within two minutes with a status code between 200 and 299 (inclusive). If the path does not respond within two minutes, or returns a status code outside the range, then the instance is considered "unhealthy". Health Check integrates with [Easy Auth](https://docs.microsoft.com/en-us/azure/app-service/overview-authentication-authorization) so our service will be able to ping the endpoint if Easy Auth is enabled. However if you are using your own authentication system, the health check path must be unauthenticated.

## Monitoring and Alerts

Once the feature has been turned on, you can visualize the Health Check status of each instance in the Portal by going to **Monitoring** > **Metrics**. In the metrics dropdown list, select "Health Check Status". This will show your healthy instances as a percentage. 

    ![Health Check Visualization](https://i.imgur.com/JeAsEiR.png)

From here, you can pin the graph to your dashboard, or create an alert.

### Metric APIs 

The data is also accessible through the monitoring APIs below. You can use [ARMClient](https://github.com/projectkudu/ARMClient) to query the information.

#### Recent overall status

```
ARMClient.exe GET "/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Web/sites/{site}/providers/microsoft.Insights/metrics?api-version=2018-01-01&metricnames=HealthCheckStatus&interval=FULL"
```

#### Hourly status during given period

The `timespan` query parameter is a string with two datetimes separated by a `/`. 

```
ARMClient.exe GET "/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Web/sites/{site}/providers/microsoft.Insights/metrics?api-version=2018-01-01&metricnames=HealthCheckStatus&timespan=2019-08-01T00:00:00.000Z/2019-08-02T00:00:00.000Z&interval=PT1H"
```

#### Detail for all worker instances

```
ARMClient.exe GET "/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Web/sites/{site}/providers/microsoft.Insights/metrics?api-version=2018-01-01&metricnames=HealthCheckStatus&$filter=Instance eq '*'"
```

#### Detail of a specific worker

```
ARMClient.exe GET "/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Web/sites/{site}/providers/microsoft.Insights/metrics?api-version=2018-01-01&metricnames=HealthCheckStatus&$filter=Instance eq 'RD00155D82AC9D'"
```

## Roadmap

This feature is currently in preview. We plan to support the following scenarios before moving this feature to GA.

- Allow users to specify a lower limit of instances to be kept in rotation
- Allow users to configure the number of pings before the instance is removed from rotation
- Alerts and monitoring when instances are added to or removed from the rotation
- Unhealthy instances will be replaced with new one. (There will be limit on number of worker replacement per hour and per day.)
  - In the meantime, users are advised to incorporate an auto-heal to try to recover the instance
