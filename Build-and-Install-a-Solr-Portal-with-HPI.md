### Set up Solr Server
1. Download Appache Solr from http://lucene.apache.org/solr/downloads.html. 
1. Unzip the file and navigate to the bin directory.
1. Open a command prompt and run the following command:
```
solr start -e schemaless
```
1. Solr will start running on it's defalut port (8983). To check if it's running open a browser and navigate to http://localhost:8983/solr.

### Set up the OpenContent HPI Portal
**Building and Deploying OpenContent**
NOTE: in the following steps OCHOME refers to the location of the OpenContent folder (that holds all the source code) on your local machine.
1. Download the OpenContent source code.
1. Navigate to OCHOME/projects/tsg/solr
1. Update the setenv-DEMOSOLR.bat to reflect the correct paths on your machine.
1. Navigate to OCHOME/projects/tsg/solr/overlays/demosolr/classes and open the override-placeholders.properties.
1. Update the paths to reflect the correct paths on your machine. 
 1. If you didn't install your solr instance on the default port update the solrUrl to the URL where your solr is installed.
1. Navigate back to OCHOME/projects/tsg/solr and open a command prompt.
1. Run build-OC.bat
1. As long as all your paths were set up correctly, this will deploy an OpenContent.war file in your tomcat's webapps folder.

**Building and Deploying HPI**

### Set up OpenMigrate Puma to Populate Solr
TODO: explain