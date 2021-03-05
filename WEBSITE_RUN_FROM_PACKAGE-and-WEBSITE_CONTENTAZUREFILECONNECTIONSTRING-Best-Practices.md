# Overview
Often times, users reported the DevOps deployment with RunFromPackage failed intermittently or why the deployment was successful but my app didn't find the expected deployed content.   

Below should help isolate one common problem.

## Understanding App Service File System
App Service provides a file system (back by storage) out of the box for user's web apps.  It is a network shared file system allowing multiple instances (in case more than one instances in an App Service Plan) to access the same content.   

There are 2 AppSettings that change the behavior.

### WEBSITE_RUN_FROM_PACKAGE
Instead of typical file layout, all artifacts are kept in one zip file.  This zip file is virtualized as a typical file system to the app.  This setting impacts both deployment (ZipDeploy) behavior to keep the deployed zip file as is (no extracting) and runtime (the zip file virtualization).   The advantage is a faster, more reliable and more atomic deployment (no partial files being changed during runtime, no file locked or in-use issue).

### WEBSITE_CONTENTAZUREFILECONNECTIONSTRING
This switches from App Service file system to user's provided Azure Files - common scenario for Azure Functions.  The advantage is there is no downtime during App Service infrastructure upgrade.   One can also achieve better performance with higher SKU Azure Files.


# Best Practice
It is strongly recommended that this setting **to be set at app creation time and immutable thru out the lifetime of a web app**.  In fact, there is no scenario that one would need to change this setting occasionally or especially during deployment.  Modifying this will cause the deployment and app runtime to behavior incorrectly, guaranteed downtime and data loss perception (deployed files are not where they are expected) - imagine swapping a hard drive while installing a software to a computer.

# Common Pitfall
Most of the times, the users don't switch this intentionally but rather by mistake due to the nature of AppSettings api.  The api requires the payload to contains all necessary settings and every api call the new set will replace the existings one entirely.  There is no partial remove or patch support with existing AppSettings.   For instance, if one want to add a new setting, one needs to get existing set, add to that collection and update as a whole.

## DevOps RunFromPackage Common issue
When setup DevOps pipeline with RunFromPackage option, for every run, DevOps will automatically add WEBSITE_RUN_FROM_PACKAGE=1 to the current AppSettings collection.   As part of the pipeline, user often provides script/template to create/update the site and its AppSettings.  If user misses to include this as well, it creates a situation as if the setting is removed and re-added back for every run.  This leads to file system being changed during deployment and a common source of transient issue if not missing deployed content altogether.

**Mitigation**: Make sure the template or script include WEBSITE_RUN_FROM_PACKAGE=1 if DevOps's RunFromPackage is selected and vice versa.

## ARM template Common issue
There are two ways to provide AppSettings - in Site and SiteConfig resources in ARM template.   Often times, AppSettings in one place contains WEBSITE_RUN_FROM_PACKAGE or WEBSITE_CONTENTAZUREFILECONNECTIONSTRING but not the others.  When ARM template run, it creates a situation as if the setting is removed and re-added back (or vice versa).  Again this is undesirable and leads to issues.

Even if the user always define AppSettings in SiteConfig resource only, it can also create such situation in initial site creation and deployment.  During creating site, since no AppSettings is provided in Site resource, the default file system is being used.   Then SiteConfig adds those AppSettings and switches the file system to right before the deployment.  This can also lead to one-time issues for the first template run.

**Mitigation**: Include AppSettings as part of Site resource - see [this example](https://docs.microsoft.com/en-us/azure/templates/microsoft.web/2020-09-01/sites) especially if containing any of these settings.



