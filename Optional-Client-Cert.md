# [**the feature availability is delayed till end of April'20**]

## Overview

We currently support enable client cert authentication as well as exclusion paths to allow pick and choose paths to enforce or ignore client certification authentication.  Recently, we enhance the feature further to allow optional certificate which enable the composition between certification (if present) and other authentication mechanism (such Azure Active Directory).

## How-to

At the time of this wiki, there is no azure portal support for the feature.  However, one can use [resource explorer](https://resources.azure.com/), navigate to the WebApp node and update **clientCertEnabled** as well as **clientCertMode** (available options: **Required** or **Optional**) accordingly.

![image](https://user-images.githubusercontent.com/1088218/76818688-76f0d600-67c3-11ea-938d-c6be93b41f4f.png)