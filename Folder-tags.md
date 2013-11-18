## What are Folder Tags?

Originally a feature in HPI 1.x, folder tags sort child documents on the stage based off a repeating attribute shared by both the parent folder and any child documents. It sorts them under fake sub folders keyed by the values of the folder tags attribute.

## Configuration

In the Admin panel>Stage Config>Related Objects there is a new Relation Type called Folder Tags (in addition to relation and query based). From there, set it up as you would normally.

**Relation Type**: Folder Tags

If you want to change the folder tags attribute from the default: keywords, edit your project-placeholders.properties file and set the attribute restHpi.folderTagsAttr to the desired attribute.

