## Visibilites

Although Private Certificates are uploaded at AppService level, they are actually stored at **WebSpace** level and, hence, are visible to every AppServices in this same **WebSpace**.  The **WebSpace** is a pre-AzureResourceManager (ARM) concept how one would group Azure resources together.  WebSpace is not one-to-one with ARM's ResourceGroup; for instance, resources in the same WebSpace can belong to different ResourceGroups and vice versa.

Unlike ResourceGroup, Azure resources can **NOT** be moved from one WebSpace to another.   Users will have to delete and recreate resources to achieve such. 

To see what WebSpace an AppService belongs to, open [Azure Resource Explorer](https://resources.azure.com/) and navigate to the specific AppService.  The WebSpace information is available via **SelfLink** property.   
       
