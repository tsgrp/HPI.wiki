The Config Archiver is an application that makes moving config files to, from, and between any OC database easy. It is located in the "Tools" section within HPI admin. 

# Export #
The export functionality of the Config Archiver sends an AJAX call to a OC REST endpoint and recursively builds a ZipStream which is then converted to binary data and downloaded on the front end. The two elements of the export tab are the user preference switch and the export button.  Having the user preferences switch on "Enable" will include all user specific documents in the zip (any documents not starting with "trac-") as well as trac documents. Disabling user preferences will ONLY include documents that begin with "trac-" Clicking the export button will immediately trigger a request to OC and the subsequent download.  The name of the zip that is downloaded will be exactly the same as the current appId for that user.  It is important to note that if the user exports the same config multiple times, the browser will include a 

# Import #
Import Documentation

