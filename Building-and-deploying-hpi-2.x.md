In order to run HPI 2.1, the following need to be installed on your system:

* Node.js - Application Server Platform - [http://nodejs.org/](http://nodejs.org/)
* Node Package Manager (NPM) - Manages node packages
* Grunt.js - Task Runner for minification, testing, etc - [http://gruntjs.com/](http://gruntjs.com/)

## Environment Setup - Windows and Linux

#### Node.js
You can install the first two items, Node.js and Node Package Manager in one shot. Download here: [http://nodejs.org/download/](http://nodejs.org/download/)

* Run the installer
* Test that you can run NPM by opening a command window, running the command ```'npm -v'``` and verifying that it outputs an installed version

#### Grunt
Run the following commands:
* ```npm install -g grunt-cli```
* NOTE: if you have multiple versions of HPI on your machine, you may want to run ```npm install grunt-cli``` to avoid anything clashing with your global npm loaded libraries.
* Verify that you can run the commmand: ```grunt``` (it should just spit out an error about a missing grunt file)

#### Project Builds
Navigate to your HPI project (dir with Gruntfile.js) and run the following command:
* ```npm install```
* NOTE: if you are having problems downloading some packages due to SSL errors, run the following command:
```npm config set strict-ssl false``` - or better yet, update the npm version you are using

This will install the required node-modules for HPI.

## Development and Deployment

### Organizing an HPI Project

#### Project Folder (formally an overlay)
Creating a project folder is simple:
* In $HPI_HOME$/project/ create a folder with whatever you want to call your project
* Create a project/PROJECTNAME/app/configs/config-project.js file. This is a very useful file for specifying all sorts of custom configuration, from individual module config to alternate/extended actions. Please see the wiki articles on extension strategy for more.

Now you can use your project with the command line arg ```--project=PROJECTNAME```, detailed in the "Building and Running HPI" section below.

Within your project folder you may override existing core HPI files or create project specific files (such as actions and unit tests).

#### Overriding an existing core HPI file

**Please use EXTREME CAUTION when overriding files. Pay careful attention to your extension strategy and consider if there is an opportunity to extend the core file rather than completely override it.**

To override an existing core HPI file, add a file with the same name as the file you wish to override in a similar folder structure. 

For example, if I wanted to override the file:

    $HPI_HOME$/app/modules/actions/checkin.js

I would add the following file to my project folder:

    $HPI_HOME$/project/$PROJECT_NAME$/app/modules/actions/checkin.js


#### Adding a project specific file
Any additional files you include in PROJECTNAME/app or PROJECTNAME/assets will be copied on top of the default application files.

So if I have a new action for my project I need to add, I can add the file to the following location:

    $HPI_HOME$/project/$PROJECT_NAME$/app/modules/actions/myNewAction.js

#### Environment Files
Where projects should contain configurations and customization common to a specific project, environment files contain configurations specific to the environment the application will run in. Things like URLs, ports and paths the application will need to run. These settings will be different for each environment a project is built for (Dev/QA/Prod/etc.).

HPI handles environment settings through the use of env.json files. The file should be named with the convention COMPUTERNAME.json and be placed in:
    
    $HPI_HOME/project/$SOME_PROJECT/env/COMPUTERNAME

You can also provide app, asset, and hpi-wrapper overrides at this level if you have to change a file by enviornment.

You specify the env you want to use with the --env option. If a project was provided the build script will look in the project directory first before falling back to the main env folder.

    \\This command will look for HPI_HOME/project/abbvie/env/kedzie.json, throwing a warning if neither is found.
    --project=abbvie --env=kedzie


You can look at another env for formatting examples, but it should be JSON with the following keys:
* context: [The location you want your proxy and serviceURLRoot] Defaults to '/OpenContent'
* port: [The port your proxy should point to] Defaults to 8080
* tomcatHome: Optional [For tomcat builds, this will auto deploy the war]
* serviceURLRoot: Defaults to context + '/rest'
* configOverrides : This object will be overlayed on top of the requirejs config last. Useful for certain scenarios where the app needs properties that change by env (openannotate url for instance).

Here's an example of an env file (works with tomcat builds):

```json
{
	"port": 8080,
	"context" : "/OpenContent",
	"host" : "localhost",
	"tomcatHome" : "C:/apache/apache-tomcat-6.0.37",
	"configOverride" : {
		"config" : {
			"app" : {
				"root" : "/hpi/"
			}
		}
	}
}
```

Additionally you can also provide ocContext, ocServer, and ocPort options on the command line for on the fly env swaps.
`` --ocContext=/oc-wizardDctm --ocPort=9080 --ocServer=10.1.1.140

#### Using Project folders for Client Styles

Project folders are an effective way to create a customized look and feel for a client:
* In your project folder, create an ```assets``` folder if there is not one already
* Create a ```css``` folder inside ```assets```
* Create a ```client.css``` file inside the ```css``` folder that contains imports to your various stylesheeets you would like to customize.  For example:
```@import "styles/cmhr.styl";```
You can optionally put the markup right into client.css but this is not best practice and you won't be able to leverage [Stylus](https://github.com/tsgrp/hpi/wiki/Style---general-css-guidelines-and-stylus-%28.styl%29-usage)
* Add a ```styles``` folder inside ```css``` and add your .styl files and any markup necessary.  **Be sure that you are being HIGHLY SELECTIVE with your CSS Selectors, as to not cause issues with other styles outside of your customization!**
* Images can be added inside the ```styles``` directory, to a folder called ```img``` - they will be copied into the build img folder.

### Building and Running HPI
Here is the basic build process:
* Copy all of assets/ and app/ to build folder
* If an overlay is applied copy the overlay/assets and overlay/app/ into the build directory
* If an env is supplied copy the overlay/env/{ENVNAME}/assets and overlay/env/{ENVNAME}/app/ into the build directory on top of the core folders (overriding)
* Combine the Core, Action and Project configs into a single config file.
* Compile all the styles to a single file
* Create an index.html file in build/ (different files depending on build level)

And if this is debug/release does the above plus:
* optimize all js files into a single file
* minify the combined require.js and index.jss
* compress the minified require.js and index.jss
* Copy all the necessary files from build/ to dist/

There are a few deployment levels as follows:

1. dev - Use for development
2. debug - Optimized - Use for debugging a release build
3. release - Optimized, minified, compressed - Use for production

The first deployment level is useful for development and runs on a node server. Use the server target to start a server and 'watch' the application files. When you change a file in your application it is automatically deployed to the server (this can take a few seconds). So all you have to do is refresh the page.

    grunt server --project=myproject --env=computername

The next two levels are debug and release. They are almost the same, expect in release all js and css files are minified and compressed. With these levels you have two target options:

* distDebug/distRelease - These targets place the ready to go application in the dist folder. From there you can copy the files onto a server for deployment
* serverDebug/serverRelease - If you want to try out the debug/release code on the node server. NOTE: There is no watch setup, so if you make changes you'll have to re-run the build.

_Note: You can use the ```--verbose``` flag with any of the build commands to see more log info if you are experiencing issues._

#### Deploying HPI
##### Tomcat
Add the desired Tomcat root path to your computername.json file (see cambridge.json for an example):

    "tomcatHome" : "C:/apache/apache-tomcat-6.0.37"

and run the command:

    grunt tomcatDebug --project=myproject --env=computername

This command will create  war file called hpi.war in the DIST folder. If you have a tomcat root path specified it will also copy to to tomcatRoot+/webapps/.

##### Apache HTTP Server
To create a static directory for use with an Apache HTTP Server, run the following command:

    grunt distDebug --project=myproject --env=computername

This command will create a static web directory in the DIST folder. This can be placed in a directory specified in your Apache httpd.conf file. Note that your configuration will have to rewrite all incoming requests to /index.html.


## Backend Setup (OC) 
HPI's main connection to a repository is through OpenContent.  We use its RESTful API to interact with the content server.

### Installing OC in Alfresco
Alfresco uses OC as a subsystem that we will install using Gradle.

* Install Alfresco using the installer for your OS.
* Once Alfresco is installed, pull down OpenContent:     
    * Repo: http://svn.tsgrp.com/repos/tsg/webservices/trunk/SourceCode/OpenContent - Can be placed in C:\Projects\OC\trunk for instance

We are going to install OC as a Subsystem of Alfresco:
* Start up Alfresco normally to allow it to initialize and create the database.
* Navigate to the project directory you want to run from: e.g. OC/projects/clients/cmhr or OC/projects/tsg/hpiAlfresco
* Create a build-YOURCOMPUTER.properties file and create the alfrescoHome property:

    * ```alfrescoHome```: points to the root alfresco directory (where tomcat and alf_data are contained, e.g. C:/Alfresco/alfresco-enterprise-4.2.1) 

* Run the following from cmd line while inside the project directory in OC: ```gradle installAmp```
    * The ```gradle installAmp``` command will attempt to delete your ALFRESCO_HOME/webapps/alfresco directory. Gradle does not do this quickly, so feel free to delete alfresco directory yourself to save build time.
    * **NOTE: You must be building with at least Java 6 - otherwise the gradle command will fail. If you are building with Alfresco 4.1.+, you must use Java 7.**
* You can also run the following command to deploy files directly into your exploded webapp: ```gradle installDevelopmentAmp```
* Add servlet mappings to OC's REST API (web.xml):

    * Open alfresco/tomcat/webapps/alfresco/WEB-INF/web.xml
    * Open OC/Trunk/war/WEB-INF/web.xml
    * Copy the ```<servlet>``` and ```<servlet-mapping>``` xml groups from the source code web.xml to Alfresco's web.xml

* Start Alfresco and verify that you can hit REST endpoints (or just try to log in to HPI)

### Installing OC in Documentum

**Pull down OpenContent and SOAP from SVN:**
* Repo: http://svn.tsgrp.com/repos/tsg/webservices/trunk/SourceCode  - can be placed in C:\Projects\OC\trunk\SourceCode for instance. This will make your SourceCode folder contain both OpenContent and SOAPWebServices folders.

**Pull down HPI from SVN:**
* Repo: http://svn.tsgrp.com/repos/hpi/trunk/code – can be placed in C:\Projects\HPI\trunk\code for instance

We are going to install OC as a subsystem of Documentum:

* Required resources: Java JDK (min version 1.6), Apache Ant, Axis2 version 1.4.1 (exact version required), Apache Tomcat 6.x, Gradle
* Go to \SourceCode\OpenContent\projects\tsg\wizardDctm
* Using WAVELAND’s files as an example, write your own build-{computername}.properties and setenv-{computername}.bat files using your computer’s given name (e.g., CLIFTON, NEWPORT, OHARE).
Don’t worry, the files are short
* For the .properties file, simply change the name to your computer’s name. Use this properties file to specify which overlay you intend to use (see the overlay folder for examples. overlays are usually responsible for specifying which Dctm docbase to connect to, as well as any computer-specific files, such as a rebel.xml for jRebel, or any other files that you want overridden only on your personal build).
* For the .bat file, alter the paths to fit the appropriate directories on your machine
* Once the .properties and .bat files are set up, open a command prompt in the wizardDctm folder and run "build-OC.bat". If everything has been set up appropriately, and if GRADLE_HOME/bin is on your path, the OpenContent.war will build and deploy to the TOMCAT_HOME/webapps folder specified in your .bat file.
* In your TOMCAT_HOME/bin folder, open a command prompt and enter the following two commands: "set JAVA_OPTS=-XX:PermSize=128m", then run "catalina start". If you wish to debug OpenContent remotely (using Eclipse or another IDE), instead run "catalina jpda start".