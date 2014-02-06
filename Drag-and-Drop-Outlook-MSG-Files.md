HPI provides some out of the box components to allow the repository to process MSG files when they are added to the system.  The general goals and requirements are to:

1. Pull off the relevant email attributes: To, From, CC, BCC, and Subject and set the relevant metadata fields
1. Store any attachments in the repository and relate them back to the original email.  The email is the parent, any attachments are children.
1. Generate a PDF for the email message.  Typically, this is only done in our code if the repository is not setup to render MSG content to PDF automatically.

## Documentum Notes
Out of the box functionality is meant to be a good starting point for this feature.  Most clients will want to customize the exact behavior.  Some general notes:

* The bulk of the requirements are handled in the HPIEmailMessage TBO.  Therefore, the code will only run when the user selects to import a MSG file as an hpi_email_message object.  Client projects may want to adapt this behavior for other repository object types.
* Attachments are stored in the same folder as the MSG file.
* Attachments are created as hpi_email_attachment objects.  This is currently not configurable, but if a client would like to change this we should think of a good way to make it configurable.  We could put it in the action config, but that would mean that TBO would have to look into the HPI configs, which is not readily available.  Clients that want to change this may also want the email attachments to inherit certain properties from the folder.  This functionality would need to be added to their TBO.
* Attachments are not automatically tagged.  Some client implementations may want to tag the attachments with the same values as the MSG file.  With the out of the box setup, attachments will only display if the hpi_emailed relationship is setup in the HPI Stage.  Some clients may prefer this behavior.  
* Reading Outlook MSG files is tricky and not completely abstracted away using Apache POI.  We have tested the functionality with Outlook 2007 email messages (which is what our current clients have used), but we would not be surprised if tweaks are needed for future or past versions of Outlook.
* MSG file attachments are not supported by the version of POI we are using.  These attachments will be skipped.

## Alfresco Notes
This feature has not been implemented on Alfresco yet (as of Q1 2014).  To get this to work, we would need to write an Alfresco behavior based on the functionality in the Documentum TBO above.