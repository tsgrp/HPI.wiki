This page details the features listed in the HPI [[Feature Matrix]] and where the feature is tested.

## HPI Feature Matrix Test Trace

### HPI Search
Feature | Test Script
--- | ---
Tableview | tableViewSpec.js
Gridview | gridViewSpec.js
Listview | listViewSpec.js
Search Facets | 
Cascading Attributes | formSupportSpec.js
Full Text Search | 
User Saved Search | savedSearchSpec.js
Search on all versions | advancedSearchSpec.js
Limit Search Results | 

### HPI Stage
Note, as with the Feature Matrix, the items listed here are in the HPI stage, but are not OpenContent actions.

Feature | Test Script
--- | ---
Export Native Content | downloadDocumentSpec.js, folderTreeSpec.js
Folder Tags | folderTreeSpec.js
Query-based Relationships | folderTreeSpec.js
Relation-based Relationships | folderTreeSpec.js
Show Annotated PDF | docViewerSpec.js
View All Documents / Recent Documents | viewAllDocumentsSpec.js
Doc Viewer - PDF.js | docviewerSpec.js
Doc Viewer - Video.js | docviewerSpec.js, videoViewerSpec.js
Doc Viewer - Image Viewer | docviewerSpec.js
Doc Viewer - HTML Viewer | docviewerSpec.js

### OpenContent Actions
Feature | Test Script
--- | ---
Acquire Wizard Workflow Task | N/A - removed in HPI 2.4
Acquire Workflow Task | *Basic Action*
Add to Collection | *Basic Action*
Add to Collection (Doc Viewer) | *Basic Action*
Annotate | *Basic Action*
Bulk Properties | bulkPropertiesSpec.js
Bulk Import | bulkUploadSpec.js
Bulk Import - Drop Off Scanning (Cover Page Generation) | bulkUploadSpec.js
Bulk Import - Email Ingestion from Gmail | bulkUploadSpec.js
Bulk Import - Cloud Links Ingestion for Dropbox | bulkUploadSpec.js
Bulk Import - Cloud Links Ingestion for Google Drive | bulkUploadSpec.js
Bulk Import - Cloud Links Ingestion for Microsoft OneDrive | bulkUploadSpec.js
Bulk Import - Make Document New Version as Existing Doc | bulkUploadSpec.js
Bulk Import - OpenCapture Integration | bulkUploadSpec.js
Cancel Checkout | *Basic Action*
Cancel Wizard Form | *Basic Action*
Cancel Wizard Workflow | *Basic Action*
Change Collection Visibility | *Basic Action*
Checkin | checkinSpec.js
Checkout | *Basic Action*
Close Wizard Form | *Basic Action*
Combine PDF (Advanced) | advancedCombineToPdfSpec.js
Complete Wizard Approval Route | completeWizardApprovalRouteSpec.js
Complete Wizard Review Route | *Basic Action*
Complete Task | completeTaskSpec.js
Create Doc from Template | createDocFromTemplateSpec.js
Create Folder | createFolderSpec.js 
Create Folder (No Context) | createFolderSpec.js
Create Related Form  | N/A - feature not yet implemented in HPI 2.1+
Create Wizard Form | createWizardFormSpec.js
Create Wizard Form (From Workflow Docs) | createWizardFormSpec.js
Delegate Workflow Task | delegateWorkflowTaskSpec.js
Delegate Wizard Workflow Task | delegateWizardWorkflowTaskSpec.js
Delete Document(s) | deleteDocumentSpec.js
Document Notes | documentNotesSpec.js
Download As Zip | downloadAsZipSpec.js
Download Document | downloadDocumentSpec.js
Export Folder | exportFolderSpec.js
Export Form Data | exportFormSpec.js
Export Search Results | *Basic Action*
Edit Doc with Google Docs | 
Folder Notes | folderNotesSpec.js
Manage Relationships | 
Manage Workflow Doc Relationships | 
Mail Merge Doc | mailMergeFieldsSpec.js
Move Document | moveDocumentSpec.js
Obsolete Document | obsoleteDocumentSpec.js
Periodic Review | performPeriodicReviewSpec.js
Promote / Demote Doc (Bulk) | promoteOrDemoteSpec.js
Property Integrity Check | propertyIntegrityCheckSpec.js
Power Promote | powerPromoteSpec.js
Power Promote (From Collection) | powerPromoteSpec.js
Reassign Wizard Workflow Task | reassignWizardWorkflowTaskSpec.js 
Redact Document (Permanent) | *Basic Action*
Redact Document (Role Based) | *Basic Action*
Remove From Collection | *Basic Action*
Remove Relationship | N/A - feature not yet implemented in HPI 2.1+
Resume (Edit) Form | *Basic Action*
Run Impact Assessment | N/A - feature not yet implemented in HPI 2.1+ 
Send Email | sendEmailSpec.js
Send Email chained with Folder Note | sendEmailSpec.js
Send Notification - Document | 
Send Notification - Folder | 
Send to Docusign | sendToDocusignSpec.js
Set Effective Dates | setEffectiveDateSpec.js
Set Effective Dates (From Collection) | setEffectiveDateSpec.js
Set Rendition | setRenditionSpec.js
Split PDF | splitPdfSpec.js
Start Wizard Approval Workflow | *Basic Action*
Start Wizard Review Workflow | 
Start Workflow | startWorkflowSpec.js
Upload New Version | 
View All Documents | viewAllDocumentsSpec.js
View Document Audit | viewAuditEventsSpec.js 
View/Edit Properties | viewPropertiesSpec.js
View Locations | viewLocationsSpec.js
View Renditions | viewRenditionsSpec.js
View Versions | 
View Versions - Compare Versions | *Basic Action*
View Wizard Audit Events | *Basic Action*
View Wizard Workflow Status | *Basic Action*

### HPI Dashboard
Feature | Test Script
--- | ---
Saved Search | savedSearchDashletSpec.js
Indexer Inbox | N/A - not implemented in HPI 2.2+
Active Wizard Inbox | 
Recent Objects | recentObjectsSpec.js

### HPI Folder Browser
Feature | Test Script
--- | ---
Folder Browser | folderBrowserSpec.js

### HPI User Preferences
Feature | Test Script
--- | ---
Manage Saved Searches | userPreferencesSpec.js
Clear Table View Column Preferences | userPreferencesSpec.js
Clear Dashlet Order Preferences | userPreferencesSpec.js

### HPI Indexer
N/A - this module has not been fully integrated into HPI 2.2+ trunk

### Other HPI Features
Feature | Test Script
--- | ---
Picklists - Static  | N/A - placeholder for HPI 2.4
Picklists - OpenContent |
Picklists - Web Service | N/A - Not available in HPI 2.2+
Picklists - Data Dictionary | N/A - Not available in HPI 2.2+
Picklists - JSON | N/A - Placeholder for HPI 2.4
Import MSG | bulkUploadSpec.js

Last Updated as of HPI 2.3 features and HPI Rev 12576
