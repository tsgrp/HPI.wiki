## HPI Config Updates
When migrating an existing HPI application from 2.3 to 2.4, it is recommended to backup your existing `/hpi/configs` folder, and then update your existing configs.  Specifically, a number of attribute selectors in the admin changed from simple values to label/value pairs.  Attributes should be verified and re-selected throughout the various configs.

**Upgrade Content Model (Wizard Alfresco)**
To update without old content, update OC and HPI, and clear cached items in your deployed tomcat. Deploy new code. Using Alfresco Share, update your configs by grabbing the latest from edge2.tsgrp.com/share. If you don't care to maintain existing content, delete all content from share, otherwise continue with the next section.

**Maintain existing content (Wizard Alfresco)**
To maintain existing content, first you will need to modify a property in alfresco.defaults.properties. 
Set the following property: 

`_alfresco.controlledDocuments.upgradeFromControlledToQuality=true_ `

* Redeploy updpated code. Verify in the tomcat's alfresco.defaults.properties. that this property is set to true (If it is not, the script will corrupt all of your controlled doc content).
*  Once verified, start the tomcat and navigate to the javascript console in share. Before moving forward, confirm that all Controlled Documents are unlocked.
*  If any are found that are checked out, please check-in before moving forward.
*  Next, run the following script:

`     var nodes = search.luceneSearch('TYPE:aw\\:controlledDocument AND NOT TYPE:aw\\:qualityDocument');`
 
     `for each(var node in nodes) {`
         `logger.log(node.name + ' (' + node.typeShort + '): ' + node.nodeRef);`
           	     `node.specializeType('aw:qualityDocument');`
           	     `if(node.hasAspect('tsg:draft')){`
                               	`node.removeAspect('tsg:draft');`
                          	`node.addAspect('tsg:qualityDraft');`
           	`}`
           	`if(node.hasAspect('tsg:pendingApproval')){`
                          	`node.removeAspect('tsg:pendingApproval');`
                          	`node.addAspect('tsg:qualityPendingApproval');`
           	`}`
           	`if(node.hasAspect('tsg:inReview')){`
                          	`node.removeAspect('tsg:inReview');`
                          	`node.addAspect('tsg:qualityInReview');`
           	`}`
           	`if(node.hasAspect('tsg:approved')){`
                          	`node.removeAspect('tsg:approved');`
                          	`node.addAspect('tsg:qualityApproved');`
           	`}`
           	`if(node.hasAspect('tsg:effective')){`
                          	`node.removeAspect('tsg:effective');`
                          	`node.addAspect('tsg:qualityEffective');`
           	`}`
           	`if(node.hasAspect('tsg:superseded')){`
                          	`node.removeAspect('tsg:superseded');`
                          	`node.addAspect('tsg:qualitySuperseded');`
           	`}`
           	`if(node.hasAspect('tsg:obsolete')){`
                          	`node.removeAspect('tsg:obsolete');`
                          	`node.addAspect('tsg:qualityObsolete');`
           	`}`
           	
     `}`


* Once finished with the script, make sure to change the property back to false:
`_alfresco.controlledDocuments.upgradeFromControlledToQuality=false_ `

* After this is done, redeploy the updated code.

