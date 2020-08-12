This page details the features listed in the OCMS [[Feature Matrix]] and where the feature is tested.

## OCMS Feature Matrix Test Trace

### OCMS Search
Feature | Test Script
--- | ---
Tableview | searchResultsSpec, tableViewSpec.js
Gridview | searchResultsSpec.js
Search Facets | facetSearchSpec.js
Cascading Attributes | formSupportSpec.js
Full Text Search | searchsidebarSpec.js
User Saved Search | savedSearchSpec.js
Public Saved Search | savedSearchSpec.js
Search on all versions | advancedSearchSpec.js
Limit Search Results | searchResultsSpec.js
Advanced Search | advancedSearchSpec.js
Composite Type Searching | attributeSearchSpec.js
Search Case Sensitive Mode | attributeSearchSpec.js
Revert Columns to Admin Defaults | searchResultsSpec.js
Revert Columns to Standard View | saerchResultsSpec.js

### OCMS Stage
Note, as with the Feature Matrix, the items listed here are in the OCMS stage, but are not OpenContent actions.

Feature | Test Script
--- | ---
Export Native Content | downloadDocumentSpec.js, folderTreeSpec.js
Execute Search in Folder | viewalldocumentsSpec.js
Folder Tags | folderTreeSpec.js
Query-based Relationships | folderTreeSpec.js
Relation-based Relationships | folderTreeSpec.js
Show Annotated PDF | docViewerSpec.js
View All Documents / Recent Documents | viewAllDocumentsSpec.js
Doc Viewer - PDF.js | docviewerSpec.js
Doc Viewer - Video.js | docviewerSpec.js, videoViewerSpec.js
Doc Viewer - OpenAnnotate | docviewerSpec.js
Doc Viewer - OpenAnnotateVideo | docviewerSpec.js
Doc Viewer - Image Viewer | docviewerSpec.js
Doc Viewer - HTML Viewer | docviewerSpec.js
Doc Viewer - XML | docviewerSpec.js
Doc Viewer - Info Pane | docviewerSpec.js
View Doc from Link | docviewerSpec.js

### OpenContent Actions
Feature | Test Script
--- | ---
Acquire Wizard Workflow Task | _Basic Action_
Acquire Workflow Task | _Basic Action_
Add to Collection | _Basic Action_
Add to Collection (Doc Viewer) | _Basic Action_
Annotate | _Basic Action_
Bulk Delete Attribute | bulkDeleteAttributeSpec.js
Bulk Properties | bulkPropertiesSpec.js
Bulk Upload | bulkUploadSpec.js
Cancel Checkout | _Basic Action_
Cancel Wizard Form | _Basic Action_
Cancel Wizard Workflow | _Basic Action_
Change Collection Visibility | _Basic Action_
Checkin | checkinSpec.js
Checkin from Cloud Service | checkinFromOneDriveSpec.js
Checkout | _Basic Action_
Checkout to Cloud Service | checkoutToCloudService.js
Close Wizard Form | _Basic Action_
Combine PDF | advancedCombineToPdfSpec.js
Compare Documents | compareDocumentsSpec.js
Complete Wizard Approval Route | completeWizardApprovalRouteSpec.js
Complete Wizard Review Route | _Basic Action_
Complete Task | completeTaskSpec.js
Controlled Print | controlledPrintSpec.js
Copy Text | copytextSpec.js
Copy AW Form | copyformSpec.js
Create Doc from Template | createDocFromTemplateSpec.js
Create Contentless Object | createContentlessObjectSpec.js
Create Folder | createFolderSpec.js 
Create Related Form  | _Basic Action_
Create Wizard Form | createWizardFormSpec.js
Create Wizard Form (From Workflow Docs) | createWizardFormSpec.js
Delegate Workflow Task | delegateWorkflowTaskSpec.js
Delegate Wizard Workflow Task | delegateWizardWorkflowTaskSpec.js
Delete Document(s) | deleteDocumentSpec.js
Document Notes | documentNotesSpec.js
Download As Zip | downloadAsZipSpec.js
Download Document | downloadDocumentSpec.js
Download Related Objects | downloadRelatedObjectsSpec.js
Export Folder | exportFolderSpec.js
Export Form Data | exportFormSpec.js
Export Search Results to PDF | _Basic Action_
Export Search Results to Excel | _Basic Action_
Finish Indexing | indexerrouterSpec.js
Folder Notes | folderNotesSpec.js
Generate Attestation Report | generateworkflowreportSpec.js
Generate Form Approval Report | formapprovalreportSpec.js
Generate Smartcomm Letter | generateSmartcommLetterSpec.js
Get Document Link | getDocumentLinkSpec.js
Impact Assessment | impactAssessmentSpec.js
Lock Document | lockServiceSpec.js
Mail Merge Doc | mailMergeFieldsSpec.js
Make Major Version | makemajorversionSpec.js
Manage Ad-Hoc Supporting Docs | manageadhocdocumentsSpec.js
Manage Legal Hold | managelegalholdSpec.js
Manage Relationships | managerelationsSpec.js
Manage Workflow Doc Relationships | 
Merge Folders | (N/A - no UI as of v3.0)
Merge Videos | 
Move Document | moveDocumentSpec.js
Move Documents | movedocumentsSpec.js
Obsolete Document | obsoleteDocumentSpec.js
Open in New Tab | openNewTabSpec.js
Periodic Review | performPeriodicReviewSpec.js
Promote / Demote Doc (Bulk) | promoteOrDemoteSpec.js
Property Integrity Check | propertyIntegrityCheckSpec.js
Power Promote | powerPromoteSpec.js
Power Promote (From Collection) | powerPromoteSpec.js
Prune PDF | prunepdfSpec.js
Reassign Wizard Workflow Task | reassignWizardWorkflowTaskSpec.js 
Redact Document (Permanent) | _Basic Action_
Redact Document to a Copy | redactedAsCopySpec.js
Redact Documents from search or folder | _Basic Action_
Reset Approved Form to Draft | resettodraftSpec.js
Reset Approved Doc to Draft | resettodraftSpec.js
Remove From Collection | _Basic Action_
Remove From Container | removefromcontainerSpec.js
Remove Relationship | N/A - feature not yet implemented in HPI 2.1+
Resume (Edit) Form | _Basic Action_
Required Documents | bulkUploadSpec.js
Send Combined PDF Email | advancedcombinetopdfsendemailSpec.js
Send Email | sendEmailSpec.js
Send Notification - Document | sendNotificationSpec.js
Send Notification - Folder | sendNotificationSpec.js
Send Smartcomm Message | sendSmartCommSpec.js
Send to Docusign | sendToDocusignSpec.js
Send to JMS Queue | sendToJmsSpec.js
Send to Kira | sendToKiraSpec.js
Set Effective Dates | setEffectiveDateSpec.js
Set Effective Dates (From Collection) | setEffectiveDateSpec.js
Set Rendition | setRenditionSpec.js
Skip AW Role | skipactivitySpec.js
Soft Delete Document | deleteDocumentSpec.js
Split PDF | splitPdfSpec.js
Start Wizard Approval Workflow | _Basic Action_
Start Wizard Review Workflow | 
Start Workflow | startWorkflowSpec.js
Upload New Version | 
Unaquire Workflow Task | unacquireWorkflowTaskSpec.js
Unlock Document | 
View All Documents | viewAllDocumentsSpec.js
View Document Audit | viewAuditEventsSpec.js 
View/Edit Properties | viewPropertiesSpec.js
View Folder Terms | viewFolderTermsSpec.js
View Locations | viewLocationsSpec.js
View Renditions | viewRenditionsSpec.js
View Versions | viewVersionsSpec.js
View Wizard Audit Events | _Basic Action_
View Wizard Workflow Status | _Basic Action_

