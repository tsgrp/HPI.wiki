## Introduction 
This page details common OCMS features and the level of support for Documentum, Alfresco, and Lucene/Solr where applicable.  If there's something you feel is missing here, check with the OCMS Product Manager and ask that it be added to the matrix.

**Notes**
* A feature marked 'Not Tested' means that it was written in generic code and tested for one of our backend repositories, but has not yet been tested for others.  Based on how OpenContent Services work, the action *should* work.  Most likely, this scenario arises when a client wants to implement a feature and their chosen back-end is Alfresco.  If we write the feature using generic code, the feature *should* work for Documentum as well, but since the client is Alfresco, it hasn't been tested yet.
* The version column notes the initial version the feature was introduced.  However, it may not have been implemented on all platforms.  So, you may see some rows where there is a version number in parentheses next to 'Yes'.  This means that it was implemented for the corresponding repository for that release.

## OCMS Feature Matrix

### Form Controls
Feature | Version | Documentum | Alfresco | Solr | Hbase | Dynamo
--- | --- | --- | --- | --- | --- | ---
AutoComplete | 2.1 | Yes | Yes | Yes | Yes | Yes
Computed<sup>1</sup> | 2.1 | Yes | Yes | N/A | Yes | Yes
Checkbox | 2.1 | Yes | Yes | Yes | Yes | Yes
DateBox<sup>2</sup> | 2.1 | Yes | Yes | Yes | Yes | Yes
DatetimeBox | 2.3 | Yes | Yes | Yes | Yes | Yes
Dropdown | 2.1 | Yes | Yes | Yes | Yes | Yes
NumericRangeSearch | 2.5 | No | Yes | No | No | No
ProximityDateSearch<sup>4</sup> | 2.4 | Yes | Yes | Yes | Yes | Yes
Radio Button | 2.1 | Yes | Yes | Yes | Yes | Yes
Textarea | 2.3 | Yes | Yes | Yes | Yes | Yes
Textarea List<sup>3</sup> | 2.3 | Yes | Not Tested | Not Tested | Not Tested | Not Tested
Textbox | 2.1 | Yes | Yes | Yes | Yes | Yes

Notes:
- All fields can have Rules applied to them.  Rules are as follows:
  - Hidden (2.4) - When checked, the field will be on the form, but will not be visible to the user
  - Visibility Dependent (2.4) - Allows the administrator to define that the field will be visible only when another field of the form has a value of `true`.
- Some fields have Options.  Example options include:
  - Textbox - min/max characters, Regex pattern validation
  - Autocomplete / Dropdown - Picklist, cascading settings
  - Date boxes - allow user to type in date.  As of OCMS 2.4, calendar can be limited to past or future
- <sup>1</sup> The computed control is read only.  It's value is derived from an admin defined pattern based on other attributes.  For example, if a policy folder has two attributes called `policy_num` and `policy_year` the object name can be computed from these attributes and automatically set to the pattern `{policy_num} - {policy_year}`.
- <sup>2</sup> Support for allowing a user to type in the date field was added in HPI 2.4.
- <sup>3</sup> The Textarea List control is a repeating text area that also appends an optional timestamp to the end of each entry.  Can only be applied to a repeating attribute.
- <sup>4</sup> The Proximity Date field allows users to search on dates in proximity to today's date.  For example: dates within 2 weeks, or in the next 6 months.  This control is called ProximityDate*Search* to indicate this control type is only useful for search forms.

### OpenContent Search
Feature | Version | Documentum | Alfresco | Solr | Hbase | Dynamo
--- | --- | --- | --- | --- | --- | ---
Table View | 2.1 | Yes | Yes | Yes | Yes | Yes
Thumbnail View | 3.0 | No (need to integrate with thumbnail server) | Yes | No (need to create thumbnail service) | No (need to create thumbnail service) | No (need to create thumbnail service)
Search Facets | 2.4 | Yes (2.4) | Yes | Yes (2.4) | Yes (2.5) | Yes
Cascading Attributes | 2.1 | Yes | Yes (2.2) | Yes (2.2) | Yes, via JDBC picklist impl (2.5) | Not Tested
Full Text Search | 2.1 | Yes | Yes | Yes | Yes | Yes
User Saved Search | 2.1 | Yes | Yes | Yes (2.5) | Yes | Yes
Public Saved Search | 2.5 | Yes | Yes | Yes (2.5) | Yes | Yes
Search on all versions<sup>1</sup> | 2.1 | Yes | Yes (see note) | N/A | Yes | No
Limit Search Results | 2.2 | Yes | Yes | Yes (2.3) | Yes | Not Tested
Advanced Search<sup>1</sup> | 2.4 | Yes | Yes | Not Tested | Not Tested | Not Tested
Composite Type Searching | 2.5 | Not Tested | Yes | Not Tested | Not Tested | Not Tested
Search Case Sensitive Mode | 3.0 | Yes | Yes | N/A | N/A | N/A
Revert Columns to Admin Defaults<sup>3</sup> | 3.0 | Yes | Yes | Yes | Yes | Yes
Revert Columns to Standard View<sup>4</sup> | 3.0 | Yes | Yes | Yes | Yes | Yes
Search Results Timing Data | 3.3 | Yes | Yes | Yes | Yes | Yes
Mobile Results View | 3.3 | Yes | Yes | Yes | Yes | Yes

