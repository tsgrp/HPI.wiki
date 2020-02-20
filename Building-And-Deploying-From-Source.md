Note - the build dependencies were overhauled in a January 2018 commit. See [this page](https://github.com/tsgrp/HPI/wiki/Building-and-Deploying-HPI-2.x-From-Source-(deprecated-as-of-Jan-2018)) for build instructions pre SVN commit #19530

----------------------
In order to run OCMS 3.0+, the following need to be installed on your system:

* nodist - Manages various releases of Node.js (Windows) - https://github.com/marcelklehr/nodist
* nvm - manages various releases of node.js (Linux/Mac)
* Node Package Manager (NPM) - Manages node packages - typically installed when installing a version of NodeJS
* Grunt.js - Task Runner for building, minifying, testing, etc - http://gruntjs.com
* Git (required to build OpenAnnotateVideo) - Allows you to pull github repos, which some node modules require. Also makes the installation of nodist easier. http://git-scm.com/download/win

If you wish to run OCMS on a server other than the Grunt development server, for instance Apache Tomcat, please follow the instructions at (https://github.com/tsgrp/HPI/wiki/Installation-Requirements#application-and-web-server-requirements) after building the WAR.

#### Installing Nodist and NodeJS
Follow the DIY installation instructions here (https://github.com/marcelklehr/nodist) - note the git command will install it to the directory the command is run in). As of November 2019, the build is validated to work with NodeJS versions 7.x - 11.x and npm versions 4.x - 6.9.x. As of the time of this post, it is recommended to install the latest stable LTS version (10.15.3 as of April 2019). Make it your "global" node version.

* Run the installer
* Test that you can run NPM by opening a command window, running the command `npm -v` and verifying that it outputs an installed version

#### Grunt
Run the following commands:

`npm install -g grunt-cli`
NOTE: if you have multiple versions of OCMS on your machine, you may want to run npm install grunt-cli to avoid anything clashing with your global npm loaded libraries.
Verify that you can run the commmand: grunt -version (it should just spit out the version number)

#### Project Builds

Navigate to your OCMS code folder (dir with Gruntfile.js) and run the following command:

```
npm install
```
This will download build dependencies for OCMS and place them into the `node_modules` folder

##### Having issues?
* if you are having problems downloading some packages due to SSL errors, run the following command: `npm config set strict-ssl false` - or better yet, update the npm version you are using.
* NOTE: On Windows 10 some users have had issues with the `node-gyp` module not building or erroring out when running `npm install`. Try running `npm install --global --production windows-build-tools` from an admin-privileged command prompt, then retrying the `npm install`. See [here](https://github.com/nodejs/node-gyp#installation) for additional information.
* If you are trying to build from behind a corporate firewall, you may encounter issues, make sure to add a proxy and ssl proxy - something like this will work 
```
    npm config set proxy http://proxy.company.com:8080 
    npm config set https-proxy http://proxy.company.com:8080
```
## Build Commands

### Build Options

Note that you may use either `grunt` commands or `npm` commands to build and run OCMS. `grunt` is the actual task runner utilized, while the `npm run ...` syntax allows the use of "shortcut" builds. As a rule, the `grunt` builds will always be supported, whereas the `npm` shortcut builds will allow useful aliases for those who wish to use it. The current shortcut builds are defined in the `package.json` file. Feel free to add your own, just don't commit those changes back to trunk if you do.

#### Grunt Targets
```
server - builds and assembles unminified, uncompressed assets and runs in lightweight NodeJS server, watching for changes to the filesystem and automatically rebuilding and relaunching the server.
tomcat - builds and assembles unminified, uncompressed assets and deploys to Tomcat server as web app folder.
help - return some helpful information on the build.
```

#### Dev Versus Release Builds

The DEV builds are intended for local development use. They are designed to build as quickly as possible and shorten development cycles.

The RELEASE builds are intended for deployment to client environments. They will take longer to build, but will minify and uglify code to serve in a minimal number of assets. This build also protects against caching between builds with the cachebuster hpi-requireJS feature.

Note that a build may only be DEV or RELEASE, not both. The intention is for both the NodeJS and the Tomcat builds of OCMS to be compatible with both DEV and RELEASE options. At this point, the builds are supported as thus:

* NodeJS DEV - supported
* NodeJS RELEASE - not supported
* Tomcat DEV - supported
* Tomcat RELEASE - supported

#### Grunt Options

* `--fast` - for direct copying of edited files to the BUILD dir, doesn't run full `copy` command of all files. Highly recommended for development.

* `--project` - string specifying the directory and project json configuration file and source overrides. Required to build.
* `--env` - string specifying the directory and environment json configuration file and source overrides. Not required.
* `--ocContext` - string specifying the OpenContent service URL base. Overrides project/env configuration if supplied.
* `--ocPort` - string specifying the OpenContent port. Overrides project/env configuration if supplied.
* `--ocServer` - string specifying the OpenContent server, ie, `localhost` or `127.0.0.110`. Overrides project/env configuration if supplied.
* `--hpiPort` - string specifying the NodeJS server port.
* `--dev` - ensures assets are unminified and uncompressed. Meant for local development. Defaults to "true".
* `--release` - ensures assets are minified and uglified. Creates a hpi.war when used with the `tomcat` target. Defaults to "false".
* `--includeTests` - include unit tests in the build. Defaults to "false"
* `--noWatch` - do not watch the filesystem when running a NodeJS server. Can save CPU. Defaults to "false"
* `--unminified` - use if you want to build a release build but do not want to minify the requireJS. Defaults to "false".
* `--noisy` - use if you want to output detailed logs. This is a first step to debugging build issues.
* `--verbose` - use if you want to output VERY detailed logs. This is a second step to debugging build issues. This is the native Grunt verbose option.
* `--oaContext` - string specifying the OpenAnnotate service URL base. Overrides project/env configuration if supplied. Defaults to "/OpenAnnotate".
* `--oaPort` - string specifying the tomcat port OpenAnnotate is running on to provide a proxy. Overrides project/env configuration if supplied. Defaults to empty string. Proxy is started only when oaPort has a value, either by grunt option or project/env configuration.

#### Example Build Commands

`grunt server --project=hpi-demo-alf --env=sample-grunt-server --includeTests` - this command runs a hpi-demo-alf project on a node server which watches for changes to both the code and test folders. Runs unit test suite every time after rebuilding.

`grunt tomcat --project=myclientname --env=myclienttestbox --release` - this command builds the myclientname project for the myclienttestbox environment and produces a `hpi.war` asset with minified, uglified hpi-requireJS code with source maps.

### Build Filters
App, asset, and test files may be filtered from builds using paths defined in `appSrc.json`, `assetSrc.json`, and `testSrc.json` project files.

Here's an example of an `appSrc.json` file that filters out the dashboard module: 
```
{
    "defaults": [
        "app/**",
        "!app/dashboardrouter.js",
        "!app/modules/dashboard/**",
        "!app/templates/dashboard/**"
    ]
}
```

A `!` is used to specify files and directories to exclude, and specific files being excluded must include their file extension. 

To use this filter, add a `--filterApp=defaults` parameter to your build or `"filterApp": "defaults"` to your env.json file. Assets and tests could be filtered in the same way by defining the paths to filter in the proper json file and setting the `filterAssets`, or `filterTests` commands/environment settings accordingly. 

Note: when removing router files such as `dashboardrouter.js` above, you must also remove the router from your `configured-routers.js` project file.

## Development and Deployment

### Common Development Build Projects
For internal TSG development, the following projects are typically used:

Scenario | Project | OC Project
--- | --- | ---
OCMS against Documentum. (Default repository is `hpi_dev_71` | hpi-demo-dctm | hpi-demo-dctm or wizardDctm
OCMS against local Alfresco | hpi-demo-alf | hpi-demo-alf
OCMS against HBase | hpi-demo-hbase | wizardHbase

### Organizing a New HPI Project

#### Project Folder
Creating a project folder is simple:
* In `$OCMS_HOME$/project/` create a folder with whatever you want to call your project
* Create a `project/PROJECTNAME/app/configs/config-project.js` file. This file is used for specifying custom configuration options, such as URL paths and custom actions for clients.
* To use/set an ApplicationID that is different than `default` you simply add the `appId` property to the `app/modules/hpiadmin` config for your project.  It should just be the desired ApplicationID without any leading or trailing slashes.

The `config-project.js` file is useful for action customizations for clients. Please see the article on [Overriding an action](https://github.com/tsgrp/hpi/wiki/Overriding-an-action) for more information on customizing actions for a client.

Now you can use your project with the command line arg ```--project=PROJECTNAME```, detailed in the "Building and Running OCMS" section below.

Within your project folder you may override existing core HPI files or create project specific files (such as actions and unit tests).

#### Overriding an existing core file

**Please use EXTREME CAUTION when overriding files. Pay careful attention to your extension strategy and consider if there is an opportunity to extend the core file rather than completely override it.**

To override an existing core OCMS file, add a file with the same name as the file you wish to override in a similar folder structure. 

For example, if I wanted to override the file:

    $OCMS_HOME$/app/modules/actions/checkin.js

I would add the following file to my project folder:

    $HPI_HOME$/project/PROJECTNAME/app/modules/actions/checkin.js


#### Adding a project specific file
Any additional files you include in `PROJECTNAME/app` or `PROJECTNAME/assets` will be copied on top of the default application files.

So if I have a new action for my project I need to add, I can add the file to the following location:

    $OCMS_HOME$/project/PROJECTNAME/app/modules/actions/myNewAction.js

#### Environment and Configuration Files
Where projects should contain configurations and customization common to a specific project, environment files contain configurations specific to the environment the application will run in. Things like URLs, ports and paths the application will need to run. These settings will be different for each environment a project is built for (Dev/QA/Prod/etc.).

Project level configurations can be overridden in the project folder.  Simply mirror the application structure in your project folder and the files will be replaced appropriately.  See the previous section for examples of `app` overrides.  Another example would be overriding properties files in the `hpi-wrapper`.  To override these at the project level, place the appropriate files here:

```
$OCMS_HOME$/project/PROJECTNAME/hpi-wrapper/hpi/src/main/resources
```

To override properties at the environment level, place the appropriate files here:

```
$OCMS_HOME$/project/PROJECTNAME/env/ENVNAME/hpi-wrapper/hpi/src/main/resources
```

In general, we recommend that the `hpi.properties` be overridden at the project level for project specific items, and the `hpi-overrides.properties` file be overridden at the environment level for environment specific overrides.  Only the overridden properties need to be included here.

OCMS handles environment settings through the use of `env.json` files. The file should be named with the convention `COMPUTERNAME.json` and be placed in:
    
    $OCMS_HOME/project/PROJECTNAME/env/COMPUTERNAME

You can also provide app, asset, and hpi-wrapper overrides at this level if you have to change a file by environment.  Note - environment overrides will overlay on top of any project overrides.

You specify the env you want to use with the `--env` option. If a project was provided the build script will look in the project directory first before falling back to the main env folder.

    \\This command will look for OCMS_HOME/project/hpi-demo-alf/env/kedzie.json, throwing a warning if neither is found.
    --project=hpi-demo-alf --env=kedzie


You can look at another env for formatting examples, but it should be JSON with the following keys:
* context: The location you want your proxy (node.js) or serviceURLRoot (apache/tomcat) to make calls to. Defaults to `/OpenContent`. Alfresco builds need to set to `/alfresco`.
* restServiceContext: The REST endpoint to use in constructing the serviceUrlRoot. Defaults to `/rest`.
* port: [node.js only:] port your node.js service proxy (OpenContent) should point to. Defaults to `8080`.
* host: [node.js only] hostname your node.js service proxy sends OC calls to
* tomcatHome: [Tomcat only] The Tomcat home location to deploy the built `hpi.war` file to during the build.
* configOverrides : This object will be overlayed on top of the requirejs config last.

Here's an example of an env file for a Documentum project (works for both node.js and tomcat builds):

```
{
	"context" : "/OpenContent", //not necessary unless you are on alfresco, but showing for illustrative purposes
	"restServiceContext": "/rest", //not necessary unless you are on alfresco, but showing for illustrative purposes
	"host" : "localhost", //only necessary for projects being run on node.js
	"port": 8080, //only necessary for projects being run on node.js
	"tomcatHome" : "C:/apache/apache-tomcat-6.0.37", //only necessary if running tomcat build
	"configOverride" : {
		"config" : {
			"app" : {
				"root" : "/hpi/" //only necessary if you are calling the war something different than hpi.war. Typically this will also be set to "/" for a node.js build which will run hpi at the root of localhost:9000
			}
		}
	}
}
```

Additionally you can also provide ocContext, ocServer, and ocPort options on the command line for on the fly env swaps:

    --ocContext=/oc-wizardDctm --ocPort=9080 --ocServer=10.1.1.140

#### Using Project folders for Client Styles

Project folders are an effective way to create a customized look and feel for a client:
* In your project folder, create an ```assets``` folder if there is not one already
* Create a ```css``` folder inside ```assets```
* Create a ```client.css``` file inside the ```css``` folder that contains imports to your various stylesheeets you would like to customize.  For example:
```@import "styles/cmhr.styl";```
You can optionally put the markup right into client.css but this is not best practice and you won't be able to leverage [Stylus](https://github.com/tsgrp/hpi/wiki/Style---general-css-guidelines-and-stylus-%28.styl%29-usage)
* Add a ```styles``` folder inside ```css``` and add your .styl files and any markup necessary.  **Be sure that you are being HIGHLY SELECTIVE with your CSS Selectors, as to not cause issues with other styles outside of your customization!**
* Images can be added inside the ```styles``` directory, to a folder called ```img``` - they will be copied into the build img folder.

### Building and Running OCMS
Here is the basic build process:
* Copy all of `assets/` and `app/` to `BUILD` directory
* Apply the `project/assets` and `project/app/` into the `BUILD` directory
* If an env is supplied copy the `project/env/{ENVNAME}/assets` and `project/env/{ENVNAME}/app/` into the `BUILD` directory on top of the core folders (overriding)
* Combine the Core, Action and Project configs into a single config file.
* Compile all the styles to a single file
* Create an `index.html` (NodeJS) / `index.jsp` (Tomcat) file in the `BUILD` directory (different files depending on build level)

And if this is a RELEASE build, it does the above plus:
* optimize all js files into a single file
* minify the combined `hpi-require.js` and `index.css`
* uglify the minified `hpi-require.min.js` and `index.css`
* create a cachebuster version of the `hpi-require.min.js` file
* if a Tomcat build, creates a `hpi.war` asset in DIST

There are two deployment types as follows:

1. dev - Use for development
1. release - Optimized, minified, compressed - Use for production

The first deployment level is useful for development and, when using the `server` target, runs on a node server. Use the server target to start a server and 'watch' the application files. When you change a file in your application it is automatically deployed to the server (this can take a few seconds). So all you have to do is refresh the page.

    grunt server --project=myproject --env=computername

Note that the clean command is run by default. Note that this is causing performance issues in some Windows environments due to slow filesystem processing and may be removed from default runs in the future.

_Note: You can use the ```--noisy``` flag to see additional TSG build log output. If you're still having issues, you can run both ```--noisy``` and ```--verbose``` flags with any of the build commands to see more log info if you are experiencing issues._

#### Deploying OCMS
##### Tomcat
Add the desired Tomcat root path to your `computername.json` env file (see `cambridge.json` for an example):

    "tomcatHome" : "C:/apache/apache-tomcat-6.0.37"

and run the command:

    grunt tomcat --project=myproject --env=computername

In DEV mode, this command will create a `/tomcat` folder in the `BUILD_TOMCAT` directory. If you have a tomcat root path specified it will also copy the folder to `tomcatRoot + /webapps/hpi` and will attempt to delete the previous `/hpi` directory, if there is one.

If you run this command in RELEASE mode:

    grunt tomcat --project=myproject --env=computername --release

This command will additionally compress the directory into a `hpi.war` in the DIST directory. If you have a tomcat root path specified it will copy the WAR to `tomcatRoot + /webapps/` and will attempt to delete the previous `/hpi` directory, if there is one.

##### Apache HTTP Server
This has been deprecated. In theory bringing this back would be a copy task from the `/BUILD` directory into a `/DIST` directory.

## Backend Setup (OC) 
OCMS's main connection to a repository is through OpenContent.  We use its RESTful API to interact with the content server.

### Installing OC in Alfresco
See [this page in the OpenContent wiki](https://github.com/tsgrp/OpenContent/wiki/Building-OpenContent-as-an-Alfresco-Subsystem) for information on how to build OC as an Alfresco Subsystem.

### Installing OC for any other repository (ex: Documentum, Solr)
See [this page in the OpenContent wiki](https://github.com/tsgrp/OpenContent/wiki/Building-OpenContent) for information on how to build an OpenContent.war file.