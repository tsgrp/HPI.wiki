When you log into a new HPI, if a default config cannot be found, you will be redirected to the admin. Here are the basic steps for configuring HPI 2.x.

## Setup Repo

**Documentum**

Nothing to do - if you've installed the HPI dar, the folders and permissions are already setup at /hpi.  For reference, the folder structure should look like:

Path | ACL | Notes
--- | --- | ---
/hpi | hpi_user_acl | 
/hpi/configs | hpi_admin_acl | 
/hpi/Templates | hpi_admin_acl | HPI 2.4+.  This is for convenience only.  Templates can live anywhere in the repository.
/hpi/user | hpi_user_acl | 

**Alfresco**

Using share, first create the hpi_administrators group and add some users to it.  Then, create the following folders:

Path | Permissions | Notes
--- | --- | ---
/hpi | Do not inherit permissions. EVERYONE - Consumer, hpi_administrators - Coordinator | 
/hpi/configs | Inherit permissions. | 
/hpi/data-merge-templates | Inherit Permissions | Only needed if using the Contract Management solution or HPI Data Merge functionality.
/hpi/docuSignData | Do not inherit Permissions - EVERYONE - Contributor, hpi_administrators - Coordinator
/hpi/Templates | Inherit permissions. | HPI 2.4+.  This is for convenience only.  Templates can live anywhere in the repository.
/hpi/user | Do not inherit permissions.  EVERYONE - Coordinator | 
*Notes:*
- This may change in the near future to be an automated WebScript
- If you'd like, you can start off by installing the "Getting Started" ACP file.  See the official [installation guide](https://github.com/tsgrp/hpi/wiki/Installation-guide) for instructions.  The ACP is located in SVN under /trunk/setup/alfresco


**Solr**

Make sure your tomcat server is shut down. You must import existing configurations from `{hpiTrunk}/demo-setup/solr/configs` by copying all folders and files within this file path to `{tomcatHome}/configs` directory. When <a href="https://github.com/tsgrp/OpenContent/wiki/Building-OpenContent">building OpenContent</a> make sure you define where to locate these configurations.

## Setup Transformation Engine
See [[Configuring Auto-Renditioning and Transformations for HPI]]

## Configure HPI
See the [[HPI Administration Guide]] for more information.