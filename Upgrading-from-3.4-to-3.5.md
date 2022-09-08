Note - the 3.5 release is currently under development.

## OCMS Config Updates
Most OCMS 3.5 actions should work with 3.4 configurations.  However, as with all releases, it's recommended that you backup your configs prior to the upgrade and visit all areas in the OCMS admin to verify and tweak configurations.  For production environments, it's recommended to perform the upgrade in a Dev/QA environment and then utilize the config archiver to move upgraded configs to higher environments.

TODO - Need to update the claims and PnP default configs for this release.  As part of this process, document what is needed to make the configs work on 3.5 for existing customers who may not want to start over with the default configs.

### Distribution List Attributes
TODO - update this section to list out the steps needed to update configs to the new attribute names.  Background - in 3.5 we changed the "oc name" of the distribution list properties in order to better support non-ACS back end repositories.

### Send Notification Updates
Sned Notification were overhauled to provide a more robust experience and will need to be reconfigured to work correctly.

1. **Ad Hoc Form**

Notifications are now sent with information setup in an Ad Hoc Form. The form can have any type of attributes configured, but there are five named attributes that are associated to the Notification action

* bpm_assignees - Repeating dropdown of all users
* bpm_groupAssignee - Repeating dropdown of all groups (optional)
* bpm_notificationType - Dropdown notification classification type
* bpm_workflowDueDate - Datebox
* bpm_comment - TextArea configured with WYSIWYG option

Note: Only bpm_assignees and bpm_groupAssignee are required for notification to work. However, if not present in the form the ACA notification interface will still show columns for Notification Type, Due Date and Comment.  Any values missing on the form will result in a column that only contains blank values.

2. **Workflow Config**

In the Workflow Config section of the Admin, select the HPI Notification workflow. Add the Ad Hoc form configured above as both the Start Form and View Notification.

3. **Action Config**

In the sendNotification Action Config, there will be an option "Select Form to Display". Select the Ad Hoc form created in step one.