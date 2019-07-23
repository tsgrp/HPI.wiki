There has been a new route within OCMS that an external application can hit that will auto-launch a contextless action. With actions like Bulk Upload, you are able to pre-select the object type and auto fill properties that are passed in the URL.

## Recommendations for configuring this Bulk Upload Contextless Action
In admin, you can configure the modal to do a number of things. 
It is recommended that your modal is configured like the following: 
* modalSize: Extra Large - this way when your action pops up, it takes up the whole thing
* keyboard: Disallow - this way you cannot hit the esc key and close out of the modal
* modalBackdrop: Static - this way you cannot click outside the modal to close the modal 

## Setting up the syntax of the URL 
To access the header action, the url must look like so: `{applicationRootURL}/ocms/contextlessAction/{actionId}`

## Info on using Autolaunch specifically for Bulk Upload
### URL Format

* To launch the action:` {applicationRootURL}/ocms/contextlessAction/BulkUpload`
* To preselect the object type:  `{applicationRootURL}/ocms/contextlessAction/BulkUpload?objectType={objectTypeId}`
* To configure properties: 

`{applicationRootURL}/ocms/contextlessAction/BulkUpload?oc_property[]={propertyIdToConfigure}~:~{propertyValue}`

If your value has multiple tags, continue to add values beginning with ~:~. For example: 
`oc_property[]=folderTags~:~tag1~:~tag2`
In order to continue to add multiple properties, place an & at the end of your last property and start again. 
e.g. `oc_property[]={propertyIdToConfigure}~:~{propertyValue}&oc_property[]={aSecondPropertyIdToConfigure}~:~{aSecondPropertyValue}`and so on...

#### Some examples
1. Picking the object type and one oc_property:`http://localhost:9000/ocms/contextlessAction/bulkUpload?objectType=engDemo_drawing&oc_property[]=objectName~:~docname`

2. Multiple properties (one with two values) configured with an object type picked:`http://localhost:9000/ocms/contextlessAction/bulkUpload?objectType=engDemo_drawing&oc_property[]=objectName~:~123456789&oc_property[]=folderTags~:~tag1~:~tag2`

##### Something to note: In the URL, some characters like spaces, [] and ~:~ might be rewritten with ASCII Encoding. Therefore, the URL can look like: ...`&oc_property%5B%5D=insuranceDemo_claimantName~%3A~theClaimName`

### URL Restrictions
Depending on the browser, the amount of characters in a URL are limited. Therefore, if you have a lot of properties to configure, take note of the maximum size. On average, you should be able to configure ~35 properties. 
* Internet Explorer: 2047 chars
* Chrome: ~7500 chars


