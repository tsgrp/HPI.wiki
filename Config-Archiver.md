> The Config Archiver is an application that makes moving HPI config files to, from, and between any OpenContent repository easy. It is located in the "Tools" section within HPI admin. 

# Export #

The export functionality of the Config Archiver makes an AJAX call to an OC REST endpoint and recursively builds a ZipStream of the current appId folder of the user that sent the request. The stream is then converted to binary data, sent back to the frontend, and downloaded. The two elements of the export tab are the user preference switch and the export button.  Having the user preferences switch on "Enable" will include all user specific documents in the zip (any documents not starting with "trac-") as well as trac documents. Disabling user preferences will ONLY include documents that begin with "trac-" Clicking the export button will immediately trigger a request to OC and begin the export.  The name of the zip that is downloaded will be exactly the same as the name of the current appId for that user.  

## Using the Export tool ##

It is important to note that if the user exports the same config multiple times, the browser will include some kind of string to make the file name unique.  For example, if a user exports the `default` (downloaded as `default.zip`) appId, makes changes, and reimports, all new files will be added and files that changed will be versioned.  But if that same appId is downloaded again and the previous zip is still in the users downloads folder, the browser will give it a unique file name, such as `default (1).zip` and the Config Archiver will import this file into the `hpi` folder of the repo as `default (1)`.  To prevent this, either clear your download folder before exporting or make sure to rename the zip exactly as it should appear in the repo. 

### Importing custom configs ###

If for some reason you need to manually make the config files from scratch, make sure to select the `config` and `user` folder as a group and zip the files from that level.  If the `config` and `user` folders are inside of another folder and you intend to use that folder as the new appId, the result will either be a file structure such as `hpi/zipname/appId/config-user/`, or the import will fail.  The import tool expects the `config` and `user` folders to be the top most folders in the zip.  To prevent any problems, ensure that the `config` and `user` folders at the top level of the zip and that the zip name is correct.  


# Import #

The import side of the config archiver works by converting a user uploaded file to a base-64 encoded string and sending it to an OC REST endpoint where that string is decoded, converted into a ZipInputStream, and handled entry by entry by either versioning or creating documents. 


## Using the import tool ## 

The front end interface for importing is also fairly simple.  In browsers that support HTML5, a user will be able to drag and drop files into the well to be uploaded or files can be manually selected with the `Select configs` button.  The front end javascript will display an import button if the file extension is of type `zip`, and any time that a file has been selected for upload, there will be a `clear configs` button to choose a different file.  After clicking the import button, the drop zone element will darken, the buttons will become disabled, and a spinner will appear until the server comes back with a response.  Upon success, the server will return information about the number of folders added, and the number of documents added/versioned in an alert modal.  Note: if any documents fail, there is currently no way the front end user can tell, but the server logs will show any information regarding a failed creation or versioning of a document, as well as a log of all the documents that failed to import. 

### Permissions ###
If the user uploads a completely new appId it is important to know that there is currently no code in the Config Archiver that sets permissions - they must be manually set. The default permission set for new imports in Documentum is currently `hpi_user_acl` rather than `hpi_admin_acl` which is the typical acl for the `config` folder and its contents.  This only applies for new appIds as docs that are versioned inherit the acl from the previous document.

