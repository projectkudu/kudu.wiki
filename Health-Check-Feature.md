### Overview

The goal is to exclude the unhealthy instance(s) from serving the requests (improve reliability).  User can specify the health check path (using resource explorer below as well as from Portal/CLI) to represent the health of the App Service instance.   We will ping the health check path on all instances every 2 mins.  The unhealthy instance is defined as failing to response to the health check ping for 10 mins. 


![](https://user-images.githubusercontent.com/1088218/57802803-a0585580-770b-11e9-9779-a4068c54e21d.PNG)

### Scopes
As of now, the instance will be excluded from serving requests.   Once the health check succeeds, it will be put back in the rotation.  User may get alert (TBD) and monitoring (TBD) of those events.  User is advised to incorporate an auto-heal to try to recover the instance.

For the next release (Jun'19), the unhealthy instance will be replaced with new one.  There will be limit on number of worker replacement per hour and per day.
