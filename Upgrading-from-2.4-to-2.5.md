Note - HPI 2.5 is currently in development.  This guide is subject to change as development continues.

## HPI Config Updates
When migrating an existing HPI application from 2.4 to 2.5, it is recommended to backup your existing `/hpi/configs` folder, and then reconfigure HPI.  The following strategy is recommended:

1. Install HPI 2.5 in a QA or Test environment
1. Configure HPI based on your existing production environment
1. Upgrade the production environment to HPI 2.5
1. Port the configurations from QA/Test to Production.

### Configuration Notes

- *Folder Notes* - The note object type name was previously set to `hpi_note`.  This was changed to `HPI Note` (the OC name) with HPI rev 16403.
- *Recent Objects Dashlet* - The recent objects dashlet now allows for configuring recent folders / documents. The dashlet must be deleted and reconfigured with HPI rev 17691.

## Alfresco Model Updates

### HPI Email Message
With the 2.5 release, the HPI Email Message now has `tsg:renditioned` as a mandatory aspect.  When upgrading, you have one of two options:

1. After deploying the new model, run a script to add the aspect to the existing objects.  Care should be taken to ensure that this is done in batches.  Attaching this aspect to an object will kick off a HTML to PDF conversion on the Transformation Server.
1. Alternatively, stick with HTML emails, and remove the mandatory aspect from the model.  With this approach, emails will not be available for use in actions like Combine PDF and cannot be annotated. 

## Controlled Doc - Alfresco Updates
The To Be Read (TBR) aspect was added as a mandatory aspect in HPI 2.5.  Here's what you need to do:

1. Ensure that the Javascript console AMP is deployed to Share
1. Ensure all Controlled documents are unlocked
1. Deploy the latest OpenContent, which will update the model
1. Run this update script in the Share Javascript console:  `HPI\trunk\setup\alfresco\upgrade\addTBRaspect.js`