### Dashboard
Feature | Test Script
--- | ---
Saved Search | savedSearchDashletSpec.js
Inbox | inboxSpec.js
Active Wizard Inbox | inboxSpec.js
Recent Objects | recentObjectsSpec.js
Dashboard tabs | dashboardSpec.js
Reporting Dashlet | reportingDashletSpec.js

### User Preferences
Feature | Test Script
--- | ---
Manage Saved Searches | userPreferencesSpec.js
Clear Table View Column Preferences | userPreferencesSpec.js
Clear Dashlet Order Preferences | userPreferencesSpec.js
Execute Saved Search and Return Excel Results | userPreferencesSpec.js

### Indexer
Feature | Test Script
--- | ---
Indexer | indexerSpec.js

### Active Wizard Module Features
Note: currently, only features added in Sept 2015 and after are listed here.

Feature | Test Script
--- | ---
Attach Document from Folder | attachDocsControlSpec.js
Create PDF with Adobe Template | _Basic Action_
Create PDF with Word Mail Merge Template | _Basic Action_
Form Micro States | wizardWorkflowSpec.js
Generic Jobs | N/A
Launch Form From Folder | activeFormRouterSpec.js
Preview Attached Image | N/A
Streamline Mode | activeFormRouterSpec.js
Task Reminder Emails | N/A
To Be Read Workflow | N/A

### Other Features
Feature | Test Script
--- | ---
Add or Update OC License | 
Attribute Driven Security | N/A
Attribute Encryption at Rest | N/A
Config Archiver | N/A
Custom Header Links | headerSpec.js
Custom Header Link Icons | headerSpec.js
External Form Validation | validationServiceSpec
Form Controls | formSupportSpec.js
Group Admin | 
HotDocs Integration | N/A
Non-Mandatory Aspects | N/A
Picklists - Static  | N/A - placeholder for HPI 2.4
Picklists - OpenContent | N/A
Picklists - Web Service | N/A - Not available in HPI 2.2+
Picklists - Data Dictionary | N/A - Not available in HPI 2.2+
Picklists - JSON | N/A - Placeholder for HPI 2.4
Template Admin | capturetemplateexistingSpec.js, capturetemplateuielementsSpec.js
Tour (Search) | 
Tour (Stage) |
Trac Security | securitySpec.js

### Other Search Features
Feature | Test Script
--- | --- 
Admin Search tool | 
Admin Search Tool - Passthrough SQL Query | 
Admin Search Tool - Direct SQL | 
Client Side Faceting | facetSearchSpec.js
Configurable Search Result Indicator Icons | searchResultsSpec.js
OpenAnnotate Auto-Search | N/A
Query Restrictions | attributeSearchSpec.js
CMIS Query Implementation | N/A

### Other Stage Features
Feature | Test Script
--- | --- 
MSG Email Processing Upon Import | bulkUploadSpec.js
Tag Tracking Folders | bulkUPloadSpec.js

### Other Non-Active Wizard Activiti Workflow Features
Feature | Test Script
--- | --- 
Process non-active wizard tasks in OCMS for any Activiti template | *workflow*Spec.js (ex: startWorkflowSpec, delegateWorfklowTaskSpec, etc)
Send task emails | N/A
Send workflow finished or aborted email | N/A
