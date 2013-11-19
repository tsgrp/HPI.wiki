**What are Folder Notes?**

Originally in HPI 1.x, folder notes are a folder action where users can attach notes to folders. The new default note type is hpi_note. An hpi_note has the following attributes:

* note_detail: abbreviated note_content <= 3000 characters
* note_type: a classification given to each note, such as "Authority", "Corrspondance, "Procedural", etc. pulled from form support in a note_type picklist
* note_attachment: if the note was created from Document Notes, note_attachment is the objectId of the parent document. Otherwise, it is undefined

These notes are now stored in a hidden folder inside the parent container called .folder-notes, not .hpi-info.

Notes can also be attached to individual documents with the Document Notes action (found in the Stage Config> Doc Viewer). All document notes, along with folder notes, are stored in the .folder-notes folder of the parent folder of the document.

**Configuration**

Just like any other folder action, in the admin panel>Stage Config>Folder Actions, you'll find the Folder Notes action. Configure either *Modal* or *Right-Side*.

To override the default hpi_note, in the action config for Folder Notes, add an additional property configured like the example below:

**key**: note_object_type

**value**: *yourNoteType* (default is hpi_note)

This note_object_type configuration also must be configured as such in OpenContent.

Document notes is a document action and folder notes is a folder action. If their configurations don't match, they will not work as expected.