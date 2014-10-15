When you log into a new HPI, if a default config cannot be found, you will be redirected to the admin. Here are the basic steps for configuring HPI 2.x.

## Setup Repo

**Documentum**

Nothing to do - if you've installed the HPI dar, the folders and permissions are already setup at /hpi.  For reference, the folder structure should look like:

Path | ACL
--- | ---
/hpi | hpi_user_acl
/hpi/user | hpi_user_acl
/hpi/configs | hpi_admin_acl


**Alfresco**

Using share, first create the hpi_administrators group and add some users to it.  Then, create the following folders:

Path | Permissions
--- | ---
/hpi | Do not inherit permissions. EVERYONE - Contributor
/hpi/user | Inherit permissions (This is default.)
/hpi/configs | Do not inherit permissions.  EVERYONE - Consumer. hpi_administrators - Coordinator

*Notes:*
- This may change in the near future to be an automated WebScript
- If you'd like, you can start off by installing the "Getting Started" ACP file.  See the official [installation guide](https://github.com/tsgrp/hpi/wiki/Installation-guide) for instructions.  The ACP is located in SVN under /trunk/setup/alfresco

## Setup Transformation Engine
See [[Configuring Auto-Renditioning and Transformations for HPI]]

## Configure HPI
See the [[HPI Administration Guide]] for more information.