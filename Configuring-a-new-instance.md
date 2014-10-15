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

## HPI 2.2
TODO...

## HPI 2.1

### Create an Application Config
1. Click the plus sign by the ApplicationConfig link
2. The name will be 'default' click Create Config
3. There a several config options, but the most important are ensuring that you add some links to your header bar.

### Create an Object type Config
1. The name of your OTC will associated with all other configs on the same 'trac' if you only have one, it is suggested that you use 'default'
2. For a basic start, just add the document type and any custom types you wish to show.

### Add a search Config
1. The config name should match the name of the OTC you just created.
2. Select the types from the list and click add.
3. Configure at least one of (grid/table/list) and then advanced searched.

### Configure Stage
#### Related Objects Config

**Query Based**
* Add a name for your config
* Select Query based
* Choose which child types you'd like to display
* Drag attributes to be displayed in the info box
* Select sorting information
* Select search criteria

**Relation Based**
* Add a name for your config
* Select Relation based
* Drag attributes to be displayed in the info box
* Select sorting information
* Enter the relation name or 'children'

