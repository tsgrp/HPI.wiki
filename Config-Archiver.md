> The Config Archiver makes moving HPI config files to, from, and between any OpenContent repository easy. It is located in the "Tools" section within HPI admin. 

# Exporting Configs
Use the export config section to export the current HPI configurations as a zip file.  When exporting configs, all Trac user preferences files are automatically archived since these files contain public saved searches.  By default, the archiver does not include individual user's preferences files in the archive, but this can be controlled by the `Include User Preferences` slider.

Clicking the export button will begin the export.  The name of the zip that is downloaded will be name as the name of the current HPI application ID.  The application ID can be found at the bottom of the Application Config (the default is `default`.

Note that the name of the archive file is important - the import tool assumes the following format: `{hpi-app-id}.zip`.

# Importing Configs
To import configs, simply access the Import section of the Config Archiver and drag the zip file containing the archived configs into the drop zone and click the `Import` button.

Remember that the system will assume that the name of the zip file (minus the extension) is the HPI application ID.  The import will handle this in one of two ways:

1. If the application ID already exists, any files that already exist will be versioned
1. If the application ID does not exist, the application ID will be created and all configs in the zip will be placed into this application ID.

Based on the above, the Config Archiver can be used to archive and update configs as well as generate a new application ID.  For example, you could export `default.zip`, rename the zip file to `hpiForClaims.zip` and then use this zip file to create a new `hpiForClaims` application ID.


### Permissions
If the user uploads a completely new appId it is important to know that there is currently no code in the Config Archiver that sets permissions - they must be manually set. The default permission set for new imports in Documentum is currently `hpi_user_acl` rather than `hpi_admin_acl` which is the typical acl for the `config` folder and its contents.  This only applies for new appIds as docs that are versioned inherit the acl from the previous document.

