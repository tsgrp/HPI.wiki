1. 1. 1. 1. ## OCMS Config Updates
Most OCMS 3.4 _should_ work with 3.3 configurations.  However, as with all releases, it's recommended that you backup your configs prior to the upgrade and visit all areas in the OCMS admin to verify and tweak configurations.  For production environments, it's recommended to perform the upgrade in a Dev/QA environment and then utilize the config archiver to move upgraded configs to higher environments.

Exception to the above:

- **Send Notification** - Notifications are now sent using a Workflow Form to provide better flexibility as to what fields are included in the notification.  Additionally, viewing notifications can now be configured as a dashlet in addition to the header modal.  See below for more information.

### Send Notification Updates
To use Notifications with OCMS 3.4, you must follow these steps:

1. Configure a Worfklow Form for sending a notification.  For example:
    - Form Name: `sendNotification`
    - Attrs:
      - `bpm_assignees` - User Assignees - Autocomplete, repeating
      - `bpm_groupAssignee` - Group Assignees - Autocomplete, repeating
      - `bpm_workflowDueDate` - Due Date - Date, single, optional
      - `bpm_comment` - Comments - Textarea, single, optional
    - Additionally any other attributes can be added in an ad-hoc manner.  Example: `notification_type`, etc
2. Set the workflow form created in the previous step as the Start Form for the HPI Notification workflow.
3. Configure the form created in step 1 for each Send Notification action.

## Repository Updates
TBD