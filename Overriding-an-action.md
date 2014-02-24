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

Similar to a regular action, an overridden action requires a define array, a main function, and a require. In the function, you need to use the [underscore extend function](http://underscorejs.org/#extend) to override your function or attribute. You will return the result of this function. Before doing that, though, you will need to register your action. You will use a unique string name for the first parameter, but for the 'actionId' property in the third parameter, use the name of the action you are overriding. In the config parameter of the registerAction module, you will put your overriding function/parameter. Here's a template:
```javascript
//customActionName should be the same as the one defined in config-project.js
define("abbspiraFolderNotes",[
	//Dependencies
	"foldernotes", //the core action being overridden, look at config-actions.js for the exact name
        "modules/actions/actionmodules"
],
//main function
function(FolderNotes, actionModules) {
	"use strict";
	//set a local variable equal to the result of the underscore extend function
	//first param is an empty object, second is the original action module (param above)        
	var AbbspiraFolderNotes = _.extend({}, FolderNotes);
        
	//function that we are going to use to override the original FolderNotes
	//writePermissionEvaluatorFunction
	var writePermissionEvaluator = function(note){
	    return true;
	}
	//first param is the unique name (will show up in the available actions in admin
	//second param is our augmented action module
	//in third param, actionId is the same as the one used for the original folder notes
	//Also, we populate 'runtimeOptions' which is where we override our permission evaluator
	actionModules.registerAction("abbspiraFolderNotes", AbbspiraFolderNotes, {
		"actionId" : "folderNotes",
		"label" : "Folder Notes",
		"icon" : "envelope",
		"handler" : "modalActionHandler",
		//here is where our overriding happens
		"runtimeOptions" : {
		   "writePermissionEvaluator" : writePermissionEvaluator
		}
	});

	return AbbspiraFolderNotes;
});
require(["abbspiraFolderNotes"]);
```

Now, in the admin, you will want to use your overridden action in place of the original. Both ids will show up in the list (above, both 'folderNotes' and 'abbspiraFolderNotes' will be in the list), so you could theoretically use your overridden action in one place and the non-overridden one somewhere else. You can also have two different implementations of the same overridden action. For folder notes, for example, in one trac you may want write access only for the creator, but in another place you may want write access for anyone, but within a certain time constraint.