# HPI Installation Guide
This document explains how to install HPI from the Open Source release.  While this guide may be helpful when building from source, we recommend following the [[Building and Deploying HPI 2.x From Source]] guide instead.

## Obtain Installation files
You can download HPI from the [TSG downloads page](http://www.tsgrp.com/misc/SourceCode.jsp).  If you are a TSG client, TSG will provide installation files tailored to your environment and application.

## Documentum Installation

### OpenContent
Please refer to the [OpenContent Installation Guide](https://github.com/tsgrp/OpenContent/wiki/Installation-guide) for information on how to install OpenContent.

### OpenAnnotate (Optional)
Before installing OpenAnnotate, you must update configurations based on your environment.  Open the OpenAnnotate.war file using a Zip viewer such as 7-zip and edit the `WEB-INF/classes/override-placeholders.properties` file.  Alternatively, you can explode the war file, edit the file, and then re-create the war file.

Basically, we need to override the `endpointAddress` property that is set in `defaults.properties` to point to the root REST endpoint URL for OpenContent.  Add or modify the following line to `override-placeholders.properties`:
    
    endpointAddress=http://${your-server}:${port}/OpenContent/rest

You must replace the tokens above as necessary.

To install OpenAnnotate, simply deploy the updated OpenAnnotate.war file to your Java application server of choice.  Using Apache Tomcat as an example:

1. Stop Tomcat
1. Place the OpenAnnotate.war file in the ${tomcat.home}/webapps folder
1. Start Tomcat

Please note that HPI and OpenAnnotate are not on the same release schedule.  If you would like, check to see if a more recent version of OpenAnnotate has been released on our downloads page.  

For more information about installing OpenAnnotate, see: https://github.com/tsgrp/OpenAnnotate/wiki/Installation-Guide

### HPI
Before installing HPI, you must update configurations based on your environment.  Open the hpi.war file using a Zip viewer such as 7-zip and edit the assets/require.js file.  Alternatively, you can explode the war file, edit the file, and then re-create the war file.

1. Open the assets/require.js file and search for the following string (include double quotes and colon at the end): `"config":`
1. Update the following configurations:
  - Under app:
    - openAnnotateURL - set to the full URL of OpenAnnotate if you are deploying OA
    - root - set to the root HPI url path.  Defaults to '/', but can be set to '/hpi' for example.
  - Under security / docbases:
    - list the repository that HPI will connect to.  Note that in the OpenSource HPI download, only one repository is supported. 

### Same Origin Policy
Note that HPI must be exposed on the same port as OpenContent.  In other words, if the user access HPI using  `http://myserver:8080/hpi`, then HPI must make Ajax requests to OpenContent at: `http://myserver:8080/OpenContent`.  This is due to the [Same Origin Policy] (http://en.wikipedia.org/wiki/Same_origin_policy).  The easiest way to set this up is to install HPI and OpenContent to the same application server.  However, you could also deploy to different application servers but proxy all HPI and OpenContent requests through a web server such as Apache.  For example:

* Install HPI on `http://myserver1:8080/hpi`
* Install OpenContent on `http://myserver2:9090/OpenContent`
* Setup Apache to route:
  * `http://myserver3/hpi` routes to `http://myserver1:8080/hpi` 
  * `http://myserver3/OpenContent` routes to `http://myserver2:9090/OpenContent`

In the above example, HPI would be configured to access OpenContent at `http://myserver3/OpenContent`.  Now, to the browser all communication is on the same protocol, server, and port so the Same Origin Policy is upheld.

### Repository Setup
The following DARs must be installed to the repository that OpenContent will be connecting to.  Note that you must use Composer 7.1 or above to perform the install.  Either the eclipse or headless versions of Composer can be used.  Install the DAR files in the order listed below:

1. hpi.dar
1. HPI Getting Started.dar

The getting started DAR is technically not required, but provides a good starting point for HPI configuration files.  It is recommended to use the default configuration and tweak it to your needs.

After the DARs above are installed, ensure that there is at least one user in the `hpi_administrators` group.  Login to HPI with a user in this group to get started configuring HPI for your environment.

By default, HPI does not direct OpenContent to limit search results.  If you plan on using the limit search results feature in the HPI admin, you must execute the following steps on the target content server:

1. On the content server, edit the `${DOCUMENTUM}/dba/config/${repository.name}/server.ini` file
1. Set the following value: `return_top_results_row_based=false`
1. Restart the docbase and content server

### HPI Configuration
In order for HPI to process any custom types properly, you must configure these types in the HPI Admin.  For more information see the [[HPI Administration Guide]].

**Note** - if you do not execute this step, you will only be able to properly search and view objects of types ``dm_document`` and ``cm:content`` for Documentum and Alfresco repositories, respectively.

In general, you will have to:

1. Login to HPI as an hpi_administrator
1. In the admin, edit the Object Type Config (OTC), and any folder and document types to the default OTC that you would like to view in HPI
1. Optionally, add additional tracs to segment types based on business functions.  This is only recommended once you are familiar with how HPI is configured.  If you are evaluating the HPI Open Source release, TSG recommends only using one 'default' trac.

## Alfresco Installation

### OpenContent
Please refer to the [OpenContent Installation Guide](https://github.com/tsgrp/OpenContent/wiki/Installation-guide) for information on how to install OpenContent.

### OpenAnnotate (Optional)
See the OpenAnnotate install instructions above.  However, the endpoint address when using Alfresco is:

    endpointAddress=http://${alf-tomcat-server}:${alf-tomcat-port}/alfresco/OpenContent


### HPI
See the HPI install instructions above, keeping in mind the following notes:

- Since OpenContent is installed as a subsystem to a single Alfresco repository, there is no security / docbases section in the config
- The easiest way to avoid cross domain issues is to simply install the hpi.war to the tomcat embedded into Alfresco.  As mentioned above, HPI can be installed to a different server, but must be fronted with Apache so that it looks like to the browser that both HPI and OpenContent are on the same server & port.

After installing OpenContent and HPI, follow these steps to get started using HPI:

1. Login to Alfresco Share as an administrator.  Create a group called 'hpi_administrators' and add at least one user.
1. The hpi.acp located in the setup folder of the HPI download for alfresco contains the necessary folders and configs to get up and running with HPI.  Follow these instructions to install the ACP for Alfresco 4.x:
  1. Login to the /alfresco webapp as an admin user.
  1. Navigate to 'Company Home' and click the 'More Actions' arrow in the top right.
  1. Choose 'import'
  1. Choose the hpi.acp from the setup folder you downloaded above and click 'OK'
  1. This will create the following folder structure:

  ```
  /hpi
    /configs
    /user
  ```
1. In Alfresco 5.x, the ACP importer is no longer available through the /alfresco webapp. Install the ACP using https://addons.alfresco.com/addons/importexport-acpzip-share or with your preferred method.
1. Navigate to `http://{alfresco-server}:{alfresco-port}/hpi` and log into HPI as an hpi_administrator
1. Follow the HPI Configuration instructions above and visit the [[HPI Administration Guide]].

## Transformation Engine Setup
HPI works best when documents are auto-renditioned to PDF upon creation or versioning.  See [[Configuring Auto-Renditioning and Transformations for HPI]] for more information on setting up auto-renditioning.
