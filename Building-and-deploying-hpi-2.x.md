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

#### Project Builds
Navigate to your HPI project (dir with Gruntfile.js) Run the following command:
* ```npm install```

You'll also want to create an COMPUTERNAME.json file for your computer. This contains the settings that point to your OC.

### Environment Setup - Linux
Should be the same as above.

## Development and Deployment
There are deployment levels.
1. dev - Use for development
2. debug - Optimized - Use for debugging a release build
3. release - Optimized, minified, compressed - Use for production

The first deployment level is useful for development and runs on a node server. Use the server target to start a server and 'watch' the application files. When you change a file in your application it is automatically deployed to the server. (This can take a few seconds) So all you have to do is refresh the page.

    grunt.cmd server --overlay=myoverlay --env=computername

The next to levels are debug and release, they are almost the same expect in release all js and css files are minified and compressed. With these levels you have two target options

* distDebug/distRelease - These targets place the ready to go application in the dist folder. From there you can copy the files onto a server for deployment
* serverDebug/serverRelease - If you want to try out the debug/release code on the node server. NOTE: There is no watch setup, so if you make changes you'll have to re-run the build.

_Note: You can use the ```--verbose``` flag with any of the build commands to see more loggin info if you are experiencing issues._

### Build Process Overview
Here is the basic build process:
* Copy all of assets/ and app/ to build folder
* If an overlay is applied copy the overlay/assets and overlay/app/ into the build directory
* Combine the Core, Action and Project configs into a single config file.
* Compile all the styles to a single file
* Create an index.html file in build/ (different files depending on build level)

And if this is debug/release does the above plus:
* optimize all js files into a single file
* minify the combined require.js and index.jss
* compress the minified require.js and index.jss
* Copy all the necessary files from build/ to dist/

#### Overlays
Creating an overlay is simple:
* In overlays/ create a folder with whatever you want to call your overlay
* Create an overlays/OVERLAYNAME/app/configs/config-project.js

Now you can use your overlay with the command line arg ```--overlay=OVERLAYNAME```

Any additional files you include in OVERLAYNAME/app or OVERLAYNAME/assets will be copied on top of the default application files. In this way you can add/overwrite files.

**Please use EXTREME CAUTION when overriding files. Pay careful attention to your extension strategy and consider if there is an opportunity to extend the core file rather than completely override it.**

#### Using Overlays for Client Styles

Overlays are an effective way to create a customized look and feel for a client:
* In your overlay folder, create an ```assets``` folder if there is not one already
* Create a ```css``` folder inside ```assets```
* Create a ```client.css``` file inside the ```css``` folder that contains imports to your various stylesheeets you would like to customize.  For example:
```@import "styles/cmhr.styl";```
You can optionally put the markup right into client.css but this is not best practice and you won't be able to leverage [Stylus](https://github.com/tsgrp/hpi/wiki/Style---general-css-guidelines-and-stylus-%28.styl%29-usage)
* Add a ```styles``` folder inside ```css``` and add your .styl files and any markup necessary.  **Be sure that you are being HIGHLY SELECTIVE with your CSS Selectors, as to not cause issues with other styles outside of your customization!**
* Images can be added inside the ```styles``` directory, to a folder called ```img``` - they will be copied into the build img folder.

####Config-project.js
This is a very useful file for specifying all sorts of custom configuration, from individual module config to alternate/extended actions. Please see the wiki articles on extension strategy for more.


#### Release Builds
##### Tomcat
Add the desired Tomcat root path to your computername.json file (see hudson.json for an example) and run the command:

    '''grunt tomcatDebug --overlay=myoverlay --env=computername'''

This command will create  war file called hpi.war in the DIST folder. If you have a tomcat root path specified it will also copy to to tomcatRoot+/webapps/. If you are developing and wish to have the webapp files copied straight into the deployed hpi/ folder. You can run:

    '''grunt tomcatDebug:fast --overlay={overlay} --env={comp}'''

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