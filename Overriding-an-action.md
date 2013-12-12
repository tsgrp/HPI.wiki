In HPI 2.2, the way actions are brought into projects has changed to a project-specific model, where individual actions can be configured for a particular project, without affecting other client projects. This strategy can be found in config-actions.js, here's an example configuration:

##Configuration##

```javascript
actions.base = {
    checkout : "modules/actions/checkout",
    checkin : "modules/actions/checkin",
    uploadnewversion : "modules/actions/uploadnewversion",
    cancelcheckout : "modules/actions/cancelcheckout",
    viewproperties : "modules/actions/viewproperties",
    viewversions : "modules/actions/viewversions",
    deletedocument : "modules/actions/deletedocument",
    adddocuments : "modules/actions/adddocuments",
    downloaddocument : "modules/actions/downloaddocument",
    downloadaszip : "modules/actions/downloadaszip",
    exportfolder : "modules/actions/exportfolder",
    exportsearchresults : "modules/actions/exportsearchresults",
    createfolder: "modules/actions/createfolder",
    sendnotification : "modules/actions/sendnotification",
    sendemail : "modules/actions/sendemail",
    foldernotes : "modules/actions/foldernotes",
    documentnotes : "modules/actions/documentnotes",
    bulkupload : "modules/actions/bulkupload",
    bulkproperties : "modules/actions/bulkproperties"
};
```

Using the same structure, we can override individual methods of an action, or even the entire action.

In project/*your client*/app/configs/config-project.js, you can create your own project-specific set of actions to override:

```javascript
actions.*your project name* = {
  'overriddenActionName': "path to overridden action"
};

//push your new configuration onto the list of all hpi action configurations
activeActionPackages.push(*your project name*);
```

**Note:** Your overridden action must have a different name then the default action name. For example, if you wanted to override part of the Folder Notes action, your custom override can't be named FolderNotes as it will break the pathing. Instead, you might name it *your project name* + *action name*.

##Overridden Action##

Similar to a regular action, an overridden action requires a define array, a main function, and a require, but you don't need to re-register the action (`actionModules.registerAction`). Here's a template:
```javascript
//customActionName should be the same as the one defined in config-project.js
define("customActionName",[
	//Dependencies
	"coreAction" //the core action being overridden, look at config-actions.js for the exact name
],
//main function
function(CoreAction) {
	"use strict";
	//override a function, it must be on the action, not the view or view model
        CoreAction.someFunction(){}

	return CoreAction;
});
require(["customActionName"]);
```
Essentially, you are passing in the core action, overriding any functions on that action, and passing it back.