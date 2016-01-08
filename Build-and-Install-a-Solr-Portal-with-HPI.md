### Set up Solr Server
1. Download Appache Solr from http://lucene.apache.org/solr/downloads.html. 
1. Unzip the file and navigate to the bin directory.
1. Open a command prompt and run the following command:
  ```
  solr start
  ```
1. Solr will start running on it's defalut port (8983). To check if it's running open a browser and navigate to http://localhost:8983/solr.

For more details on building solr 5 refer to [this page](https://github.com/tsgrp/OpenContent/wiki/Solr-5-Installation).
For details on building solr as a webapp using an instance of tomcat refer to [this page](https://github.com/tsgrp/OpenContent/wiki/Solr-Installation-with-Tomcat).

### Set up the OpenContent HPI Portal
**Building and Deploying OpenContent**

Follow these instructions to [build OpenContent](https://github.com/tsgrp/OpenContent/wiki/Building-OpenContent). Use the information below to find the correct project and setting up your environment files. 

NOTE: Below OCHome will refer to where you downloaded OpenContent. 

1. Project path ```OCHome/projects/tsg/solr```
1. In your override-placeholders.properties (located at: OCHome/projects/tsg/solr/overlays/{yourComputerName}/classes), be sure to set the following values:
```
solr.solrUrl - This is the solr url that resulted from installing solr above.
solr.basePath - This is the data folder within solr home, where items of a collection are placed after a migration: `{solrHome}/solr-home/data`
config.dictionaryFile - This is the path to your objectTypeConfig located at: {tomcatHome}/configs/ObjectTypeConfig/default
config.requiredAttrsFile - This will be at the following path: {tomcatHome}/configs/requiredAttrs.json
restConfigService.rootpath - This is the path to your HPI Configs located at: {tomcatHome}/configs
```
You can use the override-placeholders.properties in the sampleSolr overlay as a reference.
*Note: These folders and file configurations will be set up during the [solr 5 installation](https://github.com/tsgrp/OpenContent/wiki/Solr-5-Installation).*


**Building and Deploying HPI**

1. Download the HPI source code. This location will be referred to as your HPIHome.
1. Navigate to HPIHome/code/project/hpi-demo-solr and follow [these instructions](https://github.com/tsgrp/hpi/wiki/Building-and-Deploying-HPI-2.x-From-Source#environment-files) to set up your environment files.
1. In your env folder create the following folder structure: ```\hpi-wrapper\hpi\src\main\webapp\WEB-INF\config```
1. Copy the config.properties file over from the solrdemo environment folder (located in the same sub-folder path). Update the following two variables: ```ocURL and rootPath```
1. Follow [these steps to deploy HPI](https://github.com/tsgrp/hpi/wiki/Building-and-Deploying-HPI-2.x-From-Source#deploying-hpi).

You can refer to the sampleSolr env folder as a reference.


### Set up OpenMigrate Puma to Populate Solr

1. Build OpenMigrate, follow the instructions [here](https://github.com/tsgrp/OpenMigrate/wiki/Building-OpenMigrate).
1. Configure OpenMigrate to have a solr target by following the instructions [here](https://github.com/tsgrp/OpenMigrate/wiki/Configuring-OpenMigrate)
1. Set up a PUMA by following the instructions [here](https://github.com/tsgrp/OpenMigrate/wiki/Configuring-and-Running-an-OpenMigrate-PUMA).
1. To execute a migration follow the steps [here](https://github.com/tsgrp/OpenMigrate/wiki/Executing-a-Migration).