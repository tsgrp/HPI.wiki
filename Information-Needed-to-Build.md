In order to build HPI and related projects (OpenContent, AW Admin, OpenAnnotate) for a new environment, the following information is needed:

### HPI Deployments with OpenContent and OpenAnnotate
1. Back end repository type and version.  Ex: Documentum D7.1 or Alfresco 5.1.1
1. Java Version on the Application Server.  OpenContent requires Java 1.6 or above.
1. Full URL (including port if not 80) where HPI, OpenContent, and OpenAnnotate will be installed
    * It is possible to install these applications to different servers, but a Web Server proxy is required.  See the following page: [[Front Tomcat with Apache for HPI]].
1. SMTP Information - optional.  Only needed if HPI will send emails.  For example - the Send Email action or workflows that send task and other workflow notification emails.
  - SMTP Server
  - SMTP Port
  - If the server requres authentication or uses SSL, the following is also needed:
    - TLS Required?  (Yes or no)
    - Email user
    - Email user's password.  Can be [encrypted with the TSGEncrypter](https://github.com/tsgrp/OpenContent/wiki/Encrypting-a-Password#obtaining-a-tsg-encrypted-password).

### Documentum Specific Information Needed
1. `dfc.properties` that should be used from DFC clients (in this case, OpenContent) against your Content Server.
1. Docbase name that HPI will connect to.
1. Repository superuser account information.  OpenContent uses this user during startup to read the repository Data Dictionary.  We will need:
  - username (ex: dmadmin)
  - Password.  This password can be [encrypted with the TSGEncrypter](https://github.com/tsgrp/OpenContent/wiki/Encrypting-a-Password#obtaining-a-tsg-encrypted-password).

### Active Wizard Deployments
The following information is needed if you are building and deploying the Active Wizard form admin application:

1. Path to the Tomcat installation folder (the folder that contains the 'webapps' folder).  If deploying to an application server such as WebLogic or WebSphere, this can be an arbitrary location on the file system that the WebLogic or WebSphere server will have access to.

### Other Information
Depending on your deployment, additional information may be needed.  The following files should be reviewed for additional information needed:

1. HPI environment JSON config
1. [OC configuration files](https://github.com/tsgrp/OpenContent/wiki/OC-Configuration-Files)
1. Active Wizard Admin - `build.properties` and `build-filter.properties`.  Properties here can be overridden in a `build-over-*.properties` file.