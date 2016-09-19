The HPI administrator pages access can be secured in the ApplicationConfig, under the 'Application Security' section. Below is an explanation of a few tools available to secure the HPI admin and their implications against Dctm, Alfresco, Hadoop and Solr instances of HPI.

### Secure the Admin URL

HPI has the capability to the secure the admin URL with username and password credentials, by toggling the slider under this section. Anytime an unverified user attempts to access HPI's admin pages, he/she will be prompted for the admin authentication credentials. These credentials are defaulted in OpenContent, but can be overwritten for any HPI project.

### Denied Groups

This feature will only work for Documentum, Alfresco or Hadoop based HPI instances. 

Any repository groups defined under this list will be denied access to the administrator pages.

### Allowed Groups

This feature will only work for Documentum, Alfresco or Hadoop based HPI instances. 

Any repository groups defined under this list will be able to access to the administrator pages. _Note, that if no repository groups are defined in this list, the administrator pages will not be accessible to any user._ 
