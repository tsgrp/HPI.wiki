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

## HPI 2.3
Login to HPI as an `hpi_administrator`.  Navigate to the admin and visit the following sections:

### Application Config
Upon entering the admin, you will automatically be taken to this config.  Fill out the sections as directed.  Be sure to configure `hpi_administrators` as an allowed group to the HPI Admin.  Other groups can be added as well depending on your security settings.

### Other single-file configs
The following config sections are only set up once per HPI installation.  Navigate to the following tabs to configure:

- **Object Type** - Add all types that will be used in HPI.  Configure labels and other settings as needed.  Types must be added to the Object Type config before continuing. 
- **Picklists** - Add any picklists that will be used throughout the application (optional)
- **Dashboard** - Configure dashlets that appear on the Dashboard (optional)
- **Collections** - configuration for how collections are displayed in the Collections tab (optional)

### Forms
Create forms for the types you would like users to interact with in the Forms tab.  You will need forms for items such as Advanced Search, View/Edit Properties, Add Documents, Bulk Edit Properties, etc.

Note that forms can be reused.  For example, you may choose to use the same form for View/Edit Properties and Bulk Edit Properties.

### Search Config
Configure search, including modules for Advanced Search, Search Results View (Table/Grid/List), Search Facets, etc.  Typically search configurations are named the same as the trac name; however, you can apply a search config to multiple tracs.

### Stage Config
Configure how documents should appear in the HPI stage.  This includes configurations for modules such as Stage Info, Doc Viewer, Folder Tags and Related Objects.  As with search configs, stage configs are typically named with the trac name.

### Trac Config
Add a trac config for every trac in your application.  Select the appropriate search config and stage config that your trac will use.

**Types Used In Trac**
Select the types that this trac will use.  This configuration is used so that HPI knows what trac to put documents on if there is no trac context.  HPI uses the following logic:

1. If coming from a trac-aware module, the document will be sent to the stage on the context trac.  For example, if you search for a document in the 'Engineering' trac, clicking on the document will take you to the document using the Engineering Trac's stage config.
1. If coming from a non trac-aware module, the document will be sent to the stage on the trac as configured in the trac config.  For example, if the user clicks on an Engineering document in the Dashboard or in a Notification, HPI will look for any trac configs that contain the Engineering document's type in the "Types used in trac" list.  If only one trac is found, the user will be taken to the stage for that trac.  If the Engineering document's type is found in more than one trac, the user will be given a choice as to what trac to use.

## HPI 2.2
Largely the same as HPI 2.2, except the Admin has been updated to use tabs rather than the navigation bar on the right.

## HPI 2.1
Login to HPI as an `hpi_administrator`.  Navigate to the admin and:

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

