# HPI Installation Guide
This document explains how to install HPI.  This guide assumes that HPI has already been built for the target environment.  See the the [[Building and Deploying HPI 2.x From Source]] guide for more information on how to build HPI.  TSG typically performs this task for our clients.

Before beginning installation, please verify the [[HPI Installation Requirements]].  If you are using an Apache web server, be sure to follow [these configuration updates](https://github.com/tsgrp/HPI/wiki/HPI-Installation-Requirements#apache-configuration-updates-for-alfresco).

## Documentum Installation

### OpenContent
Please refer to the [OpenContent Installation Guide](https://github.com/tsgrp/OpenContent/wiki/Installation-guide) for information on how to install OpenContent.

### OpenAnnotate (Optional)
For more information about installing OpenAnnotate, see: https://github.com/tsgrp/OpenAnnotate/wiki/Installation-Guide

### HPI
HPI can be deployed as a WAR file to a Java Application Server, or can be deployed to a web server such as Apache.  Since most clients deploy as a WAR file, this approach will be discussed here.  For information on how to deploy HPI to a web server, see: https://github.com/tsgrp/hpi/wiki/Running-HPI-on-an-Apache-HTTP-Server.

1. Open the assets/require.js file and search for the following string (include double quotes and colon at the end): `"config":`
1. Verify the following configurations:
  - Under app:
    - openAnnotateURL - set to the full URL of OpenAnnotate if you are deploying OA on a _different_ application server.  This setting is not needed if OA is on the same application server as HPI.
    - root - set to the root HPI url path.  Defaults to '/', but can be set to '/hpi' for example.
  - Under security / docbases:
    - list the repository that HPI will connect to.  This is relevant for Documentum deployments only.

### Repository Setup
The HPI DAR must be installed to the repository that OpenContent will be connecting to.  Note that you must use Composer 7.1 or above to perform the install.  Either the eclipse or headless versions of Composer can be used.  

After the hpi.dar is installed, ensure that there is at least one user in the `hpi_administrators` group.  Login to HPI with a user in this group to get started configuring HPI for your environment.

By default, HPI does direct OpenContent to limit search results to 1000.This may cause undefined behavior if the steps below are not followed :

1. On the content server, edit the `${DOCUMENTUM}/dba/config/${repository.name}/server.ini` file
1. Set the following value: `return_top_results_row_based=false`
1. Restart the docbase and content server

#### Folder Security
If possible, set up the repository to use Folder Security. This can be accomplished in DA with the following steps:

1. Login to DA as an administrator (ex: dmadmin)
1. Navigate to Administration -> Basic Configuration -> Content Servers
1. Right click on the content server and choose properties
1. Under 'Authorization Settings' change the 'Inherit Permission Set From' value to 'Folder'
1. Click OK to save.

Note, if this setting is changed, the docbase must be restarted prior to using HPI.

If User or Type security is required, then run the following query on the docbase _after_ configuring HPI:

```sql
UPDATE dm_sysobject (all) objects SET acl_domain = (SELECT owner_name FROM dm_acl WHERE object_name = 'hpi_admin_acl') SET acl_name = 'hpi_admin_acl' WHERE FOLDER('/hpi/default/configs', DESCEND);
```

#### Search Results Limiting
By default HPI will limit any search results coming back to a 1000 documents. To change this, a Admin must go to the Search Config tab, select the trac they wish to change, and alter the 'Limit Search Results to` field. For Documentum or Alfresco users, please take a look at this page: [Limit Search Results](https://github.com/tsgrp/HPI/wiki/Limit-Search-Results) 

### HPI Configuration
In order for HPI to process any custom types properly, you must configure these types in the HPI Admin.  For more information see the [[HPI Administration Guide]].

**Note** - if you do not execute this step, you will only be able to properly search and view objects of types ``dm_document`` and ``cm:content`` for Documentum and Alfresco repositories, respectively.

In general, you will have to:

1. Login to HPI as an hpi_administrator
1. Create an Application Config
1. In the admin, edit the Object Type Config (OTC), and add any folder and document types to the default OTC that you would like to view in HPI
1. Create at least one trac with an appropriate search and stage config.
1. Optionally, add additional tracs to segment types based on business functions.
1. Configure dashlets, picklists, etc.

## Alfresco Installation

### OpenContent
Please refer to the [OpenContent Installation Guide](https://github.com/tsgrp/OpenContent/wiki/Installation-guide) for information on how to install OpenContent.

### OpenAnnotate (Optional)
See the OpenAnnotate install instructions above.  However, the endpoint address when using Alfresco is:

    endpointAddress=http://${alf-tomcat-server}:${alf-tomcat-port}/alfresco/OpenContent


### HPI
See the HPI install instructions above, keeping in mind the following notes:

- Since OpenContent is installed as a subsystem to a single Alfresco repository, there is no security / docbases section in the config
- The easiest way to avoid cross domain issues (see the Same-Origin Policy section below) is to simply install the hpi.war to the tomcat embedded into Alfresco.  As mentioned above, HPI can be installed to a different server, but must be fronted with Apache so that it looks like to the browser that both HPI and OpenContent are on the same server & port.

After installing OpenContent and HPI, follow these steps to get started using HPI:

1. Create the /hpi folder and associated subfolders.  This can be done in one of two ways - run a setup script to create blank folders, or import an ACP from another system.
1. If you're starting from scratch, or if your ACP only contains HPI configs and not the entire folder structure, run the HPI setup script by opening a browser window and going to the URL below.  Enter admin credentials to execute the script:
  * Alfresco 5.x: `http://${alf-tomcat-server}:${alf-tomcat-port}/alfresco/s/hpi/setup`
  * Alfresco 4.x: `http://${alf-tomcat-server}:${alf-tomcat-port}/alfresco/service/hpi/setup`
1. If you have an hpi.acp, follow these instructions to install the ACP for Alfresco 4.x:
  1. Login to the /alfresco webapp as an admin user.
  1. Navigate to 'Company Home' and click the 'More Actions' arrow in the top right.
  1. Choose 'import'
  1. Choose the hpi.acp from the setup folder you downloaded above and click 'OK'
  1. This will add the files in the to the following folder structure:
1. In Alfresco 5.x, the ACP importer is no longer available through the /alfresco webapp. Install the ACP using https://addons.alfresco.com/addons/importexport-acpzip-share or with your preferred method.
1. If you imported an ACP containing the full folder structure, run the HPI setup script as described above.  This will create the `hpi_administrators` group.
1. Login to Alfresco Share as an administrator.  Add at least one user to the `hpi_administrators` group.
1. Navigate to `http://{alfresco-server}:{alfresco-port}/hpi` and log into HPI as an hpi_administrator
1. Follow the HPI Configuration instructions above and visit the [[HPI Administration Guide]].

## Transformation Engine Setup
HPI works best when documents are auto-renditioned to PDF upon creation or versioning.  See [[Configuring Auto-Renditioning and Transformations for HPI]] for more information on setting up auto-renditioning.

## Solr Installation

### OpenContent
Please refer to the [OpenContent Installation Guide](https://github.com/tsgrp/OpenContent/wiki/Installation-guide) for information on how to install OpenContent.

### OpenAnnotate (Optional)
For more information about installing OpenAnnotate, see: https://github.com/tsgrp/OpenAnnotate/wiki/Installation-Guide

### HPI
HPI can be deployed as a WAR file to a Java Application Server, or can be deployed to a web server such as Apache.  Since most clients deploy as a WAR file, this approach will be discussed here.  For information on how to deploy HPI to a web server, see: https://github.com/tsgrp/hpi/wiki/Running-HPI-on-an-Apache-HTTP-Server.

1. Inside the project folder open the app folder.
1. Verify the following configurations in `config/config-project.js`:
  - Under app:
    - openAnnotateURL - set to the full URL of OpenAnnotate if you are deploying OA.
    - root - set to the root HPI url path.  Defaults to '/', but can be set to '/hpi' for example.
  - Under security / docbases:
    - list any repository that HPI will connect to.  This is irrelevant for Solr deployments but a required parameter nonetheless.

### Solr Setup
Please refer to the the <a href="https://github.com/tsgrp/OpenContent/wiki/Solr">Solr installation guide</a> for information on how to install Solr.

### HPI Configuration
In order for HPI to process any custom types properly, you must configure these types in the HPI Admin.  For more information see about [[Configuring a new instance]] of HPI and the [[HPI Administration Guide]].

In general, you will have to:

1. Create an Application Config
1. In the admin, edit the Object Type Config (OTC), and add any folder and document types to the default OTC that you would like to view in HPI
1. Create at least one trac with an appropriate search and stage config.
1. Optionally, add additional tracs to segment types based on business functions.
1. Configure dashlets, picklists, etc.

## Same Origin Policy
Note that HPI must be exposed on the same port as OpenContent.  In other words, if the user access HPI using  `http://myserver:8080/hpi`, then HPI must make Ajax requests to OpenContent at: `http://myserver:8080/OpenContent`.  This is due to the [Same Origin Policy] (http://en.wikipedia.org/wiki/Same_origin_policy).  The easiest way to set this up is to install HPI and OpenContent to the same application server.  However, you could also deploy to different application servers but proxy all HPI and OpenContent requests through a web server such as Apache.  For example:

* Install HPI on `http://myserver1:8080/hpi`
* Install OpenContent on `http://myserver2:9090/OpenContent`
* Setup Apache to route:
  * `http://myserver3/hpi` routes to `http://myserver1:8080/hpi` 
  * `http://myserver3/OpenContent` routes to `http://myserver2:9090/OpenContent`

In the above example, HPI would be configured to access OpenContent at `http://myserver3/OpenContent`.  Now, to the browser all communication is on the same protocol, server, and port so the Same Origin Policy is upheld.

For more information on how to setup the above with Apache, see [[Front Tomcat with Apache for HPI]].

## UTF-8 Encoding

By default, Apache Tomcat doesn't support UTF-8 characters for languages other than English. To enable support, the web.xml and server.xml files need to be modified in the deployed Tomcat:

__${tomcat.home}/conf/web.xml__

Un-comment the setCharacterEncodingFilter and its mapping in web.xml

```xml
  <!-- ================== Built In Filter Definitions ===================== -->


  <!-- A filter that sets character encoding that is used to decode -->
  <!-- parameters in a POST request -->
    <filter>
        <filter-name>setCharacterEncodingFilter</filter-name>
        <filter-class>org.apache.catalina.filters.SetCharacterEncodingFilter</filter-class>
        <init-param>
            <param-name>encoding</param-name>
            <param-value>UTF-8</param-value>
        </init-param>
    </filter>

  <!-- ==================== Built In Filter Mappings ====================== -->

  <!-- The mapping for the Set Character Encoding Filter -->
    <filter-mapping>
        <filter-name>setCharacterEncodingFilter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>
```

__${tomcat.home}/conf/server.xml__

Enable UTF-8 support for GET requests by adding ```URIEncoding="UTF-8"``` to the Tomcat connector.

```xml
    <Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443"
               URIEncoding="UTF-8" />
    <!-- A "Connector" using the shared thread pool-->
```

Restart Tomcat and all requests from HPI are now UTF-8 encoded.