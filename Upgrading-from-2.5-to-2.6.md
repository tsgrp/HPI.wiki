Note - HPI 2.6 is currently in development.  This guide is subject to change as development continues.

## HPI Config Updates
With HPI 2.6 comes the concept of an 'application ID' that can be attached to one or more HPI instances hitting the same OpenContent.  If your HPI does not specify an application ID, OpenContent will assume an `appId` of `default`.  HPI's `configs` and `user` folders are now separated out by application ID in the repository.  So, for example: `/hpi/default/configs` and `/hpi/default/user`.  If you would like to upgrade from HPI 2.5 to 2.6, you can follow this approach:

1. Create a `default` folder under `/hpi` or use another app ID if you've built HPI with a different ID.
1. Move your `configs` and `user` folders from `/hpi` to `/hpi/{appId}`
1. Login to HPI 2.6 and verify configs.

Alternatively, you could also simply install a clean HPI 2.6 in a QA/Test environment:

1. Install HPI 2.6 in a QA or Test environment
1. Configure HPI based on your existing production environment
1. Upgrade the production environment to HPI 2.5
1. Port the configurations from QA/Test to Production.

## Split PDF Action
If you have a Split PDF action configured under a prior version of HPI, you may need to remove and re-add the tracs from the action configuration in order to view them in the Split PDF Action.