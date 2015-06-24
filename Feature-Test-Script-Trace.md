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
Export Native Content | downloadDocumentSpec.js
Folder Tags | 
Query-based Relationships | 
Relation-based Relationships | 
Show Annotated PDF | 
View All Documents / Recent Documents | viewAllDocumentsSpec.js
Doc Viewer - PDF.js | docviewerSpec.js
Doc Viewer - Video.js | docviewerSpec.js, videoViewerSpec.js
Doc Viewer - Image Viewer | docviewerSpec.js
Doc Viewer - HTML Viewer | docviewerSpec.js

### OpenContent Actions
Feature | Test Script
--- | ---
Acquire Wizard Workflow Task | 
Acquire Workflow Task | 
Add Documents | N/A - removed in HPI 2.3
Add Relationship | 2.0 | 
Add to Collection | 2.1 | 
Add to Collection (Doc Viewer) | 
Annotate | 2.1 | 
Bulk Properties | 2.1 | bulkPropertiesSpec.js
Bulk Import | 2.2 | bulkUploadSpec.js
Bulk Import - OpenCapture Integration | bulkUploadSpec.js
Bulk Import - Drop Off Scanning (Cover Page Generation) | bulkUploadSpec.js
Bulk Import - Cloud Links Ingestion for Dropbox | bulkUploadSpec.js
Bulk Import - Cloud Links Ingestion for Google Drive | bulkUploadSpec.js
Bulk Import - Cloud Links Ingestion for Microsoft OneDrive | bulkUploadSpec.js
Cancel Checkout | 
Cancel Wizard Form <sup>1</sup> | 
Cancel Wizard Workflow <sup>1</sup> | 
Change Collection Visibility | 
Checkin | checkinSpec.js
Checkout | 
Close Wizard Form | 
Combine PDF (Advanced) | advancedCombineToPdfSpec.js
Complete Wizard Approval Route | completeWizardApprovalRouteSpec.js
Complete Wizard Review Route | 
Complete Task | completeTaskSpec.js
Create Folder | createFolderSpec.js 
Create Folder (No Context) | createFolderSpec.js
Create Related Form  | N/A - feature not yet implemented in HPI 2.1+
Create Wizard Form | createWizardFormSpec.js
Create Wizard Form (From Workflow Docs) | createWizardFormSpec.js
Delegate Workflow Task | delegateWorkflowTaskSpec.js
Delegate Wizard Workflow Task | delegateWizardWorkflowTaskSpec.js
Delete Document(s) | deleteDocumentSpec.js
Delete Notification | 
Document Notes | documentNotesSpec.js
Download As Zip | downloadAsZipSpec.js
Download Document | downloadDocumentSpec.js
Export Folder | exportFolderSpec.js
Export Form Data | exportFormSpec.js
Export Search Results | 
Edit Doc with Google Docs | 
Folder Notes | folderNotesSpec.js
Get Lock Owner | **Remove?**
Manage Relationships | 
Manage Workflow Doc Relationships | 
Mail Merge Doc | mailMergeFieldsSpec.js
Obsolete Document | obsoleteDocumentSpec.js
OpenContent URL | **Remove?**
Periodic Review | performPeriodicReviewSpec.js
Promote / Demote Doc (Bulk) | promoteOrDemoteSpec.js
Power Promote Form | 
Power Promote Form (From Collection) | 
Reassign Wizard Workflow Task | reassignWizardWorkflowTaskSpec.js 
Redact Document (Permanent) | 
Redact Document (Role Based) | 
Remove From Collection | 2.1 | 
Remove Relationship | N/A - feature not yet implemented in HPI 2.1+
Resume (Edit) Form | 
Run Impact Assessment | N/A - feature not yet implemented in HPI 2.1+ 
Send Email | sendEmailSpec.js
Send Email chained with Folder Note | sendEmailSpec.js
Send Notification - Document | 
Send Notification - Folder | 
Set Effective Dates | setEffectiveDateSpec.js
Set Effective Dates (From Collection) | setEffectiveDateSpec.js
Start Wizard Approval Workflow | 
Start Wizard Review Workflow | 
Start Workflow | startWorkflowSpec.js
Upload New Version | 
View All Documents | viewAllDocumentsSpec.js
View Document Audit | viewAuditEventsSpec.js 
View/Edit Properties | viewPropertiesSpec.js
View Versions | viewVersionsSpec.js
View Wizard Audit Events | 
View Wizard Workflow Status | 

### HPI Dashboard
Feature | Test Script
--- | ---
Saved Search | savedSearchDashletSpec.js
Indexer Inbox | 
Active Wizard Inbox |
Recent Objects | recentObjectsSpec.js

### HPI Indexer
N/A - this module has not been fully integrated into HPI 2.1 trunk

### Other HPI Features
Picklists - Static  |
Picklists - OpenContent |
Picklists - Web Service |
Picklists - Data Dictionary | 
Picklists - JSON |
Import MSG | bulkUploadSpec.js
 

Last Updated as of HPI 2.3 features and HPI Rev 12576
