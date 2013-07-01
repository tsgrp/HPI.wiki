In order to run HPI 2.1 (Backbone App), the following need to be installed on your system:

* Node.js - Application Server Platform - [http://nodejs.org/](http://nodejs.org/)
* Node Package Manager (NPM) - Manages node packages
* Grunt.js - Task Runner for minification, testing, etc - [http://gruntjs.com/](http://gruntjs.com/)
* Backbone Boilerplate - Boilerplate that gets a nice framework built up for Backbone which we use - [https://github.com/backbone-boilerplate/grunt-bbb](https://github.com/backbone-boilerplate/grunt-bbb)

### Environemnt Setup - Windows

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

#### Overlays (Optional)
If you want to provide a project or back-end specific configuration
* Place your overlay in code/overlays/{overlayName}.js
* Run the server using ```bbb tsgServer:{overlayName}``` - e.g. ```bbb tsgServer:alfresco``` if there is a config called 'alfresco'