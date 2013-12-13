## Relation Types

### Relation Based

### Query Based

### Folder Tags 

Originally a feature in HPI 1.x, folder tags sort child documents on the stage based off a repeating attribute shared by the parent folder and any child documents. It sorts them under fake sub folders keyed by the values of the 'folder tags' attribute. The default attribute is 'keywords'.

If you want to change the folder tags attribute from the default: keywords, edit your project-placeholders.properties file in OC and set the attribute restHpi.folderTagsAttr to the desired attribute.

**Note** - to get Folder Tags to work properly, you must:
* The type 'Folder' type configured in your trac's Object Type Config (OTC)
* The 'Folder' must be configured to be a container.  This defaults to false for all types as of Dec 2013.

## Options

### Enable Auto Expand
Automatically load this relation when the stage loads. If this is set to 'false' the user must click an expand button to load the results of the relation.
### Enable Info Block
Next to each result, show an infoblock with the attributes configured in admin.
### Enable Show Annotations
Next to each result, have a link to OpenAnnotate for that document.
### Enable Object Icon
Show an icon next to each object that matches the content type.
### Enable Dual Screen
Have a button next to each result to view it in 'dual screen' mode with the current doc.
### Number of Results Displayed
Set the number of results visible on loading of the relation, if there are more than this, a user must click to see them. 
### Expand With Folder Tags
When a subfolder expands, sort its contents using [folder tags](https://github.com/tsgrp/hpi/wiki/Related-Objects#folder-tags).