Notes:
- <sup>1</sup> Searching on all version is only available in Alfresco when using the Chain Versionable module.  See [[TSG Compliance Solution]] for more information.
- <sup>2</sup>The Advanced Search module allows users to search on attributes and choose whether the values are AND'ed or OR'd.  
- <sup>3</sup> This option reverts the user's column preferences to the admin default settings.
- <sup>4</sup> This option _temporarily_ shows columns in the admin default settings, but does not alter the user's preferences.


### OCMS Stage Features
Notes:

- Items here are for features of the stage that are not OpenContent Actions.  See below for OC Action support.
- The Stage is not supported for 'Consumer Portal' implementations against Lucene/Solr

Feature | Version | Documentum | Alfresco | HBase | Dynamo
--- | --- | --- | --- | --- | --
Execute Search in Folder | 3.4 | Not Tested | Yes | Not Tested | Not Tested
Export Native Content | 2.2 | Yes | Yes | Yes | Yes
Folder Tags | 2.1 | Yes | Yes (2.2) | Yes | Yes
Instantly Execute Action | 3.3 | Yes | Yes | Yes | Not Tested
Query-based Relationships | 2.2 | Yes | Yes | Yes | Yes
Relation-based Relationships | 2.1 | Yes | Yes | Yes | No
Show Annotated PDF | 2.1 | Yes | Yes | Yes | Yes
View All Documents | 2.2 | Yes | Yes | Yes | Yes
View All Documents - Configure Query | 3.2 | Not Tested | Yes | Not Tested | Not Tested
Doc Viewer - PDF.js | 2.3 | Yes | Yes | Yes | Yes
Doc Viewer - OpenAnnotate | 2.5 | Yes | Yes | Yes | Yes
Doc Viewer - OpenAnnotateVideo | 3.0 | Not Tested | Yes | Not Tested | Yes
Doc Viewer - Video.js | 2.3 | Yes | Yes | Yes | Yes
Doc Viewer - Image Viewer | 2.3 | Yes | Yes | Yes | Yes
Doc Viewer - Image View with manipulation controls | 2.5 | Yes | Yes | Yes | Yes
Doc Viewer - HTML Viewer | 2.3 | Yes | Yes | Yes | Yes
Doc Viewer - XML | 3.3 | Yes | Yes | Yes | Yes
Doc Viewer Properties Pane | 3.4 | Yes | Yes | Yes | Yes
View Doc from Link<sup>1</sup> | 2.5 | Yes | Yes | Yes | Yes

Notes:
- <sup>1</sup> OCMS has always had the ability to view documents using a stage link, but this feature was added to stream a document back directly outside of the stage.

### OCMS Actions

