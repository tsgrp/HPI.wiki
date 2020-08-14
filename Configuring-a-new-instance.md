When you log into a new OCMS, if a default config cannot be found, you will be redirected to the admin. Here are the basic steps for configuring OCMS.

Note - this page assumes the default application ID of `default`.  [See this page](https://github.com/tsgrp/HPI/wiki/Building-And-Deploying-From-Source#organizing-a-new-hpi-project) for information on how to set the application ID to another value.

## Setup Repo

### Documentum

Create the initial folder structure by following [instructions here](https://github.com/tsgrp/HPI/wiki/Installation-guide#repository-setup)  

After running the script, the folder structure should look like:

Path | ACL | Notes
--- | --- | ---
/hpi | hpi_user_acl | 
/hpi/default | hpi_user_acl | OCMS 3.0+ adds the application ID folder for configs and user preferences.
/hpi/default/Assets | hpi_admin_acl | This folder may not exist until the first Asset is uploaded in the admin.  Once it is created, you may need to set the ACL manually.
/hpi/default/configs | hpi_admin_acl | 
/hpi/default/user | hpi_user_acl | 
/hpi/default/ocmsTemplates | hpi_admin_acl | OCMS 2.4+.  Houses capture templates and mail merge templates. Content templates use this location for convenience only; content templates can live anywhere in the repository.

### Alfresco
The initial HPI folder structure can be automatically created via a webscript.  See the official [installation guide](https://github.com/tsgrp/hpi/wiki/Installation-guide#repository-setup-1) for instructions.

For reference, the folder structure should look like:

Path | Permissions | Notes
--- | --- | ---
/hpi | Do not inherit permissions. EVERYONE - Contributor | 
/hpi/default | Inherit permissions | OCMS 3.0+ adds the application ID folder for configs and user preferences.
/hpi/default/Assets | Do not inherit permissions.  EVERYONE - Consumer, hpi_administrators - Coordinator | This folder may not exist until the first Asset is uploaded in the admin.  Once it is created, you may need to set the permissions manually.
/hpi/default/configs | Do not inherit permissions.  EVERYONE - Consumer, hpi_administrators - Coordinator | 
/hpi/default/user | Do not inherit permissions.  EVERYONE - Coordinator | 
/hpi/data-merge-templates | Inherit Permissions | Only needed if using the Contract Management solution or HPI Data Merge functionality with HotDocs.
/hpi/docuSignData | Do not inherit Permissions - EVERYONE - Contributor, hpi_administrators - Coordinator
/hpi/default/ocmsTemplates | Do not inherit permissions.  EVERYONE - Consumer, hpi_administrators - Coordinator | OCMS 2.4+.  Houses capture templates and mail merge templates. Content templates use this location for convenience only; content templates can live anywhere in the repository.

### Solr

Make sure your tomcat server is shut down. You must import existing configurations from `{hpiTrunk}/demo-setup/solr/configs` by copying all folders and files within this file path to `{tomcatHome}/configs` directory. When <a href="https://github.com/tsgrp/OpenContent/wiki/Building-OpenContent">building OpenContent</a> make sure you define where to locate these configurations.

## Setup Transformation Engine
See [[Configuring Auto-Renditioning and Transformations for OCMS]]

## Configure HPI
See the [[OCMS Administration Guide]] for more information.