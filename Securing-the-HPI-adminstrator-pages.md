The HPI administrator pages access can be secured in the ApplicationConfig, under the 'Application Security' section. Below is an explanation of a few tools available to secure the HPI admin and their implications against Dctm, Alfresco, Hadoop and Solr instances of HPI.

### Secure the Admin URL

HPI has the capability to the secure the admin URL with username and password credentials by toggling the slider under this section to "True". Anytime an unverified user attempts to access HPI's admin pages, he/she will be prompted for the admin authentication credentials. These credentials are defaulted in OpenContent, but can be overwritten for any HPI project by following these steps:

1. In the OpenContent project folder, create a new file called "hpi-overrides.properties" in the _overlay/{overlayName}/classes_ directory.
2. Here, define the variables `hpi.securedAdminUsername` and `hpi.securedAdminPassword` with a username and password of choice to secure the HPI admin. The value for the password must be [TSG encrypted](https://github.com/tsgrp/OpenContent/wiki/Encrypting-a-Password).
3. Once you build your project you should be able to use these credentials to log in to the HPI admin.

### Denied Groups

This feature will only work for Documentum, Alfresco or Hadoop based HPI instances. 

Any repository groups defined under this list will be denied access to the administrator pages.

### Allowed Groups

This feature will only work for Documentum, Alfresco or Hadoop based HPI instances. 

Any repository groups defined under this list will be able to access to the administrator pages. _Note, that if no repository groups are defined in this list, the administrator pages will not be accessible to any user._ 
