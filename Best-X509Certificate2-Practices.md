## Overview

When using X509Certificate2 in App Services, there are some best practices to avoid issues with Private Key file (eg. dreaded Keyset not found) or leaking user profiles disk spaces (eg. not enough space on the disk).  For starter, this [Seven tips for working with X.509 certificates in .NET](http://paulstovell.com/blog/x509certificate2) provides a good read on how it works on .NET.

### Private key are stored in User Profile folder

X509Certificate2 with private key is always stored in User Profile file.   An App Service will need to have AppSettings WEBSITE_LOAD_USER_PROFILE = 1.   The equivalent settings which will enable User Profile indirectly is WEBSITE_LOAD_CERTIFICATES = * or <thumbprints>.

The X509KeyStorageFlags.UserKeySet flag should be used in constructor or during import.  One private key container file C:\Users\\\<Site>\AppData\Roaming\Microsoft\Crypto\RSA\\\<SID>\\\<KeyContainer> will be created/associated with X509Certificate2 instance.   The file is deleted when X509Certificate2 disposal or GC-ed.   Often times, application keeps creating this object without proper dispose leading C:\Users\\\<Site> out of disk space.  

### Cache and reuse X509Certificate2

Given one file is associated with X509Certificate2 instance, one instance per certificate should be be created and reused (it is thread-safe) to avoid filling up the User Profile disk space above.

### Don't load direct from a byte array

This is common when loading the cert from KeyVault.  See Tip # 5 on [this link](https://paulstovell.com/x509certificate2/).
    