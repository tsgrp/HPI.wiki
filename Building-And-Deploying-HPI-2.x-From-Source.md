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

Note that you may use either `grunt` commands or `npm` commands to build and run HPI. `grunt` is the actual task runner utilized, while the `npm run ...` syntax allows the use of "shortcut" builds. As a rule, the `grunt` builds will always be supported, whereas the `npm` shortcut builds will allow useful aliases for those who wish to use it. The current shortcut builds are defined in the `package.json` file. Feel free to add your own, just don't commit those changes back to trunk if you do.

#### Grunt Targets
```
server - builds and assembles unminified, uncompressed assets and runs in lightweight NodeJS server, watching for changes to the filesystem and automatically rebuilding and relaunching the server.
tomcat - builds and assembles unminified, uncompressed assets and deploys to Tomcat server as web app folder.
help - return some helpful information on the build.
```

#### Dev Versus Release Builds

The DEV builds are intended for local development use. They are designed to build as quickly as possible and shorten development cycles.

The RELEASE builds are intended for deployment to client environments. They will take longer to build, but will minify and uglify code to serve in a minimal number of assets. This build also protects against caching between builds with the cachebuster hpi-requireJS feature.

Note that a build may only be DEV or RELEASE, not both. The intention is for both the NodeJS and the Tomcat builds of HPI to be compatible with both DEV and RELEASE options. At this point, the builds are supported as thus:

* NodeJS DEV - supported
* NodeJS RELEASE - not supported
* Tomcat DEV - supported
* Tomcat RELEASE - supported

#### Grunt Options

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

#### Example Build Commands

`grunt server --project=hpi-demo-alf --env=myenvname --includeTests` - this command runs a hpi-demo-alf project on a node server which watches for changes to both the code and test folders. Runs unit test suite every time after rebuilding.

`grunt tomcat --project=myclientname --env=myclienttestbox --release` - this command builds the myclientname project for the myclienttestbox environment and produces a `hpi.war` asset with minified, uglified hpi-requireJS code with source maps.

## Development and Deployment

### Common Development Build Projects
For internal TSG development, the following projects are typically used:

Scenario | HPI Project | OC Project
--- | --- | ---
HPI against Documentum. (Default repository is `hpi_dev_71` | dctm or hpi-demo-dctm | hpiDctm or wizardDctm
HPI against local Alfresco | alfresco or hpi-demo-alf | hpiAlfresco or wizardAlfresco
HPI against HBase | hpi-demo-hbase | wizardHbase