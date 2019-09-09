# OCMS Installation Guide
This document explains how to install OCMS.  This guide assumes that OCMS has already been built for the target environment.  See the the [[Building and Deploying From Source]] guide for more information on how to build OCMS.  TSG typically performs this task for our clients.

Before beginning installation, please verify the [[Installation Requirements]].

The OpenContent installation guide has instructions on how to set up the license file.  For direct instructions [see here.](https://github.com/tsgrp/OpenContent/wiki/Installation-guide#license-file)

At a high level, you will need to:

1. Install OpenContent either as an AMP (Alfresco) or a WAR (any other platform).
    - See the [OpenContent Installation Guide](https://github.com/tsgrp/OpenContent/wiki/Installation-guide)
1. Ensure your repository is set up for OCMS (see below)
1. Install the ocms.war to your Application Server (Ex: Apache Tomcat)
1. Ensure that a Proxy is set up to account for the [Same Origin Policy](https://github.com/tsgrp/HPI/wiki/Installation-Requirements#same-origin-policy).  This is needed if OCMS and OC are deployed to different application servers.
1. Optionally install other supporting war files.  For example: OpenAnnotate.war, OpenAnnotateVideo.war, WizardAdmin.war.
    - [OpenAnnotate Installation Guide](https://github.com/tsgrp/OpenAnnotate/wiki/Installation-Guide)
    - OAV - simple war deployment
    - Active Wizard Components [Installation Guide](https://github.com/tsgrp/ActiveWizard/wiki/Installation-guide)
1. Add at least one user to the administrator group.  Login as this user and configure OCMS.  Optionally log in to the WizardAdmin application to configure AW forms.

### OCMS Deployment
OCMS can be deployed as a WAR file to a Java Application Server, or can be deployed to a web server such as Apache.  For Apache Tomcat, simply drop the war file in the `${catalina.home}/webapps` folder.  For information on how to deploy OCMS to a web server, see: https://github.com/tsgrp/hpi/wiki/Running-HPI-on-an-Apache-HTTP-Server.

## OCMS Configuration
In order for OCMS to process any custom types properly, you must configure these types in the OCMS Admin.  For more information see about [[Configuring a new instance]] of OCMS and the [[OCMS Administration Guide]].

In general, you will have to:

1. Create an Application Config
1. In the admin, edit the Object Type Config (OTC), and add any folder and document types
1. Create at least one trac with an appropriate search and stage config.
1. Optionally, add additional tracs to segment types based on business functions.
1. Configure dashlets, picklists, etc.

## Transformation Engine Setup
OCMS works best when documents are auto-renditioned to PDF upon creation or versioning.  See [[Configuring Auto-Renditioning and Transformations for OCMS]] for more information on setting up auto-renditioning.

## Documentum Notes

### Repository Setup
The HPI DAR must be installed to the repository that OpenContent will be connecting to.  Note that you must use Composer 7.1 or above to perform the install.  Either the eclipse or headless versions of Composer can be used.  

After the hpi.dar is installed, ensure that there is at least one user in the `hpi_administrators` group.  Login to OCMS with a user in this group to get started configuring OCMS for your environment.

By default, OCMS does direct OpenContent to limit search results to 1000.This may cause undefined behavior if the steps below are not followed :

1. On the content server, edit the `${DOCUMENTUM}/dba/config/${repository.name}/server.ini` file
1. Set the following value: `return_top_results_row_based=false`
1. Restart the docbase and content server

### Folder Security
If possible, set up the repository to use Folder Security. This can be accomplished in DA with the following steps:

1. Login to DA as an administrator (ex: dmadmin)
1. Navigate to Administration -> Basic Configuration -> Content Servers
1. Right click on the content server and choose properties
1. Under 'Authorization Settings' change the 'Inherit Permission Set From' value to 'Folder'
1. Click OK to save.

Note, if this setting is changed, the docbase must be restarted prior to using OCMS.

If User or Type security is required, then run the following query on the docbase _after_ configuring OCMS:

```sql
UPDATE dm_sysobject (all) objects SET acl_domain = (SELECT owner_name FROM dm_acl WHERE object_name = 'hpi_admin_acl') SET acl_name = 'hpi_admin_acl' WHERE FOLDER('/hpi/default/configs', DESCEND);
```

#### Search Results Limiting
By default OCMS will limit any search results coming back to a 1000 documents. To change this, a Admin must go to the Search Config tab, select the trac they wish to change, and alter the 'Limit Search Results to` field. For Documentum or Alfresco users, please take a look at this page: [Limit Search Results](https://github.com/tsgrp/HPI/wiki/Limit-Search-Results) 

## Alfresco Installation

### Repository Setup
After installing OpenContent and OCMS, follow these steps to get started using OCMS:

1. Create the /hpi root folder and associated subfolders.  Run the setup script by opening a browser window and going to the URL below.  Enter admin credentials to execute the script:
  * Alfresco 5.x: `http://${alf-tomcat-server}:${alf-tomcat-port}/alfresco/s/hpi/setup`
  * Alfresco 4.x: `http://${alf-tomcat-server}:${alf-tomcat-port}/alfresco/service/hpi/setup`
1. Login to Alfresco Share as an administrator.  Add at least one user to the `hpi_administrators` group.
1. Navigate to `http://{alfresco-server}:{alfresco-port}/ocms` and log into OCMS as an hpi_administrator
1. Follow the Configuration instructions above and visit the [[Administration Guide]].


## Solr Installation

### Solr Setup
Please refer to the the <a href="https://github.com/tsgrp/OpenContent/wiki/Solr">Solr installation guide</a> for information on how to install Solr.

## Same Origin Policy
Section Moved: https://github.com/tsgrp/HPI/wiki/Installation-Requirements#same-origin-policy

## UTF-8 Encoding
Section Moved: https://github.com/tsgrp/HPI/wiki/Installation-Requirements#utf-8-encoding