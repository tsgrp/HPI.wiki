In order to run HPI 2.1 (Backbone App), the following need to be installed on your system:

* Node.js - Application Server Platform - [http://nodejs.org/](http://nodejs.org/)
* Node Package Manager (NPM) - Manages node packages
* Grunt.js - Task Runner for minification, testing, etc - [http://gruntjs.com/](http://gruntjs.com/)
* Backbone Boilerplate - Boilerplate that gets a nice framework built up for Backbone which we use - [https://github.com/backbone-boilerplate/grunt-bbb](https://github.com/backbone-boilerplate/grunt-bbb)

### Environment Setup - Windows

#### Node.js
You can install the first two items, Node.js and Node Package Manager in one shot. Download here: [http://nodejs.org/download/](http://nodejs.org/download/)

* Run the installer
* Test that you can run NPM
* Run the cmd ```'npm -v'``` and verify that it output's an installed version

#### Grunt
Run the following commands:
* ```npm install -g grunt-cli```
* Verify that you can run the commmand: ```grunt``` (it should just spit out an error about a missing grunt file)

#### Backbone Boilerplate
Run the following command:
* ```npm install -g bbb```
* Run the following to test: ```bbb``` You should see a big list of tasks.

### Envrironment Setup - Linux
Hey Linux Users, Please add!

## Deployment

#### Overlays
Note: There are two phases to overlays available.
1. Application Overlays - Anything in your overlay/{overlayName}/app/configs/project.js
2. Asset overlays - This includes things like styles and images that you want wholesale replaced from your overlay/{overlayName}/assets folder
The second level of overlays can only be used during a release/debug build.

If you want to provide a project or back-end specific configuration
* Place your overlay in code/overlays/{overlayName}/app/config/project.js
* Run the server using ```bbb tsgServer:{overlayName}``` - e.g. ```bbb tsgServer:alfresco``` if there is an overlay folder called 'alfresco'

#### Release Builds
If deploying to a production environment, evaluation, demos etc, you should create a release build.  This minifies all the js and css and packages everything into one large compiled file.  Simply run the following command to generate the release build (specifying your overlay):

The first time you attempt to do a release build, you will have to run
'''npm install'''
from the code directory of your project.

The steps to release build are:
```bbb clean```
-This empties the dist folder
```grunt handlebars```
-This compiles all the templates to a single file in dist/temp/templates.js. NOTE: If you're running on windows and see an error about module being undefined try grunt.cmd handlebars
```bbb tsgDebug:{overlayName}:{serverOverlay}``` - e.g bbb tsgDebug:alfresco:debugAlfresco

There you have it!  Your compiled js / css should be in the dist/{overlay} folder.

## Backend Setup (OC) 
HPI's main connection to a repository is through OpenContent.  We use its RESTful API to interact with the content server.

### Installing OC in Alfresco
Alfresco uses OC as a subsystem that we will install using Gradle.

* Install Alfresco using the installer
* Once Alfresco is installed, pull down OpenContent:
     
    * Repo: http://svn.tsgrp.com/repos/tsg/webservices/trunk/SourceCode/OpenContent - Can be placed in C:\Projects\OC\trunk for instance

We are going to install OC as a Subsystem of Alfresco:
* Make sure you've ran alfresco and it is properly set up and that you have an exploded alfresco.war (alfresco directory in webapps/) **OR** use a zip tool to just explode the war manually.
* Navigate to the project directory you want to run from: e.g. Trunk/projects/clients/cmhr or Trunk/projects/tsg/wizardAlfresco
* Create a build-YOURCOMPUTER.properties file and edit the alfrescoHome and warExplodedDir properties:

    * ```alfrescoHome```: points to the root alfresco directory (where tomcat and alf_data are contained) 
    * ```warExplodedDir```: points to the exploded alfresco webapp that has been created in your tomcat/webapps directory
* Run the following from cmd line while inside the project directory in OC: ```gradle installDevelopmentAmp```
* Add servlet mappings to OC's REST API (web.xml):

    * Open alfresco/tomcat/webapps/alfresco/WEB-INF/web.xml
    * Open OC/Trunk/war/WEB-INF/web.xml
    * Copy the ```<servlet>``` and ```<servlet-mapping>``` xml groups from the source code web.xml to Alfresco's web.xml

* Start Alfresco and Verify that you can hit REST endpoints (or just try to log in to HPI)

### Installing OC in Documentum

**Pull down OpenContent from SVN:**
* Repo: http://svn.tsgrp.com/repos/tsg/webservices/trunk/SourceCode/OpenContent  - can be placed in C:\Projects\OC\trunk\SourceCode\OpenContent for instance


**Pull down SOAP from SVN:**
* Repo: http://svn.tsgrp.com/repos/tsg/webservices/trunk/SourceCode/SOAPWebServices  - can be placed in C:\Projects\OC\trunk\SourceCode\SOAPWebServices for instance


**Pull down HPI from SVN:**
* Repo: http://svn.tsgrp.com/repos/hpi/trunk/code – can be placed in C:\Projects\HPI\trunk\code for instance

We are going to install OC as a subsystem of Documentum:

* Make sure you have Apache Tomcat and axis2-1.4.1 
* Go to \SourceCode\OpenContent\projects\tsg\wizardDctm
* Using WAVELAND’s files as an example, write your own .properties and .bat files using your computer’s given name (e.g., CLIFTON, NEWPORT, OHARE).
Don’t worry, the files are short
* For the .properties file, simply change the name to your computer’s name
* For the .bat file, alter the paths to fit the appropriate directories on your machine

**Please edit this section!**
* Feel like I’m forgetting something here…  (build OC or something???)
Run OpenContent.war I think...  It’s in the webapps folder within tomcat.
Open the bin folder in your tomcat directory and call the command prompt
In the command prompt, type:  startup.bat
Navigate to the code folder for HPI, call cmd, and type:  bbb tsgServer:dctm
Open localhost:9000 in your web browser and wait for the magic
But first you need to login…