Feature | Version | Documentum | Alfresco | Solr | HBase | Dynamo
--- | --- | --- | --- | --- | --- | --
Acquire Workflow Task | 2.3 | Yes | Yes | No | Yes | Not Tested
Acquire Wizard Workflow Task<sup>17</sup> | 3.3 | Yes | Yes | N/A | Yes | Not Tested
Add to Collection | 2.1 | Yes | Yes | No | Yes | Not Tested
Add to Collection (Doc Viewer) | 2.1 | Yes | Yes | No | Yes | Not Tested
Annotate | 2.1 | Yes | Yes | No | Yes | Yes
Bulk Delete Attribute | 2.5 | Not Tested | Yes | N/A | Not Tested | Not Tested
Bulk Properties | 2.1 | Yes | Yes | N/A | Yes | Yes
Bulk Properties - Auto validation | 3.2 | Yes | Yes | N/A | Yes | Yes
Bulk Upload <sup>2</sup>| 2.2 | Yes | Yes | N/A | Yes | Yes
Bulk Upload - Box Integration | 3.0 | Yes | Yes | N/A | Yes | Yes
Bulk Upload - Cloud Links Ingestion for Dropbox | 2.3 | Yes | Yes | N/A | Not Tested | Not Tested
Bulk Upload - Cloud Links Ingestion for Google Drive | 2.3 | Yes | Yes | N/A | Not Tested | Not Tested
Bulk Upload - Cloud Links Ingestion for Microsoft OneDrive | 2.3 | Yes | Yes | N/A | Not Tested | Not Tested
Bulk Upload - Drop Off Scanning (Cover Page Generation) | 2.2 | No - some issues will need to be addressed | Yes | N/A | No | No
Bulk Upload - Direct from Mobile Upload | 3.3 | Yes | Yes | N/A | Yes | Not Tested
Bulk Upload - Email Ingestion from Gmail | 2.4 | Yes | Yes | N/A | Not Tested | Not Tested
Bulk Upload - Extension Whitelist | 3.1 | Yes | Yes | N/A | Yes | Yes
Bulk Upload - Heads Up Indexing | 2.4 | Yes (only PDFs) <sup>10</sup>| Yes | N/A | Yes | Yes
Bulk Upload - Import from Print | 3.4 | Not Tested | Yes | N/A | Not Tested | Not Tested
Bulk Upload - Lookup Similar Objects | 2.5 | Not Tested | Yes | N/A | Not Tested | Not Tested
Bulk Upload - Make Document New Version as Existing Doc | 2.4 | Yes | Not Tested | N/A | Not Tested | Not Tested
Bulk Upload - OpenCapture Integration<sup>6</sup> | 2.2 | Yes | Yes | N/A | Yes | Yes
Bulk Upload - Process Required Tags | 2.5 | Yes | Yes | N/A | Yes | Yes
Bulk Upload | Extract Docs from Zip | 3.3 | Yes | Yes | N/A | Not Tested | Not Tested
Cancel Checkout | 2.1 | Yes | Yes | No | Yes | No<sup>15</sup>
Cancel Wizard Form <sup>1</sup> | 2.1 | Yes | Yes (2.2) | No | Yes | No
Cancel Wizard Workflow <sup>1</sup> | 2.1 | Yes | Yes (2.2) | No | Yes | No
Change Collection Visibility | 2.1 | Yes | Yes | No | Yes | No
Checkin | 2.1 | Yes | Yes | N/A | Yes | No<sup>15</sup>
Checkin From Cloud Service <sup>11</sup> | 2.5 - OneDrive 3.0, - Google | OneDrive Only | Yes | N/A | Not Tested | No<sup>15</sup>
Checkout | 2.1 | Yes | Yes | N/A | Yes | No<sup>15</sup>
Checkout to Cloud Service <sup>11</sup> | 2.5 - OneDrive, 3.0 - Google | OneDrive Only | Yes | N/A | Not Tested | No<sup>15</sup>
Close Wizard Form <sup>1</sup> | 2.1 | Yes | Yes (2.2) | No | Yes | No
Combine PDF (Advanced) <sup>5</sup> | 2.2 | Yes | Yes | N/A | Yes | Yes
Combine PDF - save to repo | 2.5 | Yes | Yes | N/A | Yes | Yes
Combine PDF - Generate PDF Renditions | 3.0 | Not Tested | Yes | N/A | Not Tested | Not Tested
Complete Wizard Approval Route <sup>1</sup> | 2.1 | Yes | Yes (2.2) | No | Yes | No
Complete Wizard Review Route <sup>1</sup> | 2.1 | Yes | Yes (2.2) | No | Yes | No
Complete Task | 2.5 | Yes | Yes | N/A | Yes | Not Tested
Compare Documents (With WS Compare) | 3.2 | Yes | Yes | Yes | Yes | Yes
Controlled Print | 3.2 | Yes | No | N/A | No | No
Copy AW Form | 3.3 | Yes | Yes | N/A | Not Tested | Not Tested
Copy Text (Table View Only) | 3.1 | Yes | Yes | Yes | Yes | Yes
Create Contentless Object | 2.5 | Not Tested | Not Tested | N/A | Yes | Yes
Create Doc from Template | 2.4 | Yes | Yes | N/A | Not Tested | Not Tested
Create Folder | 2.1 | Yes | Yes | No | Yes | Yes
Create Folder (Bulk from Spreadsheet) | 2.4 | Not Tested | Yes | N/A | Not Tested | Not Tested
Create Folder (No Context) | 2.1 | Yes | Yes | No | Yes | Yes
Create Related Form <sup>1</sup> | 2.1 | No | Yes | No | No | No
Create Wizard Form <sup>1</sup> | 2.1 | Yes | Yes (2.2) | No | Yes | No
Create Wizard Form (From Workflow Docs) <sup>1</sup> | 2.1 | Yes | Yes (2.2) | No | Yes | No
Delegate Workflow Task | 2.3 | Yes | Yes | N/A | Yes | Not Tested
Delegate Wizard Workflow Task <sup>1</sup> | 2.1 | Yes | Yes (2.2) | No | Yes | No
Delegate Wizard Workflow Task - Dynamic Group to Search | 3.3 | Yes | Not Tested | N/A | Not Tested | Not Tested
Delete Document(s) | 2.1 | Yes | Yes | Yes (3.2) | Yes | Yes
Document Notes<sup>8</sup> | 2.1 | Yes | Yes (2.4) | No | Yes | Yes
Document Notes Security | 2.4 | No | Yes | No | No | No
Download As Zip | 2.1 | Yes | Yes | Yes | Yes | Yes
Download Document | 2.1 | Yes | Yes | Yes | Yes | Yes
Download Related Objects | 3.3 | Yes | Yes | N/A | Not Tested | Not Tested
Export Folder | 2.2 | Yes | Yes | No | Yes | Yes
Export Form Data | 2.3 | Yes | Yes | No | Yes | No
Export Search Results to Excel | 2.1 | Yes | Yes | Yes | Yes | Yes
Export Search Results to PDF | 3.2 | Yes | Yes | Not Tested | Yes | Yes
Folder Notes | 2.1 | Yes | Yes (2.2) | No | Yes | Yes
Finish Indexing | 2.5 | No | Yes | N/A | No | No
Generate Attestation Report | 3.4.1 | Not Tested | Yes | N/A | Not Tested | No
Generate Contract<sup>4</sup> | 2.4 | No | Yes | No | No | No
Generate AW Form Approval Report | 3.3 | Yes | Yes | N/A | Yes | Yes
Generate Smartcomm Letter | 3.3 | Not Tested | Yes | N/A | Not Tested | Not Tested
Get Document Link<sup>9</sup> | 2.5 | Yes | Yes | N/A | Yes | Yes
Get Document Link - Shortlink Support | 3.0 | No | No | N/A | Yes | No
Impact Assessment | 3.2 | No | Yes | N/A | Not Tested | Not Tested
Lock Document | 2.5 | No | Yes | N/A | No | No
Make Major Version<sup>16</sup> | 3.3 | Not Tested | Not Tested | N/A | Yes | Not Tested
Manage Ad-Hoc AW Supporting Docs | 3.3 | Yes | No | N/A | No | No
Manage Legal Hold | 3.4 | No | No | N/A | Yes | No
Manage Relationships | 2.3 | Yes | Not Tested | N/A | Not Tested | Not Tested
Manage Workflow Doc Relationships <sup>1</sup> | 2.3 | Yes | Yes | No | Yes | No
Mail Merge Doc | 2.3 | Not Tested | Yes | N/A | Not Tested | Not Tested
Merge Folders (Service only, no UI) | 3.0 | No | Yes | N/A | No | No
Merge Videos | 3.2 | Not Tested | Yes | N/A | Not Tested | Not Tested
Move Document | 2.4 | Yes | Yes | N/A | No | No
Move Documents | 3.2 | Yes | Not Tested | N/A | No | No
Obsolete Document | 2.3 | Yes (3.4) | Yes | No | Yes | No
Open in New Tab | 3.0 | Yes | Yes | Yes | Yes | Yes
Periodic Review | 2.3 | Yes (3.4) | Yes | No | Yes | No
Promote / Demote Doc (Bulk) | 2.3 | Yes | Yes | N/A | Yes | No
Property Integrity Check | 2.4 | Yes | Yes | N/A | Yes | Yes
Prune PDF | 3.3 | Yes | Yes | N/A | Not Tested | Not Tested
Power Promote Form <sup>1</sup> | 2.1 | Yes | Yes (2.2) | No | Yes | No
Reassign Wizard Workflow Task <sup>1</sup> | 2.1 | Yes | Yes (2.2) | N/A | Yes | No
Reassign Wizard Workflow Task - Support for Future Approvers | 3.3 | Yes | [No](https://github.com/tsgrp/HPI/issues/1967) | N/A | Not Tested | No
Reassign Wizard Workflow Task - Dynamic Group to Search | 3.3 | Yes | Not Tested | N/A | Not Tested | Not Tested
Redact Document (Permanent) | 2.3 | Yes | Yes | N/A | Yes | Yes
Redact to a Copy <sup>14</sup> | 3.0 | Yes | Yes | N/A | Not Tested | Not Tested
Redact Documents (From Search - Permanent or Copy) | 3.2 | Not Tested | Yes | N/A | Not Tested | Not Tested
Redact Folder Documents (Permanent or Copy) | 3.2 | Not Tested | Yes | N/A | Not Tested | Not Tested
Remove From Collection | 2.1 | Yes | Yes | No | Yes | Not Tested
Remove From Container | 3.4 | No | Yes | N/A | No | No
Required Documents / Tags | 2.5 | Yes | Yes | N/A | Yes | Yes
Reset Approved AW Form to Draft | 3.3 | Yes | [No](https://github.com/tsgrp/HPI/issues/2012) | N/A | Not Tested | No
Reset Approved Controlled Doc to Draft | 3.3 | Yes | [No](https://github.com/tsgrp/HPI/issues/2012) | N/A | Not Tested | No
Resume (Edit) Form <sup>1</sup> | 2.1 | Yes | Yes (2.2) | No | Yes | No
Send Combined PDF Email | 3.4 | Not Tested | Yes | N/A | Not Tested | Not Tested
Send Email | 2.1 | Yes | Yes (2.2) | No | Yes | Yes
Send Email chained with Folder Note | 2.2 | Yes | Yes | N/A | Yes | Yes
Send Email - Email Templates | 3.0 | Yes | Yes | N/A | Yes | Yes
Send Email - Token Replacement | 3.3 | Yes | Yes | N/A | Yes | Not Tested
Send Notification - Document | 2.1 | Yes | Yes | No | Yes | Not Tested
Send to Docusign | 2.4 | Yes (return not yet implemented) | Yes | N/A | Yes (return not yet implemented) | Yes (return not yet implemented)
Send to JMS Queue | 3.4 | Not Tested | Yes | Not Tested | Not Tested | Not Tested
Send to Kira | 3.3 | Not Tested | Yes | Not Tested | Not Tested | Not Tested
Send SmartComm Message | 3.3 | Not Tested | Yes | N/A | Not Tested | Not Tested
Set Effective Dates <sup>1</sup> | 2.1 | Yes | Yes (2.2) | No | Yes | No
Set Rendition (From File Upload) | 2.3 | Yes | Yes | N/A | Yes | Yes
Set Rendition (Request re-render) | 2.5 | No | Yes | N/A | Not Tested | Not Tested
Simple Add Document <sup>4</sup> | 2.1 | Yes | Not Tested | No | Not Tested | Not Tested
Skip AW Workflow Role | 3.3 | Yes | Yes | N/A | Not Tested | Not Tested
Signature <sup>13</sup> | 2.5 | Yes | Yes | No | Yes | Yes
Soft Delete Document | 3.0 | No | No | N/A | Yes | Not Tested
Soft Delete Document - Revert | 3.3 | No | No | N/A | Yes | Not Tested
Split PDF | 2.4 | No (See [1210](https://github.com/tsgrp/HPI/issues/1210)) | Yes | N/A | No (config issue?) | Not Tested
Start Wizard Approval Workflow <sup>1</sup> | 2.1 | Yes | Yes (2.2) | No | Yes | No
Start Wizard Review Workflow <sup>1</sup> | 2.1 | Yes | Yes (2.2) | No | Yes | No
Start Wizard Review Workflow <sup>1</sup> - Group Support | 2.1 | Yes | No | No | Not Tested | No
Start Workflow | 2.1 | Yes | Yes | N/A | Yes | Not Tested
Upload New Version<sup>4</sup> | 2.1 | Yes | Yes | N/A | Yes | No
Upload Image as New Version<sup>12</sup> | 2.5 | Yes (3.0) | Yes | N/A | Yes (3.0) | Not Tested
Unlock Document | 2.5 | No | Yes | N/A | No | No
Unaquire Workflow Task<sup>7</sup> | 2.4 | Not Tested | Yes | N/A | Not Tested | Not Tested
View All Documents | 2.2 | Yes | Yes | N/A | Yes | Yes
View Document Audit | 2.3 | Yes | Yes (ocAudit Application only) | N/A | Yes | Not Tested
View/Edit Properties | 2.1 | Yes | Yes | Yes (view) No (edit) | Yes | Yes
View Folder Terms | 3.1 | Not Tested | Yes | N/A | Not Tested | Not Tested
View Locations | 2.4 | Yes | Yes | N/A | Yes | No
View Renditions | 2.4 | Yes | Yes | N/A | Yes | Yes
View Versions | 2.1 | Yes | Yes | N/A | Yes | No
View Versions - Compare Versions with Workshare Compare | 2.4 | Yes | Yes | N/A | Yes | No<sup>15</sup>
View Versions - Revert to Previous Version | 3.0 | Not Tested | Yes | N/A | Not Tested | Not Tested
View Wizard Audit Events <sup>1</sup> | 2.2 | Yes | Yes | N/A | Yes | No
View Wizard Workflow Status <sup>1</sup> | 2.1 | Yes | Yes (2.2) | No | Yes | No

Notes:
- <sup>1</sup> These tasks are Active Wizard or TSG Compliance Solution specific.  Lucene/Solr support of AW would be a major effort.  Hadoop support was added in v2.4.
- <sup>2</sup> Bulk Upload action replaces the old Add Documents action.
- <sup>3</sup> These are experimental actions that are not fully developed.
- <sup>4</sup> Action is deprecated and will be removed.
- <sup>5</sup> The Advanced Combine to PDF action replaces the Combine PDF action in v2.3.
- <sup>6</sup> OpenCapture currently is only supported on the Plugin version of Dynamsoft Image Capture Suite (ICS).  This means that OpenCapture will only work on Chrome and Firefox.  Internet Explorer support will only be available if we [implement the ActiveX version](https://github.com/tsgrp/hpi/issues/397) of ICS.
- <sup>7</sup> As of v2.4, the unaquire task action only works for non-Active Wizard workflows.  AW task support will be added upon client request.
- <sup>8</sup> As of v2.4, Document Notes are now repeating.  In other words, a note can be attached to more than one document.
- <sup>9</sup> Previous to the Get Document Link action, you could always copy and past the URL in the stage to return to a document.  However, with this action, OCMS can generate a link that:
  - Is tied to a specific version OR to a certain attribute value (Ex: the Effective Version)
  - Is streamed directly to the user, rather than viewed in the stage.  As of 2.5, streaming is the only option.  Stage support could be added at a future time.
- <sup>10</sup> Only documents that are PDFs or Images will work for 'Heads Up Indexing'. This is because of the asynchronous nature of transforming documents and a chance that the document won't have been rendered to a PDF before OpenAnnotate asks for it.
- <sup>11</sup> These actions were previously called something like 'checkoutToOneDrive' in v2.5.
- <sup>12</sup> This action is used by the image viewer to save a manipulated image back to the repo as a new version.
- <sup>13</sup> This action is used by OpenAnnotate's signature mode.  This action only works if the document has a PDF rendition.
- <sup>14</sup> In a role based redact, the object is updated with the redacted content and the original is copied to a separate object as a child document.  The redact to a copy action is the opposite - the redacted content is a new object as a child of the original document.
- <sup>15</sup> The DynamoDB implementation does not yet support document versions.  Once this is added, these actions should all work since the underlying code is repository agnostic.
- <sup>16</sup> The Make Major Version action is meant to be used for documents outside of the TSG Compliance Solution.  This action should _not_ be used for controlled/quality documents.
- <sup>17</sup> Prior to OCMS 3.3, the regular Aquire Task action worked for both simple Activiti Workflows as well as Wizard approval workflows.  However, in the 3.3 release we needed to split this out into it's own action.

### OpenContent Jobs
Note - all OpenContent Jobs are OC Actions that are automatically scheduled with Quartz.  Each implementation can control whether each job is enabled or not and it's schedule.

OC Job | Version | Documentum | Alfresco | Solr | Hbase | Dynamo
--- | --- | --- | --- |--- | --- | --- |
Purge Workflows (Active and Archived) | 3.3 | Yes | Yes | N/A | Yes | Not Tested
Close AW Forms | 3.3 | Yes | [No](https://github.com/tsgrp/HPI/issues/2004) | N/A | No | No
Obsolete Controlled Doc | 3.3 | Yes | No (Alfresco Java-based Job instead) | N/A | Yes (3.4) | No
Start Periodic Review | 3.3 | Yes | No (Alfresco Java-based Job instead) | N/A | Yes (3.4) | No
Make Controlled Documents Effective | 3.3 | Yes | No (Alfresco Java-based Job instead) | N/A | Yes (3.4) | No

### OpenContent Dashboard
Feature | Version | Documentum | Alfresco | Solr | Hbase | Dynamo
--- | --- | --- | --- | --- | --- | ---
Saved Search (Admin) | 2.1 | Yes | Yes | Yes | Yes | Yes
Inbox | 2.1 | Yes | Yes | N/A | Yes | Not Tested
Active Wizard Inbox | 2.1 | Yes | Yes | N/A | Yes | No
Recent Objects | 2.2 | Yes | Yes | Not Tested | Yes | Yes
Dashboard tabs | 3.0 | Yes | Yes | Yes | Yes | Yes
Reporting Dashlet | 3.1 | Yes | Yes | Not Tested | Not Tested | Not Tested
IFrame Dashlet | 3.2 | Yes | Yes | Yes | Yes | Yes
User Controlled Dashlet Visibility | 3.4 | Yes | Yes | Yes | Yes | Yes

### OCMS User Preferences
A central location for managing user preferences

Feature | Version | Documentum | Alfresco | Solr | Hbase | Dynamo
--- | --- | --- | --- | --- | --- | --
Manage Saved Searches | 2.4 | Yes | Yes | N/A | Yes | Yes
Clear Table View Column Preferences | 2.4 | Yes | Yes | Not Tested | Yes | Yes
Clear Dashlet Order Preferences | 2.4 | Yes | Yes | N/A | Yes | Yes
Execute Saved Search and Return Excel Results | 2.5 | Yes | Yes | Not Tested | Yes | Not Tested

### OCMS Indexer
The indexer can be launched from a saved search dashlet.  The interface side of the indexer simply allows the user to quickly edit document properties.  The typical client requirements involve pieces outside of OCMS.  For example:

1. How do the documents enter the system?  How are they marked for indexing?  The saved search dashlet should be configured to look for these documents.
1. Once the properties are set, is the document moved?  This is typically handed in a TBO (Documentum) or in Behaviors (Alfresco, Ex: TSG's autofile AMP).
1. How is the document removed from the queue?  This can be handled by OCMS form config (ex: a hidden attribute) or by TBOs/Behaviors.

Feature | Version | Documentum | Alfresco | Hbase | Dynamo
--- | --- | --- | --- | --- | ---
OCMS Indexer | 2.5 | Yes | Yes | Yes | Not Tested
Support for Multiple Document Types | 3.0 | Not Tested | Yes | Not Tested | Not Tested
Double Click to Add Value - Text and Date fields | 3.2 | Not Tested | Yes | Not Tested | Not Tested

### Active Wizard Module Features
Note: currently, only features added in Sept 2015 and after are listed here.

Feature | Version | Documentum | Alfresco | Hbase | Dynamo
--- | --- | --- | --- | --- | ---
Attach Document from Folder | 2.5 | Not Tested | Yes | Not Tested | No
Chain Versioning Module for Alfresco | 3.0 | N/A | Yes | N/A | No
Create PDF with Adobe Template | 2.5 | Yes | Yes | Yes | No
Create PDF with Word Mail Merge Template | 3.1 | Yes | Yes | Not Tested | No
Date Comparison Validation | 3.2 | Yes | Yes | Not Tested | No
Form Micro States | 2.4 | Yes | Yes | Yes | No
Generic Jobs | 3.1 | Yes (3.5) | Not Tested | Yes | No
Launch Form From Folder | 2.5 | Not Tested | Yes | Not Tested | No
Preview Attached Image | 2.5 | Yes | Yes | Yes | No
Streamline Mode | 2.5 | Yes | Yes | Yes | No
Task Reminder Emails | 2.5 | Not Tested | Yes | Not Tested | No
To Be Read Workflow | 2.5 | Not Tested | Yes | Not Tested | No
Question Grouping | 3.3 | Yes | Yes | Not Tested | No

### Other General OCMS Features
Feature | Version | Documentum | Alfresco | Solr | HBase | Dynamo
--- | --- | --- | --- | --- | --- | --
Add or Update OC License | 3.0 | Yes | Yes | Yes | Yes | Yes
Asset Overrides in Admin (Logos) | 3.4.1 | Yes | Yes | Not Tested | Yes | Not Tested
Attribute Driven Security | 2.5 | No | No | No | Yes | No
Attribute Encryption at Rest<sup>1</sup> | 2.5 | N/A (vendor supported) | N/A (vendor supported) | No | Yes | N/A (vendor supported)
Config Archiver | 3.0 | Yes | Yes | No | Yes | Yes
Custom Header Links | 2.4 | Yes | Yes | Yes | Yes | Yes
Custom Header Link Icons | 2.5 | Yes | Yes | Yes | Yes | Yes
External Form Validation | 2.5 | Not Tested | Yes | Not Tested | Not Tested | Not Tested
FTL Template Admin | 3.4.1 | Not Tested | Yes | N/A | Not Tested | Not Tested
Group Admin | 2.4 | No | No | No | Yes | No
HotDocs Integration | 2.4 | Not Tested | Yes | N/A | Not Tested | Not Tested
Non-Mandatory Aspects | 3.0 | No | Yes | N/A | N/A | N/A
Picklist - Simple (Admin defined adhoc) | 2.4 | Yes | Yes | Yes | Yes | Yes
Picklist - OpenContent | 2.1 | Yes (via DQL) | Yes (via Lucene or Data Lists) | Yes (via JDBC) | Yes (via JDBC) | Not Tested
Picklist - Web Service | 2.1 | Yes (need to write endpoint code) | Yes (need to write endpoint code) | Yes (need to write endpoint code)| Yes (need to write endpoint code) | Yes (need to write endpoint code)
Picklist - Data Dictionary | 2.1 | No | Yes | No | No | No
SAML SSO Integration | 3.4 | No | Yes | Not Tested | No | No | No
Tour (Search) | 2.5 | Yes | Yes | Yes | Yes | Yes
Tour (Stage) | 2.5 | Yes | Yes | Yes | Yes | Yes
Trac Security | 2.5 | Yes | Yes | N/A | Yes | Yes
Workflow Notifications - Slack | 3.4 | Not Tested | Yes | N/A | Not Tested | Not Tested
Workflow Notifications - MS Teams | 3.4 | Not Tested | Yes | N/A | Not Tested | Not Tested

Notes:
- <sup>1</sup> Both Documentum and Alfresco provide encryption at rest, hence it's not applicable for us to re-invent the wheel.

### Other Search Features
Feature | Version | Documentum | Alfresco | Solr | HBase | Dynamo
--- | --- | --- | --- | --- | --- | ---
Admin Search tool | 2.5 | Yes | Yes | Yes | Yes | Not Tested
Admin Search Tool - Passthrough SQL Query | 3.0 | No | Yes | N/A | N/A | N/A
Admin Search Tool - Direct SQL | 3.0 | No | Yes | N/A | N/A | N/A
Client Side Faceting | 2.4 | Yes | Yes | Yes | Yes | Yes
Configurable Search Result Indicator Icons | 2.5 | Yes | Yes | Yes | Yes | Yes
OpenAnnotate Auto-Search | 2.5 | Yes | Yes | Yes | Yes | Yes
Query Restrictions<sup>1</sup> | 2.5 | Yes (3.0) | Yes | No | No | No
CMIS Query Implementation | 3.0 | No | Yes | N/A | N/A | N/A


Notes:
- <sup>1</sup> - Query restrictions allow the administrator to add additional criteria to the search based on the trac, type being searched on, and the user's group.  For example, if the user is in group_a, tack on criteria to make sure only documents with attribute `site` set to 'Chicago'.

### Other Stage Features
Feature | Version | Documentum | Alfresco | Solr | HBase | Dynamo
--- | --- | --- | --- | --- | --- | ---
MSG Email Processing Upon Import - [see here](https://github.com/tsgrp/hpi/wiki/Processing-Outlook-MSG-Files) | 2.1 | Yes | Yes (2.2) | N/A | Yes | Not Tested
Tag Tracking Folders | 2.4 | No | Yes | N/A | No | No

### Other Non-Active Wizard Activiti Workflow Features
Feature | Version | Documentum | Alfresco | HBase | Dynamo
--- | --- | --- | --- | --- | ---
Process non-active wizard tasks in OCMS for any Activiti template | 2.5 | Yes | Yes | Yes | Not Tested
Send task emails | 2.5 | Yes | Yes | Yes | Not Tested
Send workflow finished or aborted email | 2.5 | Yes | Yes | Yes | Not Tested

### Localization
Localization support was added in v2.4.  The following languages are officially supported:

Language | Version
--- | ---
English | 2.1
Dutch | 3.4
French | 3.4
German | 3.4
Italian | 3.4
Spanish | 3.4

Unsupported machine-translated localizations:

Language | Version
--- | ---
Japanese | 2.5

### Removed Actions and Features

Feature | Version Added | Version Removed | Description
--- | --- | --- | ---
Get Lock Owner | 2.1 | 2.3 | Removed in favor of direct Ajax calls to OC
Add Documents <sup>2</sup>| 2.1 | 2.3 | Use Bulk Upload Instead
Acquire Wizard Workflow Task | 2.1 | 2.4 | Replaced by generic Acquire action
Folder Browser | 2.4 | 2.5 | Removed due to lack of client support and other priorities
List View | 2.1 | 3.0 | Removed in favor of the new grid view and table view merge
Edit Doc with Google Docs | 2.3 | 3.0 | Removed in favor of the Cloud Service action.  This action was Alfresco Specific and could never be supported on other platforms.

