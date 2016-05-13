Note - HPI 2.5 is currently in development.  This guide is subject to change as development continues.

## HPI Config Updates
When migrating an existing HPI application from 2.4 to 2.5, it is recommended to backup your existing `/hpi/configs` folder, and then reconfigure HPI.  The following strategy is recommended:

1. Install HPI 2.5 in a QA or Test environment
1. Configure HPI based on your existing production environment
1. Upgrade the production environment to HPI 2.5
1. Port the configurations from QA/Test to Production.


## Controlled Doc - Alfresco Updates
The To Be Read (TBR) aspect was added as a mandatory aspect in HPI 2.5.  Here's what you need to do:

1. Ensure that the Javascript console AMP is deployed to Share
1. Ensure all Controlled documents are unlocked
1. Deploy the latest OpenContent, which will update the model
1. Run this update script in the Share Javascript console:  `HPI\trunk\setup\alfresco\upgrade\addTBRaspect.js`