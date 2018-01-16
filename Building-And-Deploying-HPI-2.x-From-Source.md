Note - the build dependencies were overhauled in a January 2018 commit. See this page for build instructions pre SVN commit #19530 - https://github.com/tsgrp/HPI/wiki/Building-and-Deploying-HPI-2.x-From-Source-(deprecated-as-of-Jan-2018)

----------------------
----------------------
----------------------
In order to run HPI 2.6+, the following need to be installed on your system:

* nodist - Manages various releases of Node.js (Windows) - https://github.com/marcelklehr/nodist
* nvm - manages various releases of node.js (Linux/Mac)
* Node Package Manager (NPM) - Manages node packages - typically installed when installing a version of NodeJS
* Grunt.js - Task Runner for building, minifying, testing, etc - http://gruntjs.com
* Git (optional) - Allows you to pull github repos, which some node modules require. Also makes the installation of nodist easier. http://git-scm.com/download/win

#### Installing Nodist and NodeJS
Follow the DIY installation instructions here (https://github.com/marcelklehr/nodist) - note the git command will install it to the directory the command is run in). As of January 2018, the build is validated to work with NodeJS versions 7.x - 9.x (9.3 is latest, 8.9 is stable LTS). As of the time of this post, it is recommended to install the latest stable version (8.9). Make it your "global" node version.

* Run the installer
* Test that you can run NPM by opening a command window, running the command `npm -v` and verifying that it outputs an installed version

#### Grunt
Run the following commands:

`npm install -g grunt-cli`
NOTE: if you have multiple versions of HPI on your machine, you may want to run npm install grunt-cli to avoid anything clashing with your global npm loaded libraries.
Verify that you can run the commmand: grunt -version (it should just spit out the version number)

#### Project Builds

Navigate to your HPI code folder (dir with Gruntfile.js) and run the following command:

* `npm install`
* NOTE: if you are having problems downloading some packages due to SSL errors, run the following command: npm config set strict-ssl false - or better yet, update the npm version you are using
This will install the required node-modules for HPI.

## Build Commands

### Build Options

#### Grunt Targets
```
PRIMARY TARGETS (you can and should invoke these directly)
help - return some helpful information on the build.
server - builds and assembles unminified, uncompressed assets and runs in lightweight NodeJS server, watching for changes to the filesystem and automatically rebuilding and relaunching the server.
tomcat - builds and assembles unminified, uncompressed assets and deploys to Tomcat server as web app folder.
```
#### Grunt Options

`--project` - string specifying the directory and project json configuration file and source overrides. Required to build.
`--env` - string specifying the directory and environment json configuration file and source overrides. Not required.
`--ocContext` - string specifying the OpenContent service URL base. Overrides project/env configuration if supplied.
`--ocPort` - string specifying the OpenContent port. Overrides project/env configuration if supplied.
`--ocServer` - string specifying the OpenContent server, ie, `localhost` or `127.0.0.110`. Overrides project/env configuration if supplied.
`--hpiPort` - string specifying the NodeJS server port.
`--dev` - ensures assets are unminified and uncompressed. Meant for local development. Defaults to "true".
`--release` - ensures assets are minified and uglified. Creates a hpi.war when used with the `tomcat` target. Defaults to "false".
`--includeTests` - include unit tests in the build. Defaults to "false"
`--noWatch` - do not watch the filesystem when running a NodeJS server. Can save CPU. Defaults to "false"
`--unminified` - use if you want to build a release build but do not want to minify the requireJS. Defaults to "false".

#### Dev Versus Release Builds


## Development and Deployment

### Common Development Build Projects
For internal TSG development, the following projects are typically used:

Scenario | HPI Project | OC Project
--- | --- | ---
HPI against Documentum. (Default repository is `hpi_dev_71` | dctm or hpi-demo-dctm | hpiDctm or wizardDctm
HPI against local Alfresco | alfresco or hpi-demo-alf | hpiAlfresco or wizardAlfresco
HPI against HBase | hpi-demo-hbase | wizardHbase