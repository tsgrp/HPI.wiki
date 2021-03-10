This page contains notes for recent releases of the Alfresco Content Accelerator or ACA (previously the OpenContent Management Suite or OCMS).  Note that the OCMS to ACA name change occurred as part of the 3.4 release.

# Resources
Release notes below will reference the following resources:

- Issues and Enhancements list: https://github.com/tsgrp/hpi/issues
- Feature Matrix: https://github.com/tsgrp/hpi/wiki/Feature-Matrix

# Releases

## 3.4.3
This release adds support for Alfresco ACS 7.0.

## 3.4.2
This release was comprised of bug fixes and updates to allow for greater configurability.

### Notable Enhancements
Enhancement | Short Description | More Information
--- | --- | ---
OpenOverlay Improved Configurability with AEVT | When using the AEV Transformer (formerly OAT), OpenOverlay configurations can be overridden by placing an XML file in the repository.  Note that this is only available for certain clients and customers of Alfresco PaaS | 
Manage Content Templates | Administrators can now create content templates in the admin UI |
Manage FTL Templates | Administrators can now override FTL templates in the admin UI |
Additional OpenContent Override Layer | OpenContent external properties can now be overridden by another AMP file | [see here](https://github.com/tsgrp/OpenContent/wiki/OC-Configuration-Files)

### Full Update List
- Issues and enhancements closed: https://github.com/tsgrp/hpi/issues?q=is%3Aissue+milestone%3A3.4.2+is%3Aclosed
- No feature matrix items required for the 3.4.2 release.

## 3.4.1
Note - this release is only officially supported for the Policy and Procedure Content Accelerator.

### Notable Enhancements
Enhancement | Short Description | More Information
--- | --- | ---
Distribution Lists | Properties can be added to Quality Documents to set up distribution lists for groups and/or users | 
Logo Asset Overrides | The default login page logo, login page background, header logo, and site favicon can be overridden in the ACA admin | 
Generate Attestation Report Action | Generates an Excel report related to TBR workflow attestation status | 
Effective Date Interval from Attribute | A document's Effective date can now be set based on an attribute automatically upon Approval | 
Periodic Review Interval from Attribute | A document's periodic review interval can now be set on an attribute rather than always set to 2 years | 
FTL Template Admin | FTL templates in OpenContent can be overridden in the ACA admin | 

### Full Update List
- Issues and enhancements closed: https://github.com/tsgrp/hpi/issues?q=is%3Aissue+milestone%3A3.4.1+is%3Aclosed
- [Feature Matrix](https://github.com/tsgrp/hpi/wiki/Feature-Matrix) Items listed for 3.4.1 release.

## 3.4

### Notable Enhancements

Enhancement | Short Description | More Information
--- | --- | ---
Alfresco Content Accelerator for Claims Management | Modern Claims Management with the Alfresco Content Accelerator | [web page](https://www.tsgrp.com/solutions/policy-and-claim-management/)
Alfresco Content Accelerator for Policy and Procedure Management | Modern Policy and Procedure Management with the Alfresco Content Accelerator | [web page](https://www.tsgrp.com/solutions/compliance-for-regulated-industries/)
Workflow Notifications in Slack | Send a Slack notification to users when receiving a workflow task | [blog article](https://www.tsgrp.com/2020/02/13/ocms-integration-with-slack/)
Workflow Notifications in MS Teams | Send a Teams  notification to users when receiving a workflow task | [blog article](https://www.tsgrp.com/2020/02/26/ocms-integration-with-microsoft-teams/)
Print to Repository | Allow users to print from any location and save the print as a PDF in the repository | [blog article](https://www.tsgrp.com/2020/01/13/print-to-repository-opencontent-print-driver-support/)
User Controlled Dashlet Visibility | Users can show or hide certain dashlets based on administrative configuration | 
Execute Search within Folder | Execute a respository search in a case folder.  This is useful in scenarios where there are more documents in the folder than are allowed to come back in the initial query.  For example, a folder may only display 2,000 total results.  This query allows the user to search across a claim folder that has 10,000 or more documents. | 
Doc Viewer Properties Pane | Display additional document properties in the doc viewer pane based on configuration | 
Obsolete and Periodic Review support on Documentum | The policy and Procedure solution on Documentum now contains Obsolete and Periodic Review functionality support | 

### Full Update List
- Issues and enhancements closed: https://github.com/tsgrp/hpi/issues?q=is%3Aissue+milestone%3A3.4+is%3Aclosed
- [Feature Matrix](https://github.com/tsgrp/hpi/wiki/Feature-Matrix) Items listed for 3.4 release.

## 3.3
[Release Blog Article](https://www.tsgrp.com/2019/12/19/opencontent-management-suite-fall-2019-3-3-release/)

### Notable Enhancements

Enhancement | Short Description | More Information
--- | --- | ---
Capture 2.0 | Utilize machine learning to improve the document capture process | [blog article](https://www.tsgrp.com/2019/12/12/capture-2-0-disrupting-legacy-capture-solutions-with-machine-learning/)
SmartCOMM and Twilio Integration | Utilize SmartCOMM and Twilio to improve customer communication | [blog article](https://www.tsgrp.com/2019/10/30/introducing-smart-communications-ccm-capabilities-with-opencontent-case/)
Kira Integration | Send documents to Kira for Machine Learning analysis | [blog article](https://www.tsgrp.com/2019/11/25/machine-learning-ecm-smarter-policy-management-with-kira-ocms/)
Search timing data visualization | Report and visualize search results timing information | 
Search Results - updated mobile view | Better mobile view for search results
XML Document Viewer | View XML documents natively in the browser
Bulk Upload - Extract Zip | When uploading a zip, automatically extract contents and relate them to the zip as children | 
Copy ActiveWizard Form action | Copy an ActiveWizard form to a create a new form instance | 
Generate Active Wizard Form Approval Report action | Generate an HTML approval report for an AW Form | 
Manage Active Wizard Ad-Hoc Supporting Docs action | Add supporting documents in an ad-hoc manner, without editing the form | 
PrunePDF Action | Split off pages of a PDF to a new document.  The split pages are removed from the original document, which is versioned | 
Send Email action - support for token replacement | Place tokens in email templates to save the user from re-typing information.  For example, can automatically insert the claim ID, claimant name, etc. into a claims email | 
Active Wizard - Question grouping support | Group questions together.  Example: Addresses - in a group together, city/state/zip on one line horizontally | 

### Full Update List
- Issues and enhancements closed: https://github.com/tsgrp/hpi/issues?q=is%3Aissue+milestone%3A3.3+is%3Aclosed
- [Feature Matrix](https://github.com/tsgrp/hpi/wiki/Feature-Matrix) Items listed for 3.3 release.

## 3.2
[Release Blog Article](https://www.tsgrp.com/2019/06/21/opencontent-management-suite-spring-2019-3-2-release/)

### Notable Enhancements

Enhancement | Short Description | More Information
--- | --- | ---
Support for DynamoDB | Utilize Amazon DynamoDB as the content repository | [11 Billion Document Benchmark](https://www.tsgrp.com/2019/05/13/dynamodb-amazon-web-services-11-billion-document-benchmark/)
Compare Documents with Workshare Compare | Generate redline comparisons of documents as well as versions | [video](https://www.tsgrp.com/video/workshare-compare-for-more-efficient-review-and-approval-of-document-changes/)
Controlled Print | Control and Audit the document printing process | [blog article](https://www.tsgrp.com/2018/07/17/controlled-printing/)
Generate Impact Assessment action | Automatically generate a report of documents impacted by changing a given document | 
Redact Folder Documents (Bulk Redact) | Redact text across all documents in a case folder or search  | [folder redact article](https://www.tsgrp.com/2018/10/16/redaction-for-aws-alfresco-documentum-and-hadoop-folder-case-redaction/) , [search redact article](https://www.tsgrp.com/2018/10/19/redaction-bulk-redaction-from-search-and-thoughts-for-gdpr/)

### Full Update List
- Issues and enhancements closed: https://github.com/tsgrp/hpi/issues?q=is%3Aissue+milestone%3A3.2+is%3Aclosed
- [Feature Matrix](https://github.com/tsgrp/hpi/wiki/Feature-Matrix) Items listed for 3.2 release.

## 3.1

[Release Blog Article](https://www.tsgrp.com/2018/11/07/opencontent-management-suite-fall-2018-release/)

### Notable Enhancements

Enhancement | Short Description | More Information
--- | --- | ---
Bulk Upload - Extension whitelist | Restrict uploads to only certain file formats, rejecting others | 
View Folder Terms Action | Analyze documents in a case folder for occurrences of certain terms | [blog article](https://www.tsgrp.com/2018/10/16/case-analytics-for-insurance/)
Reporting Dashlets | Build report dashlets and visualize results with graphs | 
Create PDF from Word Mail Merge | Allow the user to fill out a form and merge the data with a Word document Template | [blog article](https://www.tsgrp.com/2018/08/09/documentum-and-alfresco-automating-personalized-documents/)

### Full Update List
- Issues and enhancements closed: https://github.com/tsgrp/hpi/issues?q=is%3Aissue+milestone%3A3.1+is%3Aclosed
- [Feature Matrix](https://github.com/tsgrp/hpi/wiki/Feature-Matrix) Items listed for 3.1 release.

## 3.0

### Notable Enhancements

Enhancement | Short Description | More Information
--- | --- | ---
Search Results Thumbnail view | View thumbnail previews of search results
AEV Video (previously OpenAnnotate Video) support | View and annotate videos | [blog article](https://www.tsgrp.com/2017/11/20/alfresco-or-documentum-openannotate-support-for-video-annotations/)
Bulk Upload - Integration with Box | Utilize Box as a source for content in the Bulk Upload action | 
Checkout / Checkin from Cloud Service - Support for Google Drive | Edit documents directly in Google Docs | 
Send Email - Templates | Set up email templates for users to streamline the email creation process | 
Dashboard - Tabbed layout | Arrange dashlets by tabs to organize and speed up the dashboard | 
Alfresco Chain Versionable AMP Support for Controlled Documents | Versioning and Security improvements for Alfresco | [blog article](https://www.tsgrp.com/2017/08/14/alfresco-versioning-how-to-make-it-better-with-the-tsg-chain-version-module/)
Config Archiver | Utility to archive and upload OCMS configurations | 
Non-Mandatory Aspect Support (Alfresco) | Support for applying a non-mandatory aspect to an object type | 

### Full Update List
- Issues and enhancements closed: https://github.com/tsgrp/hpi/issues?q=is%3Aissue+milestone%3A3.0+is%3Aclosed
- [Feature Matrix](https://github.com/tsgrp/hpi/wiki/Feature-Matrix) Items listed for 3.0 release.

## 2.5

- Issues and enhancements closed: https://github.com/tsgrp/hpi/issues?q=is%3Aissue+milestone%3A2.5+is%3Aclosed
- [Feature Matrix](https://github.com/tsgrp/hpi/wiki/Feature-Matrix) Items listed for 2.5 release.

## 2.4

- Issues and enhancements closed: https://github.com/tsgrp/hpi/issues?q=is%3Aissue+milestone%3A2.4+is%3Aclosed
- [Feature Matrix](https://github.com/tsgrp/hpi/wiki/Feature-Matrix) Items listed for 2.4 release.

## 2.3

- Issues and enhancements closed: https://github.com/tsgrp/hpi/issues?q=is%3Aissue+milestone%3A2.3+is%3Aclosed
- [Feature Matrix](https://github.com/tsgrp/hpi/wiki/Feature-Matrix) Items listed for 2.3 release.

## 2.2

- Issues and enhancements closed: https://github.com/tsgrp/hpi/issues?q=is%3Aissue+milestone%3A2.2+is%3Aclosed
- [Feature Matrix](https://github.com/tsgrp/hpi/wiki/Feature-Matrix) Items listed for 2.2 release.


## 2.1

- Issues and enhancements closed: https://github.com/tsgrp/hpi/issues?q=is%3Aissue+milestone%3A2.1+is%3Aclosed
- [Feature Matrix](https://github.com/tsgrp/hpi/wiki/Feature-Matrix) Items listed for 2.1 release.
