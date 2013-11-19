**What are Folder Notes?**

Originally in HPI 1.x, folder notes are a folder action where users can attach notes to folders. Each note has a creation date, an author, note type, and of course content (restricted to < 6000 characters). Notes can also be attached to individual documents with the Document Notes action (found in the Stage Config> Doc Viewer). All document notes, along with folder notes, are stored in the folder they were created in.

**Configuration**

Just like any other folder action, in the admin panel>Stage Config>Folder Actions, you'll find the Folder Notes action. Configure either *Modal* or *Right-Side*.

To override the default dm_note, in the action config for Folder Notes, add an additional property configured like the example below:

**key**: note_object_type

**value**: *yourNoteType* (default is hpi_note)

Document notes are configured in the same way and should reflect the same configuration as Folder Notes