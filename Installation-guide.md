**NOTE** - this guide is in development and not complete

## Download
Download HPI from the [TSG downloads page](http://www.tsgrp.com/misc/SourceCode.jsp)

## Documentum Installation

### OpenContent
Please refer to the [OpenContent Installation Guide](https://github.com/tsgrp/OpenContent/wiki/Installation-guide) for information on how to install OpenContent.

### OpenAnnotate (Optional)
To install OpenAnnotate, simply deploy the OpenAnnotate.war file to your Java application server of choice.  Using Apache Tomcat as an example:

1. Stop Tomcat
1. Place the OpenAnnotate.war file in the ${tomcat.home}/webapps folder
1. Start Tomcat

### HPI
Before installing HPI, you must update configurations based on your environment.  Open the hpi.war file using a Zip viewer such as 7-zip and edit the assets/require.js file.  Alternatively, you can explode the war file, edit the file, and then re-create the war file.

1. Open the assets/require.js file and search for the following string (include double quotes and colon at the end): `"config":`
1. Update the following configurations:
  - Under app:
    - openAnnotateURL - set to the full URL of OpenAnnotate if you are deploying OA
    - root - set to the root HPI url path.  Defaults to '/', but can be set to '/hpi' for example.
  - Under security / docbases:
    - list the repository that HPI will connect to.  Note that in the OpenSource HPI download, only one repository is supported. 

Note that HPI must be exposed on the same port as OpenContent.  In other words, if the user access HPI using  `http://myserver:8080/hpi`, then HPI must make Ajax requests to OpenContent at: `http://myserver:8080/OpenContent`.  This is due to the [Same Origin Policy] (http://en.wikipedia.org/wiki/Same_origin_policy).  The easiest way to set this up is to install HPI and OpenContent to the same application server.  However, you could also deploy to different application servers but proxy all HPI and OpenContent requests through a web server such as Apache.

### Repository Setup
The following DARs must be installed to the repository that OpenContent will be connecting to.  Note that you must use Composer 7.1 or above to perform the install.  Either the eclipse or headless versions of Composer can be used.  Install the DAR files in the order listed below:

1. hpi.dar
1. HPI Getting Started.dar

The getting started DAR is technically not required, but provides a good starting point for HPI configuration files.  It is recommended to use the default configuration and tweak it to your needs.

After the DARs above are installed, ensure that there is at least one user in the `hpi_administrators` group.  Login to HPI with a user in this group to get started configuring HPI for your environment.

## Alfresco Installation

### OpenContent
Please refer to the [OpenContent Installation Guide](https://github.com/tsgrp/OpenContent/wiki/Installation-guide) for information on how to install OpenContent.

### OpenAnnotate (Optional)
See the OpenAnnotate install instructions above

### HPI
TODO - same as above, but:

- no docbases, just set to one string, doesn't matter
- mention that the easiest way to avoid cross domain issues is to just install the hpi.war to the alfresco tomcat

Notes:

- create hpi_administrators group
- Will need to run webscript (or ACP?) to setup /hpi folder