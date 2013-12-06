Send Email is a Folder and Stage action that sends email to recipients. When sending an email, only the email body is included in the email. The copy stored in the docbase includes any content from the To:, Cc:, Bcc:, Subject, and body fields.

An email may be sent with an optional attachment from the parent folder's children, so long as the child is a document. 

##Configuration##

###Max Subject Length###

The maximum number of characters allowed in the subject line of an email. If left blank, the default maximum is ten (10) characters.

###Email Storage Location###

The subfolder of all correspondence sent from the parent folder. If left blank, all correspondence will be stored in the parent folder.
  
###Email Object Type###

This is the object type for Send Email. The default object type is *HPIEmailMessage*. It can be overridden with a custom object type.

###Email Relationship###

Is the relationship between an email and its attachments. For example, in a related objects view, it would show the attachments of an email and vice versa.

###Folder Tags###

In the Stage Config, under Folder Action and Doc Viewer respectively, you can add 'tags' to the correspondence  . In the Correspondence folder, these 'tags' will group together any correspondence with that tag. Any correspondence without a tag will be stored in the parent folder.

**Note:** If you have both the folder and document action configured for send email, you will want to have the same tags in both configurations.

###Folder Notes Integration###

Users can toggle attaching a folder note in addition to the rest of their email (default is Off). When a user turns on Folder Notes Integration, they must configure a chained action for Send Email to fire Folder Notes. Details are here: [[Chained Actions]]. Just like regular folder notes, a note requires a Note Object Type (defaults to *hpi_note*) and a Note Type (defaults to *Correspondence*). When Folder Notes Integration is enabled, a second editor will appear under the email body called Folder Note. If the note is sent without any content, the email's subject line will be substituted. The note that is created will be linked to the email being sent.
