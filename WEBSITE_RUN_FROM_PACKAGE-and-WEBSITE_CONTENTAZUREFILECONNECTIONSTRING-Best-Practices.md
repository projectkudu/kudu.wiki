# Overview
Often times, we got complaints why my DevOps deployment with RunFromPackage failed intermittently or why the deployment was successful but my app doesn't find the expected deployed content.   Below should help isolate one common problem.

## Understanding App Service File System
App Service provides a file system (back by storage) out of the box for users's web apps.  It is a network shared file system allowing multiple instances (in case more than one instances in an App Service Plan) to access the same content.   There are 2 AppSettings that alters the typical file system.

### WEBSITE_RUN_FROM_PACKAGE
Instead of typical file layout, all artifacts are kept in one zip file.  This zip file is virtualized as a typical file system to the web apps.  This setting alters both deployment (ZipDeploy) behavior to keep the deployed zip file as is (no extracting) and runtime (the zip file virtualization).   The advantage is a faster, more reliable and more atomic deployment (no partial files being changed during runtime, no file locked or in use issue).

### WEBSITE_CONTENTAZUREFILECONNECTIONSTRING
This switches from App Service file system to user's provided Azure Files - common scenario for Azure Functions.  The advantage is there is no downtime during App Service infrastructure upgrade.   One can also achieve better performance with higher SKU Azure Files.


# Best Practice
It is strongly recommended that this setting **to be set at web app creation and immutable thru out the lifetime of a web app**.  In fact, there is no scenario that one would need to change this setting occasionally or especially during deployment.  Modifying this will cause the deployment and app to behavior incorrectly, guaranteed downtime and data loss perception (deployed files are not where they are expected) - imagine swapping a hard drive while a computer is running.

# Common Pitfall
Most of the times, the users do this inadvertently.  



